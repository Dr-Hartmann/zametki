Вычисление XOR.

```python
import numpy as np

# определяем входные данные (X) и целевую переменную (y)
X = np.array([[0, 0], [0, 1], [1, 0], [1, 1]])
y = np.array([[0], [1], [1], [0]])
```

```python
import torch

# Определение устройства выполнения
device = torch.device('cuda') if torch.cuda.is_available() else torch.device('cpu')

# Преобразование в тензоры
tensor_train_x = torch.tensor(X).to(torch.float32).to(device)
tensor_train_y = torch.tensor(y).to(torch.float32).to(device)

print(tensor_train_x.tolist())
print(f"Размерность: {tensor_train_x.shape}")
print(tensor_train_y.tolist())
print(f"Размерность: {tensor_train_y.shape}")
```

```python
# Параметры модели и обучения
input_shape = 2
output_shape = 1
learning_rate = 0.001
batch_size = 2
epochs = 1000
```

```python
from torch import nn
from torchsummary import summary

# Модель
model = nn.Sequential(
    nn.Linear(input_shape, 16),
    nn.ReLU(),
    nn.Linear(16, output_shape)
).to(device)

summary(model, (input_shape,))
```

```python
loss = nn.MSELoss()
optimizer = torch.optim.Adam(model.parameters(), lr=learning_rate, betas=(0.9, 0.99))
losses = []

for i in range(epochs):
    # Вычислим результат модели
    model_res = model(tensor_train_x)
    # Найдем значение ошибки между ответом модели и правильными ответами
    loss_value = loss(model_res, tensor_train_y)
    # Добавим значение ошибки в историю, для дальнейшего отображения на графике
    loss_value_item = loss_value.item()
    losses.append(loss_value_item)
    # Вычислим градиент
    optimizer.zero_grad()
    loss_value.backward()
    # Оптимизируем
    optimizer.step()
    
    # Остановим обучение, если ошибка меньше чем 0.01
    if loss_value_item < 0.01:
        break

    # Отладочная информация
    if i % 100 == 0:
        print (f"{i+1},\t loss: {loss_value_item}")

    # Очистим кэш CUDA
    if torch.cuda.is_available():
        torch.cuda.empty_cache()
```

```python
import matplotlib.pyplot as plt

plt.plot(losses)
plt.title('Loss')
plt.show()
```

```python
control_x = [[0, 0], [0, 1], [1, 0], [1, 1],]
control_x = torch.tensor(control_x).to(torch.float32).to(device)
print ("Shape:", control_x.shape)

pred = model( control_x )

for i in range(len(pred)):
    print(control_x[i].tolist(), "->", pred[i].round().tolist())
```

---

## Ссылки

[^1]: [Обучение многослойного персептрона операции XOR | BAYRELL Блог](https://blog.bayrell.org/ru/iskusstvennyj-intellekt/411-obuchenie-mnogoslojnogo-perseptrona-operaczii-xor.html)
[^2]: [[../PyTorch/Фреймворк PyTorch|Фреймворк PyTorch]]
[^3]:

