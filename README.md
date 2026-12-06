# OfficePricingArticle

В данном репозитории представлены файлы, с помощью которых проводилось обучение и оценка моделей стоимости аренды офисов, рассмотренных в статье.

Файл
- ModelWObjsV1_7.ipynb 
содержит обучение общих моделей (Catboost, линейная) для всех классов.

Файлы
- ModelWObjsV1_7_ClassA.ipynb
- ModelWObjsV1_7_ClassB.ipynb
- ModelWObjsV1_7_ClassC.ipynb<br>
содержат обучение моделей (Catboost, линейная) для отдельных классов офисных зданий.<br>
Из этих моделей всегда удалялся признак класса офиса, в остальном - набор признаков совпадает

Файлы
- MakeShapEstimationGeneral.ipynb
- MakeShapEstimationClassA.ipynb
- MakeShapEstimationClassB.ipynb
- MakeShapEstimationClassC.ipynb<br>
содержат построение SHAP value и соответствующих графиков для модели Catboost.

Файл
- SpatialModelsV1_2.ipynb<br>
Содержит построение SAR/SEM моделей и оценку устойчивости модели

Файл
- Additional_calc_v1.ipynb<br>
Содержит оценку кластерных стандартных ошибок и проверку ресторанных зон

Для работы ipynb требуется файл с собранным датасетом objects_w_geo_prepared_V0_2j.xlsx <br>
Его можно найти по ссылке <br>
https://disk.yandex.ru/d/e4ISRNTb7u4GHw

Источники таблиц и графиков в статье.
- Рисунок 1 - визуализация содержимого файла с датасетом (objects_w_geo_prepared_V0_2j.xlsx)
- Рисунки 2 и 3 - визуализация SHAP-значений общей модели с одним из random_seed, взяты из файла MakeShapEstimationGeneral.ipynb
- Таблицы 1 и 2 - содержимое файла с датасетом (objects_w_geo_prepared_V0_2j.xlsx)
- Таблица 3 собирается из метрик, полученных в файле ModelWObjsV1_7.ipynb
- Таблица 4 собирается из метрик, полученных в файле Addtitonal_calc_v1.ipynb
- Таблицы 5 и 6 получаются в ходе работы с SAR/SEM моделями и оценками устойчивости, взяты из файла SpatialModelsV1_2.ipynb

По всем вопросам писать Дмитрию Демину на почту <br>
dmitriy.demin.98@mail.ru
