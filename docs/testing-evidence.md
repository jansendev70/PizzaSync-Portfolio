# Evidências de validação / Validation evidence

[Voltar ao README / Back to README](../README.md) · [Estudos de caso / Case studies](case-studies.md)

Os resultados abaixo foram selecionados de registros internos existentes até **21/12/2026**. São resumos desidentificados de execuções reais, com dados de teste. Logs brutos permanecem no projeto original.

Results below are selected from existing internal records through **December 21, 2026**. They are de-identified summaries of actual test runs using test data. Raw logs remain with the original project.

## Resultados / Results

| Validação / Verification | Resultado registrado / Recorded result |
| --- | --- |
| Regressão geral executada pelo responsável / Full regression run by the project owner | 22 scripts; 22 aprovados / passed; 0 falhas / failed; 0 ignorados / skipped; saída / exit code 0; 222350 ms de execução / execution time. |
| Isolamento e restauração em instalação dedicada / Dedicated deployment isolation and restore | 92/92 verificações / checks passed. |
| Integridade do checkout / Checkout integrity HTTP regression | 31 métodos / test methods passed. |
| Segurança da API de pedidos / Order API security checks | 46 verificações / checks passed. |
| Concorrência na confirmação manual de Pix / Manual Pix confirmation concurrency | 5/5 execuções independentes / independent runs passed. |
| Homologação Selenium do Caixa / Cash register Selenium acceptance | Sucesso informado e aprovado pelo responsável / Successful result reported and accepted by the project owner. |
| Homologação do histórico diário no desktop / Desktop daily history acceptance | Aprovada pelo responsável em 16/12/2026 / Accepted by the project owner on Dec 16, 2026. |
| Saneamento de formulários e auditoria / Form and audit remediation | 6/6 métodos GREEN e 1/1 teste de navegador, abrangendo revisão e conflito de preço, aprovados em 21/12/2026 / 6/6 GREEN methods and 1/1 browser test covering review and price conflict, passed on Dec 21, 2026. |

As verificações pertencem a execuções diferentes e podem se sobrepor. O tempo da regressão é tempo registrado de execução dos testes. / These checks belong to different runs and may overlap. Regression time is recorded test execution time.

## O que foi exercitado / What was exercised

| Área / Area | Evidência resumida / Evidence summary |
| --- | --- |
| TDD | Contratos positivos e negativos, demonstração RED antes da implementação, GREEN e regressões após a mudança. / Positive and negative contracts, demonstrated RED before implementation, GREEN and regression after the change. |
| Segurança / Security | Requisições sem autorização, sessão e token inválidos, permissões, isolamento em instalação dedicada, proteção CSRF e acesso restrito a dados de pedidos. / Unauthorized requests, invalid sessions and tokens, permissions, dedicated-deployment isolation, CSRF protection, and scoped order access. |
| Concorrência / Concurrency | Reenvios e operações concorrentes usando conexões independentes; verificação de um único resultado financeiro persistido. / Retries and concurrent operations using independent connections; verification of a single persisted financial outcome. |
| Integridade financeira / Financial integrity | Cálculos exatos, preservação de valores informados pelo cliente, recebimento real, troco e histórico. / Exact calculations, preservation of customer-provided amounts, actual receipt, change, and history. |
| Atomicidade / Atomicity | Falhas de persistência exercitadas em ambiente isolado; comparação de estado antes e depois e confirmação de rollback. / Persistence failures exercised in isolation; before-and-after state comparison and rollback verification. |
| Persistência / Persistence | Aplicação de migrations, isolamento de schemas de teste, recuperação por backup e verificação de integridade referencial. / Migration execution, test database isolation, backup recovery, and referential-integrity verification. |

## Escopo da evidência / Verification scope

- Os registros comprovam os cenários exercitados em ambientes de teste. A homologação funcional e os resultados da regressão geral foram submetidos ao responsável humano. / Records substantiate the scenarios exercised in test environments; functional acceptance and full-regression results were reviewed by the project owner.
- A evidência de Pix abrange confirmação manual e os contratos HTTP correspondentes. / Pix evidence covers manual confirmation and the corresponding HTTP contracts.
- As medições estão associadas à versão testada na data indicada. Não constituem benchmark de produção, certificação de segurança ou cobertura exaustiva. / Measurements apply to the version tested on the recorded date. They are not a production benchmark, security certification, or an exhaustive coverage claim.
- Nenhum novo teste foi executado para este portfólio. Artefatos brutos, dados identificáveis, configurações, detalhes de defeitos e identificadores operacionais foram omitidos. / No test was rerun to create this portfolio. Raw artifacts, identifiable data, configurations, defect details, and operational identifiers have been omitted.
