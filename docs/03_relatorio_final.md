# Relatório final de QA — SauceDemo

Projeto: QA Manual — E-commerce SauceDemo (Swag Labs)
Responsável: Guilherme Santana de Araújo
Versão: 1.0 — consolidação do ciclo de testes
Data do relatório: 07/12/2026
Status: Execução concluída — encerramento documental
Natureza: Projeto prático de portfólio, sem vínculo com a operação ou a liberação real do fornecedor.

## Resumo executivo
O ciclo de testes funcionais manuais do SauceDemo teve como objetivo avaliar a qualidade observável dos principais fluxos do e-commerce demonstrativo, desde a autenticação até a confirmação da compra simulada. O trabalho compreendeu o levantamento de requisitos candidatos, a análise e priorização de riscos, a elaboração do plano de testes, o desenho dos casos, a execução manual, o registro de evidências e a consolidação dos resultados.

- Período de teste: Ciclo iniciado em novembro de 2026, com registros de execução apresentados entre 21/11 e 06/12/2026; consolidação em 06/12/2026. As datas referem-se ao acompanhamento documentado, não necessariamente à data individual de cada execução.
- Ambiente: Aplicação pública de demonstração, acessada por meio do Google Chrome em computador Windows. A versão exata do navegador e do sistema operacional deve ser consultada no plano de testes vigente.
- Escopo efetivo: Autenticação e logout, catálogo e detalhes de produtos, ordenação, inclusão e remoção de itens do carrinho, persistência durante a navegação, checkout, validação de campos obrigatórios, cancelamento, conferência de valores e confirmação do pedido simulado.
- Resultado: 25 casos planejados e executados, todos registrados com status Passou; nenhum caso falho, bloqueado ou não executado. Não foram reportados defeitos confirmados. Foram registradas quatro observações técnicas e de produto.
- Recomendação simulada: Liberar com ressalvas (GO condicionado), exclusivamente para o escopo funcional avaliado
- Justificativa: Os resultados registrados são favoráveis à jornada funcional principal e todos os casos de prioridade alta foram aprovados. A recomendação permanece condicionada à aceitação dos riscos residuais, à confirmação das pendências documentais e às limitações da base de testes e do ambiente.

## Objetivo, Escopo e Ambiente
O objetivo foi verificar os comportamentos da aplicação em relação aos requisitos candidatos documentados, identificar possíveis divergências funcionais e produzir informações rastreáveis para subsidiar uma decisão simulada sobre a qualidade dos fluxos avaliados.

- Escopo Executado

| Módulo | Cobertura funcional |
|---|---|
| Login | Autenticação válida e inválida, campos obrigatórios, conta demonstrativa bloqueada, logout e tentativa de acesso direto à área restrita após encerramento da sessão |
| Catálogo | Exibição de seis produtos, detalhes do produto Sauce Labs Backpack, retorno ao catálogo e ordenação por nome e preço, em ambos os sentidos |
| Carrinho | Inclusão de um e de dois produtos distintos, remoção pelo catálogo e pela página do carrinho, persistência durante a navegação na mesma sessão |
| Checkout e confirmação | Acesso ao formulário, validação individual dos três campos obrigatórios, avanço à revisão, compra simulada ponta a ponta, cancelamento e cálculo de subtotal e total |

- Configuração dos Casos de Teste

Aplicação: SauceDemo / Swag Labs — https://www.saucedemo.com/.
Ambiente: demonstração pública, sem controle sobre a versão implantada.
Navegador: Google Chrome; configuração registrada no plano de testes.
Dados: contas públicas de demonstração, incluindo standard_user e locked_out_user, credenciais inválidas e dados fictícios de comprador.
Ferramentas: Visual Studio Code para documentação Markdown, planilha Excel para gerenciamento dos casos e riscos, navegador e Chrome DevTools para observações técnicas, capturas de tela para evidências.

