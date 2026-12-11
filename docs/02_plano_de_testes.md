# Plano de testes — SauceDemo

**Versão:** 0.2 
**Responsável:** [Guilherme de Araújo]  
**Data:** [07/11/2026]  
**Status:** Em planejamento — execução ainda não iniciada

## Objetivo
Avaliar manualmente os principais fluxos funcionais do e-commerce demonstrativo SauceDemo, contemplando autenticação, catálogo, ordenação e detalhes de produtos, carrinho e checkout demonstrativo. O propósito é verificar o comportamento da aplicação frente aos requisitos candidatos, identificar divergências, registrar evidências e defeitos e produzir uma avaliação simulada e fundamentada em riscos sobre a qualidade dos fluxos prioritários.

## Base de testes
- Fonte primária: observação direta da interface e dos fluxos disponíveis na aplicação pública https://www.saucedemo.com/.
- Referência de análise: requisitos funcionais candidatos e hipóteses documentados em 01_mapa_e_requisitos.md (RF01 a RF11, conforme o levantamento do projeto).
- Referência de execução: 25 cenários candidatos da aba Casos de teste em casos_de_teste.xlsx.
- Referência de risco: aba Riscos da mesma planilha.
- Evidências visuais iniciais: telas de catálogo, carrinho com dois produtos e visão geral do checkout fornecidas no projeto. Elas demonstram apenas os estados capturados, não a aprovação dos casos.

## Escopo incluído
- Login / logout: Autenticação com credenciais válidas e inválidas, mensagens de erro, bloqueio de acesso indevido, saída da sessão e retorno à área de login.
- Catálogo, ordenação e detalhes: Apresentação de produtos, nomes, imagens, descrições e preços; ordenação disponível por nome e preço; verificação do resultado apresentado após selecionar cada opção.
- Adição e remoção do carrinho: Inclusão e remoção de itens pelo catálogo ou detalhe (quando disponível), atualização do contador, consistência entre catálogo e carrinho, carrinho vazio e retorno às compras.
- Checkout demonstrativo / confirmação: Navegação pelas etapas, obrigatoriedade de nome, sobrenome e CEP, tratamento de campos não preenchidos, resumo dos produtos, preços, imposto e total exibidos, cancelamento e conclusão.
- Confirmação do Pedido: Apresentação da tela final após Finish e coerência da navegação de retorno.

## Fora de escopo
- Processamento de pagamentos reais, cobrança e integrações bancárias.
- Gerenciamento de estoque e disponibilidade em sistemas não expostos na aplicação.
- Cupons, promoções e funcionalidades que não estejam implementadas no ambiente.
- Testes de carga, estresse e benchmarks de desempenho.
- Testes de segurança ofensiva, invasão ou exploração de vulnerabilidades.
- Automação de testes, reservada para etapa/projeto posterior.
- Testes diretos de backend, API, banco de dados e integrações sem documentação ou acesso autorizado.
- Compatibilidade extensa entre dispositivos e navegadores; o ciclo inicial utilizará um ambiente principal identificado.

## Ambiente
- Sistema operacional: [Windows 11]  
- Navegador/versão: [Chrome/Versão 156.0.8078.81 (Versão oficial) 64 bits]  
- URL: https://www.saucedemo.com/  
- Data: [07/11/2026.]  
- Dados: Contas demonstrativas disponibilizadas publicamente pela aplicação (por exemplo, "standard_user"), combinações de credenciais inválidas para testes negativos, nomes e sobrenomes fictícios e CEPs fictícios nos cenários de checkout. Os dados específicos deverão constar na coluna H — Dados de teste de cada caso. Não utilizar informações pessoais reais nem credenciais privadas.
- Preparação: iniciar em estado conhecido (sessão conforme pré-condição e carrinho limpo quando aplicável); registrar navegador/versão; verificar acesso à URL e disponibilidade das contas de demonstração.

## Estratégia
- Abordagem geral: testes manuais, funcionais e de caixa-preta, executados pela perspectiva do usuário, contemplando caminhos positivos e negativos. A navegação entre páginas será validada durante os cenários ponta a ponta; observações exploratórias serão registradas para investigação posterior.

- Três técnicas principais escolhidas:
1. Particionamento de equivalência: separar entradas em grupos com comportamentos esperados semelhantes, como credenciais válidas e inválidas e campos de checkout completos ou ausentes. Essa técnica reduz repetições desnecessárias e garante cobertura representativa das validações mais relevantes.
2. Transição de estados: verificar alterações observáveis entre não autenticado → autenticado → logout e carrinho vazio → com itens → vazio, além da passagem carrinho → informações do comprador → visão geral → confirmação. É adequada porque erros nesses estados podem comprometer a continuidade da compra ou mostrar contadores e itens incoerentes.
3. Teste de cálculo: conferir o subtotal dos produtos, o imposto exibido e o total apresentado no resumo do checkout. A validação aritmética é importante para evitar divergências financeiras mesmo em uma compra fictícia. Não presumir uma alíquota oficial de imposto, pois a regra não foi formalmente confirmada.

- Registro: preencher os passos, dados e resultados esperados antes da execução. Durante a execução, preencher status, resultado obtido, evidência, ID do defeito (se houver) e tempo real; não confundir o comportamento observado com um requisito oficialmente aprovado.

