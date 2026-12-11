# Mapa funcional, requisitos candidatos e perguntas

## 1. Mapa da aplicação
| Tela / fluxo | Entrada | Ação do usuário | Saída observada | Dúvidas |
|---|---|---|---|---|
| Login | Página inicial do SauceDemo | Informar usuário e senha e clicar em Login | Acesso ao catálogo com credenciais válidas | Mensagem apresentada para conta bloqueada e credenciais incorretas |
| Catálogo | Página inicial do catálogo | Procurar produtos, ordem de produtos, ordem de preço e adicionar ou remover produto do carrinho | Adição de produto ao carrinho | Limite de estoque de cada produto |
| Detalhe de produto | Catálogo | Clicar no detalhe do produto gerando a descrição do mesmo | Descrição do produto | Dimensões detalhadas de um produto específico |
| Carrinho | Catálogo |Acessar o carrinho e verificar o que foi adicionado | Produtos adicionados no carrinho | Limite de produtos no carrinho |
| Checkout | Carrinho | Realizar o Checkout | Dados de compra registrados | Sair do site antes de concluir o checkout |
| Confirmação | Checkout concluidoS |Finalizar a compra, retornar à página inicial ou solicitar a geração do PDF da compra | Exibição da mensagem "Thank you for your order!", opções "Back Home" e "Generate PDF order". A opção de geração permite baixar um PDF contendo informações da compra. | Validar o conteúdo e a consistência das informações do PDF gerado. |

## 2. Requisitos CANDIDATOS (não confirmados pelo fornecedor)
| ID | Requisito ou hipótese | Origem | Evidência | Estado |
|---|---|---|---|---|
| RF-01 | Uma conta padrão válida consegue autenticar e acessar o catálogo | Observação do login | Autenticação realizada com credenciais válidas, permitindo acesso ao catálogo de produtos. | Observado na aplicação — sem confirmação formal do fornecedor |
| RF-02 | Um produto adicionado ao carrinho aparece na lista do carrinho | Observação do catálogo | Produto selecionado e adicionado ao carrinho, sendo exibido corretamente na lista de itens. |Observado na aplicação — sem confirmação formal do fornecedor |
| RF-03 | A ordenação crescente de preço segue os valores exibidos | Observação do catálogo | Ordenação crescente de preços aplicada, com produtos apresentados do menor para o maior valor. | Observado na aplicação — sem confirmação formal do fornecedor |
| RF-04 | O checkout informa os campos obrigatórios ausentes | Observação do checkout | Tentativa de checkout com campos obrigatórios vazios, resultando na indicação dos campos que precisam ser preenchidos. | Observado na aplicação — sem confirmação formal do fornecedor |
| RF-05 | O fluxo de compra simulada pode produzir uma confirmação de conclusão | Observação do catálogo | Fluxo de compra simulada concluído, com exibição da mensagem de confirmação e disponibilização das opções de retorno ao catálogo e geração de PDF contendo as informações da compra. | Observado na aplicação — sem confirmação formal do fornecedor |
| RF-06 |O sistema deve permitir visualizar os detalhes de um produto selecionado no catálogo. | Observação direta na aplicação | Produto selecionado no catálogo, com exibição da página ou seção contendo seus detalhes. | Observado na aplicação — sem confirmação formal do fornecedor |
| RF-07 | O sistema deve permitir remover um produto previamente adicionado ao carrinho.| Observação direta na aplicação | Produto removido do carrinho após acionamento da opção de exclusão, deixando de aparecer na lista. | Observado na aplicação — sem confirmação formal do fornecedor |
| RF-08 |O sistema deve impedir a autenticação com credenciais inválidas. | Observação direta na aplicação | Tentativa de autenticação com credenciais inválidas, resultando no bloqueio do acesso à conta. | Observado na aplicação — sem confirmação formal do fornecedor |
| RF-09 | O sistema deve permitir que o usuário autenticado encerre sua sessão. | Observação direta na aplicação | Logout realizado pelo usuário autenticado, encerrando a sessão ativa. | Observado na aplicação — sem confirmação formal do fornecedor |
| RF-10 | O sistema deve permitir ordenar os produtos do catálogo alfabeticamente. | Observação direta na aplicação | Ordenação alfabética aplicada ao catálogo, com produtos apresentados conforme a sequência selecionada. | Observado na aplicação — sem confirmação formal do fornecedor |
| RF-11 | O subtotal apresentado no checkout deve corresponder à soma dos preços dos produtos selecionados, considerando suas quantidades. | Observação direta na aplicação | Subtotal do checkout conferido, correspondendo à soma dos preços unitários multiplicados pelas respectivas quantidades. | Observado na aplicação — sem confirmação formal do fornecedor |



