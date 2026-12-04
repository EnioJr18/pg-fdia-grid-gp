# Playbook Operacional de Resposta a Incidentes FDIA (Versão Preliminar)

**Responsáveis pelo documento:** Lucas Gabriel da Silva Souza (2024015209) e Entony Richard da Silva Santos (2024002087)  
**Coordenação do registro de crise:** Enio Eduardo Leão da Silva Junior (2024002837)  
**Data da revisão:** 04/12/2026  
**Fundamentação de referência:** Szczepaniuk (2025); Al Khasabah et al. (2025); NIST SP 800-82 Rev. 3; NIST SP 800-61 Rev. 3

## 1. Fluxo de Resposta e Contenção em 4 Fases

| Fase | Gatilho / Indicador | Ações Operacionais Propostas | Papel Responsável | SLA Máximo (meta simulada) |
| :--- | :--- | :--- | :--- | :---: |
| **1. Triagem e Detecção** | Divergência entre estimação de estado e carga histórica; falha de autenticação/HMAC | Sinalizar alerta no EMS e avaliar, conforme protocolo autorizado, a suspensão de comandos automáticos de redespacho (AGC) | Operador de Sala de Controle (EMS) | 5 min |
| **2. Contenção** | Confirmação de telemetria anômala em RTU/PMU | Isolar logicamente o canal suspeito mediante autorização operacional, utilizar medições redundantes verificadas e restringir escrita remota | Engenheiro de Segurança OT / SCADA | 15 min |
| **3. Erradicação** | Origem comprometida identificada (enlace, credencial ou firmware) | Revogar ou rotacionar credenciais afetadas conforme procedimento, providenciar failover seguro e validar integridade de firmware | Equipe de Resposta a Incidentes (CSIRT) | 60 min |
| **4. Recuperação e Lições** | Canal validado e medições consistentes | Reintegrar gradualmente ativos após validação técnica, atualizar riscos e elaborar relatório pós-incidente | Gestor de Operação e Riscos | 24 horas |

## 2. Critérios de Segurança e Escalonamento

As ações são **propostas para estudo acadêmico**; em uma rede elétrica real, suspensão de AGC, isolamento de SCADA, rotação de chaves e retorno de RTUs exigem aprovação dos operadores responsáveis e procedimentos formais de segurança operacional. Não executar automaticamente mudanças que possam comprometer estabilidade, disponibilidade ou segurança física.

Os SLAs são **metas de exercício**, não valores medidos ou estabelecidos pelos artigos. Devem ser revisados após simulações e aprovação da equipe.

## 3. Evidências e Próximos Passos

- Registrar horário do alerta, medidas observadas, decisões autorizadas e responsáveis.
- Preservar logs e trilha de auditoria do incidente.
- Validar a versão preliminar com os responsáveis antes do fechamento da EAP 3.3.

## 4. Procedimento específico — Missão 4 (alerta simulado na Barra 9)

### 4.1 Escopo da simulação

O exercício considera orçamento de proteção reduzido em 30% e um alerta de inconsistência em medidor da área priorizada. Para o cenário didático, a equipe considera a **Barra 9** como ponto afetado. A existência do alerta **não confirma FDIA**. As atividades abaixo serão executadas somente sobre dados sintéticos, planilhas e modelo acadêmico isolado, sem conexão com equipamentos, SCADA ou rede elétrica real.

### 4.2 Fluxo padronizado do alerta

