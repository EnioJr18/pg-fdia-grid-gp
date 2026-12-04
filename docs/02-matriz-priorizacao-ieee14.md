# Matriz de Priorização de Medidores Críticos (Estudo de Caso IEEE 14-Bus)

**Responsável:** Entony Richard da Silva Santos (2024002087)  
**Data da revisão:** 04/12/2026  
**Fundamentação de referência:** Liang et al. (2017)

## 1. Critérios de Pontuação (Modelo Multicritério)

Para operacionalizar uma restrição orçamentária **simulada**, cada barramento recebe notas de 1 a 5 conforme critérios propostos pela equipe:

- **Impacto Operacional ($I$ — Peso 40%):** risco de sobrecarga e impacto no despacho econômico.
- **Centralidade Topológica ($T$ — Peso 35%):** conectividade e influência sobre o problema de estimação de estado.
- **Custo-Benefício de Blindagem ($C$ — Peso 25%):** viabilidade de implantação de controles em RTUs/PMUs.

$$
\text{Índice de Criticidade (IC)} = (I \times 0{,}40) + (T \times 0{,}35) + (C \times 0{,}25)
$$

**Ressalva sobre o teto:** um limite estrito de **35% das 14 barras** comporta, no máximo, **4 barras inteiras** ($4/14 \approx 28{,}6\%$); **5 de 14** representam **35,7%**, acima de 35%. A seleção original de cinco barras é, portanto, um teto aproximado, não um limite rígido cumprido exatamente.

## 2. Ranqueamento Proposto (Top 7)

As notas são **estimativas ilustrativas** informadas no planejamento; não constituem saída validada de uma simulação elétrica ou de otimização. As funções topológicas precisam ser verificadas no modelo IEEE 14-Bus utilizado.

| Ranking | Barra (IEEE 14-Bus) | Função na Rede (descrição preliminar) | Impacto ($I$) | Topologia ($T$) | Custo-Benefício ($C$) | IC | Decisão sob teto **aproximado** de 5 barras |
| :---: | :---: | :--- | :---: | :---: | :---: | :---: | :--- |
| **1º** | **Barra 4** | Interligação central | 5,0 | 5,0 | 4,0 | **4,75** | **BLINDAR (Prioridade 1)** |
| **2º** | **Barra 5** | Transferência de fluxo e interligação | 5,0 | 4,5 | 4,0 | **4,58** | **BLINDAR (Prioridade 1)** |
| **3º** | **Barra 2** | Geração e interconexão | 5,0 | 4,0 | 4,0 | **4,40** | **BLINDAR (Prioridade 1)** |
| **4º** | **Barra 9** | Distribuição com compensação reativa | 4,5 | 4,5 | 3,5 | **4,25** | **BLINDAR (Prioridade 2)** |
| **5º** | **Barra 1** | Referência (*Slack Bus*) e geração | 5,0 | 3,5 | 3,5 | **4,10** | **BLINDAR (Prioridade 2)** |
| **6º** | **Barra 6** | Subestação com geração reativa | 4,0 | 3,5 | 3,5 | **3,70** | Monitoramento estatístico |
| **7º** | **Barra 14** | Extremidade de carga | 2,5 | 2,0 | 4,5 | **2,83** | Monitoramento estatístico |

## 3. Resultado Gerencial da Priorização Original

No cenário de orçamento original, a equipe propôs selecionar as barras 4, 5, 2, 9 e 1, equivalentes a **35,7%** do total. A seleção busca aumentar a dificuldade de alterações coordenadas e apoiar a priorização da defesa. **Não é possível concluir que ataques FDIA ficaram inviáveis ou que a observabilidade global está garantida sem teste quantitativo** contra um modelo de ataques e de estimação de estado.

O limiar de 35%, os pesos e as notas são **premissas da equipe**, não resultados matemáticos atribuídos sem verificação a Liang et al. (2017).

## 4. Repriorização — Missão 4 (redução de 30% do orçamento)

### 4.1 Premissas do cenário

O enunciado da Missão 4, publicado em 03/12/2026, determina uma redução simulada de **30% no orçamento de proteção dos medidores** e apresenta um alerta de inconsistência em um medidor de área importante que ficou insuficientemente protegido.

Para tornar o estudo concreto, a equipe adota a **Barra 9 como medidor-alvo do cenário simulado**, pois ela já aparece na lista de prioridade 2 da matriz original. Essa escolha é uma **premissa didática**, não uma afirmação de que houve incidente ou comprometimento real. O alerta indica anomalia a investigar; **não confirma FDIA**.

Se o orçamento original for representado por B0, o novo limite será:

$$B_1 = 0{,}70 \times B_0$$

