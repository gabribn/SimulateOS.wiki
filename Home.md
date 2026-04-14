# SimulateOS — Wiki

Simulador de conceitos de **Sistema Operacional** em **Angular**, com foco em **gerenciamento de memória** (alocação contígua e paginação) e **processos** (escalonamento e estados).

## Páginas

- [Memória, swap e fluxos](Memoria-swap-e-fluxos) — comparação modo com swap / sem swap, peculiaridades do código e referência às principais ações e funções.

## Visão geral da aplicação

1. **Processos** — criados via diálogo; armazenados em NGXS (`simulateOSProcesses`). Tipos CPU-bound / IO-bound, fatia de tempo, prioridades conforme o algoritmo escolhido no gerenciador de processos.
2. **Memória** — blocos físicos (`blocks`) e, quando aplicável, área de **swap** (`swapBlocks`). O algoritmo de “encaixe” ou de **substituição de páginas** é o `blockScaling` (First Fit, Best Fit, Worst Fit, FIFO, LRU, NRU).
3. **Persistência** — estado dos blocos é salvo em `localStorage` (`simulateOSBlocks`), com normalização ao carregar se o perfil de hardware (tamanhos de RAM/swap) não bater com o armazenado.