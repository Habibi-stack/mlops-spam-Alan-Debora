# Runbook Operacional — Classificador de Spam

Procedimento padrão de verificação, diagnóstico e resposta para o serviço `spam-service` (baseado na Aula 07, Slide 30).

---

## 1. O que verificar primeiro

1. **Saúde e prontidão da API:**
   - `GET /health` → esperado `200` com `{"status": "ok", "versao": "...", "ambiente": "..."}`.
   - `GET /ready` → esperado `200` com `{"status": "pronto"}` (se retornar `503`, o modelo não está carregado).
   - `GET /metrics` → conferir `requisicoes`, `erros_5xx` (alerta se `> 5`) e `latencia_media_ms` (alerta se `> 500 ms`).
2. **Estado dos pods e eventos no Kubernetes:**
   ```powershell
   kubectl get pods -l app=spam-service
   kubectl get events --sort-by=.metadata.creationTimestamp
   ```
3. **Logs recentes do contêiner:**
   ```powershell
   kubectl logs -l app=spam-service --tail=50
   # Se o pod reiniciou, ver logs da execução anterior:
   kubectl logs --previous <nome-do-pod>
   ```

---

## 2. Diagnóstico por estado do Pod

| Estado / Motivo | Causa provável | O que executar | Ação corretiva |
|---|---|---|---|
| `Pending` | Falta de CPU/memória no nó ou agendamento bloqueado | `kubectl describe pod <nome-do-pod>` | Verificar `resources.requests` em `k8s/deployment.yaml` ou liberar recursos no cluster |
| `ImagePullBackOff` | Nome/tag de imagem incorreto ou falha no registry | `kubectl describe pod <nome-do-pod>` | Corrigir a tag da imagem ou reverter com `kubectl rollout undo deployment/spam-service` |
| `CrashLoopBackOff` | Processo da API falhou ao iniciar ou `livenessProbe` falhando | `kubectl logs --previous <nome-do-pod>` e `kubectl describe pod <nome-do-pod>` | Corrigir erro de inicialização, variável de ambiente ou ajustar `initialDelaySeconds` da probe |
| `OOMKilled` | Contêiner ultrapassou `limits.memory` (`256Mi`) | `kubectl describe pod <nome-do-pod>` (seção `Last State`) | Investigar vazamento/pico de memória ou aumentar `resources.limits.memory` |

---

## 3. Ações operacionais padronizadas

### Reinício controlado (sem derrubar todas as réplicas)
```powershell
kubectl rollout restart deployment/spam-service
kubectl rollout status deployment/spam-service
```

### Escalar réplicas
```powershell
kubectl scale deployment spam-service --replicas=3
```

### Atualizar versão e reverter (Rollback)
```powershell
kubectl set image deployment/spam-service api=spam-service:v2
kubectl rollout status deployment/spam-service
kubectl rollout history deployment/spam-service

# Em caso de falha após deploy:
kubectl rollout undo deployment/spam-service
```

### Verificar o CronJob de checagem periódica
```powershell
kubectl get cronjobs
kubectl get jobs
kubectl logs job/<nome-do-job>
```

---

## 4. Automação segura e quando pedir ajuda

Ao usar `scripts/verificar_saude.py --auto-restart`:
- **Teste antes:** valide primeiro com `--dry-run` em ambiente de teste.
- **Limite de reinícios:** o padrão interrompe após `--max-reinicios 2` (com `--cooldown 120` segundos) para evitar laços de reinício.
- **Auditoria:** use `--log-arquivo logs/automacao.jsonl` para registrar cada ação executada.

**Quando acionar outra pessoa / escalonar o incidente:**
1. O script atingir o limite máximo de reinícios e o serviço continuar fora do ar.
2. Ocorrer `OOMKilled` ou `ImagePullBackOff` recorrente após `rollout undo`.
3. `erros_5xx` continuar subindo mesmo com pods em estado `Running` e `Ready`.

---

## 5. Resposta a incidentes da Etapa 5

### Triagem obrigatória

Antes de agir, confirmar:

- Quem está afetado e qual função deixou de funcionar.
- Se o impacto está estável ou piorando.
- Se houve deploy ou mudança de configuração recente.
- A severidade: SEV1 crítico, SEV2 alto, SEV3 médio ou SEV4 baixo.

### Primeira contenção

- Nenhum pod pronto: verificar endpoints, logs anteriores e configuração.
- Erros no `/predict`: comparar a versão atual com a versão anterior e revisar o histórico do Deployment.
- Lentidão ou memória: verificar métricas, `describe pod` e eventos de OOMKilled.
- Falha de configuração: restaurar o ConfigMap ou Secret correto. O rollback do Deployment não desfaz essas alterações.

### Checklist de recuperação

1. Confirmar impacto e severidade.
2. Avisar a equipe com horário da próxima atualização.
3. Decidir entre corrigir ou reverter.
4. Executar o rollback ou restaurar a configuração.
5. Validar `/health`, `/ready`, `/predict` e `/metrics`.
6. Confirmar que os logs não mostram novos `ERROR`.
7. Avisar que o incidente foi recuperado.
8. Registrar a linha do tempo e abrir o pós-morte.

Os procedimentos completos estão em [`docs/plano-rollback.md`](plano-rollback.md). Use [`docs/pos-morte-modelo.md`](pos-morte-modelo.md) para registrar causa raiz e ações com responsável e prazo.
