# Memória, swap e fluxos

Este documento descreve o comportamento implementado no estado NGXS **`BlocksState`** (`simulateOSBlocks`) e nas constantes de perfil de hardware em `memory-simulation.constants.ts`.

## Onde o “swap ligado” é decidido

- Estado: `BlocksStateModel.useSwap`.
- Valor inicial: `DEFAULT_USE_SWAP` (por omissão **true**).
- UI: interruptor no diálogo de criação de processo (“Simular com swap…”).
- Ao alterar: ação **`BlocksAction.SetUseSwap`** — atualiza `useSwap`, grava no `localStorage` e despacha **`Processes.StopProcesses()`** (reinício de processos e simulação, alinhado à mensagem na UI).

## Perfis de “hardware” simulado

Função **`getMemoryHardwareProfile(useSwap)`** escolhe o perfil:

| Modo | RAM (blocos) | Swap (blocos) | Máx. páginas / processo¹ | Máx. processos |
|------|--------------|---------------|---------------------------|-----------------|
| **Com swap** (`useSwap === true`) | 20 | 25 | 1 | 8 |
| **Sem swap** (`useSwap === false`) | 120 | 0 | 5 | 15 |

¹ “Página” no simulador = **5 blocos** (`PAGING_BLOCKS_PER_PAGE` em `BlocksState`).

**Total de molduras** com swap: RAM + swap = **45** (`TOTAL_FRAMES_PHYSICAL_PLUS_SWAP`), usado nas validações de alocação quando `useSwap` está ativo.

---

## Fluxo geral — **com swap** (`useSwap === true`)

```mermaid
%%{init: {'flowchart': {'useMaxWidth': false, 'padding': 20, 'nodeSpacing': 50, 'rankSpacing': 55}, 'themeVariables': {'fontSize': '13px'}}}%%
flowchart TD
  A["Criar processo /<br/>alocar blocos"] --> B{"Algoritmo<br/>blockScaling"}
  B -->|"First / Best /<br/>Worst Fit"| C["Alocação contígua<br/>só na RAM"]
  B -->|"FIFO / LRU /<br/>NRU"| D["Paginação com limite<br/>de residentes na RAM"]
  D --> E["1 página na RAM<br/>(5 blocos) por processo"]
  E --> F["Resto nos slots<br/>swapBlocks"]
  F --> G["RAM cheia: vítimas<br/>→ swap (FIFO/LRU/NRU)"]
  G --> H["BringToPhysicalMemory<br/>traz do swap"]
  H --> I["Se preciso: RAM → swap<br/>(preferência tail)"]
```

Pontos importantes:

1. **`AllocateBlocks`** — com swap, conta molduras livres **RAM + swap**; exige capacidade total coerente com `TOTAL_FRAMES_PHYSICAL_PLUS_SWAP`.
2. **FIFO / LRU / NRU** — entram em **`allocatePagingWithSwapResidentLimit`**: no máximo **`MAX_RESIDENT_PAGES_IN_RAM_WITH_SWAP`** página(s) na RAM (na prática, **1 página = 5 blocos**); o resto vai para `swapBlocks`. Se não houver RAM livre suficiente, o código **desaloca páginas de outros processos para o swap** conforme a variante (`fifo` / `lru` / `nru`).
3. **`BringToPhysicalMemory`** — se o processo tem conteúdo no swap, traz para RAM; se já exceder o limite de blocos RAM do processo, usa **`moveOneRamBlockOfProcessToSwapPreferTail`** antes de **`moveToPhysical`**. Se a RAM estiver cheia, **`moveToPhysical`** pode expulsar uma **vítima inteira** para o swap (`moveBlocksToSwap`) segundo FIFO/LRU/NRU (`getVictimBlockIndex`).
4. **Codificação em `allocatedBlocks`** — índices de RAM são índices diretos; swap usa valores **`>= ALLOC_SWAP_BASE`** (`encodeSwapInAlloc` / `swapIndexFromAllocEntry`).
5. **Histórico de páginas** — com swap, eventos em `pageAllocationHistory` (RAM vs swap) via **`appendPageLocationEvent`** e registos iniciais em **`recordInitialPagePlacements`**.

---

## Fluxo geral — **sem swap** (`useSwap === false`)

```mermaid
%%{init: {'flowchart': {'useMaxWidth': false, 'padding': 20, 'nodeSpacing': 50, 'rankSpacing': 55}, 'themeVariables': {'fontSize': '13px'}}}%%
flowchart TD
  A["Criar processo /<br/>alocar blocos"] --> B{"Algoritmo<br/>blockScaling"}
  B -->|"First / Best /<br/>Worst Fit"| C["Encaixe na RAM<br/>(120 blocos)"]
  B -->|"FIFO / LRU /<br/>NRU"| D["runPagingAllocate<br/>RamOnly"]
  D --> E["Aloca só na RAM<br/>até caber"]
  E --> F{"RAM<br/>cheia?"}
  F -->|Sim| G["Evict: processo<br/>inteiro da RAM"]
  G --> H["FIFO / LRU / NRU<br/>escolhem vítima"]
  H --> E
  F -->|Não| I["Processo só<br/>em RAM"]
```

Pontos importantes:

