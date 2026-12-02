# Análise Exploratória dos Dados — Brazilian E-Commerce Public Dataset by Olist

## 1. Introdução

O presente projeto tem como objetivo analisar a experiência dos consumidores no comércio eletrônico brasileiro, utilizando o conjunto de dados público Brazilian E-Commerce Public Dataset by Olist, disponibilizado na plataforma Kaggle.

A análise busca compreender diferentes aspectos relacionados ao processo de compra, com destaque para os prazos de entrega, as avaliações dos consumidores, os valores dos pedidos e a possível relação entre atrasos nas entregas e a satisfação dos clientes.

Para isso, foram utilizados arquivos CSV que armazenam informações sobre pedidos, produtos, pagamentos, avaliações e clientes. Como essas informações estão distribuídas em diferentes tabelas, foi necessário realizar procedimentos de tratamento, organização e integração dos dados antes de iniciar as análises.

## 2. Carregamento e exploração dos dados

Inicialmente, os arquivos foram importados utilizando a biblioteca Pandas, responsável pela manipulação e organização dos dados em Python.

Após o carregamento, foi realizada uma exploração inicial das tabelas, verificando a quantidade de registros, o número de colunas, os tipos de dados, a existência de registros duplicados e a presença de valores ausentes.

Também foi observada a quantidade aproximada de memória ocupada pelas tabelas carregadas. Essas verificações tiveram como finalidade conhecer a estrutura do conjunto de dados e identificar possíveis problemas que poderiam comprometer as etapas seguintes.

As informações encontradas nessa etapa foram organizadas em tabelas CSV, permitindo documentar a estrutura dos arquivos e a ocorrência de valores ausentes.

## 3. Tratamento e integração dos dados

Após a exploração inicial, foi realizada a preparação dos dados para possibilitar análises conjuntas.

As colunas relacionadas a datas foram convertidas para o formato adequado, enquanto os campos financeiros e as avaliações foram tratados como valores numéricos. Também foram removidos identificadores de pedidos duplicados na tabela principal.

Em seguida, as informações de itens, pagamentos e avaliações foram agrupadas pelo identificador do pedido. Esse procedimento permitiu reunir informações que originalmente estavam distribuídas em diferentes registros e tabelas.

Posteriormente, as tabelas foram integradas utilizando identificadores em comum, principalmente o campo order_id. Quando disponível, a tabela de clientes também foi incorporada, permitindo acrescentar informações geográficas, como cidade e estado.

Durante essa etapa, foram criadas novas variáveis para auxiliar as análises, incluindo o tempo de entrega em dias, a identificação de entregas atrasadas e o valor total dos produtos somado ao frete.

Ao final do processo, foram geradas uma base integrada e uma tabela contendo somente os pedidos com status de entrega concluída.

## 4. Análise dos prazos de entrega

A análise dos prazos de entrega teve como finalidade compreender o tempo necessário para que os pedidos chegassem aos consumidores.

Foram utilizadas medidas estatísticas descritivas, como média, mediana, desvio padrão, valores mínimo e máximo e quartis, permitindo observar o comportamento geral dos prazos.

Além disso, foram produzidos gráficos para visualizar a distribuição dos tempos de entrega e comparar a quantidade de pedidos entregues dentro do prazo estimado com aqueles que apresentaram atraso.

Essa etapa permite avaliar o comportamento da logística de entrega e identificar possíveis dificuldades relacionadas ao cumprimento dos prazos informados aos consumidores.

## 5. Análise das avaliações dos consumidores

Nesta etapa, foram analisadas as notas atribuídas pelos consumidores aos pedidos.

Foram calculadas a média, a mediana e a moda das avaliações, além de ser elaborado um gráfico para demonstrar a distribuição das notas.

O objetivo foi compreender o comportamento das avaliações e observar quais níveis de satisfação aparecem com maior frequência no conjunto de dados.

As avaliações foram agrupadas por pedido, utilizando a média das notas disponíveis para cada identificador. Dessa forma, a análise considera a avaliação média associada a cada pedido integrado.

## 6. Análise dos valores dos pedidos

A análise financeira teve como objetivo compreender os valores envolvidos nas compras realizadas na plataforma.

Foram considerados o valor dos produtos, o custo do frete e o valor total dos pagamentos registrados para cada pedido.

Por meio de medidas estatísticas e representações gráficas, buscou-se observar a distribuição dos valores dos produtos e identificar possíveis padrões na relação entre o preço dos produtos e o custo do frete.

Essa etapa contribui para compreender características financeiras dos pedidos e a composição dos valores envolvidos nas compras.

## 7. Relação entre atrasos nas entregas e satisfação dos consumidores

Uma das principais etapas do projeto consiste em investigar a possível relação entre o cumprimento dos prazos de entrega e as avaliações dos consumidores.

Para isso, os pedidos foram separados em dois grupos: aqueles entregues dentro do prazo estimado e aqueles entregues com atraso.

Em seguida, foram calculadas a média e a mediana das avaliações de cada grupo, além da quantidade de pedidos considerados em cada situação.

Os resultados dessa comparação permitem observar se existe diferença entre as avaliações associadas aos pedidos entregues no prazo e aqueles que sofreram atrasos.

Essa análise é relevante para o tema do projeto, pois permite investigar uma possível associação entre o desempenho logístico e a percepção dos consumidores sobre a experiência de compra. Entretanto, a comparação não é suficiente para estabelecer uma relação de causa e efeito.

## 8. Análise geográfica dos pedidos

A análise geográfica foi realizada utilizando os estados informados no cadastro dos clientes.

O procedimento contabilizou a quantidade de pedidos associados a cada estado e identificou os dez estados com maior volume de pedidos.

Os resultados foram organizados em uma tabela e em um gráfico de barras, permitindo visualizar a distribuição geográfica das compras.

Essa análise auxilia na compreensão da concentração dos consumidores e da distribuição dos pedidos entre as diferentes unidades federativas brasileiras.

## 9. Considerações gerais

O processo de análise foi desenvolvido em Python, utilizando principalmente as bibliotecas Pandas, NumPy, Matplotlib e Seaborn.

As etapas foram organizadas em um único script, responsável pelo carregamento, exploração, tratamento, integração e análise dos dados. Os resultados foram exportados em formatos CSV e PNG, facilitando sua utilização na documentação e apresentação do projeto.

De maneira geral, a análise foi estruturada para investigar diferentes fatores que compõem a experiência do consumidor no comércio eletrônico, considerando aspectos logísticos, financeiros, geográficos e de satisfação.

A integração dessas informações possibilita uma visão mais ampla do comportamento dos pedidos e fornece elementos para investigar a relação entre a qualidade das entregas e a avaliação dos consumidores.
