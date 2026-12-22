# Roteiro de vídeo demonstrativo / Demo video script

[README](../README.md) · [Capturas / Screenshots](../screenshots/README.md) · [Evidências / Evidence](testing-evidence.md)

**Duração planejada / Planned duration: 1 min 55 s.** Vídeo futuro com interfaces reais, dados fictícios autorizados e evidências já registradas. / Future video using actual interfaces, authorized synthetic data and existing evidence.

Escolha uma das narrações, em português ou inglês. Os tempos valem para uma única versão de idioma. / Choose either the Portuguese or English narration. Timings apply to one language version.

| Tempo / Time | Cena real / On screen | Narração PT-BR | English narration |
| --- | --- | --- | --- |
| 00:00–00:08 | Título e cardápio / Title and menu | “PizzaSync integra a compra online à operação de uma pizzaria.” | “PizzaSync connects online ordering with pizzeria operations.” |
| 00:08–00:25 | Cardápio, carrinho, revisão / Menu, cart, review | “O cliente escolhe produtos e revisa o pedido. O servidor valida os valores e preserva a consistência da compra.” | “Customers select products and review their order. The server validates amounts and preserves purchase consistency.” |
| 00:25–00:37 | Acompanhamento / Order tracking | “O cliente acompanha a situação do seu pedido.” | “Customers can track the progress of their own orders.” |
| 00:37–00:56 | Caixa: fila e recibo fictício / Cash register: queue and sample receipt | “O Caixa registra o recebimento efetivo, o troco e o histórico. A confirmação manual de Pix também possui contratos HTTP validados.” | “The cash register records actual receipts, change and payment history. Manual Pix confirmation is also covered by validated HTTP contracts.” |
| 00:56–01:17 | Fila e histórico desktop / Desktop queue and history | “A aplicação C com GTK4 consome a API REST e permite à equipe operar a fila e consultar o histórico diário.” | “The C and GTK4 application consumes the REST API so staff can manage the queue and view daily order history.” |
| 01:17–01:35 | Diagrama do portfólio / Portfolio architecture diagram | “A arquitetura MVC, a injeção de dependências e as transações sustentam o fluxo. O isolamento foi validado em instalação dedicada.” | “MVC, dependency injection and transactions support the workflow. Isolation was validated in a dedicated deployment.” |
| 01:35–01:48 | Tabela de evidências existente / Existing evidence table | “A regressão humana registrou 22 de 22 scripts aprovados; o ensaio dedicado, 92 de 92 verificações; e o cenário concorrente de Pix, cinco de cinco execuções.” | “The owner-run regression passed 22 of 22 scripts; the dedicated exercise passed 92 of 92 checks; and the repeated Pix concurrency scenario passed five of five runs.” |
| 01:48–01:55 | Nome, portfólio, encerramento / Name, portfolio, closing | “Engenharia assistida por IA, com requisitos, revisão e aceite humanos.” | “AI-assisted software engineering, with human-defined requirements, review and acceptance.” |

## Orientações de produção / Production notes

- As cenas devem utilizar capturas reais revisadas, sem dados de clientes reais, segredos ou caminhos internos. / Scenes should use reviewed real captures, without real customer data, secrets or internal paths.
- Use edição simples, cortes entre interfaces, zoom pontual e legendas acessíveis. Não mostre senhas, configurações, código fonte ou logs brutos. / Use simple edits, cuts between interfaces, selective zoom and accessible captions. Do not show passwords, configurations, source code or raw logs.
- Mostre somente uma operação demonstrativa autorizada em ambiente fictício; Pix deve ser descrito como confirmação manual. Os números apresentados são os dos registros existentes de 21/12/2026, sem nova execução de testes. / Show only authorized demo operations in a synthetic environment; describe Pix as manual confirmation. Numbers come from the existing Dec 21, 2026 records, with no new test run.
- Faça uma revisão humana das imagens, áudio, legendas e duração final antes de publicar. / Have the project owner review images, audio, captions and final duration before publication.
