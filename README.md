# PizzaSync | Software Engineering Portfolio

**Jansen Nunes — projeto de gestão comercial para pizzarias / software engineering case study for pizzeria operations.**

[Português](#pt-br) · [English](#en) · [Arquitetura / Architecture](docs/architecture.md) · [Evidências / Evidence](docs/testing-evidence.md) · [Galeria / Gallery](screenshots/README.md)

## PT-BR

### O projeto

O PizzaSync integra a experiência de compra do cliente a fluxos operacionais da pizzaria, com uma aplicação web e um cliente desktop para a equipe. O estudo de caso demonstra desenvolvimento de software com foco em consistência de dados, segurança, manutenção e qualidade verificável.

Este portfólio documenta o trabalho realizado até a validação registrada em **21/12/2026**. A aplicação e seus artefatos proprietários são mantidos separadamente.

### Funcionalidades implementadas

| Área | Funcionalidades verificadas |
| --- | --- |
| Compra online | Cardápio por categoria, carrinho, endereço, revisão e finalização do pedido. |
| Entrega e acompanhamento | Configuração de frete fixo ou gratuito, cálculo no servidor e acompanhamento de status do próprio pedido. |
| Administração web | Acesso administrativo, ordenação de categorias e produtos, configuração de entrega. |
| Caixa | Recebimento presencial em dinheiro, troco efetivo, histórico financeiro e confirmação manual de Pix. |
| Operação desktop | Cliente C/GTK4 com autenticação, fila de pedidos, transições de estado autorizadas e histórico diário do Atendimento. |

A confirmação de Pix é manual e foi validada por testes HTTP. A homologação funcional em dinheiro foi realizada pelo responsável humano. A validação de isolamento refere-se ao modelo de instalação com banco dedicado por empresa.

### Arquitetura e tecnologias

O backend segue MVC com Models, Controllers, Views e serviços de uso específico. Factories e injeção de dependências conectam os componentes e preservam o compartilhamento da conexão quando há uma transação. O cliente desktop consome a API REST.

| Camada | Tecnologia |
| --- | --- |
| Backend | PHP, PDO, API REST, JSON |
| Persistência | MySQL 8.4 e migrations versionadas |
| Frontend web | HTML, CSS, JavaScript, Bootstrap e SortableJS hospedados localmente |
| Cliente desktop | C (C11), GTK4, libcurl e cJSON |
| Testes | PHP CLI, Python `unittest`, Selenium, MySQL descartável |
| Ferramentas | Git, GitHub Projects, Bash, GCC, Make; ambiente de teste HTTPS com Apache |

[Diagrama e decisões de arquitetura](docs/architecture.md).

### Qualidade demonstrada com evidências

| Verificação registrada | Resultado |
| --- | ---: |
| Regressão geral, executada pelo responsável em 21/12/2026 | **22/22 scripts aprovados** |
| Ensaio dedicado de isolamento e restauração | 92/92 verificações aprovadas |
| Testes HTTP de integridade do checkout | 31 métodos aprovados |
| Repetições do cenário concorrente de Pix | 5/5 execuções aprovadas |

Os testes abrangem validação no servidor, autenticação e permissões, proteção CSRF, prevenção de duplicidade em reenvios, precisão monetária, concorrência com conexões independentes e rollback após falha de persistência. A homologação funcional confirmou a baixa em dinheiro, o troco e a preservação da previsão informada pelo cliente.

[Resultados, contexto das execuções e limites de verificação](docs/testing-evidence.md).

### Engenharia de software assistida por IA

O desenvolvimento utiliza uma abordagem de **AI-Assisted Software Engineering com supervisão humana**.

- O responsável humano define requisitos, regras de negócio, arquitetura, critérios de aceitação e prioridades.
- A IA auxilia na implementação incremental, nos cenários TDD, na organização das evidências e na análise técnica delimitada.
- O ciclo RED → GREEN → revisão exige falha funcional demonstrada, mudança proporcional e verificação com dados fictícios em ambientes isolados.
- Testes negativos e de regressão preservam expectativas aprovadas. Revisão independente, homologação e autorização de versionamento permanecem sob responsabilidade humana.
- Git e GitHub Projects dão rastreabilidade às entregas; esforço realizado é separado de estimativas e atualizado mediante validação humana.

### Demonstração visual e avaliação

A [estrutura da galeria](screenshots/README.md) está preparada para receber capturas revisadas do cardápio, checkout, acompanhamento, Caixa e cliente desktop. Os resultados apresentados acima provêm de registros existentes; nenhuma captura foi simulada nem testes reexecutados para produzir este portfólio.

## EN

### The project

PizzaSync connects the customer ordering experience with pizzeria operations through a web application and a desktop client for staff. This case study demonstrates software engineering with a focus on data consistency, security, maintainability, and verifiable quality.

The portfolio documents work backed by validation recorded through **December 21, 2026**. The application and its proprietary artifacts are maintained separately.

### Implemented functionality

| Area | Verified functionality |
| --- | --- |
| Online ordering | Category-based menu, shopping cart, address entry, order review and checkout. |
| Delivery and tracking | Fixed or free delivery configuration, server-side calculations, and customer access to their own order progress. |
| Web administration | Administrative sign-in, category and product ordering, delivery configuration. |
| Cash register | In-person cash payments, actual change, payment history, and manual Pix confirmation. |
| Desktop operations | C/GTK4 client with authentication, order queue, authorized status transitions, and daily customer-service order history. |

Pix confirmation is manual and was covered by HTTP tests. The project owner completed functional cash-payment acceptance testing. Isolation evidence applies to the dedicated database deployment model for each business.

### Architecture and technology

The backend follows MVC with Models, Controllers, Views, and purpose-specific services. Factories and dependency injection wire components together and preserve shared database connections for transactional work. The desktop client communicates through the REST API.

| Layer | Technology |
| --- | --- |
| Backend | PHP, PDO, REST API, JSON |
| Persistence | MySQL 8.4 and versioned migrations |
| Web frontend | HTML, CSS, JavaScript, locally hosted Bootstrap and SortableJS |
| Desktop client | C (C11), GTK4, libcurl, and cJSON |
| Testing | PHP CLI, Python `unittest`, Selenium, disposable MySQL databases |
| Tooling | Git, GitHub Projects, Bash, GCC, Make; Apache HTTPS test environment |

[Architecture diagram and engineering decisions](docs/architecture.md).

### Evidence-backed quality

| Recorded verification | Result |
| --- | ---: |
| Full regression, run by the project owner on Dec 21, 2026 | **22/22 scripts passed** |
| Dedicated isolation and restore exercise | 92/92 checks passed |
| Checkout integrity HTTP tests | 31 test methods passed |
| Repeated concurrent Pix confirmation scenario | 5/5 runs passed |

The tests cover server-side validation, authentication and permissions, CSRF protection, duplicate prevention on retries, monetary precision, concurrency using independent connections, and rollback after persistence failures. Functional acceptance testing confirmed cash settlement, change, and preservation of the customer's originally stated amount.

[Results, execution context, and verification boundaries](docs/testing-evidence.md).

### AI-assisted software engineering

Development follows an **AI-assisted software engineering approach with human oversight**.

- The project owner defines requirements, business rules, architecture, acceptance criteria, and priorities.
- AI supports incremental implementation, TDD scenarios, evidence organization, and scoped technical analysis.
- The RED → GREEN → review cycle requires demonstrated functional failure, a proportionate change, and verification with synthetic data in isolated environments.
- Negative and regression tests preserve approved expectations. Independent review, functional acceptance, and authorization to publish changes remain human responsibilities.
- Git and GitHub Projects support traceability; actual effort is distinguished from estimates and recorded after human validation.

### Visual material and recruiter review

The [gallery structure](screenshots/README.md) is ready for reviewed screenshots of the menu, checkout, order tracking, cash register, and desktop client. Results above are drawn from existing records; the suite was not rerun and no screenshots were simulated for this portfolio.

---

© 2026 Jansen Nunes. Todos os direitos reservados / All rights reserved. See [copyright notice](COPYRIGHT.md).
