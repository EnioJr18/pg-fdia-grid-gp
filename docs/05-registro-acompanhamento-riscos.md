# Registro e Acompanhamento de Riscos do Projeto

**Responsável pela entrega inicial:** David Gabriel Lima Martins (2024001428), conforme informação da equipe  
**Data da entrega inicial informada:** 03/12/2026  
**Revisão da Missão 4:** 04/12/2026  
**Issue de entrega inicial:** #4 (fechada)  
**Acompanhamento da Missão 4:** #6

Os riscos e probabilidades são avaliações qualitativas de planejamento. Os eventos da Missão 4 são simulações acadêmicas, não incidentes reais.

## 1. Registro consolidado

| ID | Categoria e risco | Impacto | Probabilidade/ocorrência | Resposta/mitigação | Evidência e indicador | Responsável/status |
|---|---|---|---|---|---|---|
| **R1** | Prazo — atraso em entregas | Alto | Média | Atualizar cronograma, identificar bloqueios e rever prioridades | Issues, datas efetivas, tarefas pendentes e replanejamento | Enio; acompanhamento ativo |
| **R2** | Organizacional — dependência e falha de comunicação | Médio | Alta | Registrar atribuições, bloqueios, decisões e próximos passos; usar fork/PR para Lucas enquanto o convite estiver com erro | Estado do convite, PRs, comentários e atualização da RACI | Enio; tratamento ativo |
| **R3** | Participação — evidências insuficientes de contribuição individual | Alto | Média | Relacionar entregas com commits, PRs, revisões e comentários reais; não inferir autoria | Issue #4 e documentos técnicos; indicador: entregas com evidência rastreável | David e Enio; validação pendente |
| **R4** | Técnico — controles/referências FDIA não validados para o modelo do estudo | Alto | Média | Conferir bibliografia e validar premissas; separar proposta de resultado | Artigos 07–09, matriz e controles; indicador: premissas com fonte/validação | Entony; revisão planejada |
| **R5** | Técnico/prazo — impacto de restrições da Missão 4 | Alto | Evento do cenário | Repriorizar, comparar alternativas e atualizar cronograma/documentos | Issue #6, relatório 06 e histórico de decisão | Enio; tratamento documentado |
| **R6** | Financeiro — redução simulada de 30% do orçamento de proteção | Alto | Evento do cenário | Recalcular o teto para 70% do orçamento-base, padronizar controles, preservar pacote essencial e fasear melhorias | Matriz 02: exemplo normalizado de 100 UC para 70 UC; indicador: custo estimado/orçamento-base ≤ 70% | Enio e Entony; decisão preliminar registrada |
| **R7** | Integridade — medidor de área importante insuficientemente protegido com alerta simulado | Alto | Evento do cenário | Classificar como anomalia em análise, fazer verificação cruzada com fontes sintéticas, considerar causas alternativas e registrar resultado | Playbook 03 e relatório 06; indicadores: tempo de triagem, fontes comparadas e hipóteses avaliadas | Enio e Entony; exercício de mesa documentado |

## 2. Tratamento de R6 — orçamento

- **Prioridade:** alta.
- **Resposta:** adaptar a solução por níveis.
- **Teto:** 70% do orçamento original.
- **Modelo de referência:** 100 UC no cenário-base; 70 UC no cenário reduzido. As UC são unidades fictícias para mostrar a distribuição, não preços reais.
- **Ação pendente para implementação real:** substituir o modelo normalizado por cotações/custos reais, se exigidos.
- **Indicador:** custo estimado final / custo-base × 100; limite de planejamento: 70%.

## 3. Tratamento de R7 — alerta em medidor

- **Prioridade:** alta no exercício.
- **Classificação inicial:** anomalia em análise; não equivale a FDIA confirmada.
- **Resposta:** comparar leituras sintéticas independentes, histórico, estimação e condições de comunicação/sincronismo; documentar hipótese mais provável e dados insuficientes.
- **Indicadores:** tempo de triagem, número de fontes comparadas, hipóteses avaliadas, decisão com justificativa e atualização do playbook.
- **Restrição:** nenhuma ação em medidores, RTUs, PMUs, SCADA ou EMS reais.

## 4. Responsabilidades de acompanhamento

| Papel | Integrante | Responsabilidade |
|---|---|---|
| Coordenação e decisão | Enio | Coordenar a Missão 4, registrar decisões e manter issues/documentos alinhados |
| Registro de riscos e evidências | David | Manter R1–R7, impactos, respostas, responsáveis e evidências |
| Análise técnica e priorização | Entony | Revisar matriz, premissas, custo normalizado e hipóteses do alerta |
| Procedimento de resposta | Lucas | Revisar playbook e comunicação; acesso/assignee GitHub pendente pelo convite |

## 5. Revisão e encerramento

Revisar quando houver mudança de orçamento, prioridade, hipótese ou evidência. Não marcar risco como mitigado sem evidência verificável. O registro inicial entregue por David permanece como baseline; esta versão incorpora a revisão documental do cenário da Missão 4.

## 6. Histórico

| Data | Alteração | Evidência |
|---|---|---|
| 03/12/2026 | Entrega inicial do registro, conforme informação da equipe | Issue #4 |
| 04/12/2026 | Atualização de R6–R7 após cenário da Missão 4 | Issue #6 e documento 06 |
