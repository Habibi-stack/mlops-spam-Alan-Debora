# Pós-morte: <título do incidente>

- **Data:** <AAAA-MM-DD>
- **Severidade:** SEV1 / SEV2 / SEV3 / SEV4
- **Comandante do incidente:** <nome>
- **Responsável técnico:** <nome>
- **Relator:** <nome>

## Resumo e impacto

Descrever em poucas frases:

- O que aconteceu.
- Quem ou qual parte do serviço foi afetada.
- Quando foi detectado.
- Quanto tempo durou o impacto.
- Como o serviço foi restaurado.

## Linha do tempo

| Hora | Evento |
|---|---|
| HH:MM:SS | Mudança/deploy realizado |
| HH:MM:SS | Primeiro sinal detectado |
| HH:MM:SS | Impacto confirmado e severidade definida |
| HH:MM:SS | Comunicação enviada |
| HH:MM:SS | Mitigação ou rollback iniciado |
| HH:MM:SS | Recuperação validada |

## Causa raiz

Descrever a causa técnica e fatores contribuintes.

### Cinco porquês

1. Por que o serviço apresentou o sintoma?
2. Por que essa condição técnica ocorreu?
3. Por que ela não foi detectada antes?
4. Por que a validação não impediu o problema?
5. Qual falha sistêmica permitiu que o incidente chegasse à produção?

A causa deve ser escrita sem apontar culpados.

## O que funcionou

- Alertas, probes, logs ou evidências que ajudaram.
- Procedimentos que aceleraram a contenção.
- Pessoas ou ferramentas que facilitaram a recuperação.

## O que não funcionou

- Sinal atrasado ou ausente.
- Validação que passou despercebida.
- Procedimento confuso ou incompleto.
- Comunicação insuficiente.

## Ações corretivas e preventivas

| Ação | Tipo | Responsável | Prazo | Como verificar |
|---|---|---|---|---|
| Corrigir o defeito identificado | Corretiva | | | |
| Restaurar configuração correta | Corretiva | | | |
| Adicionar teste de regressão | Preventiva | | | |
| Rever gatilho e alerta | Preventiva | | | |
| Automatizar validação no pipeline | Preventiva | | | |

Cada ação deve ser específica, ter responsável e prazo e possuir uma forma objetiva de validação.

## Evidências

- Saída de `kubectl get pods`.
- Saída de `kubectl describe pod`.
- Logs anteriores ao CrashLoopBackOff.
- Histórico e saída do rollback.
- Evidência de `/health`, `/ready`, `/predict` e `/metrics` após recuperação.
- Capturas da interface e dos alertas.
