# Estudos de caso técnicos / Technical case studies

[README](../README.md) · [Arquitetura / Architecture](architecture.md) · [Evidências / Evidence](testing-evidence.md)

Seis entregas com validação registrada até 21/12/2026. Os relatos descrevem desafios de produto, decisões em alto nível e resultados verificáveis, com base em registros existentes. / Six deliveries backed by validation recorded through December 21, 2026. The accounts describe product challenges, high-level decisions and verifiable outcomes from existing records.

[01. Idempotência / Idempotency](#case-01) · [02. Concorrência / Concurrency](#case-02) · [03. Rollback](#case-03) · [04. Isolamento / Isolation](#case-04) · [05. REST e desktop / REST and desktop](#case-05) · [06. Diagnóstico / Debugging](#case-06)

## Case 01

### Idempotência de pagamentos / Payment idempotency

| Dimensão / Aspect | Português | English |
| --- | --- | --- |
| Contexto / Context | O checkout registra o pedido e a cobrança; o Caixa posteriormente confirma o recebimento. | Checkout records the order and charge; the cash register later confirms receipt. |
| Problema / Problem | Cliques repetidos, perda de resposta e reenvios podem representar a mesma compra ou confirmação de recebimento. | Repeated clicks, lost responses and retries may represent the same purchase or receipt confirmation. |
| Decisão / Decision | Preservar a identidade da tentativa e recuperar a confirmação ou recibo equivalente já registrado; validar alterações incompatíveis de conteúdo. | Preserve purchase-attempt identity and recover the equivalent recorded confirmation or receipt; validate incompatible content changes. |
| Validação / Validation | Testes HTTP com clique duplo, duas abas, resposta perdida, reenvio de checkout e repetição da confirmação Pix. Conferência de pedidos, pagamentos, carrinho e histórico. | HTTP tests for double clicks, two tabs, lost response, checkout retries and repeated Pix confirmation. Check orders, payments, cart and history. |
| Resultado comprovado / Evidence | Reenvios equivalentes retornaram a confirmação original e os cenários de duplicidade preservaram um único pedido e pagamento. Confirmações Pix equivalentes recuperaram o histórico original sem nova baixa. A regressão do checkout registrou **31 métodos aprovados** em 21/12. | Equivalent retries returned the original confirmation and duplicate-prevention scenarios preserved one order and payment. Equivalent Pix confirmations recovered the original history without another settlement. The checkout regression recorded **31 passing test methods** on Dec 21. |
| Competências / Skills | Idempotência, contratos HTTP, modelagem de estado, testes de regressão. | Idempotency, HTTP contracts, state modeling, regression testing. |

## Case 02

### Concorrência na confirmação de Pix / Concurrent manual Pix confirmation

| Dimensão / Aspect | Português | English |
| --- | --- | --- |
| Contexto / Context | Operadores do Caixa conferem recebimentos Pix presenciais e registram manualmente a confirmação. | Cash-register operators verify in-person Pix receipts and record manual confirmation. |
| Problema / Problem | Dois operadores podem confirmar a mesma cobrança quase simultaneamente, com risco de duplicar o resultado financeiro. | Two operators may confirm the same charge nearly simultaneously, creating a risk of duplicate financial outcomes. |
| Decisão / Decision | Garantir uma única baixa por cobrança, preservar o operador efetivo e tornar recuperável o resultado já concluído. | Guarantee one settlement per charge, preserve the actual operator and make the completed outcome recoverable. |
| Validação / Validation | Requisições realmente sobrepostas por sessões e conexões independentes; comparação dos estados, histórico e recibos. | Genuinely overlapping requests from independent sessions and connections; compare states, history and receipts. |
| Resultado comprovado / Evidence | **5/5 execuções independentes aprovadas** em 21/12. Em cada rodada, uma baixa e um evento financeiro foram persistidos, com identificação do operador vencedor preservada nos reenvios. | **5/5 independent runs passed** on Dec 21. Each run persisted one settlement and one financial event, preserving the winning operator on retries. |
| Competências / Skills | Concorrência, atomicidade, auditoria financeira, testes determinísticos de invariantes. | Concurrency, atomicity, financial audit trails, invariant-focused testing. |

O escopo validado é a confirmação manual. / The validated scope is manual confirmation.

## Case 03

### Integridade transacional e rollback / Transactional integrity and rollback

| Dimensão / Aspect | Português | English |
| --- | --- | --- |
| Contexto / Context | Checkout e Caixa registram informações relacionadas ao pedido, ao valor e ao histórico financeiro. | Checkout and cash register persist related order, amount, and financial history information. |
| Problema / Problem | Uma falha parcial de persistência pode deixar a operação financeira incompleta e comprometer uma nova tentativa. | A partial persistence failure can leave the financial operation incomplete and compromise a retry. |
| Decisão / Decision | Delimitar operações atômicas, compartilhar a conexão transacional e determinar valores a partir de dados validados do servidor. | Define atomic operations, share the transactional connection, and derive amounts from server-validated data. |
| Validação / Validation | Indução controlada de falha em ambiente descartável, comparação do estado antes/depois e retentativa após a falha. | Controlled failure injection in a disposable environment, before/after state comparison, and retry after failure. |
| Resultado comprovado / Evidence | Cenários de checkout e Pix confirmaram rollback integral das gravações de negócio afetadas. Na retentativa do Pix, foi persistido um único evento; no checkout, o carrinho foi preservado. Evidências da regressão de 31 métodos e dos contratos HTTP de Pix, em 21/12. | Checkout and Pix scenarios demonstrated full rollback of the affected business writes. The Pix retry persisted one event; checkout preserved the cart. Evidence from the 31-method regression and Pix HTTP contracts on Dec 21. |
| Competências / Skills | Transações, precisão monetária, resiliência a falhas, integridade de dados. | Transactions, monetary precision, failure resilience, data integrity. |

## Case 04

### Isolamento multiempresa / Multi-company isolation

| Dimensão / Aspect | Português | English |
| --- | --- | --- |
| Contexto / Context | A operação exige segregação dos dados entre empresas e controle das unidades às quais o operador pode acessar. | Operations require data separation between businesses and control over which units staff can access. |
| Problema / Problem | Identificadores locais podem coincidir entre empresas; autorização e persistência devem respeitar o contexto operacional. | Local identifiers can coincide across businesses; authorization and persistence must respect the operational context. |
| Decisão / Decision | Utilizar o modelo de instalação dedicada por empresa, autorização contextual e conexão consistente nas operações. | Use a dedicated deployment per business, contextual authorization and consistent database connection within operations. |
| Validação / Validation | Duas empresas fictícias, identificadores coincidentes, testes de acessos permitidos e recusados, comparação de registros, instalação HTTPS e recuperação por backup em ambiente isolado. | Two synthetic businesses, coincident identifiers, allowed and denied access tests, record comparison, HTTPS installation and backup recovery in isolation. |
| Resultado comprovado / Evidence | **92/92 verificações aprovadas** no ensaio dedicado de 21/12, incluindo separação de dados, restauração e integridade referencial. | **92/92 checks passed** in the Dec 21 dedicated-deployment exercise, including data separation, restoration and referential integrity. |
| Competências / Skills | Isolamento de dados, autorização, defesa em profundidade, migrações e recuperação. | Data isolation, authorization, defense in depth, migrations and recovery. |

A evidência se restringe ao modelo dedicado validado. / Evidence is scoped to the validated dedicated deployment model.

## Case 05

### Integração REST com desktop C/GTK4 / REST integration with a C/GTK4 desktop client

| Dimensão / Aspect | Português | English |
| --- | --- | --- |
| Contexto / Context | A equipe utiliza uma aplicação desktop para acompanhar e operar os pedidos originados pela web. | Staff use a desktop application to track and operate orders placed through the web. |
| Problema / Problem | A fila operacional precisa permanecer funcional enquanto o Atendimento consulta pedidos do dia e suas situações, respeitando permissões e data local. | The operational queue must remain functional while customer service views daily orders and their states, respecting permissions and local date. |
| Decisão / Decision | Separar apresentação desktop e backend por contrato REST/JSON; evoluir a consulta diária preservando a fila e o fluxo de transições. | Separate desktop presentation and backend through a REST/JSON contract; evolve daily history while preserving queue and transition flows. |
| Validação / Validation | Contratos HTTP de autenticação, escopo, estados e histórico diário, compilação GTK4 e homologação do fluxo pelo responsável humano. | HTTP contracts for authentication, scope, states and daily history, GTK4 compilation and human functional acceptance. |
| Resultado comprovado / Evidence | Homologação desktop aprovada em **16/12**, preservando a fila e refletindo transições no histórico diário. A regressão da API registrou **46 verificações aprovadas** em 21/12. | Desktop acceptance was approved on **Dec 16**, preserving the queue and reflecting transitions in daily history. The API regression recorded **46 passing checks** on Dec 21. |
| Competências / Skills | C, GTK4, REST, JSON, interoperabilidade, evolução de contratos. | C, GTK4, REST, JSON, interoperability, contract evolution. |

## Case 06

### Diagnóstico e resolução de defeitos / Defect diagnosis and resolution

| Dimensão / Aspect | Português | English |
| --- | --- | --- |
| Contexto / Context | O checkout permite que o cliente revise o pedido quando precisa ajustar informações ou confirmar uma alteração de preço. | Checkout lets customers review their order when adjusting information or confirming a price change. |
| Problema / Problem | Um campo de referência do endereço precisava manter seu conteúdo quando o formulário era reapresentado. | An address-reference field needed to retain its content when the form was displayed again. |
| Decisão / Decision | Reproduzir o comportamento, localizar a responsabilidade da View e realizar uma correção pequena de apresentação, preservando o contrato do checkout. | Reproduce the behavior, locate the View responsibility and apply a small presentation correction while preserving the checkout contract. |
| Validação / Validation | Testes RED/GREEN e verificação em navegador dos fluxos de revisão e conflito de preço, conferindo valores e estado de negócio. | RED/GREEN tests and browser verification of review and price-conflict flows, checking values and business state. |
| Resultado comprovado / Evidence | O texto informado permaneceu disponível nos dois fluxos. O pacote de saneamento correspondente apresentou **6/6 métodos GREEN** e **1/1 teste de navegador aprovado**, abrangendo os dois fluxos, em 21/12. A revisão independente e o aceite foram realizados pelo responsável. | Entered text was retained in both flows. The corresponding remediation package recorded **6/6 passing GREEN methods** and **1/1 passing browser test** covering both flows, on Dec 21. Independent review and acceptance were completed by the project owner. |
| Competências / Skills | Investigação por evidência, diagnóstico MVC, regressão comportamental, correções incrementais. | Evidence-driven investigation, MVC debugging, behavioral regression testing, incremental fixes. |

---

As contagens citadas identificam execuções reais e podem se sobrepor. Consulte o [inventário de resultados](testing-evidence.md) para o contexto das medições. / Counts identify actual runs and may overlap. See the [results inventory](testing-evidence.md) for measurement context.
