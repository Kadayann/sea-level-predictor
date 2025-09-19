#Sea Level Predictor

Projeto desenvolvido para o FreeCodeCamp.
O objetivo é analisar dados históricos do nível do mar e prever o aumento até o ano de 2050 usando Python, Pandas e Matplotlib.



##Funcionalidades
- Lê os dados de nível do mar a partir do arquivo epa-sea-level.csv
- Cria um gráfico de dispersão (scatter plot) mostrando os dados históricos.
- Gera uma linha de regressão linear com todos os dados e projeta até 2050.
- Gera uma segunda linha de regressão linear usando só os dados a partir do ano 2000 e também projeta até 2050.
- Salva o gráfico final no arquivo sea_level_plot.png.



##Tecnologias utilizadas
- Python 3
- pandas
- matplotlib
- scipy.stats



##Como rodar

 Instale as dependências e rode a main:
   ```bash
   pip install -r requirements.txt

    python main.py
