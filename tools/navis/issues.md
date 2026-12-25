---
title: TOOLS. Замечания
description: Комментарии элементов, создание и редактирование замечаний DOCS и их привязка к модели Navisworks
published: true
date: 2026-12-14T13:10:28.381Z
tags: tools
editor: markdown
dateCreated: 2025-09-21T12:21:15.211Z
---

<summary style="font-size: 16px; color: #0D47A1; background: #E3F2FD; border-radius: 7px; border: 1px solid #64B5F6; display: flex; gap: 10px; padding: 5px 16px; display: block; margin-top: 10px;">
<span style="flex-grow: 1;"><a href="/tools/navis/issues/updates" onclick="event.stopPropagation();" style="color: inherit; text-decoration: none;">🔄 Что нового (история изменений этого функционала)</a></span>
</summary>

<sub>**[<   TOOLS FOR NAVIS. Согласование](/ru/tools/navis/approval)     **|**     [TOOLS FOR NAVIS. Расчет   >](/ru/tools/navis/calculation)**</sub>

---
> Группа инструметов отвечающая за прикрепление замечаний к элементам информационной модели. Инженеры могут выставлять замечания как в самом TOOLS, так и в браузере, используя функционал модуля DOCS
{.is-info}
  
![roamer_xspgc5f7ja.png](/sgnl_tools_navis/issues/roamer_xspgc5f7ja.png)  
  
# Вкладки{.tabset}
  
## Связь модели Navisworks с файлом DOCS

<span id="model-docs"></span>


Свяжите открытую рабочую модель с файлом модели в DOCS, чтобы создавать и назначать замечания с привязкой к элементам этого файла. 
  
Состояние без связанной модели:
![снимок_экрана_2026-12-14_152143.png](/снимок_экрана_2026-12-14_152143.png =500x) 
  
Состояние после связи модели с DOCS:
  ![снимок_экрана_2026-12-14_152406.png](/снимок_экрана_2026-12-14_152406.png =500x)

Для Navisworks связывается один файл DOCS, который может содержать несколько исходных моделей. Изменения рабочей модели не обновляют файл DOCS автоматически: публикуйте новую версию отдельно. Связь сама по себе не подтверждает наличие всех элементов в опубликованной модели.

1. Откройте сохранённую модель, войдите в SIGNAL и нажмите «Модель DOCS».
2. Нажмите «Связать с файлом из DOCS», выберите компанию, проект, папку и файл модели. Проверьте полный путь и подтвердите выбор. При открытии модели через DOCS Диск связь может определиться автоматически.
   ![снимок_экрана_2026-12-14_152201.png](/снимок_экрана_2026-12-14_152201.png =400x)

3. В окне связи можно проверить компанию, проект, папку, файл, актуальную версию и состояние, открыть файл в DOCS, обновить состояние или перейти к замечаниям модели.
    ![снимок_экрана_2026-12-14_152320.png](/снимок_экрана_2026-12-14_152320.png =400x)


Для одной рабочей модели на данном компьютере сохраняется одна связь. Чтобы выбрать другой файл, сначала нажмите «Отключить связь», затем установите новую. Отключение сохраняет файл, замечания, их привязки и данные в элементах. 
 
Пока открыта хотя бы одна связанная модель, смена компании недоступна: для перехода отключите связи или закройте все связанные модели прежней компании. При потере доступа проверьте права и сеть; при необходимости связь можно отключить.
![снимок_экрана_2026-12-14_160519.png](/снимок_экрана_2026-12-14_160519.png =500x)
  
  
### Работа с замечаниями связанной модели

1. Выберите элементы и нажмите кнопку «Из DOCS». 
2. Плагин подставит компанию и проект связанного файла. Можно создать замечание либо выбрать существующее замечание этого проекта, которое ещё не связано с файлом или относится к тому же файлу DOCS.
  
3. Замечание другого файла назначить нельзя: выберите другое или создайте новое. Новые привязки добавляются к существующим. После сохранения данные замечания записываются в выбранные элементы рабочей модели.
![снимок_экрана_2026-12-14_160901.png](/снимок_экрана_2026-12-14_160901.png =500x)
4. В списке включите фильтр «Замечания текущей модели», чтобы увидеть замечания с привязками к элементам связанного файла. По выбранному замечанию можно выделить найденные элементы в открытой модели и без включения фильтра. 
    ![снимок_экрана_2026-12-14_153028.png](/снимок_экрана_2026-12-14_153028.png =900x)
5.   Если элементы не найдены или проверка опубликованной версии недоступна, ознакомьтесь с сообщением плагина: сохранение привязок не означает, что их наличие в текущей версии DOCS подтверждено.
    ![снимок_экрана_2026-12-14_153146.png](/снимок_экрана_2026-12-14_153146.png =500x)


