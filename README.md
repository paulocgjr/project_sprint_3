# Projeto da Sprint 3 — Manipulação de dados (Instacart)

Projeto do bootcamp de Cientista de Dados da TripleTen.

## O projeto

Limpar os dados e preparar um relatório sobre os hábitos de compra dos clientes do Instacart, com gráficos ao final de cada análise.

Dados: `instacart_orders.csv`, `products.csv`, `order_products.csv`, `aisles.csv`, `departments.csv`. O arquivo `order_products.csv` (86 MB) está no Google Drive: [baixar order_products.csv](https://drive.google.com/file/d/1WiO4fLmOuhTKnUXlqBnxfJHqY_25iR1x/view?usp=drivesdk).

## O que foi feito

1. **Abertura dos arquivos:** tratamento da formatação não padronizada com argumentos de `pd.read_csv()` e inspeção das tabelas.
2. **Pré-processamento:** correção de tipos de dados, valores ausentes e duplicados, com explicação do que foi encontrado e de como foi tratado.
3. **Análise:**
   - Parte A: pedidos por hora do dia, por dia da semana e tempo até o próximo pedido.
   - Parte B: distribuição de `order_hour_of_day` entre quarta e sábado, pedidos por cliente e os 20 produtos mais comprados.
   - Parte C: itens por pedido, produtos mais frequentes em pedidos repetidos, proporção de repetições por produto e por cliente, e itens colocados primeiro no carrinho.

## Resultado

Projeto aprovado na revisão. Tecnologias: Python, pandas, matplotlib, Jupyter Notebook.
