# Roteiro de capturas reais / Real screenshot plan

[README](../README.md) · [Estudos de caso / Case studies](../docs/case-studies.md) · [Vídeo / Video](../docs/demo-video.md)

As oito capturas reais foram produzidas em 22/12/2026, em uma instalação de demonstração autorizada e isolada, todas em 1440 × 900. As cópias candidatas na galeria aguardam aprovação humana antes de publicação. / The eight actual screenshots were captured on December 22, 2026, in an authorized isolated demonstration environment, all at 1440 × 900. Gallery candidates await human approval before publication.

## Origem das fotografias e marcas / Image and brand attribution

**Português:** As capturas mostram interfaces reais do Pitza5 em ambiente de demonstração. As fotografias ilustrativas dos produtos exibidas no cardápio foram geradas com ChatGPT (OpenAI), conforme informado pelo responsável pelo projeto. Os termos de utilização da OpenAI atribuem ao usuário os direitos da OpenAI sobre o conteúdo gerado, na medida permitida pela legislação aplicável, e admitem seu uso comercial sujeito aos termos e às políticas do serviço. Essa atribuição permanece sujeita aos direitos de terceiros e não garante exclusividade. [Termos de uso da OpenAI](https://openai.com/policies/row-terms-of-use/) · [Uso comercial de conteúdo gerado pelo ChatGPT](https://help.openai.com/en/articles/6783457-what-is-chatgpt).

A marca de refrigerante visível no cardápio é **Guaraná Antarctica**, identificada pela Ambev como integrante de seu portfólio de marcas próprias. Sua representação aparece apenas como elemento ilustrativo da interface de demonstração. Os direitos da marca permanecem com seu titular; não se reivindica licença específica, patrocínio, parceria ou endosso da Ambev. [Histórico institucional da Ambev](https://ri.ambev.com.br/visao-geral/historico/).

**English:** The screenshots depict actual Pitza5 interfaces in a demonstration environment. The illustrative product photographs displayed in the menu were generated using ChatGPT (OpenAI), as reported by the project owner. OpenAI’s terms assign its rights in generated content to the user to the extent permitted by applicable law and allow commercial use subject to the service terms and policies. This assignment remains subject to third-party rights and does not guarantee exclusivity. [OpenAI Terms of Use](https://openai.com/policies/row-terms-of-use/) · [Commercial use of ChatGPT output](https://help.openai.com/en/articles/6783457-what-is-chatgpt).

The soft drink brand visible in the menu is **Guaraná Antarctica**, identified by Ambev as one of its proprietary brands. Its depiction is an illustrative element of the demonstration interface. Brand rights remain with their holder; no specific license, sponsorship, partnership or endorsement by Ambev is claimed. [Ambev corporate history](https://ri.ambev.com.br/visao-geral/historico/).

## Sequência de captura / Capture sequence

| Arquivo / File | Interface | Roteiro e evidência visual / Capture actions and visual evidence |
| --- | --- | --- |
| `01-menu.png` | Web | Abra o cardápio com produtos fictícios e enquadre categorias e produtos. / Open the menu with synthetic products and frame categories and items. |
| `02-checkout.png` | Web | Enquadre a revisão do carrinho, valores calculados e opções exibidas; use endereço fictício ou oculte os campos pessoais. / Frame cart review, calculated amounts and displayed options; use a synthetic address or hide personal fields. |
| `03-order-tracking.png` | Web | Mostre o acompanhamento de um pedido fictício já autorizado, destacando o progresso e ocultando identificadores operacionais. / Show authorized tracking of a synthetic order, highlighting progress and masking operational identifiers. |
| `04-cash-register.png` | Web administrativo / Admin web | Mostre a fila do Caixa e o recebimento de um pedido fictício. / Show the cash-register queue and receipt for a synthetic order. |
| `05-cash-register-receipt.png` | Web administrativo / Admin web | Em uma operação de demonstração autorizada, mostre o histórico ou recibo com previsão, valor efetivo e troco da fixture. / In an authorized demonstration operation, show history or receipt with estimated amount, actual receipt and change from the fixture. |
| `06-desktop-queue.png` | Desktop C/GTK4 | Mostre a fila autenticada e os estados dos pedidos de demonstração. / Show the authenticated queue and demo order statuses. |
| `07-desktop-daily-history.png` | Desktop C/GTK4 | Mostre o histórico diário do Atendimento com pedidos fictícios e estados. / Show the daily customer-service order history with synthetic orders and statuses. |
| `08-admin-catalog.png` | Web administrativo / Admin web | Mostre a ordenação de categorias e produtos em dados de demonstração. / Show category and product ordering using demo data. |

## Preparação e revisão / Preparation and review

1. Use somente uma instalação de teste autorizada com dados fictícios, sem operações em clientes ou pagamentos reais. / Use only an authorized test installation with synthetic data, without real customer or payment operations.
2. Capture a janela necessária, preferencialmente em resolução 16:9 quando compatível com a interface. Preserve a legibilidade. / Capture the necessary window, preferably at a 16:9 resolution where suitable. Preserve legibility.
3. Ignore a barra de endereço e revise nomes, contatos, credenciais, identificadores, URLs internas, valores reais e metadados. Oculte-os quando presentes, sem alterar o comportamento demonstrado. / Exclude the address bar and review names, contacts, credentials, identifiers, internal URLs, real transaction values and metadata. Mask them when present, without altering the demonstrated behavior.
4. Use a própria interface do sistema. As legendas bilíngues devem descrever apenas o que estiver visível. / Use the actual system interface. Bilingual captions should describe only what is visible.
5. Preserve os originais em `drafts/` (ignorado pelo Git); revise as cópias candidatas da galeria e solicite autorização antes de versionar ou publicar. / Preserve originals in `drafts/` (Git ignored); review gallery candidates and obtain authorization before committing or publishing.

Não há necessidade de gerar imagens ilustrativas, reexecutar a suíte ou expor dados de produção. / There is no need to create mock images, rerun the suite or expose production data.

**Nota de apresentação / Presentation note:** O nome exibido no cabeçalho das capturas 01, 04 e 05 foi substituído pela identidade visual do portfólio (Pitza5); as demais regiões das capturas permanecem inalteradas. / The name displayed in the header of screenshots 01, 04 and 05 was replaced with the portfolio branding (Pitza5); all other regions remain unchanged.
