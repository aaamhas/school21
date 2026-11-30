# DSB9 · Pandas, SQL and Data Visualization

Третий проект второй части DS Bootcamp Школы 21. Десять Jupyter Notebook объединяют SQL-запросы, обработку данных в Pandas и визуализацию учебной активности с Matplotlib, Seaborn и Plotly.

## Упражнения

| Упражнение | Визуализация и данные | Ноутбук |
| --- | --- | --- |
| 00 | Линейный график просмотров ленты по дням | [`00_line_chart.ipynb`](src/ex00/00_line_chart.ipynb) |
| 01 | Стилизованные линии просмотров и отправок решений | [`01_line_chart_styles.ipynb`](src/ex01/01_line_chart_styles.ipynb) |
| 02 | Накопительная столбчатая диаграмма отправок по времени суток | [`02_bar_chart.ipynb`](src/ex02/02_bar_chart.ipynb) |
| 03 | Почасовая активность в рабочие и выходные дни | [`03_bar_charts.ipynb`](src/ex03/03_bar_charts.ipynb) |
| 04 | Гистограммы распределения отправок по часам | [`04_histogram.ipynb`](src/ex04/04_histogram.ipynb) |
| 05 | Диаграммы размаха отклонения от дедлайна для двух групп | [`05_boxplot.ipynb`](src/ex05/05_boxplot.ipynb) |
| 06 | Матрица рассеяния для просмотров, отправок и среднего отклонения от дедлайна | [`06_scatter_matrix.ipynb.ipynb`](src/ex06/06_scatter_matrix.ipynb.ipynb) |
| 07 | Тепловые карты активности пользователей по дням недели и часам | [`07_heatmap.ipynb`](src/ex07/07_heatmap.ipynb) |
| 08 | Временные ряды попыток сдачи проекта в Seaborn | [`08_seaborn.ipynb`](src/ex08/08_seaborn.ipynb) |
| 09 | Анимированный график накопленного числа попыток в Plotly | [`09_plotly.ipynb`](src/ex09/09_plotly.ipynb) |

## Данные

[`src/data/checking-logs.sqlite`](src/data/checking-logs.sqlite) содержит учебные журналы просмотров, проверки решений и дедлайны. SQL-запросы извлекают данные из таблиц `pageviews`, `checker` и `deadlines`.

[`src/data/ab-test.csv`](src/data/ab-test.csv) используется для сравнения распределений отклонения от дедлайна между группами `test` и `control`, до и после просмотра ленты.

Исходные данные и сохранённые выводы ноутбуков включены в репозиторий.

## Запуск

Нужен Python 3 и библиотеки для анализа данных, визуализации и Jupyter.

```sh
python -m pip install pandas numpy matplotlib scipy seaborn plotly nbformat jupyterlab
python -m jupyter lab
```

Откройте ноутбуки в `src/ex00` — `src/ex09`. Рабочим каталогом каждого ноутбука должна быть соответствующая папка упражнения. Код обращается к файлам по относительным путям `../data/...`.

В упражнении 06 сохранено исходное имя файла с двойным расширением `.ipynb.ipynb`. В упражнении 08 есть ячейка `%pip install seaborn` для установки Seaborn в окружение ядра.

## Просмотр графиков

Статические графики находятся в сохранённых выводах ноутбуков. Для воспроизведения анимации Plotly откройте упражнение 09 в JupyterLab и используйте кнопку `play`.

[Вернуться к списку проектов](../../../README.md)