## Estratégia e técnicas de teste
A abordagem adotada foi manual, funcional, de caixa-preta e orientada a riscos, tomando como base a observação da interface, os requisitos candidatos e os fluxos disponíveis. Os cenários foram organizados por funcionalidade e documentados com identificador, prioridade, pré-condições, passos, dados de teste, resultado esperado, resultado obtido, status, referência de evidência e estimativa versus tempo real.

| Técnica / abordagem | Aplicação no ciclo |
|---|---|
| Particionamento de equivalência | Seleção de classes representativas de credenciais válidas e inválidas |
| Testes positivos e negativos | Login, campos obrigatórios e avanço do checkout em condições válidas ou inválidas |
| Transição de estados | Autenticação e logout, mudanças no carrinho e evolução das etapas de compra |
| Testes de navegação | Acesso aos detalhes de produto, retorno ao catálogo e transições entre carrinho e checkout |
| Verificação de ordenação | Comparação das sequências alfabéticas e numéricas exibidas |
| Teste de cálculo | Conferência independente dos preços, subtotal e soma do imposto exibido com o subtotal |
| Teste ponta a ponta (E2E manual) | Jornada de autenticação, seleção de produtos, carrinho, checkout e confirmação |
| Observação exploratória | Identificação de comportamentos complementares e mensagens técnicas, sem classificá-los automaticamente como defeitos |

## Indicadores
| Indicador | Resultado |
|---|---:|
| Casos planejados | 25 |
| Casos executados com resultado Passou ou Falhou | 25 |
| Aprovados (Passou) | 25 |
| Falhos | 0 |
| Bloqueados | 0 |
| Não executados | 0 |
| Taxa de execução | 100% |
| Taxa de aprovação | 100% |
| Taxa de reprovação | 0% |
| Taxa de bloqueio | 0% |
| Defeitos confirmados/reportados | 0 |
| Casos de prioridade alta aprovados | 15 de 15 |
| Casos de prioridade média aprovados | 10 de 10 |
| Requisitos candidatos com vínculo a casos de teste | 11 de 11 |
| Riscos analisados na matriz | 9 |
| Observações técnicas e de produto | 4 |

Critérios de cálculo: taxa de execução = (aprovados + falhos) / planejados × 100; taxa de aprovação = aprovados / (aprovados + falhos) × 100, excluindo bloqueados do denominador. Neste ciclo, ambas correspondem a 25/25 × 100. A taxa de bloqueio utiliza os 25 casos planejados como denominador.

## Resultado por módulo
| Módulo | Casos | Planejados | Aprovados | Falhos | Bloqueados | Aprovação |
|---|---|---:|---:|---:|---:|---:|
| Login | CT-001 a CT-006 | 6 | 6 | 0 | 0 | 100% |
| Catálogo | CT-007 a CT-012 | 6 | 6 | 0 | 0 | 100% |
| Carrinho | CT-013 a CT-017 | 5 | 5 | 0 | 0 | 100% |
| Checkout | CT-018 a CT-025 | 8 | 8 | 0 | 0 | 100% |
|Total | CT-001 a CT-025 | 25 | 25 | 0 | 0 | 100% |

- Principais resultados funcionais
- Login: credenciais válidas permitiram acesso ao catálogo; credenciais inválidas, campos vazios e conta bloqueada impediram a autenticação. O acesso direto ao inventário após logout foi negado.
- Catálogo: os seis produtos foram apresentados com suas informações. Os detalhes do Backpack corresponderam aos dados da listagem e as quatro opções de ordenação apresentaram sequências compatíveis com o esperado.
- Carrinho: foram registrados resultados favoráveis à adição, remoção e manutenção dos itens durante a navegação na mesma sessão.
- Checkout: os campos obrigatórios vazios impediram o avanço; dados completos permitiram acessar a revisão. A compra simulada apresentou a confirmação e o indicador do carrinho ficou sem quantidade. No cenário de cancelamento, a preservação dos produtos foi registrada pelo executor, com ressalva de evidência da transição na versão revisada.
- Cálculo (CT-025): US$ 29,99 + US$ 9,99 = US$ 39,98 de subtotal; somado ao imposto exibido de US$ 3,20, resultou em US$ 43,18, sem divergência aritmética. A regra de determinação do imposto não foi validada formalmente.

