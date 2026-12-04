# Auditoria de Riscos e Decisões — Ciclo 1 e Missão 4

**Período inicial:** 13/11 a 20/11/2026  
**Revisão:** 04/12/2026  
**Projeto:** PG-FDIA Grid GP

## 1. Revisão semanal da matriz de riscos — Critério A5

O registro detalhado de acompanhamento está em [05-registro-acompanhamento-riscos.md](./05-registro-acompanhamento-riscos.md). Este documento preserva as mudanças do primeiro ciclo e registra a decisão adicional da Missão 4.

| ID | Risco inicial | Status no registro de 20/11 | Tratamento atual |
|---|---|---|---|
| R1 | Sobreposição de escopo com outra equipe | Mitigado/controlado (informação da equipe) | Manter evidência do registro no Classroom |
| R2 | Desalinhamento de comunicação entre integrantes | Controlado, mas ativo | RACI, issues e comunicação rastreáveis; bloqueio de convite de Lucas documentado |
| R3 | Evidência insuficiente de participação individual (A4) | Controlado, sujeito a validação | Manter commits, PRs e comentários por atividade; não inferir autoria |
| R4 | Restrições inesperadas na Missão 4 | Monitorado | Cenário foi publicado em 03/12 e tratado na issue #6 |
| R5 | Complexidade excessiva da modelagem FDIA | Mitigado por delimitação de escopo | Manter o estudo em IEEE 14-Bus e registrar hipóteses/limitações |

## 2. Decisões D1–D4 — Critério A6

### D1 — Acompanhamento ágil e colaboração

**Contexto:** necessidade de coordenar entregas acadêmicas, mudanças de prioridade e riscos.  
**Alternativas:** planejamento sem revisões frequentes; acompanhamento periódico sem quadro comum; ciclos curtos com registro de tarefas e bloqueios.  
**Decisão:** adotar ciclos semanais de revisão e atualizar issues/documentos.  
**Fundamentação:** Al Khasabah et al. (2025) relatam associações positivas entre gestão de riscos, metodologia ágil, colaboração da equipe e sucesso de projetos de cibersegurança.  
**Limite:** o artigo não determina sprints semanais e não prescreve matriz RACI; frequência semanal e RACI são escolhas da equipe.  
**Impacto:** visibilidade sobre andamento, bloqueios e responsabilidade.

### D2 — Priorização de medidores críticos

**Contexto:** recursos limitados para proteger todas as medições com o mesmo nível de controle.  
**Alternativas:** aplicar o mesmo pacote a todos os pontos; priorizar apenas por custo; utilizar modelo multicritério com impacto, topologia e custo-benefício.  
**Decisão:** aplicar matriz multicritério no IEEE 14-Bus.  
**Fundamentação:** Liang et al. (2017) revisam os fundamentos, impactos e defesas de FDIA, apoiando a relevância da proteção de medições e da estimação de estado.  
**Limite:** o teto de 35% e os pesos são premissas da equipe, não resultados do artigo; cinco de 14 barras equivalem a 35,7%.  
**Impacto:** direcionar análise e controles aos pontos classificados como mais críticos.

### D3 — Defesa em camadas

**Contexto:** controles isolados podem deixar lacunas entre ativos, comunicação, aplicações e governança.  
**Alternativas:** concentrar controles apenas nos medidores; concentrar controles apenas na rede; utilizar visão integrada por camadas e atributos CIA.  
**Decisão:** organizar ameaças e controles por negócio, aplicação, comunicação e potência, com foco no atributo integridade.  
**Fundamentação:** Szczepaniuk e Szczepaniuk (2025) propõem framework conceitual de smart grid baseado em camadas e confidencialidade, integridade e disponibilidade.  
**Impacto:** relacionar ativos, ameaças, requisitos e controles sem confundir a adaptação do projeto com a taxonomia literal do artigo.

### D4 — Adaptação após redução de orçamento (Missão 4)

**Contexto:** o professor reduziu em 30% o orçamento simulado de proteção e introduziu um alerta de inconsistência em medidor importante insuficientemente protegido.  
**Alternativas:** manter plano original; aplicar corte linear de 30%; adaptar por níveis de proteção e criticidade; substituir imediatamente a solução.  
**Decisão:** adaptar, preservando controles essenciais em todas as barras e concentrando proteção avançada nas barras 4, 5, 2 e 9. A Barra 9 é o alvo didático adotado pela equipe; a premissa não veio especificada no enunciado.  
**Justificativa:** evita enfraquecer todos os controles de forma linear, considera a criticidade e atende ao alerta sem afirmar que FDIA foi confirmada.  
**Impacto:** novo orçamento máximo de 70% do orçamento-base; no exemplo normalizado da matriz, 100 UC passam a 70 UC. O uso de unidades de custo é hipótese acadêmica, não cotação.  
**Evidência:** [06-missao-4-crise-inesperada.md](./06-missao-4-crise-inesperada.md), matriz IEEE 14-Bus, playbook e registro de riscos.  
**Responsável pelo registro:** Enio; Entony com responsabilidade planejada pela revisão técnica; David pela atualização dos riscos; Lucas pelo procedimento, com atribuição formal pendente.

## 3. Riscos R6–R7 da Missão 4

- **R6 — Redução de 30% do orçamento:** risco financeiro alto; controlar com orçamento normalizado, estimativa por controle e aprovação de requisitos mínimos.
- **R7 — Medidor insuficientemente protegido com alerta de inconsistência:** prioridade alta no exercício; classificar como anomalia em análise, verificar dados independentes e considerar causas alternativas.

O registro completo e os indicadores de acompanhamento constam no documento 05.

## 4. Histórico e rastreabilidade

| Data | Registro | Evidência |
|---|---|---|
| 20/11/2026 | D1–D3 e revisão inicial R1–R5 | Issues #1–#5 e este documento |
| 03/12/2026 | Entrega inicial do acompanhamento de riscos por David, conforme informação da equipe | Issue #4 e documento 05 |
| 03/12/2026 | Divulgação do enunciado da Missão 4 | Issue #6 |
| 04/12/2026 | D4, R6–R7 e revisão dos documentos | Issue #6 e documentos 02, 03, 05 e 06 |

## 5. Referências

LIANG, Gaoqi; ZHAO, Junhua; LUO, Fengji; WELLER, Steven R.; DONG, Zhao Yang. A Review of False Data Injection Attacks Against Modern Power Systems. **IEEE Transactions on Smart Grid**, v. 8, n. 4, p. 1630–1638, 2017. DOI: https://doi.org/10.1109/TSG.2015.2495133.

AL KHASABAH, Mohammad Ali Ibrahim; HAMMOURI, Qais; NUSAIRAT, Nawras M.; AL FREIJAT, Saleh Yahya; ALQARARAH, Ehsan Ali; ALFRAIHAT, Sakher Faisal. The impact of risk management and agile methodology on cybersecurity project success: the mediating role of team collaboration. **Journal of Project Management**, v. 10, p. 737–744, 2025. DOI: https://doi.org/10.5267/j.jpm.2025.7.004.

SZCZEPANIUK, Edyta Karolina; SZCZEPANIUK, Hubert. Cybersecurity of Smart Grids: Requirements, Threats, and Countermeasures. **Energies**, v. 18, n. 18, art. 5017, 2025. DOI: https://doi.org/10.3390/en18185017.
