# Matriz de Priorização de Medidores Críticos — IEEE 14-Bus

**Responsável previsto na EAP 3.2:** Entony Richard da Silva Santos (2024002087)  
**Revisão da Missão 4:** 04/12/2026  
**Referências:** Liang et al. (2017); Szczepaniuk e Szczepaniuk (2025)

## 1. Critérios do modelo multicritério

A equipe propõe um índice de criticidade com três critérios, pontuados de 1 a 5. Os pesos são decisões metodológicas do projeto, e não pesos prescritos pelos artigos citados.

- **Impacto operacional (I — 40%):** potencial de afetar decisões, operação e consequências de uma leitura incorreta.
- **Centralidade topológica (T — 35%):** conectividade e papel da barra no modelo de rede adotado.
- **Custo-benefício de proteção (C — 25%):** viabilidade relativa de aplicar controles adicionais.

$$
IC = (0{,}40 \times I) + (0{,}35 \times T) + (0{,}25 \times C)
$$

As notas a seguir são estimativas ilustrativas fornecidas para o planejamento. Não são resultados validados por fluxo de potência, estimação de estado ou otimização.

## 2. Ranking inicial

| Ranking | Barra | Descrição funcional preliminar | I | T | C | IC | Plano inicial |
|---:|---:|---|---:|---:|---:|---:|---|
| 1 | **4** | Interligação central | 5,0 | 5,0 | 4,0 | **4,75** | Proteção avançada |
| 2 | **5** | Transferência de fluxo e interligação | 5,0 | 4,5 | 4,0 | **4,58** | Proteção avançada |
| 3 | **2** | Geração e interconexão | 5,0 | 4,0 | 4,0 | **4,40** | Proteção avançada |
| 4 | **9** | Distribuição com compensação reativa | 4,5 | 4,5 | 3,5 | **4,25** | Proteção avançada |
| 5 | **1** | Referência (Slack Bus) e geração | 5,0 | 3,5 | 3,5 | **4,10** | Proteção avançada |
| 6 | **6** | Barra com geração reativa | 4,0 | 3,5 | 3,5 | **3,70** | Essencial e monitoramento |
| 7 | **14** | Extremidade de carga | 2,5 | 2,0 | 4,5 | **2,83** | Essencial e monitoramento |

As nove barras não exibidas no ranking também permanecem cobertas pelos controles essenciais do cenário; a tabela apresenta apenas as sete posições selecionadas para discussão.

### Observação sobre 35%

Um teto estrito de 35% de 14 barras comporta no máximo quatro barras inteiras: 4/14 = 28,6%. Cinco de 14 correspondem a 35,7%, acima de 35%. A equipe registra cinco como aproximação de planejamento na proposta inicial, não como cumprimento exato de um limite rígido e não como conclusão de Liang et al. (2017).

## 3. Missão 4 — redução de 30% do orçamento

O professor apresentou uma redução simulada de 30% do orçamento de proteção. O novo limite é:

$$
B_1 = 0{,}70 \times B_0
$$

O cenário também inclui um alerta de inconsistência em medidor de uma área importante com proteção insuficiente. Para concretizar o exercício, a equipe escolheu a **Barra 9** como alvo didático, por sua posição no ranking e por estar entre os pontos cuja prioridade pode ser reforçada. Essa escolha é uma premissa do grupo; o enunciado não identifica uma barra específica. O alerta significa anomalia em análise, não FDIA confirmada.

## 4. Alternativas comparadas

| Alternativa | Descrição | Benefício | Desvantagem | Avaliação |
|---|---|---|---|---|
| **A — Manter** | Manter o pacote inicial de proteção avançada nas barras 4, 5, 2, 9 e 1 | Preserva a proposta inicial | Não demonstra adequação ao teto 70% | Não recomendada sem reorçamento compatível |
| **B — Corte linear** | Reduzir 30% de todos os controles | Distribui o corte de modo simples | Enfraquece simultaneamente todos os pontos, inclusive os mais críticos | Rejeitada |
| **C — Adaptar por níveis** | Proteger avançadamente 4, 5, 2 e 9; manter controles essenciais e monitoramento em 1 e nas demais | Prioriza os maiores índices e o ponto do alerta, mantendo uma linha de base de segurança | Exige desenho de pacote mais econômico e acompanhamento residual da barra 1 | **Recomendada** |
| **D — Substituir solução** | Trocar tecnologia ou fornecedor por opção mais barata | Pode reduzir custo unitário | Custo, compatibilidade, eficácia e prazo ainda desconhecidos | Não recomendada como reação imediata |

## 5. Modelo de custo normalizado — demonstração de viabilidade

Não foram fornecidos preços de fornecedor ou custos unitários reais. Para demonstrar a lógica da decisão, a equipe usa **unidades de custo fictícias (UC)**, com orçamento-base normalizado em 100 UC. Estes valores são hipóteses de planejamento para o exercício, não cotações, despesas reais ou estimativas de mercado.

