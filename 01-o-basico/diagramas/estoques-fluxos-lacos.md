# Diagramas · Etapa 1 · Cap. 1: O básico

## Estoque e fluxos (a banheira)

```mermaid
flowchart LR
    F((fonte)) -- "fluxo de entrada<br/>torneira" --> E[Estoque<br/>água na banheira]
    E -- "fluxo de saída<br/>ralo" --> S((sumidouro))
```

## Laço de equilíbrio (B): o café esfriando

```mermaid
flowchart LR
    T[Temperatura do café] -- "+" --> D[Diferença para o ambiente]
    D -- "+" --> P[Perda de calor]
    P -- "−" --> T
```

Um sinal negativo no caminho fecha um laço de equilíbrio: o estoque é empurrado de volta para a meta (a temperatura da sala).

## Laço de reforço (R): juros compostos

```mermaid
flowchart LR
    S[Saldo aplicado] -- "+" --> J[Juros recebidos]
    J -- "+" --> S
```

Só sinais positivos, ou um número par de negativos, fecham um laço de reforço. Tempo para dobrar ≈ 70 ÷ taxa percentual.
