# PG-FDIA Grid GP

Projeto acadêmico de gestão, arquitetura e análise de cibersegurança para ataques de injeção de dados falsos (FDIA) em smart grids.

## Objetivo

Estudar ameaças à integridade de medições, organizar controles por camada, priorizar medidores críticos em um modelo IEEE 14-Bus e elaborar resposta padronizada a um cenário simulado.

## Entregáveis

Consulte o [índice completo de documentação](./docs/README.md).

| Documento | Conteúdo |
|---|---|
| [TAP](./docs/TAP.md) | Objetivo, escopo, entregas e critérios de sucesso |
| [RACI](./docs/RACI.md) | Responsabilidades da equipe |
| [Matriz de Rastreabilidade](./docs/Matriz-de-Rastreabilidade.md) | Critérios, issues e evidências |
| [Artigo 1 — FDIA](./docs/07-artigo-1-fdia.md) | Síntese crítica de Liang et al. (2017) |
| [Artigo 2 — Gestão](./docs/08-artigo-2-gestao.md) | Síntese crítica de Al Khasabah et al. (2025) |
| [Artigo 3 — Arquitetura](./docs/09-artigo-3-arquitetura.md) | Síntese crítica de Szczepaniuk e Szczepaniuk (2025) |
| [Controles por camada](./docs/01-controles-por-camada.md) | Ameaças, superfícies e controles |
| [Matriz IEEE 14-Bus](./docs/02-matriz-priorizacao-ieee14.md) | Priorização e orçamento normalizado |
| [Playbook FDIA](./docs/03-playbook-resposta-fdia.md) | Triagem, escalonamento, comunicação e recuperação |
| [Riscos e decisões](./docs/05-registro-acompanhamento-riscos.md) | R1–R7 |
| [Missão 4](./docs/06-missao-4-crise-inesperada.md) | Impacto, alternativas, decisão e exercício de mesa |

## Missão 4 — resumo executivo

**Decisão preliminar:** adaptar a estratégia após redução simulada de 30% do orçamento. O modelo normalizado demonstra 100 unidades de custo no cenário-base e 70 no cenário adaptado. A proteção avançada é concentrada nas barras 4, 5, 2 e 9, mantendo controles essenciais nas demais barras.

A Barra 9 é uma premissa didática da equipe para o alerta, não um detalhe informado no enunciado. Dados do exercício são sintéticos; o alerta é tratado como anomalia em análise, não como FDIA confirmada.

## Limites

Trata-se de simulação acadêmica e documentação. Não realizar testes, comandos, varreduras, desconexões ou alterações em dispositivos, SCADA, EMS ou qualquer infraestrutura elétrica real. Custos normalizados não representam cotações; o modelo IEEE 14-Bus e as notas de prioridade exigem validação antes de serem tratados como resultados de engenharia.

## Estado da documentação

Documentos e issues estão versionados no GitHub. Atribuições e contribuições individuais devem ser comprovadas por comentários, commits, revisões ou pull requests; a presença de um nome na matriz RACI não substitui evidência de execução.
