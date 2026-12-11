# Quality Assurance — E-commerce SauceDemo

**Manual Testing | Functional Testing | Requirements Analysis | Risk-Based Testing | Test Management**

## Sobre o projeto

Projeto prático de Quality Assurance desenvolvido com o objetivo de aplicar competências e boas práticas de qualidade de software em um ciclo completo de testes funcionais manuais.

A aplicação utilizada foi o [SauceDemo — Swag Labs](https://www.saucedemo.com/), um e-commerce demonstrativo que permite explorar funcionalidades de autenticação, catálogo de produtos, carrinho de compras e checkout.

O projeto contempla desde o levantamento de requisitos candidatos e o planejamento dos testes até a execução, documentação de evidências, análise de riscos e elaboração do relatório final de qualidade.

## Objetivos

- Analisar requisitos funcionais e identificar possíveis riscos e inconsistências.
- Elaborar um plano de testes estruturado.
- Modelar e executar casos de teste funcionais manuais.
- Aplicar técnicas de Test Design.
- Garantir a rastreabilidade entre requisitos e casos de teste.
- Registrar resultados, evidências e observações técnicas.
- Estimar e acompanhar o esforço de execução.
- Elaborar uma recomendação simulada de liberação baseada nos resultados e riscos.

## Ferramentas utilizadas

| Ferramenta | Finalidade |
|---|---|
| SauceDemo | Aplicação submetida aos testes |
| Visual Studio Code | Documentação técnica em Markdown |
| Microsoft Excel | Gestão de casos de teste, indicadores e riscos |
| Google Chrome | Ambiente de execução |
| Chrome DevTools | Inspeção da aplicação e observações técnicas |
| Markdown | Padronização dos documentos |
| Git e GitHub | Versionamento e publicação do projeto |

## Escopo dos testes

| Módulo | Funcionalidades avaliadas |
|---|---|
| Login | Autenticação válida e inválida, campos obrigatórios, conta bloqueada, logout e acesso restrito |
| Catálogo | Listagem, detalhes dos produtos e ordenação alfabética e numérica |
| Carrinho | Adição, remoção e persistência dos produtos durante a navegação |
| Checkout | Campos obrigatórios, revisão, cancelamento, confirmação da compra e validação de valores |

## Estratégia e técnicas de teste

A abordagem adotada foi manual, funcional, de caixa-preta e orientada a riscos.

Foram aplicadas as seguintes técnicas e abordagens:

- Black-box Testing.
- Functional Testing.
- Equivalence Partitioning.
- State Transition Testing.
- Positive and Negative Testing.
- Manual End-to-End Testing.
- Verificação de ordenação e navegação.
- Observação exploratória.
- Validação de cálculos.

## Resultados da execução

| Indicador | Resultado |
|---|---:|
| Casos planejados | 25 |
| Casos executados | 25 |
| Casos aprovados | 25 |
| Casos reprovados | 0 |
| Casos bloqueados | 0 |
| Taxa de execução | 100% |
| Taxa de aprovação | 100% |
| Defeitos confirmados reportados | 0 |
| Requisitos candidatos rastreados | 11 |
| Riscos analisados | 9 |
| Observações técnicas e de produto | 4 |

### Resultados por módulo

| Módulo | Executados | Aprovados | Aprovação |
|---|---:|---:|---:|
| Login | 6 | 6 | 100% |
| Catálogo | 6 | 6 | 100% |
| Carrinho | 5 | 5 | 100% |
| Checkout | 8 | 8 | 100% |
| **Total** | **25** | **25** | **100%** |

### Estimativa de esforço

| Indicador | Resultado |
|---|---:|
| Tempo estimado de execução | 125 minutos |
| Tempo real de execução | 73 minutos |
| Desvio absoluto | -52 minutos |
| Desvio percentual | -41,6% |
| Tempo médio por caso | 2,92 minutos |

Os tempos apresentados correspondem à execução registrada dos casos de teste, não ao esforço total de planejamento, documentação e revisão do projeto.

## Documentação do projeto

| Artefato | Descrição |
|---|---|
| [Mapa de requisitos](docs/01_mapa_e_requisitos.md) | Mapeamento funcional, requisitos candidatos, observações e rastreabilidade |
| [Plano de testes](docs/02_plano_de_testes.md) | Estratégia, escopo, ambiente, prioridades, riscos e critérios de execução |
|| [Baixar planilha de casos de teste (.xlsx)](https://github.com/Guithesant/qa-manual-ecommerce-saucedemo/raw/main/casos_de_teste.xlsx) | 25 casos documentados, resultados, indicadores e matriz de riscos | |
| [Relatório final](docs/03_relatorio_final.md) | Consolidação dos resultados, análise de cobertura, riscos residuais e recomendação de liberação |
| [Gestão de defeitos](bugs/) | Modelo de reporte e registro de defeitos do ciclo |
| [Evidências](evidencias/) | Capturas de tela organizadas por módulo e caso de teste |

## Evidências de execução

As evidências foram organizadas por módulo, permitindo relacionar os resultados obtidos aos respectivos casos de teste.

- Catálogo — CT-007 a CT-012.
- Carrinho — CT-013 a CT-017.
- Checkout — CT-018 a CT-025.

### CT-005 — Autenticação com usuário bloqueado

Validação do impedimento de acesso de uma conta bloqueada
e apresentação da mensagem de erro correspondente.

![Evidência CT-005](evidencias/Login/CT-005_usuario_bloqueado.png)

### CT-011 — Ordenação crescente de preços

Validação da organização dos produtos do menor para
o maior preço, preservando a integridade do catálogo.

![Evidência CT-011](evidencias/Catalogo/CT-011_ordenacao_preco_crescente.png)

### CT-014 — Adição de dois produtos ao carrinho

Validação da integridade dos produtos, quantidades,
preços e indicador de itens no carrinho.

![Evidência CT-014](evidencias/Carrinho/CT-014_adicionar_dois_produtos.png)

### CT-025 — Validação dos valores do checkout
 
Conferência independente do subtotal, imposto exibido
e valor total da compra simulada.

![Evidência CT-025](evidencias/Checkout/CT-025_validacao_subtotal_checkout.png)

## Rastreabilidade e gestão de riscos

Os 11 requisitos candidatos documentados foram associados a casos de teste, atingindo 100% de cobertura de rastreabilidade dentro do escopo definido.

Foram analisados nove riscos relacionados às funcionalidades avaliadas, com identificação de medidas de mitigação e riscos residuais.

A cobertura apresentada não representa cobertura integral de todas as funcionalidades ou do código-fonte da aplicação.

## Gestão de defeitos e observações técnicas

Nenhum defeito confirmado foi reportado durante a execução dos 25 casos planejados.

Entretanto, foram registradas quatro observações relacionadas a mensagens técnicas no Console, usabilidade, persistência de dados e oportunidades de ampliação da cobertura.

O projeto diferencia comportamentos observados, dúvidas de negócio, oportunidades de melhoria e defeitos confirmados.

## Recomendação de liberação

**GO condicionado — Liberar com ressalvas.**

Os resultados registrados foram favoráveis à jornada funcional avaliada, considerando a aprovação dos casos planejados e os riscos residuais documentados.

A recomendação possui caráter exclusivamente simulado e não representa autorização real de liberação em produção ou certificação de qualidade do fornecedor.

## Limitações

- Aplicação pública de demonstração.
- Ausência de especificações formalmente aprovadas pelo fornecedor.
- Execução manual concentrada em um navegador.
- Cobertura limitada aos cenários definidos no plano.
- Testes de API, automação, desempenho e segurança ofensiva fora do escopo.

## Competências desenvolvidas

- Quality Assurance.
- Manual Testing.
- Test Planning e Test Design.
- Requirements Analysis.
- Functional Testing.
- Risk-Based Testing.
- Traceability Matrix.
- Test Execution e Test Reporting.
- Gestão de evidências.
- Análise de riscos e estimativas.
- Inspeção de aplicações web com Chrome DevTools.
- Documentação técnica.

## Autor

Guilherme Santana de Araújo

Engenheiro de Software | Quality Assurance | Testes de Software

Projeto desenvolvido para aprimoramento técnico e construção de portfólio profissional em Quality Assurance.