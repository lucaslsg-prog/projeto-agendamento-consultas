# Identificação dos Riscos

## R01 - Instabilidade da API do Sistema de Prontuário

### Descrição do Risco

O projeto depende da integração com um sistema externo de prontuário eletrônico para consultar e registrar informações médicas. Durante o desenvolvimento, foram observadas instabilidades e mudanças no comportamento da API fornecida pelo sistema terceiro.

### Contexto em que Pode Ocorrer

Este risco pode ocorrer durante o desenvolvimento, testes de integração ou homologação, especialmente quando a equipe precisar consumir serviços da API que estejam indisponíveis, apresentem lentidão ou retornem respostas diferentes das esperadas.

---

## R02 - Falta de Documentação Atualizada da API Externa

### Descrição do Risco

A documentação fornecida pelo fornecedor do sistema de prontuário pode estar incompleta, desatualizada ou não refletir as mudanças recentes implementadas na API.

### Contexto em que Pode Ocorrer

Esse risco pode surgir quando os desenvolvedores precisarem implementar ou corrigir integrações e encontrarem divergências entre a documentação disponível e o comportamento real da API.

---

## R03 - Alterações Frequentes nos Requisitos de Agendamento

### Descrição do Risco

Os stakeholders solicitaram novas validações e regras de negócio relacionadas ao fluxo de agendamento de consultas após parte do desenvolvimento já ter sido realizada.

### Contexto em que Pode Ocorrer

Esse risco pode ocorrer durante o refinamento dos requisitos, revisões de sprint ou reuniões com stakeholders, gerando necessidade de alterações em funcionalidades já implementadas.

---

## R04 - Sobrecarga da Equipe de Desenvolvimento

### Descrição do Risco

A equipe do projeto é composta por apenas quatro desenvolvedores e um tester. O aumento das demandas e mudanças de requisitos pode gerar uma carga de trabalho superior à capacidade disponível.

### Contexto em que Pode Ocorrer

O risco pode ocorrer durante períodos de maior concentração de entregas, correções de defeitos, implementação de mudanças ou resolução de problemas relacionados à integração externa.

---

## R05 - Atraso nas Entregas do Projeto

### Descrição do Risco

O cronograma inicialmente definido pode não ser suficiente para acomodar as mudanças de requisitos, as dificuldades de integração e os ajustes técnicos necessários.

### Contexto em que Pode Ocorrer

Pode ocorrer ao longo das sprints de desenvolvimento, principalmente quando atividades críticas forem impactadas por bloqueios externos ou retrabalho decorrente de mudanças de escopo.

---

## R06 - Falhas na Integração com o Sistema de Prontuário

### Descrição do Risco

A comunicação entre o aplicativo e o sistema de prontuário pode apresentar falhas que comprometam a troca de dados entre os sistemas.

### Contexto em que Pode Ocorrer

Esse risco pode acontecer durante testes integrados, homologação ou em ambiente produtivo, quando dados médicos precisarem ser consultados ou atualizados por meio da integração.

---

## R07 - Capacidade Limitada da Equipe para Absorver Novas Demandas

### Descrição do Risco

Além das funcionalidades planejadas, a equipe pode precisar atender mudanças solicitadas pelos stakeholders e corrigir problemas não previstos inicialmente.

### Contexto em que Pode Ocorrer

Pode ocorrer quando novas solicitações forem aprovadas sem revisão adequada de prazo, recursos ou prioridades do projeto.

---

## R08 - Retrabalho Devido a Mudanças Tardias

### Descrição do Risco

Funcionalidades já desenvolvidas podem precisar ser modificadas para atender novas regras de negócio ou mudanças de processo.

### Contexto em que Pode Ocorrer

Esse risco tende a ocorrer nas fases intermediárias ou finais do projeto, quando alterações são solicitadas após a implementação das funcionalidades.

---

## R09 - Cobertura Insuficiente de Testes

### Descrição do Risco

A existência de apenas um profissional de testes pode dificultar a validação completa de todas as funcionalidades e integrações do sistema.

### Contexto em que Pode Ocorrer

Pode ocorrer durante a fase de testes, principalmente quando diversas funcionalidades forem entregues simultaneamente ou quando a integração externa exigir múltiplos cenários de validação.

---

## R10 - Dependência de Fornecedor Externo

### Descrição do Risco

Parte do sucesso do projeto depende da disponibilidade, suporte e estabilidade do fornecedor responsável pelo sistema de prontuário.

### Contexto em que Pode Ocorrer

Esse risco pode ocorrer sempre que a equipe necessitar de esclarecimentos técnicos, correções de problemas ou atualização da documentação da API para continuar o desenvolvimento.