## Cobertura e rastreabilidade
A matriz do mapa de requisitos relaciona os 11 requisitos candidatos a pelo menos um caso de teste registrado como aprovado.

| Requisito | Comportamento | Casos diretamente vinculados | Resultado registrado |
|---|---|---|---|
| RF-01 | Autenticação válida | CT-001 | Passou |
| RF-02 | Inclusão de produto no carrinho | CT-013 | Passou |
| RF-03 | Ordenação crescente por preço | CT-011 | Passou |
| RF-04 | Validação de campos obrigatórios no checkout | CT-019 a CT-021 | Passou |
| RF-05 | Confirmação da compra simulada | CT-023 | Passou |
| RF-06 | Visualização de detalhes de produto | CT-008 | Passou |
| RF-07 | Remoção de produto | CT-015 e CT-016 | Passou |
| RF-08 | Impedimento de autenticação inválida | CT-002 a CT-004 | Passou |
| RF-09 | Encerramento da sessão | CT-006 | Passou |
| RF-10 | Ordenação alfabética | CT-009 e CT-010 | Passou |
| RF-11 | Consistência do subtotal | CT-025 | Passou |

- Cobertura de rastreabilidade dos requisitos candidatos: 11/11 × 100 = 100%. Trata-se de cobertura de vinculação aos requisitos documentados, não de cobertura integral do produto, de código ou de todas as combinações possíveis. Os demais casos da suíte complementam os fluxos, os estados e os riscos avaliados. A confirmação formal dos requisitos pelo fornecedor permanece indisponível.

## Estimativa versus tempo real
| Módulo | Estimativa (min) | Real (min) | Desvio (real − estimado) |
|---|---:|---:|---:|
| Login | 29 | 13 | -16 |
| Catálogo | 30 | 16 | -14 |
| Carrinho | 26 | 19 | -7 |
| Checkout | 40 | 25 | -15 |
| Total | 125 | 73 | -52 |

- Tempo estimado dos casos: 2 h 05 min.
- Tempo real registrado dos casos: 1 h 13 min.
- Desvio percentual: (73 − 125) / 125 × 100 = -41,6%.
- Tempo médio estimado por caso: 5,00 min.
- Tempo médio real por caso: 2,92 min.

A execução registrada consumiu 52 minutos a menos do que a estimativa agregada. O resultado constitui uma referência para recalibrar estimativas em ciclos posteriores, sem demonstrar por si só aumento de produtividade. Os valores correspondem às colunas de tempo dos casos, e não ao esforço total do projeto, que também incluiu planejamento, documentação, revisão e organização de evidências. Não há medição consolidada dessas atividades adicionais.

## Riscos Remanescentes
A matriz de riscos contém nove riscos com tratamentos associados aos testes. Os resultados da execução reduziram a incerteza sobre os cenários exercitados, mas não demonstram eliminação completa dos riscos. As classificações de probabilidade e impacto abaixo reproduzem a avaliação inicial da matriz (escala de 1 a 3). Não foi realizada uma nova mensuração quantitativa dos riscos residuais. A aceitação indicada é uma proposta para o exercício de portfólio, não uma aprovação efetiva pelo Product Owner.

