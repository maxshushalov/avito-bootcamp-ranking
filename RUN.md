# Запуск решения

Распакуйте архив и положите рядом с ноутбуком файлы задания `train.csv.gz`, `test.csv.gz` и `sample_submission.csv`.

Создайте окружение на python 3.12 и запустите jupyterlab.

```bash
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install pandas==3.1.2 numpy==2.5.5 matplotlib==3.11.2 catboost==1.2.10 lightgbm==4.7.0 scikit-learn==1.9.1 jupyterlab==4.6.7
python -m jupyterlab
```

На macos для lightgbm нужен `libomp`. Его можно установить командой `brew install libomp`.

Откройте `ranking.ipynb`. Таблицы, графики и выводы уже сохранены в ячейках. Чтобы заново обучить модели и собрать ответ, запустите все ячейки сверху вниз. Ноутбук сохранит полные прогнозы в `submission.csv` и упакованный ответ в `submission-top10.txt`.
