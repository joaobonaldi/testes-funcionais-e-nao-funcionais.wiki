
ETEC PROFESSOR BASÍLIDES DE GODOY

CURSO TÉCNICO EM DESENVOLVIMENTO DE SISTEMAS











JOÃO HENRIQUE BONALDI SOUZA











GARANTIA DE QUALIDADE EM SOFTWARE: UMA ANÁLISE COMPARATIVA ENTRE TESTES FUNCIONAIS E NÃO FUNCIONAIS











SÃO PAULO – SP
2026
 
 
JOÃO HENRIQUE BONALDI SOUZA



GARANTIA DE QUALIDADE EM SOFTWARE: UMA ANÁLISE COMPARATIVA ENTRE TESTES FUNCIONAIS E NÃO FUNCIONAIS



Trabalho de Conclusão de Curso apresentado à ETEC Professor Basílides de Godoy como requisito parcial para a obtenção do título de Técnico em Desenvolvimento de Sistemas.
Orientador(a): Prof(a). [NOME DO(A) PROFESSOR(A)]









SÃO PAULO – SP
2026
 
 
SUMÁRIO
1 INTRODUÇÃO	4
2 FUNDAMENTAÇÃO DO TESTE DE SOFTWARE	4
3 ABORDAGEM DOS TESTES FUNCIONAIS	5
3.1 Definição e Conceito	5
3.2 Escopo e Objetivos Operacionais	5
3.3 Níveis e Tipos de Testes Funcionais	5
4 ABORDAGEM DOS TESTES NÃO FUNCIONAIS	6
4.1 Definição e Conceito	6
4.2 Principais Categorias Não Funcionais	6
5 ANÁLISE COMPARATIVA E COMPLEMENTARIDADE	6
6 CONSIDERAÇÕES FINAIS	7
REFERÊNCIAS	8
 
 
1 INTRODUÇÃO
No cenário contemporâneo de engenharia de software, a dependência global por aplicações robustas e eficientes tornou a etapa de testes um pilar imprescindível do ciclo de vida de desenvolvimento. O objetivo principal do processo de validação não se restringe apenas à busca por defeitos, mas envolve a verificação sistemática de que a solução entregue cumpre rigorosamente as especificações estipuladas e satisfaz as expectativas do usuário final.
Para assegurar uma avaliação ampla da aplicação, as atividades de teste dividem-se em duas abordagens complementares: os testes funcionais, centrados nos comportamentos operacionais e regras de negócio do sistema, e os testes não funcionais, que investigam o desempenho, a estabilidade e a experiência de uso. A integração contínua dessas duas vertentes é fundamental para mitigar falhas em ambientes de produção e proteger o valor comercial do produto.
2 FUNDAMENTAÇÃO DO TESTE DE SOFTWARE
O teste de software é conceituado como o processo de execução de uma aplicação com a finalidade expressa de identificar discrepâncias entre os resultados previstos pelas especificações e os resultados reais obtidos durante a operação. Trata-se de uma disciplina de controle de qualidade que atua preventivamente e corretivamente em diferentes etapas do desenvolvimento.
Compreender a extensão das atividades de validação exige a análise de seus objetivos estratégicos primordiais:
–  detectar defeitos de código e inconsistências de arquitetura antes do lançamento comercial;
–  comprovar o alinhamento rigoroso em relação aos requisitos de negócio estipulados;
–  elevar o nível de confiabilidade e a estabilidade operacional da solução;
–  reduzir os custos de manutenção tardia e os riscos de indisponibilidade em produção;
–  garantir a conformidade legal, regulatória e de segurança da informação.
3 ABORDAGEM DOS TESTES FUNCIONAIS
3.1 Definição e Conceito
Os testes funcionais focam na validação das ações, tarefas e saídas computacionais que o sistema deve executar. Em suma, essa vertente avalia a pergunta central: “o sistema faz o que deveria fazer?”. A estrutura do teste funcional baseia-se diretamente na especificação de requisitos e no mapeamento de fluxos de trabalho do usuário.
3.2 Escopo e Objetivos Operacionais
O propósito primário dos testes funcionais é assegurar que todos os recursos operacionais respondam adequadamente a entradas de dados variadas. Durante a execução, busca-se identificar cenários onde a aplicação:
–  omita a execução de um requisito explicitado;
–  retorne saídas numéricas ou lógicas incorretas para dados válidos;
–  permita o processamento indevido de entradas inválidas ou malformadas;
–  apresente falhas de navegação entre diferentes módulos e telas.
3.3 Níveis e Tipos de Testes Funcionais
A execução funcional desdobra-se em múltiplos níveis ao longo do ciclo de desenvolvimento:
–  teste de unidade: isolamento e validação de blocos mínimos de código, como funções ou métodos específicos;
–  teste de integração: verificação das interfaces de comunicação entre módulos ou serviços heterogêneos;
–  teste de sistema: avaliação completa do software em um ambiente integrado que simula a infraestrutura final;
–  teste de regressão: reexecução de suítes de teste para garantir que novas alterações de código não comprometeram recursos preexistentes;
–  teste de aceitação (UAT): validação final conduzida ou supervisionada pelos usuários finais para homologar a entrega.
4 ABORDAGEM DOS TESTES NÃO FUNCIONAIS
4.1 Definição e Conceito
Enquanto os testes funcionais examinam os comportamentos explícitos, os testes não funcionais analisam os atributos operacionais do sistema sob condições normais e estressantes. Esta abordagem responde à questão: “quão bem o sistema executa suas funções?”. Suas diretrizes estão fundamentadas em padrões internacionais de qualidade, como a norma ISO/IEC 25010.
4.2 Principais Categorias Não Funcionais
A avaliação de atributos não funcionais compreende diversas áreas especializadas:
–  desempenho e carga: mensuração do tempo de resposta, latência e consumo de recursos sob volumes normais e elevados de solicitações;
–  segurança da informação: identificação de vulnerabilidades, brechas de autenticação e falhas na proteção de dados sensíveis;
–  usabilidade e acessibilidade: avaliação do grau de facilidade de aprendizado, intuição da interface e conformidade com acessibilidade universal;
–  compatibilidade: garantia de comportamento uniforme em múltiplos navegadores, sistemas operacionais e plataformas de hardware;
–  resiliência e confiabilidade: verificação da capacidade do sistema de manter o funcionamento contínuo e se recuperar de falhas inesperadas.
5 ANÁLISE COMPARATIVA E COMPLEMENTARIDADE
A eficácia da garantia de qualidade reside no equilíbrio estratégico entre os testes funcionais e não funcionais. Ambas as modalidades abordam dimensões distintas e essenciais para a sustentabilidade de uma aplicação.
A título de exemplo, em um ecossistema de comércio eletrônico:
–  a perspectiva funcional atesta se a regra de cálculo do frete e o processamento de pagamento via cartão ocorrem com exatidão;
–  a perspectiva não funcional comprova se o checkout consegue processar dez mil transações simultâneas em períodos festivos sem quedas de servidor ou tempos excessivos de espera.
Portanto, a negligência de qualquer um dos eixos acarreta prejuízos significativos: um sistema funcionalmente impecável torna-se inútil se sua resposta for lenta demais, enquanto um sistema extremamente rápido e seguro falhará se entregar dados errôneos.
6 CONSIDERAÇÕES FINAIS
A implementação rigorosa de um plano de testes abrangente é vital para alcançar o sucesso no desenvolvimento de sistemas contemporâneos. A diferenciação clara entre as metas funcionais e não funcionais permite o planejamento correto de recursos, ferramentas de automação e ambientes de homologação.
Conclui-se que a qualidade de um produto de software é um atributo multidimensional. A aplicação conjunta de testes funcionais e não funcionais assegura não apenas que o software cumpra sua missão pretendida, mas que o faça com estabilidade, segurança e uma experiência satisfatória para o usuário final.
REFERÊNCIAS
INTERNATIONAL ORGANIZATION FOR STANDARDIZATION. ISO/IEC 25010:2023: Systems and software engineering — Systems and software Quality Requirements and Evaluation (SQuaRE) — Product quality model. Geneva: ISO, 2023. Disponível em: https://www.iso.org/standard/78176.html. Acesso em: 1 set. 2026.
INTERNATIONAL SOFTWARE TESTING QUALIFICATIONS BOARD. ISTQB Glossary: Functional Testing. [S. l.]: ISTQB, 2026. Disponível em: https://istqb-glossary.page/pt/teste-funcional/. Acesso em: 1 set. 2026.
INTERNATIONAL SOFTWARE TESTING QUALIFICATIONS BOARD. ISTQB Glossary: Non-Functional Testing. [S. l.]: ISTQB, 2026. Disponível em: https://istqb-glossary.page/pt/teste-nao-funcional/. Acesso em: 1 set. 2026.
