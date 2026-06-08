Escolha de Locais para Centros de Distribuição com k-Means



Uma empresa de logística deseja instalar centros de distribuição em uma região para atender 1000 clientes de forma eficiente. O objetivo é minimizar a distância total de transporte entre os centros e os clientes.


1. Execute o código abaixo para observar as coordenadas geográficas (latitude e longitude) dos clientes.

import numpy as np

import pandas as pd

from sklearn.datasets import make_blobs

import matplotlib.pyplot as plt



# Gerar dados fictícios (1000 clientes, 2 clusters naturais)

clientes, _ = make_blobs(n_samples=1000, centers=2, cluster_std=0.8, random_state=0)

df = pd.DataFrame(clientes, columns=['latitude', 'longitude'])



# Plotar clientes e centroides

plt.scatter(df['latitude'], df['longitude'], s=10)

plt.xlabel('Latitude')

plt.ylabel('Longitude')

plt.title('Coordenadas geográficas (latitude e longitude) dos clientes')

plt.show()


2. Qual é a quantidade correta de centros de distribuição para minimizar a distância entre os clientes e os centros?

OBS.: Você pode usar o método do cotovelo para descobrir a quantidade de centros de distribuição.

