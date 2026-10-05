# Пример нейронной сети на Python

## Вычисление XOR

```python
import numpy as np

# определяем входные данные (X) и целевую переменную (y)
X = np.array([[0, 0], [0, 1], [1, 0], [1, 1]])
y = np.array([[0], [1], [1], [0]])
```

```python
# Фиксация случайностей и инициализация весов случайными числами
def init_weights(
    input_size: int, hidden_size: int, output_size: int
) -> tuple[np.ndarray, np.ndarray]:
    np.random.seed(42)  
    weights_i_h = np.random.randn(input_size, hidden_size)
    weights_h_o = np.random.randn(hidden_size, output_size)
    return weights_i_h, weights_h_o
```

```python
# Задаем размеры слоев
input_size = 2
hidden_size = 4
output_size = 1
```

```python
# Функция активации
def sigmoid(x: np.ndarray) -> np.ndarray:
    return 1 / (1 + np.exp(-x))

# Производная сигмоиды (нужна для обратного распространения ошибки)
def sigmoid_derivative(x: np.ndarray) -> np.ndarray:
    return x * (1 - x)
```

```python
# Прямой проход (вычисление градиента)
def forward_pass(
    X: np.ndarray, weights1: np.ndarray, weights2: np.ndarray
) -> tuple[np.ndarray, np.ndarray]:
    #умножаем входные данные на веса между входным и скрытым слоем
    hidden_layer_input = np.dot(X, weights1)
    #применяем функцию активации к скрытому слою
    hidden_layer_output = sigmoid(hidden_layer_input)

    #умножаем выход скрытого слоя на веса между скрытым и выходным слоем
    output_layer_input = np.dot(hidden_layer_output, weights2)
    # применяем функцию активации к выходному слою (здесь тоже сигмоида)
    predicted_output = sigmoid(output_layer_input)

    return hidden_layer_output, predicted_output
```

```python
# Обратное распространение ошибки (корректировка весов)
def backward_pass(
    X: np.ndarray,
    y: np.ndarray,
    h_out: np.ndarray,
    pred_out: np.ndarray,
    weights1: np.ndarray,
    weights2: np.ndarray,
    lr: float
) -> tuple[np.ndarray, np.ndarray]:
    #вычисляем ошибку на выходном слое
    output_error = y - pred_out
    #вычисляем дельту для выходного слоя (ошибка * производную функции активации)
    output_delta = output_error * sigmoid_derivative(pred_out)
    
    # вычисляем ошибку на скрытом слое
    hidden_layer_error = output_delta.dot(weights2.T)
    # вычисляем разницу или дельту для скрытого слоя
    hidden_layer_delta = hidden_layer_error * sigmoid_derivative(h_out)
    
    #обновляем веса: добавляем долю от произведения входного сигнала и дельты
    weights2 += h_out.T.dot(output_delta) * lr
    weights1 += X.T.dot(hidden_layer_delta) * lr

    return weights1, weights2
```

```python
# гиперпараметры (настраиваются экспериментально)
learning_rate = 0.01
epochs = 10000

# инициализируем веса
weights_i_h, weights_h_o = init_weights(input_size, hidden_size, output_size)
#цикл обучения
for i in range(epochs):
    h_out, pred_out = forward_pass(X, weights_i_h, weights_h_o)
    weights_i_h, weights_h_o = backward_pass(X, y, h_out, pred_out, weights_i_h, weights_h_o, learning_rate)

#периодический вывод ошибки для отслеживания процесса
    if i % 1000 == 0:
        error = np.mean(np.abs(y - pred_out))
        print(f"Эпоха {i}, Ошибка: {error:.6f}")

# финальное предсказание после обучения
print("\nРезультат после обучения:")
h_out, pred_out = forward_pass(X, weights_i_h, weights_h_o)
print("Округленные предсказания:")
print(np.round(pred_out))
```

## Источники

[^1]: [Как написать простейшую нейросеть на python, простыми словами о сложном / Хабр](https://habr.com/ru/companies/bothub/articles/948344/)
[^2]: [[../Программирование/Pyhton/Python|Python]]
