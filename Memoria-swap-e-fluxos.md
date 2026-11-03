# Memória, swap e fluxos

Este documento descreve o comportamento implementado no estado NGXS **`BlocksState`** (`simulateOSBlocks`) e nas constantes de perfil de hardware em `memory-simulation.constants.ts`, no commit `7e53b1d` da branch `main`.

## Onde o “swap ligado” é decidido

- Estado: `BlocksStateModel.useSwap`.
- Valor inicial: `DEFAULT_USE_SWAP` é **`false`**. O swap não começa ligado.
- UI: interruptor no diálogo de criação de processo (“Simular com swap…”).
- Ao alterar: ação **`BlocksAction.SetUseSwap`**. Se o valor for o mesmo, nada muda. Se mudar, atualiza `useSwap`, grava no `localStorage` e despacha **`Processes.StopProcesses()`**. Processos, memória, registros e relógios reiniciam, no mesmo efeito do comando Parar. Não há realocação parcial sobre o estado anterior.

## Perfis de “hardware” simulado

A função **`getMemoryHardwareProfile(useSwap)`** escolhe o perfil:

| Modo | RAM (blocos) | Swap (blocos) | Máx. páginas / processo¹ | Máx. processos |
|------|--------------|---------------|---------------------------|-----------------|
| **Com swap** (`useSwap === true`) | 20 | 25 | 1 | 8 |
| **Sem swap** (`useSwap === false`) | 125 | 0 | 5 | 15 |

¹ “Página” no simulador = **5 blocos** (`PAGING_BLOCKS_PER_PAGE` em `BlocksState`).

**Total de molduras** com swap: RAM + swap = **45** (`TOTAL_FRAMES_PHYSICAL_PLUS_SWAP`), usado nas validações de alocação quando `useSwap` está ativo.

O valor 120 não é o perfil deste commit. Ele aparece apenas num comentário sobre um commit anterior.

---

## Fluxo geral — **com swap** (`useSwap === true`)

```mermaid
%%{init: {'flowchart': {'useMaxWidth': false, 'padding': 20, 'nodeSpacing': 50, 'rankSpacing': 55}, 'themeVariables': {'fontSize': '13px'}}}%%
flowchart TD
  A["Criar processo /<br/>alocar blocos"] --> B{"Algoritmo<br/>blockScaling"}
  B -->|"First / Best /<br/>Worst Fit"| C["Alocação contígua<br/>só na RAM"]
  B -->|"FIFO / LRU /<br/>NRU"| D["allocatePagingWithSwap<br/>ResidentLimit"]
  D --> E["No máximo 1 página<br/>na RAM por processo"]
  E --> F{"RAM tem<br/>moldura livre?"}
  F -->|Não| G["Vítima é o processo:<br/>blocos dele vão ao swap"]
  G --> F
  F -->|Sim| H["Página do processo<br/>entra na RAM"]
  H --> I["BringToPhysicalMemory<br/>traz do swap"]
  I --> J{"RAM cheia<br/>nesse retorno?"}
  J -->|Sim| G
  J -->|Não| K["Página volta à RAM"]
```

Pontos importantes:

1. **`AllocateBlocks`** conta molduras livres na RAM e no swap e exige capacidade coerente com `TOTAL_FRAMES_PHYSICAL_PLUS_SWAP`. Se o pedido exceder essa soma, a alocação é recusada e o processo que pedia molduras não recebe evento de histórico.
2. **FIFO / LRU / NRU** entram em **`allocatePagingWithSwapResidentLimit`**. O residente fica com no máximo **`MAX_RESIDENT_PAGES_IN_RAM_WITH_SWAP`** página na RAM, isto é, **5 blocos**. O código prevê enviar ao swap os blocos que excedam a primeira página, mas o teto de uma página faz a interface não acionar essa ramificação. Não há, no uso previsto, um “resto” em `swapBlocks`.
3. Se a RAM não tiver moldura livre, a vítima é um **processo**, não uma página isolada. Nesse perfil ele tem uma página. **`moveToSwap`** transfere cada bloco dele e grava o evento de local `swap`. Se não houver vaga, aquele bloco não sai da RAM e não gera evento; os blocos já transferidos permanecem registrados.
4. **`BringToPhysicalMemory`** traz para a RAM a página que está no swap, por **`moveToPhysical`**. Se o processo já exceder o limite de blocos na RAM, **`moveOneRamBlockOfProcessToSwapPreferTail`** move um bloco antes. Se a RAM estiver cheia, a mesma escolha de vítima expulsa o processo residente. Com `useSwap === false`, há aviso e não se traz nada do swap.
5. **`allocatedBlocks`**: índices de RAM são diretos. Índices de swap são `ALLOC_SWAP_BASE + slot`, com base **1.000.000** (`encodeSwapInAlloc` / `swapIndexFromAllocEntry`).
6. A movimentação concluída entra em `pageAllocationHistory` por **`appendPageLocationEvent`**, com sequência, página, local (`physical` ou `swap`) e índices. O registro inicial usa **`recordInitialPagePlacements`**.