1. **`swapBlocks`** tem comprimento **0**; **`moveToSwap`** devolve `false` se não houver área de swap.
2. **`AllocateBlocks`** — para algoritmos de paginação, verifica se `blocks.length >= memoryBlocksRequired`; para encaixe, usa só blocos livres na RAM.
3. **FIFO / LRU / NRU** — **`runPagingAllocateRamOnly`**: enquanto não houver blocos RAM livres suficientes, **`evictEntireProcessFromRam`** remove **todo** um processo vítima da RAM (não há swap para receber páginas). A vítima é escolhida por **`getVictimBlockIndex`**.
4. **`BringToPhysicalMemory`** — se o processo só está na “RAM lógica” mas o código detectaria swap: com `useSwap === false`, há **avisos** e **não** se traz do swap (`swapBlocks` vazio na prática).
5. **`pageAllocationHistory`** — a limpeza no primeiro “placement” depende de `useSwap` em **`clearPageAllocationHistoryIfFirstPlacement`** (só atua com swap ligado).

---

## Peculiaridades (comportamento a ter em mente)

| Tópico | Detalhe |
|--------|---------|
| Reinício ao mudar opções | Trocar **swap** ou o **tipo de escalonamento de blocos** dispara **`StopProcesses()`** e pode reexecutar alocação (`PickBlockScalingType`). |
| Referências ao processo “canónico” | **`getCanonicalProcess`** / **`rebindProcessToCanonical`** mantêm o mesmo `Process` que em `ProcessesState`, para flags `swap`, `referenced`, etc., ficarem alinhadas. |
| NRU | Escolha **aleatória** dentro da classe NRU de menor prioridade (vários `Math.random`). |
| Ordem de molduras vazias | Em vários sítios os índices livres são **baralhados** antes de escolher (`sort(() => Math.random() - 0.5)`). |
| `localStorage` | Chave **`simulateOSBlocks`**. Se o JSON tiver tamanhos de `blocks`/`swapBlocks` incompatíveis com o perfil atual, **`normalizeBlocksStateFromStorage`** repõe layout e preserva o que for seguro (ex.: `blockScaling`). |
| Sincronização entre separadores | Listener **`storage`** para alinhar estado entre abas. |
| Limite de 1 página na RAM (com swap) | Constante **`MAX_RESIDENT_PAGES_IN_RAM_WITH_SWAP`** (= 1); governa `bringToPhysicalMemory` e a estratégia de alocação paginada com swap. |

---

## Principais ações (`blocks.action.ts`)

| Ação | Papel |
|------|--------|
| `AllocateBlocks` | Pedido de alocação (`process`, `memoryBlocksRequired`); encaminhado a `runMemoryBlockScaling`. |
| `ReleaseBlocks` / `ReleaseBlockById` | Libertar processo ou bloco; limpa RAM **e** swap. |
| `BringToPhysicalMemory` | Referência / trazer páginas do swap para RAM (modo com swap). |
| `PickBlockScalingType` | Escolhe First/Best/Worst/FIFO/LRU/NRU; reinicia processos e realoca. |
| `ClearReferenceBits` | NRU / referência: põe `referenced = false` em processos nas caixas RAM e swap. |
| `SetUseSwap` | Alterna perfil de hardware e reinicia processos. |
| `ResetState` | Reinicia blocos mantendo `useSwap` e `blockScaling`. |

---

## Principais funções / métodos em `BlocksState` (memória)

| Função / método | Resumo |
|-----------------|--------|
| `allocateBlocks` | Validações globais (RAM vs RAM+swap); chama `runMemoryBlockScaling`. |
| `runFirstFit` / `runBestFit` / `runWorstFit` | Partições contíguas na RAM. |
| `runFIFO` / `runLRU` / `runNRU` | Delegam em `allocatePagingWithSwapResidentLimit` **ou** `runPagingAllocateRamOnly` consoante `useSwap`. |
| `allocatePagingWithSwapResidentLimit` | Paginação com swap: residente limitado na RAM, resto no swap, pressão com variantes fifo/lru/nru. |
| `runPagingAllocateRamOnly` | Paginação sem swap: eviction **de processo inteiro** da RAM. |
| `moveToSwap` | Move **um** bloco RAM para um slot livre do swap; atualiza `allocatedBlocks` com encoding de swap. |
| `moveBlocksToSwap` | Move **todos** os blocos RAM de um processo (vítima) para o swap. |
| `moveToPhysical` | Traz página do swap para RAM; pode expulsar vítima para swap se não houver moldura livre. |
| `getVictimBlockIndex` | Seleciona processo vítima (FIFO por `allocationOrderIds`, LRU por `lastAccessed`, NRU por classes R/M). |
| `setUseSwap` | NGXS `@Action` para o interruptor de swap. |
| `saveStateToLocalStorage` / `loadStateFromLocalStorage` / `normalizeBlocksStateFromStorage` | Persistência e migração de layout. |

---

## Ligação ao resto da app

- **Processos**: `ProcessesState` (escalonamento, estados, IO). Interage com memória em despachos como `BringToPhysicalMemory` e libertação ao terminar.
- **UI**: `memory-manager`, `process-manager`, diálogos de criar/editar processo reflectem caps via selectores `getMaxProcessesCap`, `getMaxPagesPerProcessCap`, `getUseSwap`.

Para mais instruções de execução local, ver o **`README.md`** na raiz do repositório.