### 5.1 Plano-base de referência

| Componente | Composição | Custo normalizado |
|---|---|---:|
| Controles essenciais e monitoramento | Cobertura básica distribuída pelas 14 barras | 40 UC |
| Proteção avançada inicial | 5 barras × 12 UC (4, 5, 2, 9 e 1) | 60 UC |
| **Total do plano-base** |  | **100 UC** |

Com redução de 30%, o limite passa a 70 UC.

### 5.2 Plano adaptado dentro do teto

| Componente | Composição | Custo normalizado |
|---|---|---:|
| Controles essenciais e monitoramento | Mantidos em todas as 14 barras | 40 UC |
| Camada avançada priorizada | 4 barras (4, 5, 2 e 9) com pacote otimizado de 7,5 UC por barra | 30 UC |
| **Total adaptado** |  | **70 UC** |

A otimização de 30 UC na parcela avançada é uma hipótese de planejamento composta por: retirar a expansão avançada da Barra 1 nesta etapa (12 UC) e obter 18 UC adicionais por padronização de controles, compartilhamento de funções de monitoramento e faseamento de melhorias não essenciais. O pacote otimizado deve continuar atendendo aos requisitos mínimos definidos pela equipe; se isso não for demonstrado, a economia não pode ser considerada aprovada.

### 5.3 Comparação

| Indicador | Plano-base | Plano adaptado |
|---|---:|---:|
| Orçamento de referência | 100 UC | 70 UC |
| Controles essenciais e monitoramento | 40 UC | 40 UC |
| Proteção avançada | 60 UC | 30 UC |
| Barras com pacote avançado | 5 | 4 |
| Variação do orçamento total | — | **−30%** |

**Resultado do modelo normalizado:** a proposta adaptada fecha em 70 UC, respeitando o teto de 70% do orçamento-base, desde que as hipóteses de padronização/compartilhamento e faseamento sejam válidas. A validação financeira com custos reais permanece fora do alcance dos dados fornecidos.

## 6. Decisão recomendada

**ADAPTAR a estratégia**, não manter inalterada nem substituir imediatamente a solução.

1. **Barras 4, 5 e 2:** preservar os controles avançados priorizados pelo índice.
2. **Barra 9:** direcionar o pacote avançado otimizado e a prioridade imediata de verificação por ser o alvo do alerta simulado.
3. **Barra 1:** manter controles essenciais, validação estatística, registros e monitoramento; fasear apenas a expansão avançada.
4. **Demais barras:** manter a linha de base de controles e monitoramento, elevando prioridade se surgirem evidências justificáveis.

A decisão é reversível: caso as verificações sintéticas apontem maior risco em outro medidor, a matriz deve ser recalculada e a justificativa registrada.

## 7. Impactos no planejamento

- **Custo:** teto de 70 UC no modelo normalizado; composição real ainda depende de custos por controle e ativo.
- **Cronograma:** primeiro concluir a revisão de prioridades e custo estimado; depois confirmar o pacote e registrar eventuais fases de implantação hipotética.
- **Escopo:** mantém-se proteção e detecção de FDIA; muda-se a sequência e profundidade de controles adicionais.
- **Qualidade:** preservar os controles essenciais em todos os pontos e revisar os requisitos mínimos do pacote otimizado.
- **Risco residual:** a Barra 1 terá menos proteção avançada na fase atual; deve permanecer monitorada e ser reavaliada em cada revisão.

## 8. Condições de aprovação e indicadores

- Confirmar a relação entre a Barra 9 e a área importante na versão do IEEE 14-Bus adotada.
- Verificar se fontes de comparação são independentes e confiáveis no cenário sintético.
- Substituir as UC por preços/custos reais se o professor ou o exercício exigir estimativa monetária.
- Verificar se o pacote otimizado preserva requisitos mínimos de segurança, integridade e disponibilidade.
- Monitorar: orçamento estimado / orçamento-base (limite 70%); barras com proteção avançada; medidores com controles essenciais; tempo de triagem no exercício; evidências de decisão completas.

## 9. Limitações

A matriz é um modelo acadêmico de priorização. As notas, pesos, funções preliminares das barras e custos normalizados precisam ser validados. A escolha de quatro barras para proteção avançada não comprova por si só observabilidade global nem inviabilidade de ataques FDIA. Não foram executados testes em rede elétrica real.

## Referência

LIANG, Gaoqi; ZHAO, Junhua; LUO, Fengji; WELLER, Steven R.; DONG, Zhao Yang. A Review of False Data Injection Attacks Against Modern Power Systems. **IEEE Transactions on Smart Grid**, v. 8, n. 4, p. 1630–1638, 2017. DOI: https://doi.org/10.1109/TSG.2015.2495133.
