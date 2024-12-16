Welcome to the aplica-o-de-derivadas-no-processamento-de-imagem- wiki!
import numpy as np

# Definir os kernels de Sobel
Gx = np.array([[-1, 0, 1], [-2, 0, 2], [-1, 0, 1]])
Gy = np.array([[-1, -2, -1], [0, 0, 0], [1, 2, 1]])

# Matriz fornecida
imagem = np.array([[1, 2, 3], [4, 5, 6], [7, 8, 9]])

# Calcular as derivadas parciais
Gx_result = np.sum(Gx * imagem)
Gy_result = np.sum(Gy * imagem)

# Calcular a magnitude do gradiente
G = np.sqrt(Gx_result**2 + Gy_result**2)

print("Derivada parcial em x (Gx):", Gx_result)
print("Derivada parcial em y (Gy):", Gy_result)
print("Magnitude do gradiente (G):", G)
