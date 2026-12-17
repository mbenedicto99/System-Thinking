# Perguntas · Etapa 3 · Cap. 3: Por que os sistemas funcionam tão bem

## 1. Qual a diferença entre resiliência e estabilidade? Dê um exemplo de sistema estável e pouco resiliente.

_Resposta (Marcos, 17/12/2026):_ Estável é um sistema que tem pouca chance de erro; resiliente é um sistema que pode errar mas se recupera rápido. Um exemplo de sistema resiliente é um cluster Kubernetes.

_Comentário:_ A definição de resiliente está certa. Para Meadows, estável é o sistema cujo estado varia pouco, o que não garante que ele aguente um choque. O Kubernetes é um ótimo exemplo de resiliência: o laço de reconciliação compara o estado desejado com o real e corrige a diferença, um laço de equilíbrio clássico, e há vários deles (réplicas, health checks, reagendamento de nós). Faltou o exemplo pedido de sistema estável e pouco resiliente, como uma aplicação com uma única instância num único servidor, que roda igual por meses até o dia em que o servidor cai.

## 2. Em que situações a busca por eficiência ou produtividade corrói a resiliência?

_Resposta (Marcos, 17/12/2026):_ Um subsistema dentro de um sistema maior, se ficar mais eficiente, pode quebrar o modelo global. Exemplo: se o consumo de comida varia desproporcionalmente ou o subsistema de distribuição trabalha 5x mais rápido, pode quebrar o subsistema de logística, tornando o sistema sem resiliência e confiabilidade.

_Comentário:_ Boa observação, e ela antecipa a subotimização: a eficiência local de uma parte sobrecarrega a parte vizinha. O caso típico do capítulo é um pouco diferente: a eficiência que elimina folga, como rodar o cluster a 95% de uso para economizar ou zerar o estoque de segurança. Tudo funciona melhor no dia normal e não há margem quando o choque chega.

## 3. Quando uma hierarquia deixa de servir aos níveis de baixo, quais sinais aparecem?

_Resposta (Marcos, 17/12/2026):_ Quebras em blocos do subsistema, que podem colapsar o sistema como um todo. Os níveis mais baixos normalmente são os mais distribuídos e incorporam grande parte da execução; se não forem confiáveis, o colapso é iminente.

_Comentário:_ Correto ao dizer que a base concentra a execução, e é por isso que a hierarquia existe para servi-la. Os sinais que Meadows aponta são de outro tipo: partes perseguindo metas próprias contra o todo, o topo controlando demais e tirando autonomia de quem executa, e informação da base que não chega a quem decide. Quebras em bloco costumam ser a consequência desses sinais.
