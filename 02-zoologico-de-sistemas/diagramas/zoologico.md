# Diagramas · Etapa 2 · Cap. 2: Uma breve visita ao zoológico de sistemas

## Termostato: dois laços de equilíbrio

```mermaid
flowchart LR
    A[Aquecimento] --> S[Calor na sala]
    S --> V[Vazamento]
    S -. "B1: diferença para a meta" .-> A
    S -. "B2: diferença para lá fora" .-> V
```

## População: reforço e equilíbrio

```mermaid
flowchart LR
    N[Nascimentos] --> P[População]
    P --> M[Mortes]
    P -. "R: natalidade" .-> N
    P -. "B: mortalidade" .-> M
```

## Concessionária: equilíbrio com atrasos

```mermaid
flowchart LR
    E[Estoque de carros] -- "−" --> D[Discrepância]
    D -- "+ ‖ atraso de resposta" --> P[Pedidos à fábrica]
    P -- "+ ‖ atraso de entrega" --> En[Entregas]
    En -- "+" --> E
    V[Vendas] -- "‖ atraso de percepção" --> VP[Vendas percebidas]
    VP -- "+" --> ED[Estoque desejado]
    ED -- "+" --> D
```

## Capital e recurso

```mermaid
flowchart LR
    I[Investimento] --> K[Capital]
    K --> Dp[Depreciação]
    K -- "+" --> X[Extração]
    R[(Recurso)] -- "+ rendimento" --> X
    X -- "esgota" --> R
    X -- "+ lucro" --> I
```

Petróleo: o recurso não se renova e o limite está no estoque. Pesca: o recurso se regenera e o limite está no fluxo de regeneração.
