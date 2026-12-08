# Notas da investigação

Copie este arquivo para `entregas/notas.md` e preencha. Apague as instruções entre colchetes.

Este é o caderno. Ele não substitui o relatório. Quem avalia usa estas notas para ver a condução e a linha de raciocínio, e confere se o relatório e a detecção seguem daqui.

## Ordem do trabalho

[Lista curta, em ordem. O que você fez primeiro, o que isso mostrou e o que você decidiu fazer depois. Inclua hora aproximada se a janela for apertada.]

1. 

## Mapa da telemetria
No index "soc-edge-access" filtrei para 24hrs em fuso UTC. Encontrei varios campos com identificações e registros, com resultados de buscas no site em diferentes contas (ID's). Em sua maioria como GET para consultas.

Index "soc-edge-waf-*", filtrei para 24hrs em fuso UTC e o susposto IP: 3.129.187.38 . Ele me retornou um log, dizendo nos campos: o id da regra, a categoria de detecção: "web, intrusion detection", o valor da severidade:4, e com um codigo de retorno: 200, entre outras informações.  

Index "soc-api-events-*" Resultou quando fui pesquisar, em: "No matching indices found".


## Hipóteses

Uma linha por hipótese, tenha virado conclusão ou não.

| Hipótese | Por que surgiu | Consulta | Desfecho |
| --- | --- | --- | --- |
| Pode ter acontecido um reconhecimento no site |logs retornarem com o codigo de retorno 400 com o ip: 3.129.187.38. Dentro dos horarios: Dec 7, 2026 @ 16:03:56.000 e Dec 7, 2026 @ 16:06:53.000. | Consulta feita no index soc - edge- access-* | Consultei index WAF: Que me retornou um log com o IP: 3.129.187.38. Consultei o index Events: Que não tinha nenhum alerta.| Desfecho: Foi confirmado no index WAF que teve uma detecção, porem permitido (codigo 200), vindo do que era o ip suspeito (IP: 3.129.187.38), onde no index "soc-edge-access-*" tinha observado o seu codigo de retorno no site (400).


No descarte e no inconclusivo, uma frase de motivo abaixo da tabela ou na própria célula. “Não deu tempo” serve se for verdade; “não achei” sem dizer o que foi olhado não serve. Falso positivo é um desfecho confirmado: escreva o que derrubou o alerta.

## Decisões de consulta

| Pergunta que eu tinha | Index pattern e consulta | O que a saída mudou na condução |
| --- | --- | --- |
| | | |

Consulta que rodou e não mudou nada também entra, com esse desfecho.

## Conclusões, da hipótese ao relatório

Repita por conclusão que entrou no relatório.

### [Mesmo título do relatório]

- **Observação:** [o que você viu antes de consultar]
- **Hipótese:**
- **O que confirmaria:**
- **O que derrubaria:**
- **O que foi feito:**
- **Evidência:** [caminho do arquivo]
- **Conclusão:**
- **Confiança:** [alta, média ou baixa, e o que falta para subir]
- **Por que esta severidade:**

## Detecções

[Para cada arquivo em `entregas/deteccoes/`: qual comportamento ela cobre, qual evento deve casar, qual pedido legítimo ou descartado não deve casar. Se você decidiu não escrever regra para um fio, diga o motivo.]

## O que ficou de fora do relatório

[Ponto que você viu e decidiu não promover a conclusão. Motivo: falso positivo, impacto baixo demais, prova insuficiente. Se não houve, escreva isso.]

## Parada
Comecei a analisar quando vi mais de 2 requisições dando codigo de retorno 400, vindo do mesmo IP. Isso me instigou a investigar sobre esse IP suspeito. Foi quando me aprofundei e encontrei "anomalias" vindo do log WAF em sequencia.
