# Mapeamento de Ameaças e Controles de Integridade FDIA por Camada

**Projeto:** PG-FDIA Grid GP  
**Responsável previsto na EAP 3.1:** David Gabriel Lima Martins (2024001428)  
**Consolidação documental:** 04/12/2026  
**Referências principais:** Liang et al. (2017); Szczepaniuk e Szczepaniuk (2025)

> **Rastreabilidade de autoria:** a versão inicial deste arquivo foi criada no repositório por Enio Jr. A EAP 3.1 foi atribuída a David. A atribuição não constitui, por si só, comprovação de autoria individual. Para evidenciar a contribuição de David, deve-se vincular comentário substantivo, revisão, commit ou pull request efetivamente produzido por ele.

## 1. Fundamentação arquitetural

Szczepaniuk e Szczepaniuk (2025) apresentam uma arquitetura de smart grid com camadas de **negócio, aplicação, comunicação e potência**. A camada de potência é subdividida em controle de potência e sistema de potência. Os autores analisam requisitos, ameaças e contramedidas de acordo com confidencialidade, integridade e disponibilidade (CIA).

Para o PG-FDIA Grid, a equipe utiliza essa arquitetura como referência e a traduz em quatro áreas de análise. A correspondência abaixo é uma adaptação operacional, não uma transcrição literal da arquitetura do artigo.

## 2. Mapeamento de ameaças e controles

| Camada de referência | Ativos e superfícies | Ameaça relacionada a FDIA | Controles preventivos propostos | Controles detectivos propostos | Resposta/recuperação proposta |
|---|---|---|---|---|---|
| **1. Negócio e governança** | Políticas, processos, credenciais administrativas, fornecedores e regras de operação | Alteração não autorizada de políticas, privilégios ou parâmetros que possibilite manipular a cadeia de medição | Políticas de segurança, segregação de funções, gestão de fornecedores, privilégio mínimo e aprovação formal de mudanças | Auditoria de acessos, revisão de mudanças e correlação de eventos administrativos | Escalonar ao gestor, preservar trilha de auditoria e revisar permissões e procedimentos |
| **2. Aplicação e controle** | SCADA, EMS, estimador de estado, IHM, sistemas de gestão de dados e contas privilegiadas | Manipulação de medições ou parâmetros no processamento, para distorcer a estimativa de estado | Controle de acesso, proteção de configuração, integridade de software e revisão de alterações | Validação de medições independentes, monitoramento de resíduos e análise de anomalias temporais | Classificar a leitura como suspeita, aplicar procedimento de contingência aprovado e registrar decisão |
| **3. Comunicação** | Redes WAN/PAN, gateways, concentradores, enlaces e protocolos como DNP3 e IEC 61850 | Interceptação, repetição, alteração ou injeção de mensagens em trânsito | Proteção criptográfica compatível, autenticação de mensagens, gestão de chaves e segmentação de rede | Monitoramento de falhas de autenticação, sequência/tempo de mensagens e correlação de logs | Escalonar o canal suspeito, preservar registros e utilizar fonte/canal alternativo somente após validação autorizada |
| **4. Potência — controle e sistema físico** | Controladores, medidores inteligentes, RTUs, PMUs, IEDs, linhas e equipamentos de campo | Adulteração física ou lógica das leituras antes da estimação, inclusive comprometimento de dispositivo | Proteção física, inventário de ativos, autenticação de dispositivo quando disponível e configuração segura | Comparação entre fontes independentes, alarmes de integridade e consistência com o modelo/histórico | Avaliar a confiabilidade da medição, registrar o evento e encaminhar inspeção conforme procedimento de segurança aprovado |

## 3. Controles de integridade e limites

Szczepaniuk e Szczepaniuk (2025) discutem HMAC como mecanismo de verificação da integridade de mensagens, além de autenticação, controle de acesso, criptografia e detecção de anomalias. O artigo também aponta limitações importantes: comprometimento da chave HMAC permite fabricar mensagens falsas e dispositivos de baixa capacidade podem ter dificuldades para executar operações criptográficas em tempo real.

Assim, a equipe não trata HMAC, TLS, IPsec, IDS/IPS ou qualquer tecnologia isolada como garantia completa contra FDIA. A escolha precisa considerar compatibilidade, latência, gestão de chaves, capacidade dos dispositivos, disponibilidade e custo.

## 4. Relação com FDIA e estimação de estado

Um modelo simplificado de medição é:

$$
z = Hx + e
$$

em que z representa as medições, H a matriz do modelo, x o vetor de estado e e o erro de medição. Um ataque pode adicionar uma perturbação a às medições:

$$
z_a = z + a
$$

A revisão de Liang et al. (2017) explica a ameaça de perturbações construídas para comprometer a estimação de estado e escapar a mecanismos convencionais de detecção por resíduos. Por isso, a defesa do projeto combina controles na origem, comunicação, aplicação, validação cruzada e resposta organizacional.

## 5. Decisão técnica aplicada ao projeto

A equipe propõe priorizar controles de maior custo nos medidores classificados como mais críticos, mantendo controles essenciais e monitoramento nos demais. A decisão considera restrição orçamentária simulada e criticidade do ativo.

A matriz IEEE 14-Bus utiliza notas e pesos definidos pela equipe. O teto de 35% é uma premissa do projeto, não um limite universal demonstrado por Liang et al. (2017). Cinco de 14 barras equivalem a 35,7%; a diferença foi explicitada na matriz.

## 6. Limitações

- A taxonomia em quatro camadas é a referência do artigo de Szczepaniuk e Szczepaniuk (2025); a tradução dos ativos do projeto para essas camadas é uma adaptação.
- A estrutura conceitual do artigo não substitui engenharia, testes de segurança nem validação empírica.
- As notas e prioridades do IEEE 14-Bus são estimativas didáticas, ainda sujeitas à validação no modelo de estudo.
- Não foram executados testes em medidores, sistemas SCADA/EMS ou infraestrutura elétrica real.

## 7. Referências

LIANG, Gaoqi; ZHAO, Junhua; LUO, Fengji; WELLER, Steven R.; DONG, Zhao Yang. A Review of False Data Injection Attacks Against Modern Power Systems. **IEEE Transactions on Smart Grid**, v. 8, n. 4, p. 1630–1638, 2017. DOI: https://doi.org/10.1109/TSG.2015.2495133.

SZCZEPANIUK, Edyta Karolina; SZCZEPANIUK, Hubert. Cybersecurity of Smart Grids: Requirements, Threats, and Countermeasures. **Energies**, v. 18, n. 18, art. 5017, 2025. DOI: https://doi.org/10.3390/en18185017.
