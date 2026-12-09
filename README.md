# 📊 Dashboard de Vendas (Python + Streamlit)

Projeto de estudo de análise exploratória: um app em **Streamlit** que recebe um CSV de vendas e mostra prévia dos dados, estatísticas descritivas, valores nulos, KPIs e gráficos.

## O que o app mostra

- Prévia, informações gerais (`df.info()`), estatísticas descritivas e contagem de nulos
- Receita por linha (`quantidade × preço`)
- **KPIs:** produto mais vendido (em unidades) e produto com maior receita
- **Gráficos:** unidades vendidas por mês e receita por produto

Gráficos salvos no repositório:

| Vendas por mês | Top 5 produtos |
|---|---|
| ![Vendas por mês](vendas_por_mes.png) | ![Top 5 produtos](top5_produtos.png) |

## Base de dados

`vendas.csv`: base **sintética** com 19 vendas, criada para praticar. Colunas:

| Coluna | Descrição |
|---|---|
| `dados` | Data da venda |
| `produto` | Nome do produto |
| `quantidade` | Unidades vendidas |
| `preço` | Preço unitário |

## Como executar

```bash
pip install -r requirements.txt
streamlit run analise.py
```

No app, envie o arquivo `vendas.csv` pelo campo de upload.

## Estrutura

```
sales_analysis/
├── analise.py          # App Streamlit
├── vendas.csv          # Base sintética
├── vendas_por_mes.png  # Gráfico de vendas por mês
├── top5_produtos.png   # Gráfico dos 5 produtos mais vendidos
├── relatorio.html      # Modelo de relatório em HTML
└── requirements.txt
```

**Tecnologias:** Python · pandas · Matplotlib · Streamlit

---

Feito por **Ana Paula Machado Condessa** · [LinkedIn](https://www.linkedin.com/in/anapaulacondessa/) · [GitHub](https://github.com/apcondessa)
