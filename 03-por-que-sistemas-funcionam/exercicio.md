# Exercício · Etapa 3 · Cap. 3: Por que os sistemas funcionam tão bem

Mapeie os níveis hierárquicos do sistema âncora. Aponte uma fonte de resiliência que ele tem e um ponto onde ela foi sacrificada, e descreva um caso de auto-organização que você observou ali.

## Desenvolvimento

_Resposta (Marcos, 17/12/2026):_ Na borda estão as prateleiras dos mercados, os produtos devem estar frescos e disponíveis. Caso a logística não funcione bem aparecem buracos nestas prateleiras ou produtos ruins. Os consumidores deixam de entender que o mercado é bom, passando aos concorrentes. Neste caso não há reorganização e resiliência. Mudando para a situação do Kubernetes, a resiliência é o estado do cluster; ela é sacrificada com descompasso do consumo e sazonalidade não prevista, e são necessários ajustes de configuração porque a resiliência não é suficiente. Um atalho foi a observabilidade histórica: antes do Natal a configuração é ajustada em +30%.

_Comentário:_ A prateleira é o nível certo para começar, e a saída de clientes é um laço de reforço de declínio (prateleira vazia, menos clientes, menos venda, menos investimento), por isso parece não haver recuperação. Os níveis hierárquicos do centro ainda precisam ser listados (rede, centro, transporte, armazenagem, lojas, prateleira). No Kubernetes, o ajuste de +30% antes do Natal é meta-resiliência: um laço de aprendizado que muda o parâmetro de outro laço. O fato de a equipe ter criado esse hábito a partir da observabilidade, sem ninguém mandar, é auto-organização.

## O que aprendi
