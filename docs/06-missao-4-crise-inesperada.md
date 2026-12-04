# Missão 4 — A Crise Inesperada
## PG-FDIA Grid: orçamento, priorização de medidores e resposta a alerta FDIA

**Enunciado divulgado:** 03/12/2026  
**Consolidação documental:** 04/12/2026  
**Coordenação do registro:** Enio Eduardo Leão da Silva Junior (2024002837)  
**Natureza:** exercício acadêmico de mesa, com valores sintéticos; sem teste ou intervenção em infraestrutura real.

## 1. Contexto

O professor apresenta duas mudanças simultâneas:

1. Redução de 30% no orçamento de proteção dos medidores, sem alteração do orçamento disponível.
2. Identificação de um medidor de área importante com proteção insuficiente e alerta simulado de inconsistência nos dados.

A equipe adotou a **Barra 9 do modelo IEEE 14-Bus como alvo didático** para tornar a análise concreta. Essa escolha é uma premissa da equipe, não uma identificação expressa no enunciado. O alerta é tratado como anomalia em análise, não como FDIA confirmada.

## 2. Impactos no projeto

| Dimensão | Impacto | Resposta no planejamento |
|---|---|---|
| Financeiro | O limite de orçamento passa a 70% do original | Recalcular a composição de controles e usar modelo de custo normalizado enquanto não houver preços |
| Técnico | O medidor-alvo tem proteção insuficiente e alerta de inconsistência | Priorizar verificação da Barra 9 e comparar fontes independentes sintéticas |
| Operacional | A equipe precisa saber quem recebe, analisa, decide e comunica | Definir coordenador, analista técnico, responsável por riscos e responsável por playbook |
| Prazo | A matriz e o plano precisam ser revistos antes de fechar o escopo | Inserir replanejamento e fasear melhorias adicionais |
| Qualidade/auditoria | Há risco de atribuir causa sem evidência ou de deixar decisão sem justificativa | Preservar hipóteses alternativas, dados, papéis e decisões |

## 3. Alternativas avaliadas

| Alternativa | Estratégia | Benefício | Limitação | Decisão |
|---|---|---|---|---|
| A — Manter | Preservar o plano original de cinco barras avançadas | Evita mudanças no escopo inicial | Não comprova aderência ao novo teto de 70% | Não recomendada sem reorçamento |
| B — Corte linear | Reduzir todos os controles em 30% | Simplicidade de cálculo | Enfraquece todos os pontos de forma uniforme e não prioriza o medidor com alerta | Rejeitada |
| C — Adaptar | Manter controles essenciais em todas as barras e concentrar pacote avançado nas barras 4, 5, 2 e 9 | Prioriza criticidade e alerta, mantendo proteção-base | Exige pacote otimizado e gestão de risco residual | **Recomendada** |
| D — Substituir | Trocar tecnologia/fornecedor imediatamente | Pode reduzir custo unitário | Custos, compatibilidade, eficácia e prazo não estão demonstrados | Não recomendada como resposta imediata |

## 4. Decisão justificada

**Decisão: ADAPTAR a estratégia de proteção.**

A equipe mantém uma linha de base de controles essenciais e monitoramento para as 14 barras, mas concentra a proteção avançada nas barras 4, 5, 2 e 9. A Barra 9 recebe prioridade de triagem devido ao alerta simulado. A Barra 1 mantém proteção essencial e monitoramento, enquanto melhorias avançadas adicionais são faseadas.

A recomendação combina o ranking da matriz, a ocorrência simulada, a necessidade de manter controles básicos e o teto orçamentário. Ela é reversível: a equipe deve recalcular prioridades se evidências sintéticas futuras apontarem outro ponto de maior risco.

## 5. Demonstração de custo normalizado

Não foram fornecidos custos de fornecedores. Para avaliar a lógica do corte, usa-se um orçamento fictício de 100 unidades de custo (UC):

| Componente do plano-base | Cálculo | Custo |
|---|---|---:|
| Controles essenciais e monitoramento em 14 barras | Pacote agregado | 40 UC |
| Proteção avançada inicial em cinco barras | 5 × 12 UC | 60 UC |
| **Total-base** |  | **100 UC** |

Com o corte de 30%, o novo teto é 70 UC.

| Componente do plano adaptado | Cálculo | Custo |
|---|---|---:|
| Controles essenciais e monitoramento em 14 barras | Mantidos | 40 UC |
| Proteção avançada otimizada nas barras 4, 5, 2 e 9 | 4 × 7,5 UC | 30 UC |
| **Total adaptado** |  | **70 UC** |

A economia hipotética de 30 UC decorre de retirar a expansão avançada da Barra 1 nesta etapa (12 UC) e de padronizar/compartilhar monitoramento e fasear melhorias não essenciais (18 UC). Esses valores são hipóteses para a simulação. A solução só seria financeiramente aprovada em contexto real após cotações e avaliação de requisitos mínimos; esta atividade não realiza tal aprovação.

## 6. Exercício de mesa — resultado com dados sintéticos

### 6.1 Dados do cenário

Foi montado um exemplo sintético para testar o fluxo de triagem. Os valores abaixo não vêm de medidor real nem representam operação real do IEEE 14-Bus.

| Fonte sintética | Leitura simulada (p.u.) |
|---|---:|
| Medidor da Barra 9 sob análise | 1,047 |
| Referência independente A | 1,021 |
| Referência independente B | 1,020 |
| Referência independente C | 1,022 |
| Mediana das referências | **1,021** |

A diferença relativa entre a leitura sob análise e a mediana é:

$$
\frac{1{,}047 - 1{,}021}{1{,}021} \times 100 \approx 2{,}55\%
$$