## Priorização
- Alta (P1): autenticação, integridade do carrinho e conclusão do checkout. Esses fluxos sustentam a jornada principal e falhas podem bloquear a compra simulada, impedir acesso ou gerar valores incorretos.
- Média (P2): ordenação, informações e detalhes do catálogo, quando a falha não impedir selecionar produtos e finalizar a jornada.
- Baixa (P3): inconsistências visuais e textuais sem impacto funcional relevante, sem prejuízo da acessibilidade e da compreensão da interface.

A classificação final é por caso, considerando impacto no usuário, probabilidade, dependências e risco de propagação; um problema grave no catálogo pode, portanto, receber prioridade alta.

## Critérios de entrada
- Site acessível e página inicial carregando adequadamente.
- Ambiente, navegador e versão registrados.
- Contas de demonstração e demais dados necessários disponíveis.
- Casos prioritários documentados com identificador, pré-condições, passos reproduzíveis, dados e resultado esperado.
- Fonte do resultado esperado identificada como observação da aplicação ou hipótese derivada de requisito candidato.
- Estado inicial de sessão e carrinho conhecido para permitir reprodução.
Impedimentos ou dúvidas de regra de negócio identificados antes de interpretar resultados como falhas.

## Critérios de saída propostos (não são compromisso do fornecedor)
- 100% dos casos de prioridade alta executados ou, quando impossível, registrados como Bloqueado com justificativa, impacto e risco residual.
- Demais casos executados na medida do escopo e do tempo disponível; itens não executados explicitamente identificados.
- Resultados lançados com status (Passou, Falhou, Bloqueado ou Não executado), resultado observado e evidência quando pertinente.
- Defeitos encontrados registrados com passos para reprodução, resultado esperado/obtido, ambiente, severidade e evidências; retestes registrados quando realizados.
- Riscos remanescentes e dúvidas de requisitos descritos no relatório final, sem apresentar hipóteses como regras confirmadas.
- Síntese da rodada produzida com quantidades por status, principais achados, limitações e recomendação simulada de liberação ou não liberação.
Observação: um caso bloqueado não equivale a aprovado. A conclusão pode ser inconclusiva quando os bloqueios impedirem avaliar a jornada crítica.

## Suspensão e retomada
Suspender a execução de casos afetados quando o site estiver indisponível, houver falha de autenticação que impeça os fluxos dependentes, o estado inicial não puder ser preparado ou alguma pré-condição indispensável não estiver disponível.

Registrar o caso como Bloqueado, anotar data, etapa, motivo, evidência possível e casos relacionados. Verificar se o problema é específico do ambiente e evitar classificá-lo automaticamente como defeito do produto. Retomar após restaurar a pré-condição, conferir o estado da sessão/carrinho e executar novamente o cenário desde o início ou de um ponto de controle justificável. Registrar a retomada, o novo status e o tempo efetivamente gasto.

## Estimativas
A planilha inicial apresenta 25 casos candidatos com estimativa agregada de 124 minutos para a execução prevista. Esse total é referencial e deve ser recalculado se a coluna N — Tempo estimado for alterada.

| Atividade | Tempo planejado |
|---|---:|
| Execução dos 25 casos (estimativa inicial da planilha) | 124 min |
| Preparação de ambiente, dados e condições iniciais | 5 min |
| Captura e organização das evidências | 20 min |
| Investigação e documentação de possíveis falhas | 30 min |
| Reserva para retestes | 30 min |
| Total de referência com reservas | 209 min (3 h 29 min) |

## Riscos

| Risco candidato | Impacto potencial | Mitigação proposta |
| Regras de negócio não confirmadas pelo PO | Falso positivo de bug ou expectativa incorreta | Diferenciar hipótese, comportamento observado e defeito reproduzível; manter perguntas pendentes |
| Indisponibilidade ou alteração do ambiente público | Bloqueio e resultados pouco reproduzíveis | Registrar data, navegador, estado inicial, prints e motivo do bloqueio |
| Estado residual de sessão ou carrinho | Contaminação entre casos e inconsistência de contagem | Preparar/limpar dados antes de cada caso dependente e explicitar pré-condições |
| Divergências entre subtotal, imposto e total | Inconsistência crítica no checkout | Recalcular valores exibidos e documentar as parcelas; não inventar regra tributária |
| Cobertura limitada a um navegador e testes manuais | Falhas fora da configuração usada podem não ser percebidas | Declarar limitação e propor expansão de cobertura em ciclo futuro |

## Artefatos finais
- docs/02_plano_de_testes.md — plano de testes revisado.
- 01_mapa_e_requisitos.md — mapa e requisitos candidatos de referência.
- casos_de_teste.xlsx — casos CT-001 a CT-025 preenchidos e aba Riscos atualizada.
- Evidências de execução — capturas de tela identificadas por ID de caso, etapa, data e resultado, quando aplicável.
- Relatórios de defeitos — se houver, com ID, severidade, passos, esperado × observado e evidência.
- Relatório final de execução — cobertura, resultados por status, tempo previsto × real, defeitos, riscos residuais e conclusão da rodada.

## Critérios para recomendação de liberação
A decisão será simulada e baseada em risco, pois este projeto não controla a aplicação nem possui autoridade real de release. O relatório deve distinguir qualidade observada no ciclo de testes de uma garantia geral sobre o sistema do fornecedor.

## Observações
- O módulo Login foi executado integralmente, com seis casos aprovados, mantendo os outros módulos pendentes.

