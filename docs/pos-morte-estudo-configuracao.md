# Pós-morte: indisponibilidade causada por MODEL_PATH incorreto

- **Data:** estudo de caso da Aula 08
- **Severidade:** SEV1 — nenhum pod pronto e Service sem endpoints
- **Comandante do incidente:** dupla responsável pelo projeto
- **Responsável técnico:** integrante responsável pelo Kubernetes
- **Relator:** integrante responsável pela documentação

## Resumo e impacto

Às 14:00, o `MODEL_PATH` foi alterado incorretamente no ConfigMap. Os pods existentes não leram imediatamente a mudança. Quando reiniciaram por falta de memória às 14:20 e 14:35, ambos tentaram carregar `models/modelo.jolib` e entraram em `CrashLoopBackOff`. Nenhum pod ficou pronto e o serviço ficou indisponível.

O incidente foi recuperado restaurando o caminho correto do modelo e reiniciando os pods.

## Linha do tempo

| Hora | Evento |
|---|---|
| 14:00 | ConfigMap alterado com `MODEL_PATH=models/modelo.jolib` |
| 14:20 | Primeiro pod reinicia e entra em `CrashLoopBackOff` |
| 14:35 | Segundo pod reinicia; nenhum pod permanece pronto |
| 14:36 | Triagem confirma SEV1: Service sem endpoints |
| 14:38 | Investigação mostra `FileNotFoundError` no log anterior |
| 14:40 | Causa confirmada no ConfigMap |
| 14:42 | ConfigMap correto reaplicado e pods reiniciados |
| 14:45 | `/health`, `/ready`, `/predict` e endpoints validados |

## Causa raiz

O valor correto deveria apontar para o modelo existente em `/app/model/modelo.joblib`. A grafia incorreta `modelo.jolib` fez a aplicação falhar durante a inicialização.

Os cinco porquês:

1. **Por que o serviço ficou indisponível?** Nenhum pod terminou a inicialização porque o modelo não foi encontrado.
2. **Por que o caminho estava incorreto?** O ConfigMap continha um nome digitado incorretamente.
3. **Por que a alteração não teve efeito imediatamente?** ConfigMaps não reiniciam pods automaticamente; o efeito apareceu no próximo reinício.
4. **Por que a falha passou sem detecção?** Não havia validação do `MODEL_PATH` no pipeline nem alerta rápido para ausência de readiness.
5. **Por que os dois pods saíram do ar?** O reinício ocorreu em cada pod sem uma configuração conhecida como válida.

## O que funcionou

- O log anterior mostrou o `FileNotFoundError` e revelou o valor usado.
- Os probes separaram falha de inicialização de falha geral da aplicação.
- O Service ficou sem endpoints, oferecendo evidência clara do impacto.
- O runbook orientou a inspeção de pods, logs e configuração.

## O que não funcionou

- Não havia configuração validada no pipeline.
- Não havia teste que confirmasse a existência do arquivo antes do deploy.
- O ConfigMap incorreto ficou ativo até que os pods reiniciaram.
- Não havia alerta configurado especificamente para nenhum pod Ready.

## Ações corretivas e preventivas

| Ação | Tipo | Responsável | Prazo | Como verificar |
|---|---|---|---|---|
| Reaplicar o ConfigMap com `/app/model/modelo.joblib` | Corretiva | Responsável técnico | Imediato | `/ready` HTTP 200 em todos os pods |
| Reiniciar o Deployment após corrigir o ConfigMap | Corretiva | Responsável técnico | Imediato | `kubectl rollout status` concluído |
| Adicionar teste que verifica o `MODEL_PATH` no pipeline | Preventiva | Integrante da API/testes | Próximo commit | Pipeline falha com caminho inexistente |
| Validar o caminho do modelo durante o início da aplicação | Preventiva | Integrante da API | Próximo commit | Falha clara com mensagem de configuração inválida |
| Aplicar ConfigMap e Secret por Git com revisão | Preventiva | Responsável por infraestrutura | Próxima entrega | Mudança aprovada antes do merge |
| Monitorar pods sem Ready e endpoints vazios | Preventiva | Responsável por operações | Próxima entrega | Alerta dispara antes dos dois pods reiniciarem |

## Evidências

- `kubectl get pods`: dois pods em `CrashLoopBackOff`.
- `kubectl get endpoints spam-service`: lista vazia.
- `kubectl logs --previous`: `FileNotFoundError: models/modelo.jolib`.
- ConfigMap incorreto e seu respectivo valor correto.
- `kubectl rollout status` após restauração da configuração.
- Respostas de `/health`, `/ready`, `/predict` e `/metrics` após a recuperação.