---

## Fluxo geral — **sem swap** (`useSwap === false`)

```mermaid
%%{init: {'flowchart': {'useMaxWidth': false, 'padding': 20, 'nodeSpacing': 50, 'rankSpacing': 55}, 'themeVariables': {'fontSize': '13px'}}}%%
flowchart TD
  A["Criar processo /<br/>alocar blocos"] --> B{"Algoritmo<br/>blockScaling"}
  B -->|"First / Best /<br/>Worst Fit"| C["Encaixe na RAM<br/>(125 blocos)"]
  B -->|"FIFO / LRU /<br/>NRU"| D["runPagingAllocate<br/>RamOnly"]
  D --> E["Aloca só na RAM<br/>até caber"]
  E --> F{"RAM<br/>cheia?"}
  F -->|Sim| G["Mensagem de remoção<br/>no histórico"]
  G --> H["Evict: processo<br/>inteiro da RAM"]
  H --> I["FIFO / LRU / NRU<br/>escolhem o processo"]
  I --> E
  F -->|Não| J["Processo só<br/>em RAM"]
```

Pontos importantes:

1. **`swapBlocks`** tem comprimento **0**. **`moveToSwap`** devolve `false` se não houver área de swap.
2. **`AllocateBlocks`**, na paginação, verifica se há blocos livres suficientes na RAM. First-Fit, Best-Fit e Worst-Fit usam só a RAM.
3. **FIFO / LRU / NRU** chamam **`runPagingAllocateRamOnly`**. Enquanto as molduras livres não bastam, **`getVictimBlockIndex`** escolhe o processo e **`evictEntireProcessFromRam`** o retira por inteiro. Antes disso, o histórico recebe a mensagem “Processo removido da memória física”, sem local e sem índices.
4. **`BringToPhysicalMemory`** não traz página do swap quando `useSwap === false`.
5. **`clearPageAllocationHistoryIfFirstPlacement`** só apaga o histórico com swap ligado e com o processo fora da RAM e do swap. Sem swap, essa limpeza não ocorre.

---

## Histórico e término

| Situação | O que o histórico grava |
|----------|-------------------------|
| Movimentação concluída | Sequência, página, local (`physical` ou `swap`) e índices dos blocos. |
| Desalocação integral, sem swap | Sequência, página e a mensagem de remoção. Sem local e sem índices. |
| Swap cheio no meio da troca | O bloco que não saiu da RAM não gera evento. Os já transferidos permanecem. |
| Recusa de alocação | Nenhum evento no processo que pedia molduras. |
| Término (`ReleaseBlocks` / `ReleaseBlockById`) | Nenhum evento. Libera molduras na RAM e no swap e retira o identificador da fila. |
| Suspensão | Nenhum evento novo e não apaga os já gravados. |

Nenhum desses formatos guarda o instante de `simulationClock` nem campos separados de origem e destino. PID, prioridade e tempo de CPU permanecem no processo.

---

## Peculiaridades (comportamento a ter em mente)

