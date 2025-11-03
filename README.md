# ProjetoMLclaudio

# Projeto Final - Fundamentos de Machine Learning I

##  Problema Abordado

Neste projeto, buscamos prever o nível de condicionamento físico (fitness_level) de indivíduos com base em variáveis fisiológicas e comportamentais registradas por dispositivos de monitoramento de saúde e atividade física. A base utilizada foi retirada do Kaggle e contém dados detalhados sobre atividades, sono, hidratação, frequência cardíaca, entre outros.

##  Base de Dados

* Dataset: [FitLife Health and Fitness Tracking Dataset](https://www.kaggle.com/datasets/jijagallery/fitlife-health-and-fitness-tracking-dataset)
* Linhas utilizadas: 3.000 amostras
* Colunas: 22 variáveis (idade, gênero, tipo de atividade, calorias queimadas, horas de sono, etc)

##  Objetivo

Construir modelos de regressão capazes de prever a variável `fitness_level`, utilizando técnicas de aprendizado supervisionado. A ideia é auxiliar na estimativa do nível de condicionamento físico a partir de dados diários monitorados.

## Etapas Realizadas

### 1. Importação de Bibliotecas

Importação das principais bibliotecas para análise de dados, visualização e Machine Learning (Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn).

### 2. Carregamento da Base de Dados

Foi utilizado o `kagglehub` para importar diretamente o dataset do repositório do Kaggle.

### 3. Análise Exploratória (EDA)

* Verificação de dados ausentes e tratamento da coluna `health_condition`
* Visualizações: boxplots, histogramas, correlações com heatmap
* Redução da base para 3.000 linhas visando desempenho

### 4. Pré-processamento

* Criação de pipeline com `ColumnTransformer`
* Aplicado `OneHotEncoder` para variáveis categóricas e `StandardScaler` para numéricas
* Exclusão de variáveis irrelevantes (ID e data)

### 5. Treinamento e Teste

* Separado em treino e teste (80/20)
* Aplicado modelo de Regressão Linear e Random Forest
* Utilizado `Cross-Validation` para avaliar consistência

### 6. Otimização

* Utilizado `RandomizedSearchCV` para ajuste fino de hiperparâmetros do Random Forest

### 7. Avaliação de Modelos

* Métricas utilizadas: RMSE, R² e MAE
* O modelo de Regressão Linear apresentou menor RMSE, mas Random Forest mostrou resultado competitivo após otimização

## Conclusão

O modelo de Regressão Linear se mostrou mais adequado neste caso específico, com RMSE de 0.53. O Random Forest, após ajuste de hiperparâmetros, alcançou RMSE de 1.01. Ambos os modelos conseguem prever o nível de condicionamento com boa precisão.

O projeto cumpre as exigências propostas, passando por todas as etapas da pipeline de Machine Learning, utilizando uma base real, com mais de 1000 amostras, e explorando ferramentas ensinadas em aula.

---

Claudio Roberto Schmidt
Turma 1486 - AdaTech