Não foram fornecidos custos unitários por medidor, fornecedor ou tecnologia. Portanto, a equipe não afirma que determinada quantidade de equipamentos caberá matematicamente no novo orçamento antes de receber uma composição de custos atualizada.

### 4.2 Alternativas avaliadas

| Alternativa | Descrição | Vantagem | Limitação / risco | Avaliação |
|---|---|---|---|---|
| **A — Manter o plano original** | Preservar proteção avançada nas cinco barras (4, 5, 2, 9 e 1) | Mantém a cobertura originalmente planejada | Não absorve a redução de 30% sem desconto, faseamento ou corte em outra despesa | Não recomendada sem comprovação de que cabe em 0,70B0 |
| **B — Reduzir todos os controles em 30%** | Aplicar redução linear a todos os medidores priorizados | Simples de distribuir no orçamento | Enfraquece simultaneamente todos os pontos e pode manter a lacuna no medidor que gerou o alerta | Não recomendada |
| **C — Adaptar por níveis de proteção e risco** | Preservar controles mais fortes nas barras 4, 5 e 2; reforçar prioritariamente a Barra 9; manter controles essenciais e monitoramento na Barra 1; fasear recursos adicionais | Protege primeiro os pontos de maior criticidade e trata o alerta sem abandonar a cobertura básica | Exige reorçamento por item, comprovação de custos e monitoramento mais intenso na Barra 1 | **Recomendada** |
| **D — Substituir imediatamente a solução** | Trocar a tecnologia/fornecedor por alternativa mais barata | Pode reduzir custo de aquisição | Nova solução ainda precisaria de validação técnica, compatibilidade, segurança e prazo; risco de atrasar a resposta | Não recomendada como resposta imediata |

### 4.3 Decisão recomendada: ADAPTAR

A equipe recomenda **adaptar**, e não manter inalterado ou substituir imediatamente, o plano de proteção:

1. **Barras 4, 5 e 2 — prioridade técnica elevada:** preservar os controles de maior garantia previstos, sujeitos à validação dos custos revisados.
2. **Barra 9 — prioridade de resposta à crise:** elevar a prioridade operacional devido ao alerta simulado; aplicar verificação cruzada, revisar a integridade das medições e direcionar a ela os controles adicionais que forem tecnicamente e financeiramente viáveis.
3. **Barra 1 — proteção essencial mantida:** não deixar o ponto sem proteção. Manter controles básicos já disponíveis, controle de acesso, registros, validação estatística e monitoramento; adiar apenas melhorias adicionais de maior custo até a reestimativa.
4. **Barras restantes:** manter monitoramento proporcional ao risco e registrar os critérios que justificariam futura elevação de prioridade.

A seleção de quatro barras com proteção avançada (4, 5, 2 e 9) equivale a **28,6% de 14 barras**. A Barra 1 continua com controles essenciais, mas não recebe, nesta etapa, o pacote adicional de maior custo. A contagem de barras é uma abstração do exercício; na aplicação técnica, deve ser mapeada para o conjunto real de medidores e pontos de medição do modelo.

### 4.4 Impactos no projeto

- **Custo:** o teto do exercício cai para 70% do orçamento original. A equipe precisa solicitar ou elaborar uma nova composição de custos por ativo/controle. O rateio final não pode ser fechado sem esses valores.
- **Cronograma:** a compra/implantação do pacote adicional deve ser faseada. A revisão de custos e da matriz precede a confirmação do novo plano; os aprimoramentos da Barra 1 podem ser deslocados para uma etapa posterior, sem remover seus controles essenciais.
- **Escopo:** permanece o objetivo de proteger os medidores críticos e detectar inconsistências FDIA; muda a ordem e a profundidade dos controles.
- **Qualidade e risco:** o alerta da Barra 9 aumenta a urgência de verificação e documentação. Não se pode classificar o evento como FDIA até haver evidências suficientes.
- **Critério de retorno à priorização original:** disponibilidade de orçamento, validação dos custos e demonstração de que a cobertura avançada proposta atende aos requisitos de segurança e observabilidade do modelo.

### 4.5 Condições para aprovação da decisão

- Obter ou estimar custos por tipo de controle e medidor, comparando o total com o teto 0,70B0.
- Confirmar a identidade do medidor/Barra 9 no modelo acadêmico e a sua relação com a área considerada importante.
- Verificar se as fontes redundantes usadas na comparação são independentes e confiáveis.
- Atualizar a matriz após a análise, mantendo histórico da versão anterior.
- Registrar aprovação da equipe e revisão do responsável técnico.

**Limitação:** esta é uma decisão gerencial preliminar para o exercício, não uma avaliação de engenharia validada em rede elétrica real. Todas as verificações e exercícios serão feitos com dados sintéticos/modelo acadêmico, sem conexão ou intervenção em sistemas reais.
