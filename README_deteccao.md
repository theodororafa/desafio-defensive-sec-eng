
# Detecção

Copie este arquivo para `entregas/deteccoes/<nome-curto>.md` e preencha. Um arquivo por comportamento. Apague as instruções entre colchetes.

A regra tem que ser implementável por quem não leu as notas. O raciocínio longo fica no caderno. Aqui ficam o comportamento, o teste no laboratório e o YAML.

## Comportamento

[Falando da regra do WAF, ela pega o aviso de que foi permitido a resposta 200 (GET), porem ela passa com um aviso de :web, instrusion.]

## Telemetria
Index pattern: `soc-edge-access-*` `event.dataset`: edge.access
Index pattern, `event.dataset` . Dec 7, 2026 @ 16:03:56.000 a 16:06:53.000 UTC. 

## Teste no laboratório

- **Deve casar:** `http.request.id`: 0af6d6cabec3fc8505ee4aa2a459c2ec.
- **Não deve casar:** Nada a declarar.
## Consulta no Discover
Inicialmente o range de horas 24 horas dentro do index pattern: soc-edge-access-* apos encontrar a anomalia, Consultei o IP: 3.129.187.38.

## Falso positivo
No caso de apenas ser um codigo 400 sem multiplas vezes alertado e sem analise em outros logs para correlacionar, pode ser apenas um usuario com erros de digitação e preenchimento.

## Regra


```yaml
title: Retornos de resposta da web como 400, mas não necessariamente sinaliza uma ameaça.
id: 6BmMUKIBoRnt-pVQ4l30
status: experimental
description: retorno de resposta da web:400
logsource:
  category: webserver
  product: nginx
detection: e2078568f2f9d4f2f596ad1eebaf2e35
  selection:
    url.path: Não existe o campo dentro do log mencionado.
  condition: selection
falsepositives: Não existe o campo dentro do log mencionado, porem nenhuma evidencia de reconhecimento no site alvo, apenas erro do usuario.
  -
level: low
tags: []
```
