# Mapeamento de Ameaças e Controles de Integridade FDIA por Camada

**Responsável:** David Gabriel Lima Martins (2024001428)  
**Data:** 20/11/2026  
**Fundamentação de referência:** Szczepaniuk (2025); Liang et al. (2017)

**Autoria e responsabilidade:** o arquivo original foi criado por Enio Jr; a atividade EAP 3.1 foi atribuída a David. Vincular as alterações desta revisão ao commit/PR de David e à issue para evidenciar a contribuição sem confundi-la com a autoria original.

## 1. Arquitetura de Controles de Integridade

A partir de uma abordagem de segurança em camadas, a equipe propõe controles contra ataques de injeção de dados falsos (FDIA), priorizando o atributo de **integridade** em três camadas críticas da Smart Grid.

| Camada Arquitetural | Ativos e superfície de ataque | Ameaça FDIA | Controles preventivos | Controles detectivos | Controles responsivos |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1. Campo e Medição** | Medidores inteligentes, RTUs, PMUs e IEDs; acesso físico, sensores e interfaces locais | Adulteração física ou local de sensores antes da transmissão | Restringir e registrar acesso físico; usar autenticação de hardware quando disponível (por exemplo, TPM); verificar assinatura na origem e proteger a configuração dos dispositivos | Gerar alertas de violação física e falhas de integridade; comparar medições de fontes independentes, incluindo PMUs redundantes | Retirar a medição suspeita do conjunto usado para decisões, conforme procedimento autorizado; inspecionar o ativo e usar apenas fontes redundantes validadas; preservar os registros |
| **2. Comunicação SCADA** | Enlaces DNP3, IEC 61850 e concentradores; canais, gateways e credenciais | Interceptação *man-in-the-middle* e injeção de mensagens falsas em trânsito | Aplicar proteção criptográfica compatível com protocolos/equipamentos (por exemplo, TLS/IPsec), autenticação de mensagens (HMAC) e segmentação de redes operacionais | Monitorar falhas de autenticação, integridade e sequência/tempo das mensagens; correlacionar eventos nos enlaces e concentradores | Conter o canal ou credencial suspeita mediante autorização operacional; usar canal alternativo validado quando disponível e preservar logs para investigação |
| **3. Centro de Controle (EMS)** | Estimador de Estado (SE), SCADA Master e IHM; contas privilegiadas, interfaces e configurações | Manipulação coordenada de medidas para contornar a detecção baseada em resíduos ($r = z - H\hat{x}$) | Aplicar controle de acesso por privilégio mínimo; proteger alterações de software e configuração; exigir aprovação para ações críticas | Validar medições com histórico de carga e fontes independentes; sinalizar telemetria incoerente e revisar resíduos do estimador; exigir confirmação humana para despachos críticos | Submeter decisões dependentes da telemetria suspeita à revisão do operador e seguir o procedimento de contingência aprovado; investigar a origem, restaurar configuração íntegra e registrar as decisões |

As respostas são propostas para o estudo acadêmico. Em uma rede real, isolamento de ativos/canais ou suspensão de decisões automatizadas depende de autorização operacional e dos procedimentos de segurança aplicáveis.

## 2. Decisão Técnica Registrada

- **Decisão proposta:** Concentrar controles criptográficos de maior custo (como PMUs autenticadas e túneis IPsec dedicados) nos nós classificados como **Criticidade Alta** na matriz de priorização, mantendo controles proporcionais e validação estatística nos demais.
- **Justificativa:** Priorizar recursos sob restrição orçamentária. O efeito dessa seleção sobre a observabilidade global do estimador de estado **deve ser verificado tecnicamente**, e não pode ser garantido apenas pela priorização. Liang et al. (2017) é uma referência sobre FDIA, não comprovação automática desta escolha específica.

> **Nota de rastreabilidade acadêmica:** confirmar os títulos, dados bibliográficos e trechos exatos das obras antes de atribuir a elas a taxonomia ou a eficácia dos controles propostos.
