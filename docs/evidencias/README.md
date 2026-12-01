# Evidências da Etapa 5 — Rollback

## Atividade executada

Foi realizado um teste de rollback no Kubernetes local (Docker Desktop).

Passos executados:

1. Criação da imagem local `spam-service:v2`.
2. Aplicação dos manifestos Kubernetes.
3. Mudança da imagem para `spam-service:v1`.
4. Registro da revisão 2 do Deployment.
5. Execução de `kubectl rollout undo deployment/spam-service`.
6. Registro da revisão 3 após o rollback.
7. Validação dos pods, endpoints e API.

## Evidências textuais

- `rollback-history.txt`: histórico das revisões.
- `rollback-status.txt`: resultado do status do rollout.
- `pods.txt`: pods após a recuperação.
- `endpoints.txt`: endpoints entregues pelo Service.
- `health.txt`: resposta do `/health` após o rollback.
- `ready.txt`: resposta do `/ready` após o rollback.
- `predict.txt`: predição realizada após o rollback.
- `metrics.txt`: métricas após a recuperação.

## Validação observada

- Deployment concluído com sucesso.
- Dois pods em estado `Running` e `Ready`.
- Service com dois endpoints na porta 8000.
- `/health` respondeu status `ok`.
- `/ready` respondeu `pronto`.
- `/predict` respondeu com rótulo, probabilidade e versão `v2`.
- Nenhum erro 5xx foi observado no teste de recuperação.

## Comandos usados

```powershell
kubectl rollout history deployment/spam-service
kubectl set image deployment/spam-service api=spam-service:v1
kubectl rollout status deployment/spam-service
kubectl rollout undo deployment/spam-service
kubectl rollout status deployment/spam-service
kubectl get pods -l app=spam-service
kubectl get endpoints spam-service
```