Замечания также можно создавать из [результатов Checker](/ru/tools/navis/checker#создание-замечаний-docs-по-результатам-проверки).
  
## Комментарий
### Комментарий {#comment}
  
> Инструмент позволяет вносить комментарии в элемент
{.is-info}

1\. Выберите элементы и нажмите на вкладке SIGNAL PRO на панели Замечания ➤ Комментарий

2\. Введите текст комментария и нажмите “ОК”.

![image-1683704058436.png](https://lh7-rt.googleusercontent.com/docsz/AD_4nXdkTc94Q6-k_F7DJATgjdDdKLpz_bD_WjJ2y3i-vfGK3N3se27_jTKO4wdmAxnYf74Sfpy4Q9F1BPi11xluXH8a1qcDRQj_ZSgszJqycncqokwCVhPBtoJlyXoYxtuXd2es_V34BweQFNvgnTK59Q?key=MV_rTRc50nEUH7sVyTB2wA)

3\. После добавления комментария произойдет следующее:

![image-1683704072183.png](https://lh7-rt.googleusercontent.com/docsz/AD_4nXcQTa-dM7-hv0M5XG166gNzAsZnuGZBHg0hTeS8xIOwomHdCbvySmA4lOZG-2dTCUBcR7HGW5wXsUGnTWpyIQWArNVoucQD2wzeWlebhxkXDhTzbO13K1ia7QkIrBRThBCKUm4Mm-Ni4EZsxAynhg?key=MV_rTRc50nEUH7sVyTB2wA)

-   В выбранный элемент во вкладку SIGNAL добавляются свойства “Comment” с значением комментария и “IssueColor” с цветом замечания.
-   Элемент окрасится в цвет указанный для комментариев в настройках [_“Раскраски”_](https://wiki.sgnl.pro/ru/tools/navis/settings#painting). По умолчанию оранжевый.
-   Создаются поисковые наборы “Comments” с значением комментария и “IssueColor” с цветом замечания.

  
  
  

  
  
## Из DOCS
### Из DOCS {#from_docs_link}
  
> *Инструмент для переноса и назначения замечаний из DOCS, на определенные элементы в модели, с ссылкой и комментариями полученными из веб-приложения.*
{.is-info}

Замечания на элемент назначаются из реестра DOCS. Можно выбрать уже существующее замечание либо создать новое прямо в окне выбора плагина — предварительно переходить в браузер не требуется.

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXd8KTYgkrnQyR1ABlvM_tFf5G2LToUkCV1irkklvKwICdJeunqpQTjMmpwQu2qain7Yvju5A0yNmjbuxjzWMVG3IMXm5NnyaNTDrWpFUrV6DNs1eY5a5EbhcMcN19Gj5vE6hJgVIg?key=IbnQ9QC0ZrgOH91pJKt7uA)

Откройте модель Navisworks и выберите элементы, к которым нужно привязать замечание. 

В модели Navisworks выделите необходимые элементы которым хотите назначить замечания. Это может быть как один, так и несколько элементов.

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXfPcoDpRa48YX56BAe_UY810EeJTQKLtq6dLqyTGFhwS4WQ3JC6PMzRqSGt_5lRUS2RHyMdMDHR7eizczrOsH_p6hFC1l3Idz__A-eVwUrBGem2XzB51BDE6a6pEu0-bj7nVXAJXg?key=IbnQ9QC0ZrgOH91pJKt7uA)

Для назначения готового замечания на элемент, нажмите на кнопку “Из DOCS” в категории Замечания, во вкладке SIGNAL PRO.

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXdjUhhqQXsDNtSurTWqw1mDDAZoIHp1OeNGhlcrcJPC3HZIYdl7CNCveGfJskjtzwAa3cHMsrUFHXruDaipELj3wiQUIxM_XViCJ93QDvGcaVa8JVye4x3buHyRddBNsR7MW0M9Hg?key=IbnQ9QC0ZrgOH91pJKt7uA)

После чего вам откроется окно с выбором замечаний. Все замечания подгружаются прямо из реестра веб-приложения DOCS. Найдите с помощью фильтра “Типа” и поисковой строке нужное замечание и нажмите “Продолжить”.

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXfcagp5ZtRj8MpyZAIiUjCdKHkc5s6ejJZcR8z1-RTVWqZ4augiP0gB-_wS2_2e3U5w0BxLQJsZb5jghdiDACwzk8BbEEIw8U_9GzfYBYxDC6l2vMNhZze_4O6Iue2MbVXXMTJr?key=IbnQ9QC0ZrgOH91pJKt7uA)

