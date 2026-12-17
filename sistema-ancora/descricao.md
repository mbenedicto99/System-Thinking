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

## Estrutura suspeita

## Histórico

Em 16/12/2026 o âncora escolhido foi um centro de distribuição de uma rede de supermercados, com os problemas de perdas de perecíveis e caminhões vazios (hipótese: subotimização entre a meta do transporte, caminhão cheio, e a das lojas, produto fresco). Em 17/12 Marcos preferiu trocar para o Kubernetes. O centro de distribuição segue útil como exemplo nas aulas 2 e 3.
