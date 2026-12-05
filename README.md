# 💳 Credit Score Predictor: Modelagem de Risco com Árvore de Decisão

![Machine Learning](https://img.shields.io/badge/Machine%20Learning-Scikit--Learn-blue?style=for-the-badge&logo=scikit-learn)
![Python](https://img.shields.io/badge/Python-3.8+-yellow?style=for-the-badge&logo=python)
![GitHub](https://img.shields.io/badge/GitHub-README-success?style=for-the-badge&logo=github)

Bem-vindo ao repositório do projeto **Credit Score Predictor**! Aqui aplicamos algoritmos de classificação para resolver um dos desafios mais cruciais do setor financeiro: avaliar de forma automatizada e justa o risco de concessão de crédito para novos clientes.

---

## 🎯 O Desafio

O objetivo principal deste projeto foi construir e comparar modelos de Inteligência Artificial capazes de classificar o perfil de crédito dos clientes em três categorias distintas:
* **Baixo Risco (0)** 🟢
* **Médio Risco (1)** 🟡
* **Alto Risco (2)** 🔴

---

## 🛠️ O Caminho Percorrido (Pipelines do Projeto)

### 📦 Fase 1: Engenharia de Dados (Módulo 17)
* **Tratamento Inicial:** Limpeza de dados nulos e formatação das variáveis numéricas.
* **Preparação Teórica:** Codificação de atributos categóricos (`One-Hot Encoding` e mapeamento ordinal).
* **Equilíbrio Perfeito:** Como os dados originais apresentavam forte desbalanceamento, aplicamos técnicas de balanceamento de classes na base de treinamento para que o modelo aprenda de maneira justa e sem viés.

### 🔬 Fase 2: Primeiro Experimento - Naive Bayes (Módulo 20)
* Testamos o algoritmo probabilístico **Naive Bayes**.
* **Desafio Encontrado:** O modelo atingiu apenas **51.52% de acurácia** no teste, pois assume de forma ingênua que as variáveis não têm nenhuma correlação entre si (o que não é verdade na vida real de finanças!).

### 🌳 Fase 3: A Solução com Árvore de Decisão (Módulo 21)
* Treinamos um classificador de **Árvore de Decisão** utilizando o critério de **Gini**.
* **Resultados Iniciais:** 
  * **Acurácia de Treino:** `100.00%` (Overfitting natural inicial)
  * **Acurácia de Teste:** `93.94%` (Excelente generalização em dados reais!)

---

## 📊 Inteligência Visual & Descobertas Críticas

Ao analisarmos a importância das variáveis do nosso modelo, descobrimos que **apenas 2 variáveis dominam mais de 99.9%** das decisões:
1. **`Income` (Renda Anual):** `54.23%` de peso 💰
2. **`Home Ownership` (Posse de Imóvel):** `45.68%` de peso 🏠

Variáveis como gênero, educação e estado civil demonstraram impacto praticamente nulo na determinação do score de crédito.

```
Importância das Variáveis:
+-----------------+------------+
| Variável        | Peso Gini  |
+-----------------+------------+
| Income          | 54.23%     |
| Home Ownership  | 45.68%     |
| Outros          | < 0.10%    |
+-----------------+------------+
```

---

## 💡 Otimização Final: O Modelo Simplificado 🚀

Aplicando o princípio da parcimônia (**Navalha de Occam**), treinamos um novo modelo utilizando **exclusivamente** as variáveis `Income` e `Home Ownership`.

* **Resultado:** O modelo simplificado manteve a fantástica acurácia de **93.94%** no teste!

**Por que isso é incrível para o negócio?**
* 📉 **Menos Custos:** Coletar e validar apenas 2 informações do cliente é muito mais rápido e barato do que gerenciar 7.
* 🛡️ **Robustez:** Evita erros de processamento e reduz drasticamente as chances de quebra de pipeline em produção.
* ⚖️ **Explicabilidade:** Fica incrivelmente simples justificar e explicar a um cliente ou órgão regulador o exato motivo da aprovação ou reprovação do crédito.

---

## ⚙️ Tecnologias Utilizadas

* **Python 3** 🐍
* **Pandas & NumPy** (Manipulação e estruturação de dados)
* **Scikit-Learn** (Treinamento, avaliação de modelos e métricas)
* **Seaborn & Matplotlib** (Geração de gráficos estéticos e matrizes de confusão)
