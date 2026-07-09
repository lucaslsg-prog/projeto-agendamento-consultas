# Análise dos Riscos do Projeto

## Projeto

Aplicativo Mobile para Agendamento de Consultas Médicas

## Objetivo da Análise

Avaliar os riscos identificados no projeto, compreendendo seus possíveis impactos e os fatores que podem contribuir para sua ocorrência, fornecendo subsídios para ações de mitigação e tomada de decisão.

---

# R01 - Instabilidade da API do Sistema de Prontuário

## Análise

A integração com o sistema de prontuário é considerada uma funcionalidade crítica para o projeto. Qualquer instabilidade na API externa pode comprometer o desenvolvimento, os testes e a operação do aplicativo.

## Impactos Potenciais

- Interrupção de funcionalidades dependentes da integração.
- Atraso na conclusão das atividades de desenvolvimento.
- Dificuldade na validação dos fluxos de negócio.
- Possibilidade de inconsistência de dados entre sistemas.
- Aumento do esforço para correção de problemas.

## Fatores Condicionantes

- Dependência de um fornecedor externo.
- Mudanças frequentes na API.
- Falta de controle da equipe sobre o ambiente externo.
- Ausência de acordos de nível de serviço (SLA) claros.
- Baixa disponibilidade do ambiente de integração.

---

# R02 - Falta de Documentação Atualizada da API Externa

## Análise

A ausência de documentação confiável dificulta o entendimento dos contratos de integração e aumenta a probabilidade de erros técnicos durante a implementação.

## Impactos Potenciais

- Retrabalho da equipe de desenvolvimento.
- Aumento do tempo de implementação.
- Falhas na comunicação entre sistemas.
- Erros de interpretação dos serviços disponíveis.

## Fatores Condicionantes

- Atualizações não documentadas pelo fornecedor.
- Comunicação ineficiente entre as equipes.
- Ausência de versionamento da documentação.
- Dependência de conhecimento informal.

---

# R03 - Alterações Frequentes nos Requisitos de Agendamento

## Análise

Mudanças frequentes nos requisitos podem impactar diretamente o escopo do projeto e comprometer o planejamento realizado inicialmente.

## Impactos Potenciais

- Aumento do esforço de desenvolvimento.
- Necessidade de replanejamento das atividades.
- Retrabalho em funcionalidades já concluídas.
- Crescimento não controlado do escopo (scope creep).

## Fatores Condicionantes

- Falta de detalhamento inicial dos requisitos.
- Mudanças constantes nas necessidades do negócio.
- Participação tardia dos stakeholders.
- Ausência de processo formal para controle de mudanças.

---

# R04 - Sobrecarga da Equipe de Desenvolvimento

## Análise

A equipe possui tamanho reduzido em relação à criticidade e complexidade do projeto. O acúmulo de demandas pode comprometer a produtividade e a qualidade das entregas.

## Impactos Potenciais

- Redução da velocidade de desenvolvimento.
- Maior incidência de defeitos.
- Desmotivação da equipe.
- Risco de atrasos nas entregas.

## Fatores Condicionantes

- Mudanças frequentes de escopo.
- Muitas atividades simultâneas.
- Dependências externas bloqueando tarefas.
- Distribuição inadequada da carga de trabalho.

---

# R05 - Atraso na Entrega das Funcionalidades

## Análise

A combinação de problemas técnicos, mudanças de escopo e limitação de recursos aumenta significativamente a possibilidade de atrasos no cronograma.

## Impactos Potenciais

- Descumprimento dos marcos do projeto.
- Insatisfação dos stakeholders.
- Necessidade de extensão dos prazos.
- Impacto sobre o planejamento das próximas fases.

## Fatores Condicionantes

- Problemas na integração externa.
- Retrabalho causado por alterações de requisitos.
- Capacidade limitada da equipe.
- Estimativas iniciais imprecisas.

---

# R06 - Falhas na Integração com o Sistema de Prontuário

## Análise

Mesmo que a API esteja disponível, erros de implementação ou incompatibilidades podem gerar falhas na troca de informações entre os sistemas.

## Impactos Potenciais

- Informações inconsistentes para usuários e médicos.
- Falhas em consultas ou atualizações de dados.
- Necessidade de correções emergenciais.
- Redução da confiança no sistema.

## Fatores Condicionantes

- Complexidade da integração.
- Ausência de testes automatizados suficientes.
- Falta de padronização nos contratos da API.
- Ambiente de testes insuficiente.

---

# R07 - Capacidade Limitada da Equipe para Absorver Novas Demandas

## Análise

A equipe atual pode não possuir recursos suficientes para acomodar novas solicitações sem comprometer os compromissos já assumidos.

## Impactos Potenciais

- Acúmulo de backlog.
- Priorização inadequada.
- Redução da qualidade técnica.
- Aumento da dívida técnica.

## Fatores Condicionantes

- Número reduzido de profissionais.
- Crescimento do escopo do projeto.
- Ausência de recursos adicionais.
- Dependência de especialistas específicos.

---

# R08 - Retrabalho Devido a Mudanças Tardias

## Análise

Mudanças solicitadas após a implementação das funcionalidades exigem ajustes que podem invalidar parte do trabalho anteriormente realizado.

## Impactos Potenciais

- Perda de produtividade.
- Aumento dos custos do projeto.
- Necessidade de novos ciclos de testes.
- Impacto no cronograma.

## Fatores Condicionantes

- Aprovação tardia de requisitos.
- Falta de alinhamento inicial.
- Mudanças de regras de negócio.
- Comunicação insuficiente entre stakeholders e equipe.

---

# R09 - Cobertura Insuficiente de Testes

## Análise

A existência de apenas um tester pode limitar a capacidade de validação das funcionalidades desenvolvidas e das integrações críticas.

## Impactos Potenciais

- Defeitos não detectados.
- Problemas em produção.
- Redução da qualidade percebida pelos usuários.
- Maior esforço de manutenção corretiva.

## Fatores Condicionantes

- Grande volume de funcionalidades para testar.
- Prazo reduzido para execução dos testes.
- Dependência de testes manuais.
- Mudanças frequentes nos requisitos.

---

# R10 - Dependência de Fornecedor Externo

## Análise

O sucesso do projeto depende diretamente da disponibilidade, suporte e estabilidade do fornecedor responsável pelo sistema de prontuário.

## Impactos Potenciais

- Bloqueio de atividades críticas.
- Atrasos em desenvolvimento e homologação.
- Dificuldade na resolução de incidentes.
- Risco para a entrega final do projeto.

## Fatores Condicionantes

- Dependência tecnológica do fornecedor.
- Tempo elevado de resposta para suporte.
- Falta de governança compartilhada.
- Ausência de alternativas técnicas viáveis.

---

# Conclusão da Análise

A avaliação dos riscos demonstra que os maiores fatores de exposição do projeto estão relacionados à integração com o sistema de prontuário e à gestão das mudanças de requisitos. Esses riscos possuem elevado potencial de impacto sobre prazo, qualidade e escopo, exigindo acompanhamento contínuo por parte do gerente de projetos.

Os riscos considerados mais críticos são:

1. R01 – Instabilidade da API do sistema de prontuário.
2. R02 – Falta de documentação atualizada da API.
3. R03 – Alterações frequentes nos requisitos.
4. R05 – Atraso nas entregas do projeto.
5. R10 – Dependência de fornecedor externo.

Esses riscos devem receber prioridade máxima no monitoramento e no planejamento das estratégias de resposta.