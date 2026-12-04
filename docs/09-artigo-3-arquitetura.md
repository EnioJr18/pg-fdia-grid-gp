# Artigo 3 — Cibersegurança de Smart Grids: Requisitos, Ameaças e Contramedidas

**Tipo de documento:** síntese crítica de literatura e aplicação ao projeto PG-FDIA Grid  
**Referência central:** Szczepaniuk e Szczepaniuk (2025)  
**Consolidação documental:** 04/12/2026

## Resumo

Szczepaniuk e Szczepaniuk (2025) propõem uma visão holística da cibersegurança em smart grids, relacionando arquitetura em camadas, requisitos de segurança, ameaças e contramedidas. A análise é organizada pelos atributos de confidencialidade, integridade e disponibilidade (CIA). Os autores descrevem camadas de negócio, aplicação, comunicação e potência, sendo esta última subdividida em controle de potência e sistema elétrico. O artigo discute ameaças à integridade, incluindo ataques de injeção de dados falsos, e mecanismos como autenticação, criptografia, HMAC, gestão de acesso e detecção de anomalias. No PG-FDIA Grid, o referencial orienta a organização dos ativos e controles, sem afirmar que o mapeamento simplificado da equipe seja uma transcrição literal do artigo.

**Palavras-chave:** smart grid; arquitetura em camadas; integridade; FDIA; SCADA; contramedidas.

## 1. Introdução

Smart grids integram infraestrutura elétrica, medidores, sistemas de supervisão, aplicações e redes de comunicação. Essa arquitetura distribuída e heterogênea cria benefícios operacionais, mas também amplia a superfície de ataque. Uma análise de segurança precisa considerar tanto os componentes tecnológicos quanto os atributos de segurança que podem ser comprometidos.

## 2. Objetivo e método da referência

O artigo de Szczepaniuk e Szczepaniuk (2025) apresenta uma revisão da literatura e síntese de requisitos, ameaças e salvaguardas para smart grids. Os autores informam utilizar bases como MDPI, Scopus e IEEE, além de literatura e atos normativos. O resultado é um framework conceitual que relaciona camadas arquiteturais, requisitos e contramedidas.

## 3. Arquitetura em camadas apresentada no artigo

O modelo descrito pelos autores contempla:

| Camada | Função descrita | Exemplos de componentes/assuntos |
|---|---|---|
| **Negócio (Business)** | Gestão, lógica de negócio, políticas regulatórias/econômicas e princípios de troca de dados entre participantes | Governança, políticas, mercado e stakeholders |
| **Aplicação (Application)** | Software e serviços para gestão, monitoramento e otimização da rede | SCADA/EMS, distribuição, qualidade de energia, demanda e gestão de falhas |
| **Comunicação (Communication)** | Transporte e coordenação de dados entre sistemas, aplicações e dispositivos | WAN/PAN e protocolos como TCP/IP, DNP3 e IEC 61850 |
| **Potência (Power)** | Infraestrutura que controla o fluxo de energia e o entrega aos consumidores | Controle de potência e sistema elétrico físico; inclui plantas, linhas e medidores |

A camada de potência é descrita com dois níveis: controle de potência e sistema de potência. A decomposição operacional utilizada nos arquivos do PG-FDIA Grid é uma adaptação de trabalho desses elementos, não a taxonomia literal do artigo.

## 4. Atributos de segurança: CIA

O artigo organiza requisitos e contramedidas por três atributos:

- **Confidencialidade:** restringir o acesso a dados e informações sensíveis a pessoas e dispositivos autorizados.
- **Integridade:** impedir alterações ou corrupção não autorizadas. É o atributo diretamente relacionado ao FDIA, pois medições adulteradas podem comprometer a visão do estado da rede.
- **Disponibilidade:** manter dados e serviços acessíveis para as entidades autorizadas, conforme as necessidades operacionais.

A equipe prioriza integridade no estudo de FDIA, mas reconhece que um incidente pode afetar simultaneamente disponibilidade e confidencialidade.

## 5. Ameaças e contramedidas relevantes

Szczepaniuk e Szczepaniuk discutem ameaças como DoS/DDoS, ransomware, ataques de interceptação e adulteração de dados. Para integridade, o artigo destaca mecanismos como:

1. **Verificação de integridade:** HMAC e funções criptográficas para validar mensagens; a proteção e guarda das chaves é indispensável.
2. **Detecção de anomalias:** IDS/IPS para monitorar tráfego, detectar manipulação e gerar registros para auditoria.
3. **Autenticação:** certificados digitais e autenticação multifator, conforme compatibilidade e capacidade dos dispositivos.
4. **Gestão de acesso:** modelos de autorização e privilégios para limitar operações a usuários e dispositivos autorizados.
5. **Criptografia:** TLS/SSL e IPSec/VPN em contextos de AMI e comunicação SCADA, observando limitações dos equipamentos.

Os autores também discutem limitações, como capacidade computacional restrita em medidores, risco de comprometimento de chaves HMAC e custo/latência de soluções de blockchain. A escolha de controles precisa considerar as características da rede e não deve ser feita apenas por disponibilidade de tecnologia.

## 6. Aplicação ao PG-FDIA Grid

A equipe adapta o framework para relacionar ativos, ameaças e controles:

- **Campo e medição:** corresponde sobretudo ao sistema físico de potência e seus dispositivos; prioriza autenticidade de origem, proteção física, consistência e redundância de leituras.
- **Comunicação SCADA:** relaciona-se à camada de comunicação; prioriza proteção dos canais, autenticação de mensagens, gestão de chaves, segmentação e auditoria.
- **Aplicações e centro de controle:** relaciona-se às camadas de aplicação e negócio/controle; prioriza controle de acesso, proteção de configuração, análise de resíduos, detecção de anomalias e aprovação de decisões críticas.

Essa síntese em três blocos operacionais facilita a aplicação no projeto, mas não substitui as quatro camadas arquiteturais originais da referência.

## 7. Limitações e cautelas

- O framework proposto no artigo é conceitual e requer adaptação e validação empírica para contextos específicos.
- As tecnologias listadas não são recomendações automáticas para qualquer equipamento; capacidade de processamento, tempo real, interoperabilidade, custo e segurança operacional precisam ser considerados.
- A equipe não testou equipamentos reais, redes SCADA ou dispositivos de medição.
- As medidas e os fluxos do playbook são propostas para exercício acadêmico com dados sintéticos.

## 8. Conclusão

Szczepaniuk e Szczepaniuk (2025) fornecem base para organizar a cibersegurança de smart grids por arquitetura em camadas e atributos CIA. O PG-FDIA Grid utiliza essa abordagem para mapear ameaças e controles contra FDIA, articulando integridade das medições, segurança da comunicação, proteção das aplicações e resposta organizacional.

## Referência

SZCZEPANIUK, Edyta Karolina; SZCZEPANIUK, Hubert. Cybersecurity of Smart Grids: Requirements, Threats, and Countermeasures. *Energies*, v. 18, n. 18, art. 5017, 2025. DOI: https://doi.org/10.3390/en18185017.
