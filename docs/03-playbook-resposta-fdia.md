# Playbook Operacional de Resposta a Incidentes FDIA — Versão Final do Exercício Acadêmico

**Projeto:** PG-FDIA Grid GP  
**Coordenação do exercício:** Enio Eduardo Leão da Silva Junior (2024002837)  
**Responsáveis previstos no documento inicial:** Lucas Gabriel da Silva Souza (2024015209) e Entony Richard da Silva Santos (2024002087)  
**Revisão documental:** 04/12/2026  
**Referências complementares:** NIST SP 800-82 Rev. 3 (2023); NIST SP 800-61 Rev. 3 (2025)

> Este playbook é um procedimento acadêmico para estudo de mesa com dados sintéticos. Não autoriza operação, acesso, comando, isolamento, alteração ou teste em qualquer infraestrutura elétrica real.

## 1. Objetivo

Padronizar reconhecimento, triagem, escalonamento, comunicação, registro e encerramento de uma ocorrência suspeita de FDIA, distinguindo anomalia de ataque confirmado e mantendo rastreabilidade das decisões.

## 2. Fluxo de resposta em quatro fases

| Fase | Gatilho/indicador | Procedimento simulado | Papel operacional | Meta de exercício |
|---|---|---|---|---:|
| **1. Triagem e detecção** | Divergência entre medição e fontes de referência; falha de integridade/autenticação; resíduo anômalo | Registrar alerta, horário, ativo, fonte e turno; classificar como anomalia em análise; conferir qualidade e contexto dos dados | Operador do exercício / Enio como coordenador | 5 min |
| **2. Contenção** | Anomalia corroborada por fontes independentes ou suspeita consistente | No cenário de mesa, marcar o dado suspeito como não confiável para a análise, comparar fonte alternativa e simular a escalada para o responsável; nenhuma ação em ativo real | Enio, com parecer técnico de Entony | 15 min |
| **3. Investigação e erradicação** | Hipótese de causa sustentada por evidências adicionais | Comparar hipótese de FDIA com falha de sensor, comunicação, sincronismo, manutenção ou erro de processamento; registrar evidências e recomendar correção para o plano hipotético | Entony — análise técnica | 60 min |
| **4. Recuperação e lições** | Dados de referência consistentes e decisão documentada | No exercício, marcar a condição como resolvida apenas quando critérios de consistência forem atendidos; atualizar riscos, decisões, playbook e relatório pós-exercício | Enio e David, com contribuições previstas de Entony e Lucas | 24 h |

Os tempos são **metas didáticas**, não SLAs medidos ou prescritos pelo NIST ou pelos artigos acadêmicos.

## 3. Regras de classificação

- **Alerta:** sinal automático ou relato que merece análise.
- **Anomalia em análise:** divergência ainda sem causa confirmada.
- **Suspeita de FDIA:** mais de um indicador independente sugere manipulação intencional, ainda sujeita a investigação.
- **FDIA confirmada (no exercício):** somente quando as evidências sintéticas e as regras definidas pelo exercício sustentarem essa conclusão.
- **Falso positivo/causa alternativa:** falha de sensor, comunicação, sincronismo, configuração, manutenção ou dado de referência inadequado.

Um único alerta, isoladamente, não comprova ação maliciosa.

## 4. Protocolo da Missão 4 — Barra 9 (cenário simulado)

### 4.1 Premissa

A equipe escolheu a Barra 9 do modelo IEEE 14-Bus como alvo didático porque o enunciado descreve medidor importante insuficientemente protegido. A identificação da Barra 9 é uma premissa do grupo, não uma informação do professor. Todos os dados abaixo são sintéticos e servem exclusivamente para ensaiar o procedimento.

### 4.2 Sequência padronizada

