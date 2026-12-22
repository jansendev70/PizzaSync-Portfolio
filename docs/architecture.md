# Arquitetura em alto nível / High-level architecture

[Voltar ao README / Back to README](../README.md)

```mermaid
flowchart LR
    Customer[Cliente / Customer] --> Web[Web storefront]
    Operator[Operador / Staff] --> Admin[Web administration and cash register]
    Operator --> Desktop[C / GTK4 desktop client]
    Web --> MVC[PHP MVC backend]
    Admin --> MVC
    Desktop --> API[REST API]
    MVC --> Domain[Models and services]
    API --> Domain
    Domain --> Data[(Dedicated MySQL database)]
```

*Diagrama conceitual de componentes, sem rotas internas, topologia de implantação ou estrutura de dados. / Conceptual component diagram, without internal endpoints, deployment topology, or database structure.*

## Português

- **Apresentação:** interfaces web para compra, administração e Caixa; desktop voltado à operação da equipe.
- **Controladores:** tratam requisições, validação de entrada e respostas, mantendo as regras de negócio em componentes apropriados.
- **Models e serviços:** encapsulam acesso a dados, cálculo monetário e operações com requisitos transacionais. As dependências são fornecidas por factories nos pontos de composição.
- **Persistência:** migrations numeradas e verificadas por checksum permitem preparar e atualizar bancos operacionais. A validação inclui recuperação com backup restaurado em ambiente descartável.
- **Isolamento:** a instalação validada utiliza banco e credenciais dedicados por empresa. O acesso às operações também considera permissões e escopo de unidade aplicáveis.
- **Cliente desktop:** comunicação HTTP/JSON com a API, evitando acesso direto do cliente desktop ao banco.

### Decisões de engenharia demonstradas

| Decisão | Finalidade |
| --- | --- |
| MVC e injeção de dependências | Preservar responsabilidades, facilitar testes e manter a conexão consistente durante operações transacionais. |
| Valores monetários exatos | Preservar totais, troco previsto e realizado e consistência do histórico de pagamento. |
| Idempotência e concorrência | Evitar duplicidade quando uma operação é reenviada ou processada simultaneamente. |
| Migrations incrementais | Preservar rastreabilidade e evolução controlada da persistência. |
| Dependências frontend locais | Permitir entrega consistente dos recursos estáticos da aplicação. |

## English

- **Presentation:** web interfaces for ordering, administration, and cash register operations; a desktop client for daily staff workflows.
- **Controllers:** handle requests, input validation, and responses while keeping business rules in the appropriate components.
- **Models and services:** encapsulate data access, monetary calculations, and transactional operations. Factories supply dependencies at composition points.
- **Persistence:** numbered, checksum-verified migrations support database provisioning and incremental updates. Validation includes a backup and restore exercise in an isolated environment.
- **Isolation:** the validated deployment uses a dedicated database and credentials per business. Operational access also considers permissions and applicable unit scope.
- **Desktop client:** communicates with the API over HTTP/JSON, keeping database access on the server side.

### Demonstrated engineering decisions

| Decision | Purpose |
| --- | --- |
| MVC and dependency injection | Maintain clear responsibilities, support testing, and preserve connection consistency during transactions. |
| Exact monetary values | Preserve totals, expected and actual change, and payment-history consistency. |
| Idempotency and concurrency | Prevent duplicate outcomes on retries and simultaneous operations. |
| Incremental migrations | Provide traceable, controlled persistence evolution. |
| Local frontend dependencies | Support consistent delivery of static application assets. |

The diagram is scoped to the documented and validated deployment model. This portfolio does not disclose source code, SQL schemas, credentials, or internal configuration.