Para este exercício, a equipe define **2,0%** como limiar didático de sinalização. Esse limiar foi criado para testar o procedimento; não é parâmetro de proteção de rede nem valor normativo.

### 6.2 Resultado do exercício

- O valor da Barra 9 excedeu o limiar didático em aproximadamente 2,55%.
- O alerta foi classificado como **anomalia em análise**.
- Foram comparadas três fontes sintéticas de referência; a mediana foi adotada como valor-base do exercício.
- A equipe não concluiu que houve FDIA, pois a divergência, isoladamente, não prova intenção maliciosa.
- As hipóteses de falha de medidor, comunicação, sincronismo, configuração e manutenção permaneceram abertas.
- A resposta simulada foi registrar, escalar, restringir o uso analítico da leitura questionada no exercício e solicitar avaliação complementar.

### 6.3 Linha do tempo simulada

| Tempo do exercício | Ação | Papel |
|---|---|---|
| T+0 min | Receber alerta SIM-FDIA-001, registrar fonte e horário | Enio — coordenação |
| T+5 min | Classificar como anomalia em análise | Enio |
| T+15 min | Comparar medidor com três fontes sintéticas e calcular divergência | Entony — análise técnica |
| T+20 min | Registrar impacto no risco R7 e atualizar evidências | David — gestão de riscos |
| T+30 min | Preparar mensagem neutra e encaminhamento ao responsável do exercício | Lucas — procedimento planejado; Enio aprova |
| T+60 min | Registrar conclusão do exercício: anomalia sinalizada, causa não confirmada e necessidade de investigação adicional | Enio e Entony |

Esta linha do tempo é uma execução documental de mesa com dados criados para o exercício; não representa participação confirmada de todos os integrantes nem execução de teste real.

## 7. Responsabilidades e comunicação

| Integrante | Papel planejado | Responsabilidade |
|---|---|---|
| Enio | Coordenação e decisão | Coordenar o registro, aprovar a classificação e a comunicação |
| David | Gestão de riscos | Atualizar riscos, impacto de custo/prazo e evidências |
| Entony | Análise técnica | Revisar ranking, dados sintéticos e hipóteses alternativas |
| Lucas | Procedimento/comunicação | Revisar escalonamento e playbook; atribuição formal no GitHub pendente pelo convite |

### Mensagem inicial simulada

**Assunto: Alerta simulado de inconsistência em medidor crítico — ocorrência em análise**

Foi registrado um alerta simulado de inconsistência associado ao medidor da Barra 9 no exercício PG-FDIA Grid. A ocorrência está em triagem e ainda não há confirmação de ataque FDIA. A equipe está comparando os dados com fontes independentes e verificando hipóteses técnicas alternativas, incluindo falha de medição, comunicação e sincronismo. O plano de proteção também está sendo reavaliado em razão da redução simulada de 30% do orçamento. Uma nova atualização será emitida após a revisão técnica do cenário.

## 8. Atualização do planejamento

As datas abaixo são metas internas de consolidação, não prazos oficiais adicionais do professor.

| Data interna | Atividade | Responsável planejado | Evidência |
|---|---|---|---|
| 04/12/2026 | Registrar decisão, riscos R6–R7, matriz, playbook e resultado do exercício de mesa | Enio, com papéis definidos na RACI | Issues #5 e #6; documentos 02, 03 e 05 |
| 05/12/2026 | Revisar premissas, classificação da Barra 9 e modelo de custo normalizado | Enio e Entony | Matriz IEEE 14-Bus |
| 07/12/2026 | Revisar procedimento, comunicação e passagem de informação | Lucas, contribuição planejada; Enio coordena | Playbook |
| 08/12/2026 | Conferir rastreabilidade, pendências de participação e pacote final | Enio; papéis de David e Entony registrados | RACI e Matriz de Rastreabilidade |

O marco original de 27/11/2026 já passou. O cronograma interno acima organiza a consolidação do material, sem presumir extensão de prazo concedida pelo professor.

## 9. Critérios de encerramento do exercício

- Cenário, impactos e alternativas documentados.
- Decisão preliminar justificada e ligada aos riscos/decisões.
- Novo teto de 70% demonstrado por modelo normalizado explicitamente hipotético.
- Matriz IEEE 14-Bus e playbook atualizados.
- Alerta sintético triado sem declaração indevida de FDIA.
- RACI e rastreabilidade atualizadas.
- Pendências de custo real, validação técnica e contribuição individual mantidas explícitas.
- Nenhuma atividade em infraestrutura real.

## 10. Referências complementares

NATIONAL INSTITUTE OF STANDARDS AND TECHNOLOGY. **Guide to Operational Technology (OT) Security**. NIST SP 800-82 Rev. 3. Gaithersburg, 2023. DOI: https://doi.org/10.6028/NIST.SP.800-82r3.

NELSON, Alexander; REKHI, Sanjay; SOUPPAYA, Murugiah; SCARFONE, Karen. **Incident Response Recommendations and Considerations for Cybersecurity Risk Management: A CSF 2.0 Community Profile**. NIST SP 800-61 Rev. 3. Gaithersburg, 2025. DOI: https://doi.org/10.6028/NIST.SP.800-61r3.


## Nota de autoria da consolidação

A versão final deste relatório, o modelo normalizado de orçamento e a análise com leituras sintéticas foram consolidados individualmente por **Enio** para concluir a entrega documental. A linha do tempo e os papéis de David, Entony e Lucas representam responsabilidades propostas para o exercício; não afirmam que esses integrantes participaram desta simulação de mesa, aprovaram a decisão ou realizaram as análises aqui descritas. Suas contribuições individuais devem ser comprovadas separadamente caso venham a ocorrer.