| ID / risco residual | Probabilidade inicial | Impacto inicial | Mitigação realizada / proposta de continuidade | Aceitação proposta |
|---|---:|---:|---|---|
| R-01 — Outras condições de acesso não testadas | 3 | 3 | Login positivo, negativo e logout avaliados; ampliar combinações e condições de acesso | Condicionada ao escopo |
| R-02 — Persistência do carrinho após logout e novo login | 3 | 3 | Inclusão, remoção e navegação na mesma sessão avaliadas; esclarecer a regra e testar em ciclo futuro | Condicionada à regra de negócio |
| R-03 — Formatos inválidos de dados do checkout | 3 | 3 | Obrigatoriedade avaliada; ampliar testes de formato, comprimento e limites quando definidos | Condicionada ao escopo |
| R-04 — Ordenação com outros conjuntos de dados | 2 | 2 | Quatro ordenações conferidas; ampliar a diversidade dos dados e esclarecer desempate de preços iguais | Aceitável no conjunto demonstrativo |
| R-05 — Regra tributária não confirmada | 2 | 3 | Subtotal e total conferidos; confirmar alíquota e critérios de arredondamento antes de validar regras fiscais | Condicionada à confirmação da regra |
| R-06 — Demais perfis especiais não avaliados | 3 | 2 | Bloqueio intencional identificado; ampliar cobertura de perfis com comportamentos distintos | Condicionada ao escopo |
| R-07 — Regra de preservação dos itens ao cancelar checkout | 2 | 3 | Preservação relatada; confirmar a regra e assegurar evidência anterior e posterior ao cancelamento | Condicionada à confirmação da regra e da evidência |
| R-08 — Outras condições de gerenciamento de sessão | 3 | 3 | Acesso direto após logout impedido; ampliar cenários de sessão e navegação | Condicionada ao escopo |
| R-09 — Detalhes individuais dos demais produtos | 2 | 2 | Consistência do Backpack conferida; ampliar a verificação aos demais produtos | Aceitável para a amostra definida |

- Limitações adicionais de cobertura: compatibilidade entre navegadores e dispositivos não avaliada extensivamente; indisponibilidade ou alteração do ambiente público fora do controle do executor; geração, download e conteúdo do PDF da compra sem validação formal específica. A ausência de especificação do fornecedor também limita a identificação de divergências relativas a regras de negócio.

## Bugs
Defeitos confirmados e reportados: 0. Não houve falhas funcionais registradas nos 25 casos executados que justificassem a abertura de relatórios de defeito. Não houve, portanto, correções de bugs que exigissem retestes formais neste ciclo. Isso não significa que a aplicação esteja livre de defeitos.

As observações a seguir foram registradas no mapa de requisitos, sem classificação automática como bugs:

| ID | Observação | Classificação | Referência |
|---|---|---|---|
| OBS-01 | Mensagens de violação de política e respostas HTTP 401 no Console; possível relação com serviço externo de telemetria, sem causa confirmada | Observação técnica | CT-001 a CT-005 |
| OBS-02 | Campos preenchidos também recebem indicadores vermelhos quando um campo obrigatório está vazio | Observação de usabilidade; possível confusão na identificação do campo inválido | CT-019 a CT-021 |
| OBS-03 | Preservação dos produtos após cancelamento do checkout, conforme execução relatada; regra formal pendente | Comportamento observado/relatado, com ressalva de evidência na versão revisada | CT-024 |
| OBS-04 | Presença da opção `Generate PDF order` após a conclusão da compra | Oportunidade de expansão da cobertura; geração e conteúdo não validados formalmente | CT-023 |