| Tópico | Detalhe |
|--------|---------|
| Reinício ao mudar opções | Trocar **swap** ou o **tipo de escalonamento de blocos** dispara **`StopProcesses()`** e reinicia a simulação. Política contígua força `useSwap` para `false`. |
| Processo canônico | **`getCanonicalProcess`** / **`rebindProcessToCanonical`** mantêm o mesmo `Process` de `ProcessesState`, para `swap`, `referenced` e `modified` ficarem alinhados. |
| NRU | Um **`Math.random()`** dentro da menor classe não vazia, na ordem 0, 1, 2, 3. `modified` nunca recebe `true`, então as classes 1 e 3 ficam vazias. A disputa é entre a classe 0 (`R = 0`) e a classe 2 (`R = 1`). |
| Limpeza de `R` | **`ClearReferenceBits`** só com NRU selecionado e swap ativo, a cada 15 segundos de `performance.now()`. Zera `referenced` na RAM e no swap. Não altera `modified` e não usa `simulationClock`. |
| Molduras livres | Podem ser embaralhadas com `sort(() => Math.random() - 0.5)` antes da ocupação. |
| `localStorage` | Chave **`simulateOSBlocks`**. Se os tamanhos de `blocks` ou `swapBlocks` não baterem com o perfil, **`normalizeBlocksStateFromStorage`** repõe o layout e preserva o que for seguro, como `blockScaling`. |
| Sincronização entre abas | Listener **`storage`**. |
| Uma página na RAM com swap | **`MAX_RESIDENT_PAGES_IN_RAM_WITH_SWAP`** = 1. Governa o retorno do swap e a alocação paginada com swap. |

---

## Principais ações (`blocks.action.ts`)

| Ação | Papel |
|------|--------|
| `AllocateBlocks` | Pedido de alocação (`process`, `memoryBlocksRequired`); encaminhado a `runMemoryBlockScaling`. |
| `ReleaseBlocks` / `ReleaseBlockById` | Liberam o processo na RAM e no swap e retiram o identificador da fila. Não geram evento de histórico. |
| `BringToPhysicalMemory` | Traz a página do swap para a RAM quando `useSwap` está ativo. |
| `PickBlockScalingType` | Escolhe First/Best/Worst/FIFO/LRU/NRU e reinicia a simulação. |
| `ClearReferenceBits` | Zera `referenced` na RAM e no swap. Só é disparada no NRU com swap ativo. |
| `SetUseSwap` | Alterna o perfil de hardware e reinicia a simulação. |
| `ResetState` | Reinicia os blocos e mantém `useSwap` e `blockScaling`. |

---

## Principais funções / métodos em `BlocksState` (memória)

| Função / método | Resumo |
|-----------------|--------|
| `allocateBlocks` | Valida RAM ou RAM+swap e chama `runMemoryBlockScaling`. |
| `runFirstFit` / `runBestFit` / `runWorstFit` | Partições contíguas na RAM. |
| `runFIFO` / `runLRU` / `runNRU` | Com swap, `allocatePagingWithSwapResidentLimit`. Sem swap, `runPagingAllocateRamOnly`. |
| `allocatePagingWithSwapResidentLimit` | No máximo uma página na RAM. Se faltar moldura, o processo vítima vai ao swap. |
| `runPagingAllocateRamOnly` | Sem swap: escolhe o processo e o remove por inteiro da RAM. |
| `moveToSwap` | Move um bloco da RAM para um slot livre do swap e grava o evento de local `swap`. Sem vaga, devolve `false` e não grava evento. |
| `moveBlocksToSwap` | Move todos os blocos de RAM de um processo vítima para o swap. |
| `moveToPhysical` | Traz a página do swap para a RAM. Se não houver moldura, expulsa o processo vítima. |
| `evictEntireProcessFromRam` | Libera todas as molduras do processo e o tira de `allocationOrderIds`. |
| `appendPageLocationEvent` | Evento de movimentação: sequência, página, local e índices. |
| `appendPageHistoryNotice` | Evento da desalocação integral: sequência, página e mensagem, sem local e sem índices. |
| `getVictimBlockIndex` | FIFO por `allocationOrderIds`, LRU por `lastAccessed`, NRU por classes de `R` e `M`, com `M` falso. |
| `setUseSwap` | Ação NGXS do interruptor de swap. |
| `saveStateToLocalStorage` / `loadStateFromLocalStorage` / `normalizeBlocksStateFromStorage` | Persistência e ajuste de layout. |

---

## Ligação ao resto da app

- **Processos**: `ProcessesState` trata escalonamento, estados e entrada e saída. A memória entra em `BringToPhysicalMemory` e na liberação ao terminar.
- **UI**: `memory-manager`, `process-manager` e os diálogos de criar e editar processo leem os tetos por `getMaxProcessesCap`, `getMaxPagesPerProcessCap` e `getUseSwap`.

Para executar o projeto localmente, ver o **`README.md`** na raiz do repositório.