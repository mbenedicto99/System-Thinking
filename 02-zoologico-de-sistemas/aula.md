# Aula · Etapa 2 · Cap. 2: Uma breve visita ao zoológico de sistemas

Página interativa desta aula: [Zoológico de sistemas](https://claude.ai/artifact/DJqE1gKpj3AGWtee4LTUQA) (cópia do código em [visual/index.html](visual/index.html)). Os diagramas em Mermaid estão em [diagramas/zoologico.md](diagramas/zoologico.md).

O capítulo 1 deu as peças: estoques, fluxos e os dois tipos de laço. O capítulo 2 é um passeio por combinações típicas dessas peças, como quem visita animais num zoológico. A ideia que atravessa o capítulo é que estruturas parecidas geram comportamentos parecidos, então reconhecer a estrutura ajuda a prever o que vai acontecer.

## Um estoque, dois laços de equilíbrio: o termostato

O aquecedor tenta levar a sala até a meta do termostato, enquanto o calor vaza para fora. São dois laços de equilíbrio com alvos diferentes disputando o mesmo estoque. Como o vazamento nunca para, a sala se estabiliza um pouco abaixo da meta, porque o aquecedor só trabalha quando já existe uma diferença. Meadows tira daqui uma lição geral: a informação que um laço entrega só pode afetar o comportamento futuro, e a meta de um laço de equilíbrio precisa ser ajustada para compensar o que drena ou alimenta o estoque. Quem regula o termostato um pouco acima do que quer sentir já aplica isso sem saber.

## Um estoque, um laço de reforço e um de equilíbrio: população e capital

A população cresce pelos nascimentos (reforço) e diminui pelas mortes (equilíbrio). Enquanto a natalidade supera a mortalidade, o reforço domina e o crescimento é exponencial. Quando as taxas se cruzam, a dominância passa para o laço de equilíbrio e o comportamento muda de natureza, sem que nenhuma peça nova entre no sistema. O capital de uma economia industrial tem exatamente a mesma estrutura, com investimento no lugar dos nascimentos e depreciação no lugar das mortes, e por isso se comporta da mesma maneira.

Meadows usa esses exemplos para lembrar o que um modelo responde. Ele não prevê o futuro; ele responde a perguntas do tipo "o que aconteceria se". Para julgar um modelo, pergunte se os fatores que o movem tendem a se comportar daquele jeito, se o sistema reagiria daquele jeito e o que move os próprios fatores.

## Um estoque com atrasos: a concessionária

A concessionária quer manter estoque para dez dias de vendas. Quando as vendas sobem, o estoque cai, o gerente pede mais carros e o estoque se recupera: um laço de equilíbrio simples. Só que existem três atrasos. O gerente leva dias para perceber que as vendas mudaram de verdade, mais alguns para decidir quanto pedir, e a fábrica leva outros dias para entregar. Quando os carros chegam, a falta já virou excesso, e o estoque oscila.

O resultado contraintuitivo é que reagir mais rápido piora a oscilação, enquanto reagir com mais calma a suaviza. Atrasos estão em toda parte e determinam fortemente o comportamento de um sistema. Mudar a duração de um atraso pode mudar tudo, para melhor ou para pior.

## Dois estoques: petróleo e pesca

Aqui o capital (poços ou barcos) cresce por reforço, reinvestindo o lucro, mas o lucro depende de um segundo estoque, o recurso. No petróleo, que não se renova, o limite está no estoque: a extração cresce, atinge um pico e desaba quando fica cara demais extrair o que sobrou. Dobrar o tamanho da jazida empurra o pico só uns poucos anos para frente.

Na pesca, que se renova, o limite está no fluxo de regeneração. Dependendo da eficiência da frota, o sistema chega a um equilíbrio, oscila em ciclos de expansão e quebra, ou entra em colapso quando a frota captura mais rápido do que os peixes conseguem se repor. A regra geral do capítulo: num sistema físico que cresce, há pelo menos um laço de reforço que puxa o crescimento e pelo menos um laço de equilíbrio que esbarra num limite.

## Perguntas de reflexão

Por que o termostato nunca alcança exatamente a temperatura desejada quando há perda de calor constante? O que acontece com o comportamento de um sistema quando a dominância passa de um laço para outro, e onde você já viu isso acontecer? Por que reagir mais rápido, na concessionária, pode aumentar as oscilações em vez de reduzi-las? E que atraso existe no sistema que você mapeou no capítulo 1: de percepção, de resposta ou de entrega?

## Exercício

O exercício desta etapa está em [exercicio.md](exercicio.md): montar o modelo da concessionária numa planilha. A página interativa traz a tabela de fórmulas, linha por linha, para servir de ponto de partida.
