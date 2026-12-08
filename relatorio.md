# Relatório

# Relatório: Defensive Security Engineer

Copie este arquivo para `entregas/relatorio.md` e preencha. Apague as instruções entre colchetes.

Este é o documento para o cliente. A ordem da investigação, as hipóteses e os descartes ficam em [`template-notas.md`](template-notas.md). A regra fica em `entregas/deteccoes/`. Aqui entra só o que alguém precisa para decidir e corrigir.

## Resumo
 Um ip teve um comportamento anormal diante de outros ip's que passavam por ali nas consultas no site da rede, onde todos retornavam um codigo 200. Porem esse, teve multiplos retornos de "400" fazendo com que eu analisasse esse comportamento inadequado. Consegui confirmar isso atraves do log WAF que é por onde se bloqueia. O codigo GET retornou 200 para esse IP. A confiança é baixa por apenas analisar esses pontos de logs por mais que tenham bastante evidencia. Analisar os logs e comparar os comportamentos de multiplos ip's em diferentes index patterns.


| Conclusão | Confiança | Severidade | Onde |
| --- | --- | --- | --- |
| O ip malicioso: 3.129.187.38 gerou multiplos retornos "400" nos logs "edge.access". E retorno do codigo: 200 no index: edge.waf para GET, com aviso de alerta. | baixa | Média | edge.waf |

Severidade: crítica, alta, média, baixa ou informativa. A severidade acompanha o impacto descrito na conclusão, não a severidade da regra do CRS. Falso positivo entra na tabela com severidade informativa quando for a conclusão principal.

## Escopo
Investigado o Ip: 3.129.187.38 , Codigos de retorno da web "200 e 400" vindo o mesmo ip, os três index patterns para correlacionar: 'soc-edge-access-*', 'soc-edge-waf-*' e 'soc-api-events-*' horario dos logs registrados entre: Dec 7, 2026 @ 16:03:56.000 e Dec 7, 2026 @ 16:06:53.000 UTC. 


## Linha do tempo

| Quando | Fonte | Evento |
| --- | --- | --- |
| Dec 7, 2026 @ 16:03:56.000 a 16:06:53.000 UTC | soc-edge-access-*, soc-edge-waf-* E soc-api-events-*| multiplos retornos de resposta web: 400 no log access e no log do WAF, um retorno 200 GET vindo do mesmo ip.

## Metodologia
Filtrei o ip: 3.129.187.38 nos logs pesquisando por cada index pattern, comparei a resposta no retorno http: 400, 200 e a requisição: GET.


## Conclusões
Concluo que o incidente é verdadeiro positivo. Severidade média, com um alerta feito pelo WAF mas sem bloqueio do ip.


### [Título curto, dizendo o que aconteceu]

- **Severidade:**
- **Confiança:** [alta, média ou baixa]
- **Onde:** [caminho, método, fonte: edge.access, edge.waf ou evento da API]
- **O que se sabe:** [fato com evidência]
- **O que se supõe:** [e o que falta para fechar]
- **Impacto:** [o que isso muda no laboratório]
- **Evidência:** [caminho em `entregas/evidencias/`, redactado]

## Contenção e correção
Bloqueio no IP: 3.129.187.38 e Atualização da regra do WAF ao deixar passar uma resposta 200 com o GET de informações depois de multiplas respostas 400, vindo do log access.

## Detecções

| Regra | Comportamento | Arquivo |
| --- | --- | --- |
| Reforçar a regra para suspensão/bloqueio de ip's no WAF após multiplas respostas "400" vindo da web.| Não foi elaborada uma regra nova| N/A|

## Limitações
A limitação de não retonar logs no index pattern: api-events.
