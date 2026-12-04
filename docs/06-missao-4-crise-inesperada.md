# Missão 4 — A Crise Inesperada
## PG-FDIA Grid: repriorização de medidores críticos e resposta a incidente

**Projeto:** PG-FDIA Grid GP  
**Data do registro:** 04/12/2026  
**Cenário divulgado pelo professor:** 03/12/2026  
**Coordenador do exercício:** Enio Eduardo Leão da Silva Junior (2024002837)  
**Natureza:** simulação acadêmica — nenhuma atividade em sistemas reais

## 1. Contexto da crise

O enunciado apresenta duas ocorrências simultâneas:

1. O orçamento de proteção dos medidores foi reduzido em **30%**, sem aumento do orçamento disponível.
2. Um medidor de uma área importante ficou com proteção insuficiente e surgiu um alerta simulado de inconsistência nos dados desse medidor.

Para tornar o estudo concreto, a equipe adota a **Barra 9 do modelo IEEE 14-Bus como medidor-alvo**. Essa escolha decorre da sua posição na matriz de priorização existente (4º lugar, prioridade 2) e é uma premissa didática do grupo. Não se afirma que houve ataque ou comprometimento real. **Alerta de inconsistência não é confirmação de FDIA.**

## 2. Impacto no projeto

| Dimensão | Impacto identificado | Efeito no planejamento |
|---|---|---|
| **Financeiro** | O teto de proteção passa de B0 para 0,70B0 | Recalcular custos por medidor e por controle; priorizar gastos e fasear itens adicionais |
| **Técnico** | A proteção avançada inicialmente prevista para cinco barras pode não caber no novo limite; a Barra 9 passa a ter alerta | Revisar a ordem de prioridade e ampliar verificação/monitoramento na Barra 9 |
| **Operacional** | O alerta exige triagem, validação cruzada e comunicação entre responsáveis | Definir coordenador, analista técnico, responsável por riscos e responsável pelo playbook |
| **Cronograma** | A reavaliação de custos e da estratégia precede a confirmação do pacote de proteção | Incluir uma etapa de replanejamento e deslocar melhorias não essenciais da Barra 1 para fase posterior |
| **Qualidade e auditoria** | Decisão apressada pode produzir falsa confirmação de FDIA ou deixar a justificativa sem evidência | Registrar hipóteses alternativas, dados sintéticos, decisão, autor e data |

Não há composição de custos unitários por medidor no material disponível. Assim, o impacto financeiro quantificável neste momento é a redução de 30% no orçamento total; qualquer valor monetário ou promessa de cobertura precisa aguardar a estimativa detalhada.

## 3. Alternativas avaliadas

| Alternativa | Estratégia | Benefícios | Custos/risco | Decisão |
|---|---|---|---|---|
| **A — Manter o plano original** | Manter os cinco medidores com proteção avançada | Evita mudança de escopo e mantém a proposta inicial | Não demonstra aderência ao novo teto de 70% do orçamento | Não manter sem desconto/faseamento comprovado |
| **B — Corte linear** | Reduzir 30% de todos os controles | É simples de aplicar | Pode enfraquecer todos os pontos, inclusive os mais críticos, e não resolve a lacuna do medidor alertado | Rejeitada |
| **C — Proteção em níveis e repriorização** | Manter proteção avançada em 4, 5 e 2; reforçar 9 devido ao alerta; manter proteção essencial e monitoramento em 1 | Concentra os recursos nos maiores índices e no ponto com alerta; não abandona a proteção básica | Requer detalhamento de custos e acompanhamento maior na Barra 1 | **Recomendada** |
| **D — Substituição imediata da solução** | Trocar fornecedor/tecnologia por uma opção de menor preço | Pode oferecer redução de preço | Compatibilidade, eficácia e segurança precisam ser reavaliadas; substituição imediata aumenta risco de cronograma | Não recomendada nesta etapa |

## 4. Decisão justificada

**Decisão da equipe: ADAPTAR a estratégia de proteção.**

A equipe não recomenda manter a compra original sem reorçamento, nem substituir imediatamente a solução de detecção. A resposta escolhida é uma priorização em níveis:

- **Proteção avançada:** preservar primeiro as barras 4, 5 e 2, que possuem os maiores índices de criticidade da matriz atual.
- **Reforço orientado pelo alerta:** elevar a Barra 9 à prioridade de resposta imediata no exercício, com validação da medição e direcionamento dos controles adicionais compatíveis com o orçamento.
- **Proteção essencial mantida:** a Barra 1 não fica desprotegida; mantém controle de acesso, registros, validação estatística e monitoramento. Melhorias adicionais de maior custo são faseadas para etapa posterior.
- **Demais barras:** permanecem sob monitoramento proporcional ao risco, com revisão de prioridade caso surjam novas evidências.

Com proteção avançada em quatro das 14 barras, a cobertura avançada representa **28,6%** do sistema-modelo. A Barra 1 permanece com controles básicos; portanto, não deve ser descrita como totalmente desprotegida. A viabilidade do plano dentro de 0,70B0 deve ser confirmada a partir de cotações ou estimativas por item.

### Critérios usados para decidir

