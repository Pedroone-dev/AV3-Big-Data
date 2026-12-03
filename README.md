# Análise Exploratória dos Dados — Brazilian E-Commerce Public Dataset by Olist

## 1. Sobre o projeto

O presente projeto tem como objetivo analisar a experiência dos consumidores no comércio eletrônico brasileiro, utilizando o conjunto de dados público **Brazilian E-Commerce Public Dataset by Olist**, disponibilizado na plataforma Kaggle.

A análise busca compreender diferentes aspectos relacionados ao processo de compra, com destaque para os prazos de entrega, as avaliações dos consumidores, os valores dos pedidos e a possível relação entre atrasos nas entregas e a satisfação dos clientes.

Para isso, foram utilizados arquivos CSV que armazenam informações sobre pedidos, itens, pagamentos, avaliações e clientes. Como essas informações estão distribuídas em diferentes tabelas, foi necessário realizar procedimentos de exploração, tratamento e integração dos dados antes de iniciar as análises.

**Fonte dos dados:** [Brazilian E-Commerce Public Dataset by Olist — Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

## 2. Tecnologias utilizadas

O projeto foi desenvolvido em Python, utilizando as seguintes bibliotecas:

| Tecnologia | Aplicação no projeto |
|---|---|
| Python | Linguagem utilizada no desenvolvimento do script. |
| Pandas | Leitura, manipulação, tratamento, agregação e integração dos dados. |
| NumPy | Operações numéricas e apoio aos cálculos estatísticos. |
| Matplotlib | Construção dos gráficos e visualizações. |
| Seaborn | Criação e configuração de visualizações estatísticas. |

## 3. Estrutura do projeto

A organização dos arquivos segue a seguinte estrutura:

```text
Projeto-Olist/
│
├── Analise.py
│
├── Data/
│   ├── olist_orders_dataset.csv
│   ├── olist_order_items_dataset.csv
│   ├── olist_order_reviews_dataset.csv
│   ├── olist_order_payments_dataset.csv
│   └── olist_customers_dataset.csv
│
├── Resultados/
│   ├── graficos/
│   └── tabelas/
│
└── requirements.txt
```

**Descrição dos diretórios:**

- `Analise.py`: script principal responsável pela execução de todas as etapas do projeto.
- `Data/`: contém os arquivos CSV originais utilizados na análise.
- `Resultados/graficos/`: armazena as imagens dos gráficos gerados pelo código.
- `Resultados/tabelas/`: armazena as tabelas processadas e os resultados estatísticos exportados em CSV.
- `requirements.txt`: registra as bibliotecas necessárias para executar o projeto.

A tabela de clientes é utilizada como arquivo complementar para a análise geográfica.

## 4. Como executar o projeto

### 4.1. Pré-requisitos

Para executar o projeto, é necessário ter instalado:

- Python 3;
- Visual Studio Code ou outro editor de código;
- Bibliotecas Pandas, NumPy, Matplotlib e Seaborn.

### 4.2. Obtenção dos dados

1. Acesse o [dataset Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) na plataforma Kaggle.
2. Faça o download do conjunto de dados.
3. Extraia os arquivos CSV.
4. Coloque os arquivos utilizados pelo projeto dentro da pasta `Data/`, respeitando os nomes esperados pelo script.

Os arquivos de dados não precisam ser armazenados diretamente no GitHub caso seu tamanho dificulte o versionamento. Nesse caso, disponibilize o link original do Kaggle e as instruções para obtenção.

### 4.3. Instalação das dependências

Abra o terminal na pasta principal do projeto e execute:

```bash
pip install -r requirements.txt
```

Esse comando instala as bibliotecas necessárias para o funcionamento do script.

Caso não exista um arquivo `requirements.txt`, ele deverá conter:

```text
pandas
numpy
matplotlib
seaborn
```

### 4.4. Execução do código

Após organizar os arquivos e instalar as dependências, execute o script principal pelo terminal:

```bash
python Analise.py
```

O código realiza automaticamente as etapas de carregamento, exploração, tratamento, integração e análise dos dados.

Ao longo da execução, são gerados arquivos CSV e imagens PNG, organizados nas pastas de resultados.

**Importante:** mantenha a estrutura de diretórios apresentada neste README para que os caminhos utilizados pelo script encontrem os arquivos corretamente.

## 5. Funcionamento do código — Analise.py

O script `Analise.py` concentra as operações de processamento e análise dos dados. Sua execução está organizada em etapas, desde a leitura dos arquivos originais até a exportação dos resultados.

### 5.1. Importação das bibliotecas e organização dos diretórios

Inicialmente, o código importa as bibliotecas necessárias para o processamento:

- `pandas`: manipulação e análise das tabelas;
- `numpy`: operações numéricas;
- `matplotlib`: geração dos gráficos;
- `seaborn`: visualizações estatísticas;
- `pathlib`: organização e criação dos caminhos dos arquivos.

Em seguida, são definidos os diretórios utilizados no projeto, incluindo as pastas de dados, gráficos e tabelas. Caso necessário, as pastas de resultados são criadas automaticamente.

### 5.2. Carregamento dos arquivos CSV

Nesta etapa, o Pandas é utilizado para carregar os arquivos CSV para estruturas chamadas DataFrames.

São importadas as tabelas de pedidos, itens, avaliações e pagamentos. A tabela de clientes é carregada como informação complementar, quando disponível.

Cada DataFrame representa uma das tabelas originais do conjunto de dados e contém informações específicas sobre as operações de comércio eletrônico.

### 5.3. Exploração e diagnóstico da qualidade dos dados

Após o carregamento, o código realiza uma inspeção inicial das tabelas.

São verificadas informações como:

- Quantidade de registros e colunas;
- Tipos de dados de cada variável;
- Existência de registros duplicados;
- Quantidade de valores ausentes;
- Memória aproximada ocupada pelos DataFrames.

Essas informações permitem compreender a estrutura dos arquivos e identificar possíveis problemas de qualidade que precisam ser considerados durante o processamento.

Os resultados dessa etapa são organizados em tabelas CSV para consulta posterior.

### 5.4. Tratamento e preparação dos dados

Com a estrutura das tabelas conhecida, o código realiza os ajustes necessários para permitir as operações estatísticas.

As colunas relacionadas a datas são convertidas para formatos apropriados, enquanto os campos numéricos são preparados para os cálculos.

Também é realizado o tratamento de registros repetidos pelo identificador `order_id` na tabela principal de pedidos, mantendo uma estrutura com um registro por pedido.

Os valores ausentes são avaliados de acordo com a finalidade de cada variável, evitando a exclusão indiscriminada de informações que ainda podem ser utilizadas nas análises.

### 5.5. Agregação e integração das tabelas

Como um mesmo pedido pode possuir diversos itens, pagamentos e registros associados, é necessário agrupar essas informações antes de realizar a integração.

O código utiliza o identificador `order_id` para agrupar os registros das diferentes tabelas.

São realizadas as seguintes operações:

- **Itens:** agregação dos valores dos produtos e do frete por pedido.
- **Pagamentos:** consolidação dos valores registrados na tabela de pagamentos por pedido.
- **Avaliações:** cálculo da média das notas disponíveis para cada pedido.

Após essas operações, as tabelas resumidas são integradas à tabela principal de pedidos utilizando o identificador `order_id`.

Quando disponível, a tabela de clientes também é incorporada, permitindo acrescentar informações geográficas.

Ao final, são exportados dois arquivos principais:

- `dados_integrados.csv`: reúne as informações consolidadas por pedido.
- `pedidos_entregues.csv`: contém o recorte dos pedidos com entrega concluída, utilizado nas análises de prazos.

A agregação evita que pedidos com múltiplos itens ou pagamentos tenham seus valores multiplicados indevidamente durante a integração.

### 5.6. Construção dos indicadores

Com a base integrada, o código calcula variáveis que permitem investigar diferentes aspectos da experiência do consumidor.

Os principais indicadores são:

| Indicador | Descrição |
|---|---|
| Valor dos produtos | Soma dos valores dos itens associados ao pedido. |
| Valor do frete | Soma dos valores de frete associados ao pedido. |
| Valor total | Soma do valor dos produtos com o frete. |
| Valor dos pagamentos | Valores consolidados a partir dos registros de pagamento. |
| Tempo de entrega | Diferença, em dias, entre a aprovação do pedido e a entrega ao consumidor. |
| Situação da entrega | Classificação do pedido como entregue no prazo ou atrasado, considerando a data estimada. |
| Avaliação média | Média das notas associadas ao pedido. |

Esses indicadores são utilizados nas etapas posteriores para produzir comparações e identificar padrões nos dados.

### 5.7. Análise estatística dos prazos de entrega

Nesta etapa, o código investiga o comportamento dos prazos de entrega.

São calculadas medidas estatísticas descritivas, como média, mediana, desvio padrão, valores mínimo e máximo e quartis.

Também são gerados gráficos para representar a distribuição dos tempos de entrega e a comparação entre pedidos entregues dentro e fora do prazo estimado.

O objetivo é identificar concentrações de pedidos, variações nos prazos e possíveis ocorrências de entregas muito demoradas.

### 5.8. Análise das avaliações dos consumidores

O código utiliza os registros de avaliações para investigar os níveis de satisfação associados aos pedidos.

São calculadas medidas como média, mediana e moda, além da geração de gráficos que representam a distribuição das notas.

As avaliações são agrupadas por `order_id`, utilizando a média das notas disponíveis para cada pedido.

Essa organização permite observar a distribuição geral das avaliações e utilizar os resultados em comparações com outras variáveis.

### 5.9. Análise financeira dos pedidos

Nesta etapa, são investigados os valores dos produtos, os custos de frete e os valores registrados nos pagamentos.

São utilizadas medidas estatísticas e visualizações para observar a distribuição dos valores e identificar possíveis relações entre o preço dos produtos e o custo do frete.

O valor total calculado pela soma dos produtos e do frete é mantido separado dos valores efetivamente registrados na tabela de pagamentos, pois representam indicadores diferentes.

### 5.10. Relação entre atrasos e avaliações

Uma das principais análises do projeto consiste em investigar se existe diferença entre as avaliações dos pedidos entregues dentro do prazo e daqueles que apresentaram atraso.

Para isso, os pedidos são separados em dois grupos, conforme a situação da entrega.

Em seguida, são calculadas medidas como média e mediana das avaliações, além da quantidade de pedidos em cada grupo.

Os resultados são utilizados para construir comparações entre os grupos e verificar possíveis associações entre o cumprimento dos prazos e a satisfação dos consumidores.

Essa análise não permite estabelecer causalidade, mas contribui para compreender como o desempenho logístico pode estar relacionado à experiência de compra.

### 5.11. Análise geográfica

Quando o arquivo de clientes está disponível, o código utiliza as informações de localização para investigar a distribuição geográfica dos pedidos.

São contabilizados os pedidos associados aos diferentes estados brasileiros e identificados os dez estados com maior volume.

Os resultados são organizados em tabelas e gráficos de barras, permitindo visualizar a concentração geográfica dos consumidores.

## 6. Resultados gerados

Após a execução do script, os resultados são organizados em duas categorias principais:

**Tabelas — `Resultados/tabelas/`**

Contêm informações sobre a exploração inicial, valores ausentes, dados integrados e estatísticas utilizadas nas análises.

**Gráficos — `Resultados/graficos/`**

Contêm as visualizações produzidas durante o processamento, incluindo distribuições de valores, prazos de entrega, avaliações e comparações entre grupos.

Esses arquivos servem como base para a interpretação dos resultados apresentada no relatório da AV3.

## 7. Considerações finais

O projeto foi desenvolvido para investigar diferentes fatores relacionados à experiência do consumidor no comércio eletrônico brasileiro, considerando aspectos financeiros, logísticos, geográficos e de satisfação.

A utilização do Python permitiu automatizar o processo de carregamento, exploração, tratamento, integração e análise dos dados, organizando as informações originalmente distribuídas em diferentes arquivos.

A combinação das tabelas e dos indicadores possibilitou investigar padrões nos valores dos pedidos, nos prazos de entrega e nas avaliações dos consumidores, com atenção especial à possível relação entre atrasos e satisfação.

Dessa forma, o projeto demonstra a aplicação de técnicas de análise exploratória e estatística para transformar dados de comércio eletrônico em informações que podem apoiar a compreensão de problemas de negócio.

## 8. Referências

OLIST. Brazilian E-Commerce Public Dataset by Olist. Kaggle. Disponível em: https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce. Acesso em: [inserir data de acesso].

Documentação oficial das bibliotecas utilizadas:

- [Pandas](https://pandas.pydata.org/docs/)
- [NumPy](https://numpy.org/doc/)
- [Matplotlib](https://matplotlib.org/stable/users/index.html)
- [Seaborn](https://seaborn.pydata.org/)
