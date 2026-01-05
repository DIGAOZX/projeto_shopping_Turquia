# 🛍️ Desvendar o Consumidor: Segmentação Estratégica em Shoppings (Turquia)

![Status do Projeto](https://img.shields.io/badge/Status-Concluído-brightgreen)
![Python](https://img.shields.io/badge/Python-3.x-blue)
![Lib](https://img.shields.io/badge/Lib-Scikit--Learn-orange)
![Lib](https://img.shields.io/badge/Lib-Pandas-150458)

> **Uma abordagem de Data Science para identificar perfis de consumo e otimizar estratégias de marketing.**

## 📋 Visão Geral
Este projeto realiza uma **segmentação estratégica de clientes** utilizando dados reais de compras em shoppings na Turquia (2021-2023). Através de técnicas de **Machine Learning (Clustering)**, identificamos perfis distintos de consumidores para responder a perguntas de negócio cruciais sobre comportamento, preferências e impacto no faturamento.

O objetivo final é fornecer insights acionáveis para campanhas de marketing direcionadas e otimização de estoque.

---

## 🖼️ Visualizações do Projeto

*(Coloque aqui um print do seu Gráfico 3D ou do Gráfico de Dispersão 2D)*
<img width="980" height="680" alt="image" src="https://github.com/user-attachments/assets/faf61af0-593a-4f9c-af2f-2667430b5990" />


---

## 📊 Fonte de Dados
Os dados são provenientes do [Customer Shopping Dataset](https://www.kaggle.com/datasets/mehmettahiraslan/customer-shopping-dataset) no Kaggle. O dataset abrange transações de 10 shoppings diferentes e inclui:

| Coluna Original | Descrição (Pt-BR) |
| :--- | :--- |
| `customer_id` | Identificador único do cliente |
| `gender` | Gênero do cliente |
| `age` | Idade |
| `category` | Categoria do produto (ex: Roupas, Tecnologia) |
| `price` | Preço unitário (TL) |
| `payment_method`| Método de pagamento (Cartão, Dinheiro) |
| `shopping_mall` | Nome do Shopping |

---

## 🛠️ Metodologia Aplicada

### 1. Pré-processamento e Engenharia de Atributos
* Limpeza de dados e tradução de colunas.
* Criação de features como `total_gasto` e `ano`.
* Conversão de tipos (Datetime).

### 2. Análise Exploratória (EDA)
Análise profunda do período de 2021 a 2023, investigando distribuições de gênero, categorias mais vendidas ("Best Sellers") e sazonalidade.

### 3. Clusterização com K-Means
Para a segmentação, os dados foram agregados por cliente, criando um perfil único baseado em RFM (Recência, Frequência, Valor) e dados demográficos.
* **Padronização:** StandardScaler.
* **Definição de K:** Método do Cotovelo (Elbow Method) e Silhouette Score indicaram **K=3**.
* **Redução de Dimensionalidade:** PCA (Principal Component Analysis) para visualização em 2D e 3D.

---

## 📈 Principais Insights e Perfis Identificados

O algoritmo identificou 3 perfis claros de consumidores:

### 🥇 Cluster 1: VIP - Alto Valor
* **Características:** Ticket médio substancialmente superior aos demais.
* **Comportamento:** Preferência clara por *Clothing* e *Cosmetics*. Compram majoritariamente nos maiores shoppings e utilizam Cartão de Crédito.
* **Estratégia Sugerida:** Programas de fidelidade exclusivos e ofertas de luxo.

### 🥈 Cluster 2: Padrão 01 (Predominância Feminina)
* **Características:** Grupo massivo com ticket médio padrão.
* **Impacto:** Apesar do ticket menor que o VIP, o volume de compras é alto. Representam uma fatia crucial do faturamento recorrente.

### 🥉 Cluster 3: Padrão 02 (Predominância Masculina)
* **Características:** Similar ao Padrão 01 em gastos, mas com preferências de categorias ligeiramente distintas e comportamento de compra mais objetivo.

### 💡 Outras Descobertas
* **Fator Gênero:** O público feminino contribui com a maior parcela do faturamento total.
* **Sazonalidade:** Janeiro se destacou como o "mês campeão" em vendas (pós-festas/liquidações).
* **Afinidade Etária:** *Tecnologia* mantém relevância em todas as idades, enquanto *Livros* atraem o público mais jovem.

---

## 🚀 Como Executar o Projeto

### Pré-requisitos
* Python 3.8+
* Jupyter Notebook

### Passo a Passos
1. Clone o repositório:
git clone [https://github.com/SEU-USUARIO/NOME-DO-REPOSITORIO.git](https://github.com/SEU-USUARIO/NOME-DO-REPOSITORIO.git)

3. instale ass dependencias 
pip install pandas numpy matplotlib seaborn scikit-learn

4. Execute o Notebook
jupyter notebook projeto_shopping_Turquia.ipynb

   
