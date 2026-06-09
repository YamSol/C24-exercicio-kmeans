# Exercício K-Means — Escolha de Centros de Distribuição

Exercício de aprendizado de máquina (INATEL C24) que aplica o algoritmo K-Means para determinar a localização ideal de centros de distribuição para 1000 clientes fictícios.

## Problema

Uma empresa de logística quer minimizar a distância total de transporte entre seus centros de distribuição e os clientes. O notebook resolve isso em três etapas:

1. Visualização das coordenadas geográficas dos clientes
2. Método do cotovelo para determinar o número ideal de clusters
3. Aplicação do K-Means com `k=2` e visualização dos clusters resultantes

## Como executar

```bash
pip install -r requirements.txt
jupyter notebook main.ipynb
```

## Dependências

- numpy
- pandas
- scikit-learn
- matplotlib

## Gerar versão renderizada do notebook

```bash
# HTML (recomendado — sem dependências extras)
jupyter nbconvert --to html main.ipynb

# PDF (requer LaTeX instalado)
jupyter nbconvert --to pdf main.ipynb

# Script Python puro
jupyter nbconvert --to script main.ipynb
```

O arquivo gerado aparece na mesma pasta (`main.html`, `main.pdf`, etc.).
