import pandas
import pandas as pd
print(pd.__version__)
from google.colab import drive
drive.mount("/content/drive")
head -n 100 "/content/drive/MyDrive/pdad_pandas/moradores.csv" > "/content/drive/MyDrive/pdad_pandas/moradores_parcial.csv"
PASTA = "/content/drive/MyDrive/pdad_pandas/"
mor = pd.read_csv(PASTA + "moradores_parcial.csv", sep=";", decimal=",",
encoding="utf-8-sig")
