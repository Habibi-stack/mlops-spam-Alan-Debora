# Plano de rollback — `spam-service`

## Objetivo

Restaurar o serviço rapidamente após um incidente causado por uma imagem ou configuração de deploy recente.

## Gatilhos de rollback

Reverter imediatamente quando houver um destes sinais:

- Nenhum pod do Deployment estiver pronto (`SEV1`).
- O `/predict` estiver devolvendo erros 5xx em parte das requisições (`SEV2`).
- O contador de erros 5xx ultrapassar 5 ou continuar subindo após o deploy.
- A latência média ultrapassar 500 ms e não voltar ao normal.
- Os logs começarem a registrar novos `ERROR` após a implantação da nova versão.
- A versão anterior foi implantada recentemente e a mudança recente é suspeita.

## Responsabilidades

- **Comandante do incidente:** autoriza o rollback e coordena a comunicação.
- **Responsável técnico:** executa os comandos e monitora o cluster.
- **Comunicação:** informa o impacto e a recuperação.
- **Relator:** registra horário de início, término e evidências.

## Antes do rollback

```powershell
kubectl get pods -l app=spam-service
kubectl get endpoints spam-service
kubectl rollout history deployment/spam-service
kubectl get deployment spam-service -o wide
kubectl logs -l app=spam-service --tail=100
```

Anotar:

- Hora da detecção.
- Versão atual.
- Revisão selecionada no histórico.
- Impacto e severidade.

## Execução

### Opção A — voltar à revisão anterior do Deployment

```powershell
kubectl rollout undo deployment/spam-service
kubectl rollout status deployment/spam-service
```

### Opção B — escolher uma revisão conhecida

```powershell
kubectl rollout undo deployment/spam-service --to-revision=<numero-da-revisao>
kubectl rollout status deployment/spam-service
```

### Opção C — voltar diretamente para uma imagem versionada

```powershell
kubectl set image deployment/spam-service api=spam-service:v1
kubectl rollout status deployment/spam-service
```

Depois de voltar para `v1`, registre a hora e guarde a saída dos comandos.

## Quando o rollback não resolve

`kubectl rollout undo` reverte o Deployment, mas não desfaz alterações feitas em ConfigMap ou Secret.

Se a causa for configuração:

```powershell
kubectl apply -f k8s/configmap.yaml
kubectl apply -f k8s/secret.yaml
kubectl rollout restart deployment/spam-service
kubectl rollout status deployment/spam-service
```

Não coloque uma chave real em arquivos versionados. O arquivo de Secret neste repositório usa valor fictício apenas para exercício.

## Validação da recuperação

Executar todos os itens:

- [ ] `/health` responde HTTP 200.
- [ ] `/ready` responde HTTP 200 com `{"status":"pronto"}`.
- [ ] `POST /predict` devolve `rotulo`, `probabilidade` e `versao`.
- [ ] Todos os pods estão `Running` e `Ready`.
- [ ] `kubectl get endpoints spam-service` apresenta endpoints.
- [ ] O contador de erros 5xx parou de subir.
- [ ] A latência voltou ao normal.
- [ ] Os logs não apresentam novos `ERROR`.
- [ ] O time recebeu a comunicação de recuperação.

Comandos de validação:

```powershell
kubectl get pods -l app=spam-service
kubectl get endpoints spam-service
kubectl rollout status deployment/spam-service
Invoke-RestMethod http://127.0.0.1:8000/health
Invoke-RestMethod http://127.0.0.1:8000/ready
Invoke-RestMethod http://127.0.0.1:8000/metrics
```

No Kubernetes local, use `kubectl port-forward service/spam-service 8000:80` antes do `Invoke-RestMethod` quando não houver um Ingress.

## Mensagem de status

```text
[HH:MM] SEV<nível>: <impacto resumido>
Ação: rollback/reversão da configuração em execução.
Próxima atualização: HH:MM
```

Evitar especulação sobre causa antes da triagem.

## Escalonamento

Escalar para intervenção humana quando:

- Não houver pod saudável após o rollback.
- O limite máximo de reinícios for atingido.
- A falha persistir em `/ready` ou `/predict`.
- O problema envolver memória, registro de imagens ou credenciais.
