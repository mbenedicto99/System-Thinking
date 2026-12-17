# Diagramas · Etapa 3 · Cap. 3: Por que os sistemas funcionam tão bem

## Resiliência: vários laços de equilíbrio sobre o mesmo estoque

```mermaid
flowchart LR
    E[Estoque no centro de distribuição]
    E -. "B: reposição normal" .-> E
    E -. "B: estoque de segurança" .-> E
    E -. "B: fornecedor alternativo" .-> E
    E -. "B: caminhão de reserva" .-> E
```

Cada laço a mais é uma forma diferente de o sistema voltar depois de um choque. Eficiência máxima costuma cortar os laços que parecem ociosos.

## Hierarquia e subotimização no sistema âncora

```mermaid
flowchart TD
    R[Rede de supermercados] --> CD[Centro de distribuição]
    R --> L[Lojas<br/>meta: produto fresco]
    CD --> T[Transporte<br/>meta: caminhão cheio]
    CD --> A[Armazenagem<br/>meta: câmara bem ocupada]
    T <-. "metas em conflito no fluxo de expedição" .-> L
```
