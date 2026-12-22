# PizzaSync — Software Engineering Portfolio

**Jansen Luiz Botana Nunes** · Sistema integrado de gestão de pedidos e operações para pizzarias / Integrated order and operations management system for pizzerias.

[Português](#pt-br) · [English](#en) · [Demonstração / Demo](#demonstração--demo) · [Estudos de caso / Case studies](docs/case-studies.md) · [Arquitetura / Architecture](docs/architecture.md) · [Evidências / Evidence](docs/testing-evidence.md) · [Vídeo / Video](docs/demo-video.md)

| Regressão geral / Full regression | Isolamento e restauração / Isolation and restore | Concorrência Pix / Pix concurrency |
| --- | --- | --- |
| **22/22** scripts | **92/92** verificações / checks | **5/5** execuções / runs |

Resultados registrados em 21/12/2026, em execuções distintas. / Results recorded on December 21, 2026, in separate runs.

## PT-BR

O PizzaSync é desenvolvido como projeto de produto comercial. Integra uma aplicação web, uma API REST e um aplicativo desktop nativo, contemplando diferentes etapas do processo operacional, desde a realização do pedido até seu acompanhamento e recebimento financeiro.

### Funcionalidades

- Cardápio digital organizado por categorias.
- Carrinho de compras e checkout, com cálculo de entrega no servidor.
- Acompanhamento do ciclo de vida dos pedidos.
- Gestão de recebimentos presenciais em dinheiro e confirmação manual de Pix.
- Cálculo de troco e histórico financeiro.
- Controle de acesso por perfil operacional.
- Ordenação interativa de categorias e produtos e configuração de entrega.
- Aplicativo desktop para consulta e atualização de pedidos.
- Histórico diário de pedidos do Atendimento.
- Isolamento de dados no modelo validado de instalação dedicada por empresa, com autorização por unidade nas operações aplicáveis.

### Stack tecnológica

| Camada | Tecnologia |
| --- | --- |
| Backend | PHP, PDO |
| Frontend | HTML, CSS, JavaScript, Bootstrap e SortableJS hospedados localmente |
| Banco de dados | MySQL 8.4, migrations versionadas |
| Integração | API REST, JSON |
| Desktop | C (C11), GTK4, libcurl e cJSON |
| Testes e automação | PHP CLI, Python `unittest`, Selenium e Bash |
| Infraestrutura | Linux; ambiente de teste HTTPS com Apache |
| Versionamento | Git e GitHub Projects |

## EN

PizzaSync is developed as a commercial product project. It integrates a web application, REST API and native desktop application across the operational workflow, from placing an order through tracking and recording payment.

### Functionality

- Digital menu organized by category.
- Shopping cart and checkout with server-side delivery calculations.
- Order lifecycle tracking.
- In-person cash receipts and manual Pix confirmation.
- Change calculation and financial history.
- Role-based operational access control.
- Interactive category and product ordering and delivery configuration.
- Desktop application for order consultation and status updates.
- Daily customer-service order history.
- Data isolation in the validated dedicated deployment model per business, with unit-based authorization where applicable.

### Technology stack

| Layer | Technology |
| --- | --- |
| Backend | PHP, PDO |
| Frontend | HTML, CSS, JavaScript, locally hosted Bootstrap and SortableJS |
| Database | MySQL 8.4, versioned migrations |
| Integration | REST API, JSON |
| Desktop | C (C11), GTK4, libcurl and cJSON |
| Testing and automation | PHP CLI, Python `unittest`, Selenium and Bash |
| Infrastructure | Linux; Apache HTTPS test environment |
| Version control | Git and GitHub Projects |

## Demonstração / Demo

Capturas reais da aplicação web e desktop, produzidas em 22/12/2026 em ambiente descartável e isolado, com dados fictícios de demonstração. / Actual web and desktop screenshots captured on December 22, 2026, in a disposable, isolated environment using synthetic demonstration data.

### Cardápio digital / Digital menu

![Cardápio digital organizado por categorias / Digital menu organized by category](screenshots/01-menu.png)

### Checkout e acompanhamento / Checkout and tracking

| Checkout | Acompanhamento / Tracking |
| --- | --- |
| ![Revisão do pedido e valor total / Order review and total amount](screenshots/02-checkout.png) | ![Ciclo de vida do pedido / Order lifecycle](screenshots/03-order-tracking.png) |

O checkout calcula o total e permite preencher o endereço manualmente. A consulta externa de CEP foi bloqueada no ambiente da demonstração. / Checkout calculates the total and supports manual address entry. External postal-code lookup was blocked in the demonstration environment.

### Gestão financeira / Payment operations

| Fila do Caixa / Cash-register queue | Recebimento confirmado / Confirmed cash receipt |
| --- | --- |
| ![Cobranças pendentes em dinheiro e Pix / Pending cash and Pix charges](screenshots/04-cash-register.png) | ![Recebimento confirmado e troco / Confirmed cash receipt and change](screenshots/05-cash-register-receipt.png) |

Na demonstração, o pedido em dinheiro totaliza R$ 32,50, com recebimento efetivo de R$ 42,50 e troco de R$ 10,00. / The demonstration cash order totals R$32.50, with R$42.50 actually received and R$10.00 in change.

### Aplicativo desktop nativo / Native desktop application

Aplicação desenvolvida em C com GTK4, integrada ao backend por API REST. / Application developed in C with GTK4, integrated with the backend through a REST API.

| Fila de pedidos / Order queue | Histórico diário / Daily order history |
| --- | --- |
| ![Consulta de pedidos no desktop / Desktop order queue](screenshots/06-desktop-queue.png) | ![Histórico diário do Atendimento / Daily customer-service order history](screenshots/07-desktop-daily-history.png) |

### Administração do catálogo / Catalog administration

![Ordenação administrativa de categorias e produtos / Administrative category and product ordering](screenshots/08-admin-catalog.png)

## Engenharia de software / Software engineering

O desenvolvimento contempla práticas de engenharia orientadas à segurança, qualidade e integridade dos dados. / Development incorporates engineering practices focused on security, quality and data integrity.

| Português | English |
| --- | --- |
| Test-Driven Development (TDD), RED → GREEN → revisão | Test-Driven Development (TDD), RED → GREEN → review |
| Testes de unidade, integração e regressão, com cenários negativos | Unit, integration and regression tests, including negative scenarios |
| Controle de concorrência, transações e rollback | Concurrency control, transactions and rollback |
| Idempotência de operações críticas e integridade financeira | Idempotency for critical operations and financial integrity |
| CSRF, autenticação, autorização e isolamento multiempresa | CSRF protection, authentication, authorization and multi-company isolation |
| Engenharia assistida por IA com supervisão humana | AI-assisted software engineering with human oversight |

O responsável humano define requisitos, regras de negócio, arquitetura, critérios de aceitação e prioridades. A IA auxilia na implementação incremental, elaboração de testes e organização de evidências. Revisão independente, homologação e autorização de versionamento permanecem humanas. / The project owner defines requirements, business rules, architecture, acceptance criteria and priorities. AI assists with incremental implementation, test scenarios and evidence organization. Independent review, functional acceptance and authorization to publish changes remain human responsibilities.

## Estudos de caso / Case studies

| Desafio técnico / Engineering challenge | Competência central / Core skill |
| --- | --- |
| [Idempotência de pagamentos / Payment idempotency](docs/case-studies.md#case-01) | Reenvios e prevenção de duplicidade / Retries and duplicate prevention |
| [Concorrência na confirmação de Pix / Concurrent Pix confirmation](docs/case-studies.md#case-02) | Consistência sob concorrência / Concurrency consistency |
| [Integridade transacional e rollback / Transactions and rollback](docs/case-studies.md#case-03) | Atomicidade financeira / Financial atomicity |
| [Isolamento multiempresa / Multi-company isolation](docs/case-studies.md#case-04) | Autorização e segregação de dados / Authorization and data separation |
| [Integração REST e desktop C/GTK4 / REST and C/GTK4 desktop](docs/case-studies.md#case-05) | Interoperabilidade / Interoperability |
| [Diagnóstico e resolução de defeitos / Defect diagnosis and resolution](docs/case-studies.md#case-06) | TDD e regressões / TDD and regression testing |

## Documentação técnica / Technical documentation

- [Arquitetura do sistema / System architecture](docs/architecture.md)
- [Processo de engenharia / Engineering process](#engenharia-de-software--software-engineering)
- [Estratégia de testes e evidências / Testing strategy and evidence](docs/testing-evidence.md)
- [Roteiro de capturas / Screenshot plan](screenshots/README.md)
- [Roteiro do vídeo demonstrativo / Demo video script](docs/demo-video.md)

## Sobre o repositório / About this repository

Este repositório apresenta a documentação e as demonstrações visuais do PizzaSync. O código-fonte do produto é mantido em repositório privado. As evidências correspondem a validações realizadas até 21/12/2026. As capturas foram produzidas em uma instalação isolada com dados fictícios. Projeto em desenvolvimento.

This repository presents PizzaSync documentation and visual demonstrations. Product source code is maintained in a private repository. Test evidence reflects validation recorded through December 21, 2026; screenshots were produced in an isolated installation using synthetic data. The product is under development.

## Autor / Author

**Jansen Luiz Botana Nunes**

Desenvolvimento de software, integração de sistemas, qualidade de software e automação. / Software development, systems integration, software quality and automation.

© 2026 Jansen Luiz Botana Nunes. Todos os direitos reservados / All rights reserved. [Aviso de direitos autorais / Copyright notice](COPYRIGHT.md).
