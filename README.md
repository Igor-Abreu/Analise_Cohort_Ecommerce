# Análise de Cohort e Retenção — E-commerce

Análise de retenção de clientes por safra de aquisição (cohort), com foco em sazonalidade:
**clientes adquiridos em janeiro retêm e geram muito mais receita do que os das demais safras.**

## O que o notebook faz
1. Carga e validação dos dados (duplicados, nulos, receita inválida)
2. Cohort vetorizado + matriz de retenção (distinguindo "churn" de "ainda não observável")
3. Heatmap de retenção por safra
4. Curvas de retenção: janeiro vs. demais meses, e retenção por mês de entrada (M1, M3, M6, M12)
5. Teste z de proporções com IC de Wilson e checagem de consistência entre safras de janeiro
6. LTV acumulado por safra
7. Conclusões e recomendações de negócio

## Dados
`pedidos_ecommerce_100k.csv`: **100.000 pedidos sintéticos** (01/01/2024 a 31/12/2026), colunas
`order_id`, `customer_id`, `order_date`, `revenue`. Os padrões (maior retenção em janeiro, safra fraca em novembro,
pico sazonal em Nov/Dez) foram embutidos propositalmente para fins de demonstração.

## Como rodar
```bash
pip install -r requirements.txt
jupyter notebook cohort_retencao.ipynb   # CSV na mesma pasta (ou em ./data/)
```