Элементы будут выделены в цвет замечания и в свойствах, в категории SIGNAL, можно будет увидеть ссылку на замечание в реестре веб-приложения, а также комментарии к нему:

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXc8DJIqMP0oC5ZrKbCkQub9V7QsutStLCZlgAmCtlRRt54_sYITPYUtsipBwTVfhIp7xQNXEq7s7NtXJW8f3u3oH6PPFumOJVKAAfXSmVX3Es76nlyfZeOfMgA7zMaTUUyK2NVWhw?key=IbnQ9QC0ZrgOH91pJKt7uA)

  
  
  
  
В окне выбора также можно редактировать существующее замечание. Изменения сохраняются в DOCS. Создание и редактирование доступны с учётом прав пользователя на тип замечания проекта.

После сохранения выберите замечание и продолжите привязку к элементам модели.


## Импорт замечаний
### Импорт замечаний {#from_docs}
  
> *Инструмент позволяет импортировать и закреплять замечания с привязкой по элементам, из модели SIGNAL DOCS в ту же модель Navisworks, по коду элементов.*
{.is-info}

В веб-приложении SIGNAL DOCS, в модели nwd. создайте замечание с привязкой по элементу.

1\. Откройте модель и через “плюсик” и создайте замечание

2\. В модели выберите нужные элементы на которые нужно задать замечание.

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXefRvSk8VPARQJlfvl2FUljwICSPXtl2_rE_5-4Y3A0I2d3JUK1FTkNEwyPg_fpwOKuCG5cI1wa1_R9y-Rr4xKd2FHOCRiGgBP-ZwZ5HHB_TmXXxtlNndlXfnvQ-Q8BKvcTOm4eTA?key=IbnQ9QC0ZrgOH91pJKt7uA)

3\. Нажмите “Сохранить выбор” и далее заполните все оставшиеся поля по необходимости.

4\. Привязанные элементы будут записаны в левом окне замечания.

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXcBjMQ2HfUn_d_1XunZ7cR68tm_LP-kBeAYZl3fTFduSX0uWx6YTrIn6scJqpLItNlIFWO2BCwJW-fRzOcwPH7raWHN6d8yGzT_QBQMVsZGv83zpw0LojJZv70TXPbQ9c7_3LAo9A?key=IbnQ9QC0ZrgOH91pJKt7uA)

5\. Сохраните замечание и перейдите в Navisworks.

В Navisworks откройте ту же модель которая загружена в DOCS. После чего во вкладке SIGNAL PRO, в категории Замечания, нажмите “Импорт замечаний”.

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXfhtEAwHDzagCGKGs2Th3NH7whFb20OFsnL0NjTcpmeEZ33X_lZwNdaxAXTdTM61TNQqLi34UL1Zat-uz2WgkgYesK2p38v3HT_Q7TtwnwRW6F-H3KXC1xC2wmPOm0G5BTUzSrJPw?key=IbnQ9QC0ZrgOH91pJKt7uA)

> ВАЖНО! Если вы ранее не указывали в настройках SIGNAL PRO компанию и проект - инструмент доступен не будет!
{.is-warning}

Откроется окно с указанным в настройках проектом. Выберите тот же файл в котором были созданы замечания ранее.

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXeecV_QE2VEcJRZBtaVkCvLx6mCt6WGd--QGZvMnUQR7fMlRGLgfRpMMeNMwy_5-dZtRTpL2q9QOgzF5kwfiJl3Nn7K8hDm9SHO2o0BuSxOK4qeFcLNqBf5Ayx-GDl7itw6_9eQxQ?key=IbnQ9QC0ZrgOH91pJKt7uA)

После чего, все замечания по модели загрузятся и привяжутся по идентификаторам к элементам.

При успешной загрузке выйдет это окно:

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXeIHhlHTevpg5lgO-aKYvMqbVydBCwDIoIof4SCdfpiPd6zzqdLHWEA_zz7QXg0eflbDl7IqM5gVWNY5zgeVxYzohXE_rXJv_ak-BNRW5usFmFZw7V5pznvIyadhNyq1YIHOP79?key=IbnQ9QC0ZrgOH91pJKt7uA)

Элементы перекрасятся в цвет замечания и будут иметь в свойствах категорию SIGNAL, в которой будет описано замечание.

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXc9vNcQiE-yzQfZ4lxzYhp1CGcgrdNpKuFZYaFnKBQ3Yf0inmw_5pjG5HTjjiP1KV30Mj_MfcaJq6y_2ENnAKTLp_CCiKfITFCTjJRZj9pbyoiORTz9brsKjFoxHTDyZMqj1pE0?key=IbnQ9QC0ZrgOH91pJKt7uA)

#
<sub>**[<   TOOLS FOR NAVIS. Согласование](/ru/tools/navis/approval)     **|**     [TOOLS FOR NAVIS. Расчет   >](/ru/tools/navis/calculation)**</sub>
