# MVP — Análise de Dados e Boas Práticas

## Análise exploratória dos fatores associados à eficiência de combustível dos automóveis

Projeto desenvolvido para a disciplina de Análise de Dados e Boas Práticas da Pós-Graduação em Ciência de Dados e Analytics da PUC-Rio.

**Autora:** Maria Clarice Bezerra Feitosa

## 1. Objetivo

Investigar a relação entre as características dos automóveis e sua eficiência de combustível, por meio de técnicas de análise exploratória, estatística descritiva, visualização e pré-processamento de dados.

## 2. Base de dados

A base Auto MPG foi disponibilizada pelo UCI Machine Learning Repository e contém informações históricas sobre automóveis.

- Registros: 398
- Variáveis: 9
- Período: 1970 a 1982
- Licença: Creative Commons Attribution 4.0
- Fonte: https://archive.ics.uci.edu/dataset/9/auto-mpg

## 3. Hipóteses investigadas

- H1: Automóveis com maior peso apresentam menor eficiência de combustível?
- H2: Automóveis com maior número de cilindros apresentam menor eficiência de combustível?

## 4. Metodologia

O desenvolvimento do projeto foi organizado nas seguintes etapas:

1. Definição do problema e das hipóteses.
2. Obtenção e carregamento dos dados.
3. Verificação da qualidade dos dados.
4. Análise estatística descritiva.
5. Visualização das distribuições e relações entre variáveis.
6. Tratamento de valores ausentes.
7. Identificação de possíveis valores extremos.
8. Comparação entre alternativas de pré-processamento.
9. Validação da base preparada.
10. Interpretação dos resultados e conclusão.

## 5. Principais resultados numéricos

| Indicador | Resultado |
|---|---|
| Eficiência média | 23,51 mpg |
| Correlação entre peso e MPG | -0,832 |
| Média MPG — 4 cilindros | 29,29 |
| Média MPG — 6 cilindros | 19,99 |
| Média MPG — 8 cilindros | 14,96 |

## 6. Pré-processamento

| Indicador | Base original | Base preparada |
|---|---:|---:|
| Registros | 398 | 398 |
| Variáveis | 9 | 9 |
| Valores ausentes | 6 | 0 |
| Linhas duplicadas | 0 | 0 |

## 7. Tecnologias utilizadas

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- GitHub

## 8. Estrutura do repositório

- MVP_Analise_de_Dados.ipynb — Notebook completo do projeto.
- auto-mpg.data — Base original utilizada na análise.
- README.md — Documentação do repositório.

## 9. Instruções de execução

1. Acesse o notebook pelo link do Google Colab.
2. Se necessário, salve uma cópia no Google Drive.
3. Execute todas as células em ordem.
4. Os dados serão carregados diretamente deste repositório.

[Abrir notebook no Google Colab](https://colab.research.google.com/drive/1pEuhtS7tRoFjXL_lV4vwPuxzZnYCOqxT)

## 10. Referência

QUINLAN, R. Auto MPG. UCI Machine Learning Repository, 1993.

DOI: https://doi.org/10.24432/C5859H