## 3. Perguntas para um Product Owner
1. Um usuário bloqueado deve ver exatamente qual mensagem?
2. O carrinho deve persistir após logout e novo login?
3. Quais campos e regras de validação do checkout são obrigatórios?
4. Como arredondar tributos e total exibido na revisão?
5. Se o cliente cancelar o checkout antes de concluir o pedido, os produtos devem permanecer no carrinho?
6. Caso o sistema futuramente tenha um fluxo de controle de estoque, deve impedir que o cliente adicione ao carrinho produtos sem estoque disponível?
7. Futuramemte existirá uma quantidade máxima de unidade de produtos que um cliente pode adicionar ao carrinho?


## 4. Observações e inconsistências
| ID | O que foi observado? | Qual risco? | É defeito confirmado ou dúvida? | Evidência |
|---|---|---|---|---|
| OBS-01 | Mensagens de violação de política e respostas 401 no Console durante a navegação | Possível falha em política ou serviço de telemetria | Observação técnica, não defeito confirmado | CT-001_login_valido.pdf, páginas 1 a 5. |
| OBS-02 | Campos preenchidos também recebem indicadores vermelhos quando um campo obrigatório está vazio | Confusão na identificação do campo inválido | Observação de usabilidade | CT-019 a CT-021 |
| OBS-03 | Produtos permanecem no carrinho após cancelamento do checkout, conforme execução relatada |Regra de persistência não confirmada formalmente | Comportamento observado, evidência parcial | CT-024 |
| OBS-04 | Opção Generate PDF order disponível após conclusão da compra |Funcionalidade sem cobertura integral de testes| Oportunidade de expansão de cobertura | CT-023|


## 5. Melhorias propostas / Backlog futuro
| ID | Requisito ou hipótese | Origem | Evidência | Estado |
| ML-01 | Assim que o usuário passar o mouse sobre o produto, automaticamente deve-se  gerar um zoom ampliando os detalhes daquele produto | Hipótese a confirmar | [preencher] | Em análise |
| ML-02 | Os produtos devem ser agrupados de acordo com a sua caracteristica específica, acessórios agrupados, roupas agrupadas.| Hipótese a confirmar | [preencher] | Em análise |
| ML-03| Na tela de login o sistema deve especificar qual campo (senha ou usuário) está preenchido de forma incorreta | Hipótese a confirmar | [preencher] | Em análise |
| ML-04 | Na tela de login o sistema deve fornecer a opção de criar um novo usuário | Hipótese a confirmar | [preencher] | Em análise |
| ML-05 | Na tela de de produtos, o sistema deve informar se o produto está em estoque, indisponivel ou se são as últimas unidades disponíveis | Hipótese a confirmar | [preencher] | Em análise |
| ML-06 | No Carrinho, ao remover um produto, o sistema deve pedir a confirmação da exclusão de um produto com a mensagem "Are you sure you want to remove this product from the cart? | Hipótese a confirmar | [preencher] | Em análise |

## 6. Matriz de rastreabilidade

Requisito |	Caso de teste
|---------|-------------|
RF01 — Autenticação válida | CT-001
RF02 — Adicionar produto | CT-013
RF03 — Ordenação crescente de preço | CT-011
RF04 — Validação de obrigatórios | CT-019 a CT-021
RF05 — Confirmação da compra | CT-023
RF06 — Detalhes do produto | CT-008
RF07 — Remover produto | CT-015 e CT-016
RF08 — Credenciais inválidas | CT-002 a CT-004
RF09 — Logout | CT-006
RF10 — Ordenação alfabética | CT-009 e CT-010
RF11 — Subtotal | CT-025