## Evidências-chave
Os resultados foram documentados na planilha e nas capturas de tela organizadas por módulo. Os nomes das evidências individuais constam na coluna Evidência da aba Casos de teste. Exemplos de referências-chave:
| Caso | Evidência / verificação |
|---|---|
| CT-001 | `CT-001_login_valido.png` — acesso ao catálogo |
| CT-005 | `CT-005_usuario_bloqueado.png` — bloqueio intencional da conta |
| CT-006 | `CT-006_logout_acesso_restrito.png` — impedimento de acesso após logout |
| CT-008 | `CT-008_detalhes_produto.png` e `CT-008_retorno_catalogo.png` — detalhes e retorno |
| CT-011 / CT-012 | `CT-011_ordenacao_preco_crescente.png` e `CT-012_ordenacao_preco_decrescente.png` — ordenação numérica |
| CT-014 | `CT-014_adicionar_dois_produtos.png` — integridade do carrinho |
| CT-016 | `CT-016_remover_produto_pagina_carrinho1.png` e `CT-016_remover_produto_pagina_carrinho2.png` — remoção |
| CT-019 a CT-021 | Capturas de mensagens de obrigatoriedade do primeiro nome, sobrenome e CEP |
| CT-023 | `CT-023_fluxo_compra_ponta_a_ponta1.png` e `CT-023_fluxo_compra_ponta_a_ponta2.png` — revisão e confirmação |
| CT-025 | `CT-025_validacao_subtotal_checkout.png` — conferência dos valores |

## Restrições do estudo
- Aplicação demonstrativa pública, com contas de comportamentos especiais e sem acesso a requisitos internos formalmente aprovados.
- Testes manuais de caixa-preta, concentrados em um ambiente principal de navegador.
- Código-fonte não consultado para fins de análise ou medição de cobertura, aos serviços internos, ao banco de dados ou a especificações de integração.
- Não foram realizados testes extensivos de segurança, desempenho, compatibilidade ou automação.
- As hipóteses e perguntas de negócio permanecem sujeitas à validação do fornecedor; as melhorias propostas não são requisitos aprovados do escopo atual.

| Critério de saída | Avaliação |
|---|---|
| Casos de prioridade alta executados | Atendido: 15/15 registrados como aprovados |
| Demais casos planejados executados | Atendido: 10/10 registrados como aprovados |
| Resultados e referências de evidência registrados | Atendido nos registros; conferência de complementos documentais ressalvada na Evidências-chave |
| Defeitos encontrados documentados e retestados quando aplicável | Não aplicável: nenhum defeito confirmado reportado |
| Riscos residuais e limitações comunicados | Atendido neste relatório e no mapa de requisitos |
| Síntese dos resultados e recomendação simulada produzidas | Atendido neste relatório |

## Recomendação simulada de liberação (Go/No-Go)
- Parecer: Liberar com ressalvas — GO condicionado ao escopo funcional testado.
- A recomendação é favorável considerando o resultado registrado dos 25 casos, a aprovação de todos os cenários de prioridade alta e a inexistência de defeitos confirmados reportados que bloqueiem a jornada principal avaliada. A decisão pressupõe o fechamento das pendências de evidência/documentação, a aceitação explícita dos riscos residuais pelos responsáveis hipotéticos e a compreensão de que regras não confirmadas e funcionalidades fora do escopo permanecem sem garantia de cobertura.
- A conclusão é exclusivamente técnica, simulada e limitada às condições observadas neste estudo. Não representa certificação de qualidade, aprovação oficial do fornecedor ou autorização real para implantação em produção. Em um contexto profissional, a decisão efetiva de release caberia aos responsáveis pelo produto e pela entrega, com apoio das informações fornecidas pelo QA.

## Lições aprendidas
- Melhor descoberta: A utilização do Chrome DevTools foi uma das principais descobertas durante o projeto, auxiliando na inspeção das páginas do SauceDemo ao longo da execução dos casos de teste. Além disso, desenvolvi uma percepção mais crítica em relação aos detalhes de usabilidade da aplicação.
- Técnicas aplicadas: Testes de caixa-preta, testes de navegação, testes ponta a ponta (E2E manual), observação exploratória, transição de estados, particionamento de equivalência, testes positivos e negativos e testes de cálculo.
- O que faria diferente no próximo ciclo: Ampliaria a cobertura de testes para dispositivos móveis e outros navegadores, como Microsoft Edge e Brave. Também aprofundaria a análise dos requisitos candidatos que não foram contemplados no ciclo atual, avaliando a possibilidade de incorporá-los ao escopo de uma nova rodada de testes.
