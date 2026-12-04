# Registro e Acompanhamento de Riscos do Projeto

**Responsável pela entrega inicial:** David Gabriel Lima Martins (2024001428), conforme registro da equipe  
**Data da entrega inicial:** 03/12/2026  
**Data da revisão da Missão 4:** 04/12/2026  
**Issue de entrega inicial:** #4 — Registro e acompanhamento de riscos (fechada)  
**Complemento da Missão 4:** #6 — Missão 4: A Crise Inesperada

Este documento preserva os riscos iniciais entregues por David e incorpora os riscos novos decorrentes do cenário divulgado em 03/12/2026. Probabilidade e impacto são avaliações qualitativas de planejamento, não estatísticas observadas. As duas ocorrências específicas da Missão 4 são **eventos do exercício simulado**, não incidentes reais.

## 1. Registro consolidado

| ID | Categoria e risco | Impacto | Probabilidade / ocorrência | Resposta / mitigação | Evidência e acompanhamento | Responsável / status |
| :--- | :--- | :---: | :---: | :--- | :--- | :--- |
| **R1** | Prazo — atraso em entregas | Alto | Média | Acompanhar marcos, identificar bloqueios cedo e replanejar entregas com a equipe | As datas iniciais de 27/11/2026 passaram; registrar o novo cronograma interno e confirmar eventual prazo oficial | Enio + responsáveis por entrega; replanejamento necessário |
| **R2** | Organizacional — dependência ou desalinhamento entre integrantes | Médio | Alta | Manter tarefas, decisões e bloqueios descritos no repositório; Lucas pode contribuir por fork e pull request enquanto o convite estiver com erro | Convite de Lucas ainda não aceito; registrar contribuições em PRs/comentários e atualizar assignee quando possível | Enio; acompanhamento ativo |
| **R3** | Participação — evidências insuficientes de contribuição individual | Alto | Média | Vincular responsáveis, commits, PRs, revisões e comentários às entregas; não atribuir autoria sem evidência | Issue #4 e arquivo de riscos entregues; revisar autoria dos documentos técnicos e contribuições individuais | David + Enio; validação contínua |
| **R4** | Técnico — controles ou referências FDIA não validados para o modelo do estudo | Alto | Média* | Confirmar bibliografia, validar premissas e distinguir propostas de resultados demonstrados | Controles por camada e matriz IEEE 14-Bus registram ressalvas; simulações quantitativas ainda requerem comprovação | Entony; validação pendente |
| **R5** | Técnico/prazo — restrições da Missão 4 afetarem a solução ou a entrega | Alto | Evento do cenário | Adaptar priorização, comparar alternativas, replanejar e registrar a decisão | Documento da Missão 4, issue #6 e atualizações na matriz/playbook | Enio + Entony; tratamento em andamento |
| **R6** | Financeiro — redução simulada de 30% no orçamento de proteção | Alto | Evento do cenário | Reduzir o teto disponível para 70% do orçamento-base, priorizar controles em níveis e fasear melhorias não essenciais; obter nova estimativa de custos | Matriz IEEE 14-Bus e comparação de alternativas na Missão 4; composição de custos por item ainda pendente | Enio + Entony; decisão preliminar de adaptação |
| **R7** | Integridade/FDIA — medidor de área importante insuficientemente protegido com alerta simulado de inconsistência | Alto | Evento do cenário | Tratar como anomalia em análise, validar fontes independentes, considerar causas alternativas, escalar pelo playbook e preservar evidências sintéticas | Playbook FDIA e Missão 4; Barra 9 adotada como premissa didática a confirmar no modelo | Entony (análise), Enio (coordenação), Lucas (procedimento planejado); exercício em andamento |

\* Estimativa inicial para discussão da equipe; não é probabilidade validada em campo.

## 2. Tratamento e prioridade da Missão 4

### R6 — Redução orçamentária

- **Prioridade:** alta.
- **Decisão:** adaptar o plano, em vez de manter todos os pacotes inalterados ou substituir imediatamente a solução.
- **Resposta:** reorçar com limite de 0,70B0, preservar os controles mais fortes nos pontos de maior criticidade, reforçar o medidor com alerta e manter proteção essencial nos demais.
- **Indicador:** estimativa atualizada / orçamento original, com limite de 70%.
- **Dependência:** obter custos por medidor e por tipo de controle; sem esses valores, a alocação permanece preliminar.

### R7 — Alerta de inconsistência na Barra 9

- **Prioridade:** alta no exercício.
- **Decisão:** não declarar FDIA com base apenas no alerta; executar triagem, verificação cruzada e escalonamento em dados sintéticos.
- **Resposta:** comparar fontes independentes, histórico e estimativa de estado; verificar hipóteses de sensor, comunicação, sincronismo e manutenção; documentar decisão e incertezas.
- **Indicadores:** tempo de triagem no exercício, fontes independentes verificadas, hipóteses avaliadas e completude do registro.
- **Restrição:** não realizar comandos, varreduras, desconexões ou mudanças em equipamentos/sistemas reais.

## 3. Responsabilidades de acompanhamento

| Papel | Integrante | Responsabilidade |
|---|---|---|
| Coordenação e decisão | Enio | Coordenar a Missão 4, aprovar a decisão do exercício e manter issues/documentos alinhados |
| Gestão de riscos e evidências | David | Atualizar a matriz de riscos, impactos, respostas, responsáveis e evidências |
| Análise e priorização técnica | Entony | Revisar pontuação, medidor-alvo, controles e análise das hipóteses |
| Procedimento de resposta | Lucas | Revisar o playbook e o escalonamento; participação formal no GitHub pendente por erro no convite |

## 4. Revisão e atualização

- Rever riscos quando houver mudança de orçamento, escopo, prioridade ou evidência.
- Atualizar impacto, ocorrência/probabilidade, prioridade, responsável, resposta, indicador e status.
- Registrar data da revisão, autor e link da evidência.
- Não marcar risco como mitigado/encerrado sem evidência verificável.
- Manter os dados da Missão 4 no campo da simulação e identificar premissas adotadas.
- Enquanto o acesso de Lucas ao repositório não for resolvido, ele pode contribuir por fork e pull request, desde que a contribuição seja registrada e revisada.

## 5. Histórico de atualização

| Data | Alteração | Evidência |
|---|---|---|
| 03/12/2026 | Entrega inicial do registro de riscos | Issue #4 e versão inicial deste arquivo |
| 04/12/2026 | Inclusão dos riscos R6 e R7 e revisão do tratamento para a Missão 4 | Issue #6 e documento da Missão 4 |