1. Índice de criticidade da matriz multicritério (impacto, centralidade e custo-benefício).
2. Existência de alerta e insuficiência de proteção no ponto simulado.
3. Possibilidade de reduzir custo sem retirar todos os controles de um ponto crítico.
4. Segurança operacional e disponibilidade de fontes independentes para a validação.
5. Capacidade de cumprir o cronograma após faseamento e reestimativa.
6. Rastreabilidade da decisão e possibilidade de reversão caso novos dados mudem a classificação.

## 5. Protocolo de resposta ao alerta simulado

| Etapa | Procedimento | Responsável |
|---|---|---|
| **1. Acionamento** | Registrar o alerta, horário, medidor/Barra 9, turno e fonte; classificar inicialmente como “anomalia em análise” | Enio — coordenador |
| **2. Verificação** | Comparar os dados com fontes independentes sintéticas, histórico e estimativa de estado; verificar falha de medidor, comunicação, sincronismo e manutenção | Entony — análise técnica |
| **3. Risco e impacto** | Atualizar probabilidade/impacto, prioridade, custo e prazo no registro de riscos | David — responsável pelo registro |
| **4. Decisão** | Registrar a alternativa escolhida e as razões; não declarar FDIA sem evidência corroborada | Enio, com parecer técnico de Entony |
| **5. Comunicação** | Padronizar destinatários, escalonamento e mensagem inicial sem afirmar causa não confirmada | Lucas — procedimento/comunicação, com Enio como aprovador |
| **6. Revisão** | Atualizar matriz, playbook, RACI, rastreabilidade e tarefas do Board; realizar exercício de mesa com dados sintéticos | Todos, conforme seus papéis |

**Regra de segurança:** as atividades limitam-se a dados sintéticos, análise documental e simulação isolada. Não executar comandos, varreduras, desconexões, alterações de configuração ou testes em medidores, SCADA, EMS ou qualquer infraestrutura real.

## 6. Atualização do planejamento

As datas abaixo são **metas internas propostas** para organizar a conclusão, não prazos publicados pelo professor.

| Marco | Atividade | Responsável | Evidência |
|---|---|---|---|
| **04/12/2026** | Reabrir issue da Missão 4, registrar cenário, decisão preliminar e riscos R6–R7 | Enio + David | Issue #6; este documento; registro de riscos |
| **05/12/2026** | Revisar matriz IEEE 14-Bus e conferir premissa da Barra 9 | Entony + Enio | Matriz IEEE 14-Bus |
| **07/12/2026** | Revisar fluxo de resposta, papéis e comunicação; preparar exercício de mesa | Lucas (contribuição planejada) + Enio | Playbook FDIA |
| **08/12/2026** | Revisar custo estimado, atualizar planejamento, RACI e rastreabilidade; registrar aprovação da equipe | David + Enio + Entony + Lucas | Registro de riscos, RACI, Matriz de Rastreabilidade e Project |

Se a equipe não obtiver custos detalhados até a revisão, registrar explicitamente essa limitação e manter a decisão como preliminar, sem inventar valores.

## 7. Indicadores de acompanhamento

- **Orçamento:** estimativa revisada / orçamento original; limite máximo = 70%.
- **Cobertura:** medidores com proteção avançada e com proteção essencial, separados por nível.
- **Integridade do alerta:** quantidade de fontes independentes verificadas e hipóteses ainda não descartadas.
- **Tempo de triagem:** horário de recebimento versus horário de registro/classificação no exercício.
- **Rastreabilidade:** percentual de decisões com justificativa, responsável, data e evidência.
- **Plano de ação:** tarefas concluídas, pendentes e bloqueadas.

As metas numéricas finais devem ser aprovadas pela equipe após detalhamento dos custos e dos dados da simulação.

## 8. Comunicação inicial padronizada

> **Assunto: Alerta simulado de inconsistência em medidor crítico — ocorrência em análise**
>
> Foi registrado um alerta simulado de inconsistência associado ao medidor da Barra 9 no exercício PG-FDIA Grid. A ocorrência está em triagem e, neste momento, não há confirmação de ataque FDIA. A equipe está comparando os dados com fontes independentes e verificando hipóteses técnicas alternativas. O plano de proteção também está sendo reavaliado em razão da redução simulada de 30% do orçamento. A próxima atualização será emitida após a revisão técnica e o registro da decisão.

## 9. Referências de apoio

- NATIONAL INSTITUTE OF STANDARDS AND TECHNOLOGY (NIST). **Guide to Operational Technology (OT) Security**. NIST SP 800-82 Rev. 3. Gaithersburg, 2023. https://doi.org/10.6028/NIST.SP.800-82r3.
- NATIONAL INSTITUTE OF STANDARDS AND TECHNOLOGY (NIST). **Incident Response Recommendations and Considerations for Cybersecurity Risk Management: A CSF 2.0 Community Profile**. NIST SP 800-61 Rev. 3. Gaithersburg, 2025. https://doi.org/10.6028/NIST.SP.800-61r3.

Essas referências apoiam a integração entre gestão de riscos, preparação, detecção, resposta, recuperação, comunicação e requisitos de segurança operacional em OT. A proposta foi adaptada apenas para o cenário acadêmico.