| Etapa | Ação no exercício | Responsável primário | Registro obrigatório |
|---|---|---|---|
| **1. Receber e registrar** | Anotar ID do alerta, horário simulado, medidor/Barra 9, valor observado, fonte e turno que recebeu | Operador simulado; coordenação de Enio | Registro cronológico do evento |
| **2. Classificar inicialmente** | Marcar como **anomalia em análise**, não como FDIA confirmada; definir severidade preliminar e abrir o registro do incidente | Enio — coordenação | Estado inicial e justificativa |
| **3. Fazer verificação cruzada** | Comparar a medição com fontes independentes/sintéticas, estimativa de estado, histórico e sequência temporal; verificar também hipótese de erro de sensor, comunicação, sincronismo ou manutenção | Entony — análise técnica | Tabela de evidências e hipóteses |
| **4. Recomendar contenção** | No cenário de mesa, simular restrição do uso do dado suspeito para decisões dependentes, usando apenas valores alternativos previamente validados; não executar comandos reais nem alterar ativos | Enio, com parecer de Entony | Alternativa escolhida e autorização simulada |
| **5. Escalonar e comunicar** | Encaminhar a ocorrência ao responsável de segurança/OT e ao gestor do exercício; informar status conhecido, incertezas, impacto e próxima atualização | Lucas — procedimento e comunicação, com Enio como aprovador | Mensagem, destinatários e horário |
| **6. Recuperar e encerrar** | No exercício, reintegrar o dado apenas após critérios simulados de consistência e revisão; documentar causa provável, lacunas e ações futuras | Entony e Enio | Relatório pós-exercício e atualização de riscos |

### 4.3 Critérios de escalonamento

O alerta permanece como **suspeita** enquanto não houver evidência corroborada. Para avançar a classificação, a equipe deve procurar mais de um indicador independente, por exemplo:

- divergência persistente entre a medição e fontes de referência independentes;
- resíduo/anomalia no estimador de estado, interpretado com o contexto do modelo;
- falha de autenticação ou integridade da mensagem;
- inconsistência temporal ou alteração não explicada de configuração.

Uma falha isolada ou um único alerta não basta, por si só, para atribuir a causa a um invasor. Erros de medidor, comunicação, sincronismo e qualidade de dados também devem ser avaliados.

### 4.4 Papéis e responsabilidades na equipe

| Integrante | Papel na Missão 4 | Evidência a registrar |
|---|---|---|
| **Enio** | Coordenar o exercício, convocar a revisão, registrar a decisão e aprovar a comunicação simulada | Ata/decisão, issue e atualização de planejamento |
| **David** | Atualizar o registro de riscos, acompanhar impacto de custo/prazo e evidências | Registro de riscos e histórico da issue |
| **Entony** | Revisar pontuação/priorização, analisar a consistência simulada e propor controles | Matriz IEEE 14-Bus e tabela de evidências |
| **Lucas** | Revisar o procedimento de resposta, escalonamento e passagem de informação | Esta seção do playbook e comentário/PR de contribuição; atribuição formal no GitHub fica pendente enquanto persistir o erro de convite |

### 4.5 Comunicação simulada inicial

> **Assunto: Alerta de inconsistência em medidor crítico — em análise**
>
> Foi registrado um alerta simulado de inconsistência associado ao medidor da Barra 9 no exercício PG-FDIA Grid. A ocorrência está em triagem e ainda não há confirmação de ataque FDIA. A equipe está comparando os dados com fontes independentes e verificando hipóteses técnicas alternativas. Até a próxima atualização, as decisões do exercício considerarão apenas dados de referência validados. Uma nova comunicação será emitida após a análise técnica.

### 4.6 Resultado esperado e critério de aceite

- O evento é classificado sem antecipar a causa.
- O responsável pela triagem, análise, decisão e comunicação está identificado.
- As alternativas e a justificativa ficam registradas.
- O impacto da redução orçamentária aparece na matriz e no planejamento.
- O procedimento produz trilha de auditoria com horário, evidências e decisão.
- A simulação não envolve qualquer ação em sistemas elétricos reais.

## 5. Referências complementares

- NATIONAL INSTITUTE OF STANDARDS AND TECHNOLOGY (NIST). **Guide to Operational Technology (OT) Security**. NIST SP 800-82 Rev. 3. Gaithersburg, 2023. Disponível em: https://doi.org/10.6028/NIST.SP.800-82r3.
- NATIONAL INSTITUTE OF STANDARDS AND TECHNOLOGY (NIST). **Incident Response Recommendations and Considerations for Cybersecurity Risk Management: A CSF 2.0 Community Profile**. NIST SP 800-61 Rev. 3. Gaithersburg, 2025. Disponível em: https://doi.org/10.6028/NIST.SP.800-61r3.

As publicações do NIST apoiam o planejamento de resposta, análise, contenção, recuperação, comunicação e gestão de riscos em OT. Sua aplicação no presente trabalho é adaptada ao exercício acadêmico, não constituindo procedimento autorizado para operação real.
