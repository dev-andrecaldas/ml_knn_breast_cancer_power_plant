# Algoritmo k-NN para Classificação e Regressão

Projeto desenvolvido para a disciplina **Introdução ao Aprendizado de Máquina (ENGG67)** do Departamento de Engenharia Elétrica e de Computação da **Universidade Federal da Bahia (UFBA)**, ministrada pelo Prof. Dr. Antônio C. L. Fernandes Jr.

O repositório reúne a implementação, validação e análise crítica do algoritmo **k-Nearest Neighbors (k-NN)** aplicado a dois problemas clássicos de aprendizado supervisionado: **classificação binária** (diagnóstico de câncer de mama) e **regressão** (geração de energia elétrica em usina termelétrica).

---

## Problemas Abordados

### 1. Classificação — Breast Cancer Wisconsin (Diagnostic)

- **Fonte:** [UCI Machine Learning Repository (ID 17)](https://archive.ics.uci.edu/dataset/17/breast+cancer+wisconsin+diagnostic)
- **Dataset:** 569 amostras e 30 atributos numéricos contínuos extraídos de exames de punção aspirativa por agulha fina (PAAF), com duas classes: Benigno (`B`, 62,74%) e Maligno (`M`, 37,26%).
- **Pipeline implementado:**
  - Análise exploratória inicial (estatísticas descritivas e distribuição de classes);
  - Divisão estratificada em treino (80%) e teste (20%) com `random_state=42`;
  - Padronização com `StandardScaler` ajustado exclusivamente no conjunto de treino para evitar vazamento de dados (*data leakage*);
  - Ajuste do hiperparâmetro $k \in [1, 30]$ via validação cruzada *5-fold* e gráfico das curvas de erro de treino vs. validação;
  - Avaliação no conjunto de teste com **Acurácia, Precisão, Recall, F1-Score e Matriz de Confusão**, priorizando o *Recall* da classe maligna (`M`);
  - Análise do impacto da **maldição da dimensionalidade** usando redução via PCA (1 e 4 componentes);
  - Comparação entre ponderação uniforme (`uniform`) e ponderação pelo inverso da distância (`distance`).

### 2. Regressão — Combined Cycle Power Plant

- **Fonte:** [UCI Machine Learning Repository (ID 294)](https://archive.ics.uci.edu/dataset/294/combined+cycle+power+plant)
- **Dataset:** 9.568 observações de uma usina termelétrica de ciclo combinado, com 4 variáveis ambientais preditoras (`AT`, `V`, `AP`, `RH`) e a produção líquida horária de energia elétrica (`PE`, em MW) como variável alvo.
- **Pipeline implementado:**
  - Análise exploratória inicial (estatísticas descritivas e matriz de correlação);
  - Divisão em treino (80% — 7.654 amostras) e teste (20% — 1.914 amostras) com `random_state=42`;
  - Padronização das variáveis com `StandardScaler` ajustado apenas no conjunto de treino;
  - Ajuste do hiperparâmetro $k \in [1, 30]$ via validação cruzada *5-fold* com curva de MSE de treino vs. validação;
  - Avaliação no conjunto de teste com **MSE, RMSE, MAE e $R^2$**, acompanhada de gráfico de dispersão Real vs. Predito;
  - Comparação entre `weights='uniform'` e `weights='distance'`.

---

## Resultados Obtidos

| Tarefa | Dataset | $k$ Ótimo | Principais Métricas no Teste |
| :--- | :--- | :---: | :--- |
| Classificação | Breast Cancer Wisconsin | `[3]` | Acurácia: `[0.9386]` \| Precisão: `[0.9730]` \| Recall: `[0.8571]` \| F1: `[0.9114]` |
| Regressão | Combined Cycle Power Plant | `4` | MSE: `13.7134` \| RMSE: `3.7032 MW` \| MAE: `2.6393 MW` \| $R^2$: `0.9527` |


---

## Tecnologias Utilizadas

- **Python 3**
- **Jupyter Notebook** (VS Code / Google Colab)
- **NumPy** e **Pandas** — manipulação e análise estatística dos dados
- **Matplotlib** e **Seaborn** — visualização de gráficos, matriz de confusão e mapas de calor
- **Scikit-learn** — pré-processamento, validação cruzada (*k-fold*), PCA, `KNeighborsClassifier`, `KNeighborsRegressor` e métricas de avaliação
- **ucimlrepo** — carregamento direto das bases de dados do repositório da UCI

---

## Estrutura do Repositório

```text
.
├── IAM_AVA02_Andredasilva_BrianPaixao_LeandroGabriel.ipynb
├── .gitignore
└── README.md
```

---

## Como Executar Localmente (VS Code)

1. Clone o repositório:
   ```bash
   git clone [https://github.com/dev-andrecaldas/ml_knn_breast_cancer_power_plant.git](https://github.com/dev-andrecaldas/ml_knn_breast_cancer_power_plant.git)
   cd ml_knn_breast_cancer_power_plant
   ```

2. Crie e ative um ambiente virtual:
   ```powershell
   python -m venv .venv
   # Windows (PowerShell)
   .venv\Scripts\Activate.ps1
   # Linux / macOS
   source .venv/bin/activate
   ```

3. Instale as dependências:
   ```bash
   pip install ipykernel numpy pandas matplotlib seaborn scikit-learn ucimlrepo
   ```

4. Abra a pasta do projeto no **VS Code** (com as extensões **Python** e **Jupyter** instaladas), selecione o kernel do `.venv` no canto superior direito do arquivo `IAM_AVA02_Andredasilva_BrianPaixao_LeandroGabriel.ipynb` e clique em **Run All**.

---

## Autores

- **André da Silva Caldas Chagas** — [GitHub](https://github.com/dev-andrecaldas)
- **Brian Paranhos da Paixão**
- **Leandro Gabriel dos Santos**