1. **Receber e registrar:** anotar ID simulado, horário, barra, valor, origem e turno.
2. **Classificar:** iniciar como anomalia em análise; não declarar FDIA.
3. **Verificar:** comparar a leitura com fontes independentes sintéticas, histórico e estimativa do modelo; considerar falha de medidor, comunicação, sincronismo ou manutenção.
4. **Recomendar contenção:** no exercício, marcar o dado como não confiável para decisões analíticas e usar referência validada; registrar autorização simulada.
5. **Escalonar:** informar coordenação e responsável técnico, compartilhando fatos conhecidos, incertezas e próxima atualização.
6. **Recuperar e encerrar:** documentar resultado, hipótese mais provável, evidências que faltaram e ação de melhoria.

### 4.3 Papéis na equipe

| Integrante | Papel planejado | Evidência esperada |
|---|---|---|
| **Enio** | Coordenar o exercício, registrar decisões e aprovar comunicação | Issue #6, ata/registro e planejamento |
| **David** | Atualizar riscos, impactos, custo, prazo e evidências | Registro de riscos e issue #4/#6 |
| **Entony** | Revisar a matriz, o modelo e a análise técnica do alerta | Matriz IEEE 14-Bus e comentário/revisão |
| **Lucas** | Revisar o procedimento de resposta, escalonamento e passagem de informação | Revisão/PR/comentário; atribuição formal no GitHub pendente pelo convite |

A indicação de papel na matriz não substitui evidência de contribuição individual efetivamente registrada.

## 5. Comunicação inicial

**Assunto: Alerta simulado de inconsistência em medidor crítico — ocorrência em análise**

Foi registrado um alerta simulado de inconsistência associado ao medidor da Barra 9 no exercício PG-FDIA Grid. A ocorrência está em triagem e, neste momento, não há confirmação de ataque FDIA. A equipe está comparando os dados com fontes independentes e verificando hipóteses técnicas alternativas, incluindo falha de medição, comunicação e sincronismo. O plano de proteção também está sendo reavaliado em razão da redução simulada de 30% do orçamento. Uma nova atualização será emitida após a revisão técnica do cenário.

## 6. Checklist de registro do incidente

- [ ] ID do alerta e horário do exercício.
- [ ] Barra/medidor e fonte da leitura.
- [ ] Nome/papel de quem recebeu e de quem classificou.
- [ ] Evidências sintéticas e fontes comparadas.
- [ ] Hipóteses alternativas avaliadas.
- [ ] Decisão de contenção simulada e justificativa.
- [ ] Destinatários, mensagem e horário do escalonamento.
- [ ] Resultado, limitações e lições aprendidas.
- [ ] Atualização da matriz de riscos e da matriz de priorização.

## 7. Segurança e limites do exercício

A simulação deve ocorrer apenas com dados sintéticos, tabelas e modelo acadêmico sem conexão com infraestrutura real. Não executar comandos de controle, varreduras, alterações de configuração, desconexões, rotação de credenciais ou testes em RTU, PMU, medidor, SCADA ou EMS real. Em ambiente operacional, qualquer ação exige autoridade, análise de segurança e procedimento formal do operador responsável.

## 8. Referências complementares

NATIONAL INSTITUTE OF STANDARDS AND TECHNOLOGY. **Guide to Operational Technology (OT) Security**. NIST SP 800-82 Rev. 3. Gaithersburg, 2023. DOI: https://doi.org/10.6028/NIST.SP.800-82r3.

NELSON, Alexander; REKHI, Sanjay; SOUPPAYA, Murugiah; SCARFONE, Karen. **Incident Response Recommendations and Considerations for Cybersecurity Risk Management: A CSF 2.0 Community Profile**. NIST SP 800-61 Rev. 3. Gaithersburg, 2025. DOI: https://doi.org/10.6028/NIST.SP.800-61r3.


## Nota de autoria e validação

A consolidação desta versão do playbook foi realizada por **Enio** para a entrega documental. Lucas e Entony permanecem indicados nos papéis planejados do projeto, mas não se afirma que tenham revisado ou aprovado esta versão. A validação individual deve ser registrada por contribuição efetiva quando possível.
