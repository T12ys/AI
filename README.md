# AI: домашние задания

Домашние задания по курсу «AI Applications Using Python». Каждое задание лежит в своей папке внутри `Solutions/`.

| Папка | Задание | Файлы |
|---|---|---|
| `Solutions/01_Matplotlib` | Графики на Matplotlib: линейный график, столбчатые диаграммы, диаграмма рассеяния с colorbar | `Matplotlib_Homework.ipynb` |
| `Solutions/02_UsedCars_LinearRegression` | Прогноз стоимости подержанного автомобиля: линейная регрессия | `Used_Cars_Price_Prediction.ipynb` |
| `Solutions/03_UsedCars_Trees` | Та же задача: Decision Tree, Random Forest, Gradient Boosting и их сравнение | три ноутбука `01`–`03` |
| `Solutions/04_UsedCars_XGBoost_ByLesson` | Та же задача по темам урока AI 09: полиномиальная регрессия, регуляризация, XGBoost | три ноутбука `01`–`03` |
| `Solutions/05_HeartDisease_PyTorch` | Прогноз болезни сердца нейросетью на PyTorch: сравнение архитектур, Dropout и переобучение | `Heart_Disease_NN_Experiments.ipynb` |

В каждой папке с данными лежит свой файл данных, поэтому ноутбуки запускаются самостоятельно.

## Как запустить

```bash
pip install numpy pandas matplotlib seaborn scikit-learn xgboost torch jupyter
```

Откройте нужный `.ipynb` в VS Code или Jupyter и выполните все ячейки по порядку (**Run All**).
