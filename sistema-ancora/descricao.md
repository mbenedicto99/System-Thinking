# Sistema âncora

O sistema real acompanhado do início ao fim do estudo. Todos os exercícios voltam a ele.

## Qual é o sistema

Um cluster Kubernetes em produção, com suas aplicações, o tráfego que recebe e a equipe que o opera (escolhido por Marcos em 17/12/2026, por ser o sistema em que ele tem mais domínio e enxerga melhor as interações).

Primeiro esboço com o vocabulário dos capítulos 1 a 3:

| Peça | No cluster |
| --- | --- |
| Estoques | Réplicas (pods) em execução; capacidade livre dos nós; fila de requisições; orçamento de erro (error budget) |
| Fluxos | Pods criados e encerrados; nós adicionados e removidos; requisições chegando e sendo atendidas |
| Laços de equilíbrio | Reconciliação dos controllers (estado desejado contra estado real); HPA (uso contra meta de CPU ou latência); cluster autoscaler (pods pendentes contra capacidade); health checks reiniciando pods |
| Laços de reforço | Tempestade de retries (falha gera mais tentativas, que geram mais carga e mais falha); falha em cascata entre serviços |
| Atrasos | Janela de métricas do HPA; tempo de subida do pod (imagem, readiness); provisionamento de nó novo; tempo até a equipe perceber e reagir |
| Limites | Cota de recursos, tamanho máximo do node pool, limites do banco e de APIs externas |
| Hierarquia | Cluster, namespaces, deployments, réplicas, contêineres; plataforma e times de produto |
| Meta-resiliência | Ajuste de configuração por sazonalidade a partir da observabilidade histórica (+30% antes do Natal) |

## O problema persistente

Picos de latência e escalonamento que oscila (Marcos, 17/12/2026).

Hipótese inicial a testar: os dois são o mesmo problema, com a estrutura da concessionária do capítulo 2. O estoque que importa é o trabalho em espera (requisições na fila ou em voo), e o HPA é um laço de equilíbrio que tenta manter a capacidade (pods prontos) em linha com ele. Há três atrasos no caminho: percepção (coleta e janela das métricas), resposta (ciclo do HPA e janelas de estabilização) e entrega (subida do pod, readiness e, se faltar nó, provisionamento). Enquanto a capacidade não chega, a fila cresce e a latência dispara; quando chega, o pico já passou, sobra capacidade, o HPA reduz, e o próximo pico encontra o cluster curto de novo.

Pela lição do capítulo 2, deixar o HPA mais agressivo (reagir mais rápido) tende a aumentar a oscilação. Os pontos mais promissores são encurtar o atraso de entrega (pods que sobem rápido, capacidade de reserva aquecida) e antecipar a demanda conhecida, como o ajuste sazonal que a equipe já faz.

## Eventos recentes

## Padrão ao longo do tempo

Gráfico de um dia enviado por Marcos em 17/12/2026: ![Tráfego, réplicas e latência](diagramas/trafego-replicas-latencia.png)

O tráfego tem cinco picos regulares (por volta de 03h, 08h, 13h, 18h e 22h), indo de cerca de 18 mil para 60 mil requisições por segundo em menos de uma hora. A latência p95 sobe de cerca de 30 ms para perto de 370 ms exatamente no pico. As réplicas ficam em 1.000 durante toda a subida do tráfego e só saltam para cerca de 2.800 depois do pico, quando a latência já voltou ao normal. Depois descem em degraus (cerca de 1.900 e então 1.000) ao longo de umas duas horas, e o pico seguinte encontra o cluster de novo em 1.000.

## Estrutura suspeita

O padrão confirma a hipótese do laço de equilíbrio com atraso, com uma nuance: o atraso total do HPA é do mesmo tamanho da duração do pico. A capacidade chega fora de fase. Ela não ajuda na latência, que já caiu sozinha com o tráfego, e fica ociosa no vale (custo). Não é a correção exagerada da concessionária, e sim um laço lento demais para acompanhar uma perturbação rápida.

Como os picos são regulares e previsíveis, os pontos de alavancagem mais prováveis são: antecipar a demanda (escalonamento agendado minutos antes de cada pico, a mesma lógica do ajuste de Natal); reduzir o atraso de percepção, escalando por um indicador que se move antes (taxa de requisições ou fila) em vez de uma média atrasada; e reduzir o atraso de entrega (pods que sobem rápido, capacidade aquecida).

Dado confirmado por Marcos (17/12/2026): o HPA escala pela latência. Isso explica o atraso de percepção. A latência é um sintoma tardio e não linear: fica quase plana enquanto há folga e só dispara perto da saturação, então o sinal chega quando o cluster já está sobrecarregado. A janela do p95 soma mais atraso. E quando os pods novos sobem, a latência já caiu com o tráfego, o que libera a redução. O laço está medindo a consequência, não a causa. A alternativa é escalar por uma medida da causa, como requisições por segundo por pod, e deixar a latência como proteção.

## Histórico

Em 16/12/2026 o âncora escolhido foi um centro de distribuição de uma rede de supermercados, com os problemas de perdas de perecíveis e caminhões vazios (hipótese: subotimização entre a meta do transporte, caminhão cheio, e a das lojas, produto fresco). Em 17/12 Marcos preferiu trocar para o Kubernetes. O centro de distribuição segue útil como exemplo nas aulas 2 e 3.
