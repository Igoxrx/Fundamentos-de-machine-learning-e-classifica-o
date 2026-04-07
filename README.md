# Fundamentos de Machine Learning e Classificação

## Resumo

Este repositório reúne uma série de experimentos e estudos focados em Aprendizado de Máquina Supervisionado, com ênfase em problemas de classificação. O conteúdo abrange desde a preparação e exploração de dados até a aplicação de técnicas de redução de dimensionalidade e a comparação rigorosa de diferentes algoritmos. O objetivo principal é demonstrar o ciclo de avaliação de modelos, analisando como diferentes parâmetros e métricas de distância influenciam os resultados finais.

## Conteúdo do Repositório

O projeto é composto por notebooks que abordam os seguintes tópicos:

* **Comparativo de Modelos e PCA:** Análise de como a redução de dimensionalidade via Principal Component Analysis (PCA) impacta a performance de diferentes classificadores.
* **Avaliação de Modelos e Distâncias:** Estudo aprofundado sobre métricas de avaliação e o comportamento de algoritmos baseados em vizinhança e distâncias.
* **Modelos SVM e Random Forest:** Implementação e ajuste de hiperparâmetros para algoritmos de Support Vector Machines e florestas aleatórias, focando em robustez e acurácia.

## Dependências e Requisitos

* **Linguagem:** Python 3.x.
* **Bibliotecas Principais:**
    * `scikit-learn`: Para implementação dos modelos de ML, pré-processamento e métricas.
    * `pandas` e `numpy`: Para manipulação e tratamento de estruturas de dados.
    * `matplotlib` e `seaborn`: Para visualização de dados e matrizes de confusão.
* **Ambiente:** Jupyter Notebook ou Google Colab.

## Instruções de Instalação e Execução

Para explorar os notebooks localmente, siga estas etapas:

1.  **Clone o repositório:**
    ```bash
    git clone https://github.com/Igoxrx/Fundamentos-ML-Classificacao.git
    ```

2.  **Instale as dependências:**
    ```bash
    pip install pandas numpy scikit-learn matplotlib seaborn notebook
    ```

3.  **Inicie o ambiente:**
    ```bash
    jupyter notebook
    ```

4.  **Acesse os arquivos:**
    Abra qualquer um dos arquivos `.ipynb` para visualizar as análises e executar as células de código.

## Exemplo de Fluxo de Trabalho

Os notebooks seguem um padrão estruturado de análise:

1.  **Carregamento e Limpeza:** Tratamento de valores ausentes e normalização de escalas.
2.  **Redução de Dimensionalidade:** Aplicação de PCA para visualização ou otimização.
3.  **Treinamento:** Divisão entre conjuntos de treino e teste.
4.  **Avaliação:** Geração de relatórios de classificação, incluindo Precisão, Recall, F1-Score e Matriz de Confusão.

---

## Licença

Este projeto foi desenvolvido para fins acadêmicos e de composição de portfólio pessoal.
