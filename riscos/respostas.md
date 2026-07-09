# Planejamento das Respostas aos Riscos

## Projeto

Aplicativo Mobile para Agendamento de Consultas Médicas

## Objetivo

Definir estratégias de resposta para os riscos identificados no projeto, estabelecendo ações preventivas e corretivas que permitam reduzir impactos negativos sobre prazo, escopo, qualidade e recursos.

---

# R01 - Instabilidade da API do Sistema de Prontuário

## Estratégia de Resposta

**Mitigar**

## Justificativa

A integração com o sistema de prontuário é um requisito crítico do projeto e não pode ser eliminada. Como a equipe não possui controle sobre a infraestrutura externa, a melhor abordagem é reduzir os impactos causados por eventuais instabilidades.

## Ações Associadas

- Criar serviços mockados para permitir o desenvolvimento independente da API externa.
- Implementar logs e monitoramento para identificar falhas rapidamente.
- Desenvolver mecanismos de tratamento de erros e retentativas.
- Realizar testes frequentes de integração.
- Estabelecer canal direto de comunicação com o fornecedor.

---

# R02 - Falta de Documentação Atualizada da API Externa

## Estratégia de Resposta

**Mitigar**

## Justificativa

A equipe não tem controle sobre a documentação fornecida pelo fornecedor. Portanto, é necessário reduzir a dependência desse recurso por meio de validações técnicas e documentação complementar.

## Ações Associadas

- Solicitar documentação atualizada formalmente ao fornecedor.
- Realizar reuniões técnicas de alinhamento.
- Documentar internamente os endpoints utilizados.
- Criar exemplos de consumo da API.
- Manter uma base de conhecimento compartilhada pela equipe.

---

# R03 - Alterações Frequentes nos Requisitos de Agendamento

## Estratégia de Resposta

**Mitigar e Controlar**

## Justificativa

As mudanças de requisitos são comuns em projetos de software, porém precisam ser controladas para evitar crescimento excessivo do escopo e retrabalho.

## Ações Associadas

- Formalizar solicitações por meio de Change Requests.
- Avaliar impacto de cada mudança antes da aprovação.
- Realizar sessões periódicas de refinamento com stakeholders.
- Atualizar backlog e cronograma sempre que alterações forem aprovadas.
- Priorizar requisitos com maior valor de negócio.

---

# R04 - Sobrecarga da Equipe de Desenvolvimento

## Estratégia de Resposta

**Mitigar**

## Justificativa

O tamanho reduzido da equipe aumenta o risco de sobrecarga. A melhor abordagem é otimizar o uso dos recursos disponíveis e reduzir atividades de baixo valor.

## Ações Associadas

- Revisar e repriorizar backlog.
- Redistribuir atividades entre os membros da equipe.
- Reduzir trabalho paralelo excessivo.
- Promover reuniões de acompanhamento da capacidade da equipe.
- Avaliar a necessidade de horas adicionais ou reforço temporário.

---

# R05 - Atraso na Entrega das Funcionalidades

## Estratégia de Resposta

**Mitigar**

## Justificativa

Embora não seja possível eliminar completamente o risco, é possível reduzir sua probabilidade por meio do acompanhamento contínuo do cronograma e da priorização adequada das atividades.

## Ações Associadas

- Revisar estimativas de esforço.
- Realizar acompanhamento semanal das entregas.
- Priorizar funcionalidades críticas.
- Antecipar identificação de impedimentos.
- Ajustar cronograma quando necessário.

---

# R06 - Falhas na Integração com o Sistema de Prontuário

## Estratégia de Resposta

**Mitigar**

## Justificativa

A integração representa um dos componentes mais críticos do projeto e falhas podem comprometer funcionalidades essenciais para o usuário final.

## Ações Associadas

- Implementar testes automatizados de integração.
- Utilizar validação de contratos de API.
- Criar ambientes controlados para testes integrados.
- Monitorar respostas e performance dos serviços.
- Revisar periodicamente as implementações de integração.

---

# R07 - Capacidade Limitada da Equipe para Absorver Novas Demandas

## Estratégia de Resposta

**Mitigar**

## Justificativa

Como a equipe possui recursos limitados, é necessário controlar o volume de trabalho para evitar impactos no desempenho e na qualidade das entregas.

## Ações Associadas

- Limitar quantidade de atividades simultâneas.
- Revisar capacidade da equipe a cada sprint.
- Ajustar prioridades de acordo com recursos disponíveis.
- Negociar prazos quando necessário.
- Evitar aprovação de demandas sem análise de capacidade.

---

# R08 - Retrabalho Devido a Mudanças Tardias

## Estratégia de Resposta

**Mitigar e Controlar**

## Justificativa

O retrabalho geralmente está associado a falhas de alinhamento ou mudanças tardias. Melhorar a gestão dos requisitos reduz significativamente esse risco.

## Ações Associadas

- Promover validação antecipada dos requisitos.
- Realizar demonstrações frequentes das funcionalidades.
- Formalizar aprovações dos stakeholders.
- Realizar refinamentos contínuos.
- Utilizar protótipos para validação prévia.

---

# R09 - Cobertura Insuficiente de Testes

## Estratégia de Resposta

**Mitigar**

## Justificativa

A presença de apenas um tester exige que a equipe adote práticas que aumentem a eficiência da validação e reduzam a dependência exclusiva de testes manuais.

## Ações Associadas

- Priorizar testes com base em risco.
- Automatizar cenários críticos.
- Executar testes exploratórios focados.
- Envolver desenvolvedores em validações técnicas.
- Criar critérios claros de aceite para cada funcionalidade.

---

# R10 - Dependência de Fornecedor Externo

## Estratégia de Resposta

**Mitigar e Aceitar Parcialmente**

## Justificativa

A dependência do fornecedor não pode ser eliminada, pois a integração é obrigatória para o sucesso do projeto. Dessa forma, parte do risco deve ser aceita enquanto ações são implementadas para reduzir sua influência.

## Ações Associadas

- Estabelecer comunicação formal com o fornecedor.
- Definir responsáveis pelo acompanhamento da integração.
- Planejar atividades alternativas quando houver indisponibilidade.
- Utilizar ambientes mockados para continuidade do desenvolvimento.
- Documentar todas as dependências externas.

---

# Resumo das Estratégias

| Risco | Estratégia |
|---------|------------|
| R01 | Mitigar |
| R02 | Mitigar |
| R03 | Mitigar e Controlar |
| R04 | Mitigar |
| R05 | Mitigar |
| R06 | Mitigar |
| R07 | Mitigar |
| R08 | Mitigar e Controlar |
| R09 | Mitigar |
| R10 | Mitigar e Aceitar Parcialmente |

---

# Conclusão

As estratégias definidas buscam minimizar os impactos dos riscos mais relevantes do projeto, com foco especial na integração com o sistema de prontuário, nas mudanças de requisitos e na capacidade limitada da equipe. A adoção das ações propostas contribuirá para aumentar a previsibilidade do projeto, reduzir atrasos e melhorar a qualidade das entregas.

Considerando o cenário apresentado, os riscos R01, R03, R05 e R10 devem receber monitoramento prioritário durante toda a execução do projeto, devido ao seu elevado potencial de impacto sobre os objetivos do projeto.