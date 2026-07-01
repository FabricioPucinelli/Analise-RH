# Análise de Rotatividade de Funcionários (HR Attrition Analysis)

Analise para saber quais sao os problemas que fazem as pessoas pedirem desligamento ou serem desligadas da empresa

## Tecnologias

- Python
- Pandas
- Matplotlip
- Seaborn

## Dataset
IBM HR Analytics Employee Attrition —  [Kaggle](https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-employee-attrition)

## Como rodar

1. Baixe o dataset no link acima e coloque o arquivo CSV na pasta do projeto
2. Instale as dependências: `pip install pandas matplotlib seaborn`
3. Abra o terminal na pasta do projeto e rode: `jupyter notebook`
4. Abra o arquivo `analise_rh.ipynb` e rode todas as células


## Seção de analises realizadas

- Taxa de desligamento por idade
- Taxa de desligamento por salário
- Impacto das horas extras no desligamento
- Taxa de desligamento por cargo
- Impacto das viagens corporativas
- Relação entre satisfação no trabalho e desligamento

 
## Seção de conclusões principais
 
 1. Funcionários mais jovens (média 33 anos) saem mais que os veteranos (37 anos)
 2. Salário é o fator mais forte — desligados ganham 30% menos
 3. Horas extras triplicam a taxa de desligamento (30% vs 10%)
 4. Sales Representative tem a maior taxa de saída (40%)
 5. Cargos de liderança têm taxa de saída mínima (2-5%)

