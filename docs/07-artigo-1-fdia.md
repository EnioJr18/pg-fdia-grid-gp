# Artigo 1 — Ataques de Injeção de Dados Falsos (FDIA) em Sistemas Elétricos Modernos

**Tipo de documento:** síntese crítica de literatura e aplicação ao projeto PG-FDIA Grid  
**Referência central:** Liang et al. (2017)  
**Consolidação documental:** 04/12/2026

## Resumo

Os ataques de injeção de dados falsos (*False Data Injection Attacks* — FDIA) representam uma ameaça à integridade dos dados usados na estimação de estado de sistemas elétricos. Um atacante que altera medições pode induzir estimativas incorretas sem necessariamente ser identificado por verificações convencionais baseadas no resíduo. Liang et al. (2017) apresentam uma revisão abrangente do tema, reunindo fundamentos teóricos, impactos físicos e econômicos, estratégias de defesa e direções de pesquisa. Este documento sintetiza as contribuições verificáveis da revisão e mostra como elas orientam a análise de medidores críticos e os controles propostos para o PG-FDIA Grid. Os percentuais e notas da matriz IEEE 14-Bus são premissas metodológicas do grupo, não resultados atribuídos ao artigo.

**Palavras-chave:** FDIA; smart grid; estimação de estado; integridade; medidores críticos; cibersegurança.

## 1. Introdução

Smart grids integram sensores, medidores, redes de comunicação, sistemas de supervisão e aplicações de controle. Essa integração melhora monitoramento e operação, mas amplia a superfície de ataque. A integridade das medições é especialmente importante porque decisões operacionais podem depender da estimação de variáveis elétricas a partir de leituras distribuídas.

Em um FDIA, medições comprometidas são alteradas com o objetivo de influenciar a estimativa do estado do sistema. O risco não se limita à adulteração de um valor: ataques coordenados podem explorar a relação entre medições, modelo elétrico e mecanismos de detecção.

## 2. Objetivo e escopo da referência

Liang et al. (2017) publicaram uma revisão do estado da arte sobre FDIA em sistemas elétricos modernos. O artigo resume fundamentos teóricos, discute impactos físicos e econômicos de ataques bem-sucedidos, apresenta estratégias básicas de defesa e aponta direções futuras de pesquisa.

A contribuição é de revisão da literatura: não é uma validação experimental da matriz específica deste projeto nem uma regra universal de quantos medidores precisam receber proteção avançada.

## 3. Fundamento conceitual

Na estimação de estado, um modelo simplificado de medições pode ser escrito como:

\[
z = Hx + e
\]

em que \(z\) representa as medições, \(H\) a matriz de relacionamento do sistema, \(x\) o vetor de estado e \(e\) o erro de medição.

Um ataque FDIA adiciona uma perturbação \(a\) às medições:

\[
z_a = z + a
\]

O risco central é que a perturbação seja construída de modo a não ser facilmente detectada por verificações convencionais de dados ruins baseadas em resíduos. Por isso, a defesa não deve depender de um único indicador; precisa combinar integridade de origem, validação cruzada, análise temporal, monitoramento e resposta organizada.

## 4. Impactos para a operação

A adulteração de medições pode distorcer estimativas de tensão e ângulo, afetar a visão operacional e influenciar decisões de controle ou mercado. A consequência possível depende da localização das medidas afetadas, do modelo do sistema, da coordenação do ataque e da capacidade de detecção e resposta.

A revisão de Liang et al. fundamenta a relevância de estudar os impactos físicos e econômicos e de avaliar estratégias de proteção. Ela não permite concluir, sem análise adicional, que uma configuração de proteção específica elimina ataques ou garante observabilidade.

## 5. Estratégias de defesa e aplicação ao PG-FDIA Grid

A equipe converteu a discussão sobre FDIA em cinco frentes de trabalho:

1. **Inventário e criticidade:** mapear quais medições sustentam a estimação e decisões importantes.
2. **Integridade na origem:** considerar autenticação de dispositivos, proteção de credenciais e mecanismos de integridade de mensagens quando compatíveis.
3. **Validação cruzada:** comparar medições independentes, histórico e estimativas do modelo.
4. **Detecção e registro:** correlacionar anomalias, falhas de autenticação, alterações de configuração e eventos de comunicação.
5. **Resposta e recuperação:** definir triagem, escalonamento, decisão, comunicação e preservação de evidências.

Essas frentes constituem a proposta do projeto. A implementação concreta depende de validação em modelo acadêmico e não será executada em infraestrutura real.

## 6. Priorização de medidores e limite orçamentário

O PG-FDIA Grid utiliza o sistema IEEE 14-Bus como estudo de caso didático. A equipe propôs um modelo multicritério que considera impacto operacional, centralidade topológica e custo-benefício dos controles.

O teto de 35% foi inicialmente adotado como uma **premissa de planejamento**, não como uma conclusão de Liang et al. (2017). Além disso, cinco de 14 barras correspondem a 35,7%, acima de um limite estrito de 35%. Essa distinção foi mantida na matriz revisada. A revisão da Missão 4 também reduziu o orçamento simulado em 30% e exigiu uma nova alocação em níveis.

## 7. Limitações e cautelas

- A referência é uma revisão de literatura, não uma simulação do modelo IEEE 14-Bus deste projeto.
- O artigo não deve ser citado como fonte de um teto de 35% de medidores.
- A priorização por barras exige considerar topologia, conjunto de medições, redundância e observabilidade.
- Notas, pesos e resultados gerenciais apresentados na matriz são premissas do grupo até que sejam validados em ferramenta de análise.

## 8. Conclusão

Liang et al. (2017) fornecem a fundamentação conceitual para tratar FDIA como uma ameaça à integridade da estimação de estado, estudar seus impactos e organizar estratégias de defesa. No PG-FDIA Grid, essa base é aplicada à priorização de medições, aos controles por camada e ao playbook de resposta. A equipe separa explicitamente o que é contribuição da literatura do que é decisão gerencial e hipótese de simulação.

## Referência

LIANG, Gaoqi; ZHAO, Junhua; LUO, Fengji; WELLER, Steven R.; DONG, Zhao Yang. A Review of False Data Injection Attacks Against Modern Power Systems. *IEEE Transactions on Smart Grid*, v. 8, n. 4, p. 1630–1638, 2017. DOI: https://doi.org/10.1109/TSG.2015.2495133.
