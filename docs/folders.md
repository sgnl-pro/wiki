---
title: DOCS. Документы
description: "Загрузка и версии файлов, пакетные команды, маски именования, подписание и управление папками DOCS"
published: true
date: 2026-11-05T13:54:22.302Z
tags: 
editor: markdown
dateCreated: 2025-09-09T09:17:01.781Z
---

<sub>**[<   DOCS. Настройки проекта](/ru/docs/settings)     **|**     [DOCS. Работа в файлах   >](/ru/docs/viewers)**</sub>

<summary style="font-size: 16px; color: #0D47A1; background: #E3F2FD; border-radius: 7px; border: 1px solid #64B5F6; display: flex; gap: 10px; padding: 5px 16px; display: block; margin-top: 10px;">
<span style="flex-grow: 1;"> <a href="/docs/folders/updates" onclick="event.stopPropagation();" style="color: inherit; text-decoration: none;">🔄 Что нового (история изменений этого функционала)</a></span>
</summary>

----
  
> См. также:
> • **[DOCS. Работа в файлах](/docs/viewers)**
> • **[DOCS. Публикация файлов](/docs/sharedSettings)**
{.is-info}

  
  
----
<!-- Оглавление в виде карточек -->
<div class="toc-grid">
  <!-- 1. Добавление файлов (Зеленый) -->
  <div class="toc-card toc-green">
    <h4 class="toc-card-title"><a href="#addingFiles">1. Добавление файлов</a></h4>
    <ul class="toc-list">
      <li><a href="#uploadings"><span class="toc-badge">1.1</span> Загрузка файлов</a></li>
      <li><a href="#statuses"><span class="toc-badge">1.2</span> Статусы файлов</a></li>
      <li><a href="#versions"><span class="toc-badge">1.3</span> Версионность файлов</a></li>
      <li><a href="#weblinks"><span class="toc-badge">1.4</span> Добавление ссылок</a></li>
      <li><a href="#bulk-actions"><span class="toc-badge">1.5</span> Действия с несколькими файлами</a></li>
    </ul>
  </div>

  <!-- 2. Подписание документов (Зеленый) -->
  <div class="toc-card toc-green">
    <h4 class="toc-card-title"><a href="#signing">2. Подписание документов</a></h4>
    <ul class="toc-list">
      <li><a href="#crypto_pro"><span class="toc-badge">2.1</span> Подписание ЭЦП</a></li>
      <li><a href="#faximile"><span class="toc-badge">2.2</span> Ручное подписание (факсимиле)</a></li>
    </ul>
  </div>

  <!-- 3. Фильтрация (Зеленый) -->
  <div class="toc-card toc-green">
    <h4 class="toc-card-title"><a href="#filters">3. Фильтрация</a></h4>
    <ul class="toc-list">
      <li><a href="#filters"><span class="toc-badge">3.1</span> Быстрые фильтры и поиск</a></li>
    </ul>
  </div>

  <!-- 4. Экспорт данных о файлах (Зеленый) -->
  <div class="toc-card toc-green">
    <h4 class="toc-card-title"><a href="#export">4. Экспорт данных о файлах</a></h4>
    <ul class="toc-list">
      <li><a href="#export"><span class="toc-badge">4.1</span> Выгрузка реестра файлов</a></li>
    </ul>
  </div>

  <!-- 5. Администрирование (Фиолетовый) -->
  <div class="toc-card toc-purple">
    <h4 class="toc-card-title"><a href="#admin">5. Администрирование (Админ)</a></h4>
    <ul class="toc-list">
      <li><a href="#structure_tree"><span class="toc-badge">5.1</span> Создание структуры дерева</a></li>
      <li><a href="#naming-masks"><span class="toc-badge">5.2</span> Маски именования файлов</a></li>
      <li><a href="#access_folders"><span class="toc-badge">5.3</span> Настройка прав доступа</a></li>
      <li><a href="#subscribe"><span class="toc-badge">5.4</span> Подписка на папки</a></li>
      <li><a href="#trashbin"><span class="toc-badge">5.5</span> Корзина удаленных файлов</a></li>
    </ul>
  </div>
</div>  
  
----
  
  
# Вкладки {.tabset}
## 1. Добавление файлов
### 1. Добавление файлов {#addingFiles}  
### Вкладки {.tabset}
  
#### 1.1. Загрузка файлов
###### 1.1. Загрузка файлов {#uploadings}

Если для папки настроены [маски именования](#naming-masks), система проверяет имена и расширения файлов при загрузке. В окне загрузки исправьте отмеченные ошибки, прежде чем подтверждать загрузку. Примеры допустимых имён и общего правила для других форматов приведены в разделе [«Маски именования файлов»](#naming-masks).

В папке с маской DOCS также проверяет обязательные атрибуты, назначенные файлам в этой папке. Заполните недостающие значения в окне размещения. При загрузке новой версии система подставит сохранённые значения файла и попросит заполнить только недостающие.
  
**Способ 1.** Для загрузки файлов можно воспользоваться “Перетаскиванием” файлов из проводника в SIGNAL DOCS.

![addfiles_1.gif](/sgnl_docs/docs_documents/addfiles_1.gif)

**Способ 2.** В нужной папке нажать “+”  → выбрать файл →  в открывшемся окне выбрать файл для загрузки.

![addfiles_2.gif](/sgnl_docs/docs_documents/addfiles_2.gif)

**Способ 3.** Если в системе уже загружен файл предыдущей версии, загрузите следующую версию через контекстное меню файла: нажмите на файл правой кнопкой мыши и выберите **Загрузить версию**.

Способ подходит, даже если название файла на компьютере и название файла в SIGNAL DOCS не совпадают.

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXezyz6BgmOBWw5JINshCPQaBOQ6ihoHPf9gge44Ur9JEA3n2s26X8Lw1zPktlSS0nobpym6OzCrdLE1gNXFIPGX7lvTW8NhoL6KHWZ5M4jQbvqGw4XrnuvdK2-rJwqd93S5l1eEqCk30_ak3qQ7FA?key=6Xw886XRITsgkPdRw22mAg)

**Пакетное обновление версий**

Чтобы загрузить новые версии сразу для нескольких файлов:

1. Выделите файлы в папке. Если вместе с файлами выделены папки, система не добавит их в список обновления.
2. Нажмите на один из выделенных файлов правой кнопкой мыши и выберите **Загрузить версию**.
3. Выберите на устройстве файлы с новыми версиями. Система автоматически сопоставит файлы с одинаковыми именами. Если однозначного совпадения по имени нет, система также может сопоставить единственную пару файлов с одинаковым расширением.
4. Проверьте пары в окне сопоставления. Перетащите файл к нужному файлу DOCS, чтобы изменить пару. При необходимости добавьте или удалите файлы как со стороны DOCS, так и со стороны устройства.
5. Нажмите **Загрузить**. Если сопоставлены не все файлы DOCS, подтвердите загрузку только сопоставленных пар или вернитесь к редактированию.

Для каждого файла можно выбрать только новую версию с тем же расширением. Если файл DOCS занят другим пользователем, обновить его версию нельзя: сначала дождитесь освобождения файла.

![Окно сопоставления файлов для пакетного обновления версий](/release_notes/2026-17-обновление_версий.png =1200x)

  
  
  
  
#### 1.2. Статусы файлов
###### 1.2. Статусы файлов {#statuses}
  
В таблице документов рядом со статусом согласования отображается отдельный столбец с итоговым статусом файла в последней итерации согласования. Столбец можно скрыть в настройках таблицы.

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXfU_oj9iPjyCpppYbuRAZJ5yVvVqWMtsiYSdYwAFow3dL9N4D_hhEn3BHohIpC-z2EFmOf7cngpuMNnIFodLFdpqQz0K0_qTBQeRdfLhw6_Xpimj0G10p-AonKfpxQEmf6nxEPb5anDqX7FoOlJmQ?key=Jk1iD7eu81nhSX4JQcW_nQ =70%x)

Статусы также доступны в окне просмотра версий

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXdjLM5FbTqx8reXsPZ82UfJUa8T7Fv_6HH7CMFASVR2bKK3rowxGJ78oikaxiK_UEY9U9U5G05iCk9gNq_g-MLsZNMJK74fDQQuZV6EbCdi-NfYlLSJAuKwH5QE-Uy2rjGche-WAS7Y0nWPxBxqBA?key=Jk1iD7eu81nhSX4JQcW_nQ =70%x)

При нажатии на статус открывается комплект согласования.

Доступные статусы:

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXdz75f8gppb0d6zBPUsFUQjv6QLha_goCtuKBBjZckrsSDtjUaK4mirkbHPURi6IpF3eYbOiPodoD4by1LXlOnVrDLp6azYf3SI9zGlB-HwHBjFrRqQlA4QOB77RdJOdCkECwufiZKM9u1UDnDyKQ?key=Jk1iD7eu81nhSX4JQcW_nQ =70%x)

  
  
  
#### 1.3. Версионность файлов
###### 1.3. Версионность файлов {#versions}  
В сервисе SIGNAL DOCS доступна работа с версиями файлов. Предыдущая версия файла сохраняется в истории, при загрузке нового файла с таким же именем. Таким образом, версионность позволяет отслеживать различные версии файла и возвращаться к предыдущим версиям при необходимости.

1\. Чтобы открыть историю файла, нажмите на номер версии файла в колонке “Версия”

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXci1WYOTWRlPLxvydlk6kgDnPsMfT4VKRO4XeAUO4txhpgzGRaJgy7MpX7brorU7K7p2HSIbQ0KKSHQur8kVisiRnLSQoNPui4QhCbFszdztFRTyUt737G0pZfANQLaoBOC-5LZwZCMCSz-Hcn6?key=TFBRQnMDqnFewlQGqykJ7w =70%x)

2\. Откроется окно со списком всех версий файла с информацией о том, кто и когда добавлял документ. Напротив актуальной версии файла стоит отметка (Текущая).

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXdzA_5v1j-oVdELyYAZZ_GRjcTc3Xlu0C-9KOThw5At4pzWEXUan1S8Ny97KFiThVODhev4m90LIZCOEcFQo4cSIMZ4wlWhm4q5P7DQmAOGISPp8yn7_YgZhGlZPlekaXvnJeIqoibDbc1xWqxKzg?key=TFBRQnMDqnFewlQGqykJ7w =50%x)

-   Пользователи с правами доступа на редактирование могут сделать старую версию текущей. Для этого необходимо нажать . При этом номер версии останется исходным
-   Для скачивания любой версии файла нажмите [](https://wiki.sgnl.pro/uploads/images/gallery/2023-08/image-1691669882765.png)

![image-1691669882765.png](https://lh7-rt.googleusercontent.com/docsz/AD_4nXfzUyfdfMF3fnVdE9rkXntbpHGKOGzbNK-cdQJztMfgUOA0lZJ9cSfO1Gqsa3aOz5pTf8ziwbPmK83kqhPSsQG5ySuoKzH4nCqCyfiYm2xSY_ZDevSZQdCZoYPhsHaRwAOBkMzrTB3TKvnxoA3Liw?key=TFBRQnMDqnFewlQGqykJ7w )

![image-1691669859628.png](https://lh7-rt.googleusercontent.com/docsz/AD_4nXdjEhR1qqIsFdPu_osfcvkJZ5DO8uE1g0s1320xhdHdc2fxyO5WCQFmz_8SMYU1jYZJIs8qAMRscy9KlHP8zth22qXj9aK2flW8K4BXD8GJ8xHwhwtyP04P5bqQ06x0r2wqtiGDP7ZlrLGNDVOW?key=TFBRQnMDqnFewlQGqykJ7w )

#### 1.4. Добавление ссылок
###### 1.4. Добавление ссылок {#weblinks}  
В сервисе SIGNAL DOCS возможно добавлять ссылки на Google Документы и Google Таблицы, а также любые другие ссылки на сторонние сервисы.

1\. Нажмите + и выберите “Ссылка”

2\. В появившемся окне впишите название файла и вставьте скопированную ссылку на docs.google в поле “Ссылка на файл”. Нажмите “Загрузить”

3\. Будет создан файл, при нажатии на который Документы и Таблицы google будут открываться в сервисе DOCS, остальные ссылки будут открываться в новой вкладке браузера.
  
![add_weblink.gif](/sgnl_docs/docs_documents/add_weblink.gif =50%x)

 

  
  
  
  
  
  
#### 1.5. Действия с несколькими файлами
###### 1.5. Действия с несколькими файлами {#bulk-actions}

1. Выделите нужные файлы в таблице документов.
2. Нажмите правой кнопкой мыши на одном из выделенных файлов.
3. Выберите действие в контекстном меню. Оно применяется ко всему выделению.

<p>
<img src="/release_notes/2026-20-docs-bulk-menu.png" alt="Контекстное меню для нескольких выделенных файлов DOCS" width="1200">
</p>

В зависимости от состава выделения, прав и настроек проекта доступны перемещение, копирование, скачивание, удаление, загрузка новых версий, добавление в согласование или передачу, подписание и обработка моделей. Если действие недоступно для выбранного набора, команда не показывается или недоступна.

Переименование и создание публичной ссылки относятся к одному файлу и скрываются при множественном выборе. Если открыть контекстное меню на файле вне выделения, действия будут относиться к этому файлу. Для пакетного обновления версий следуйте [инструкции загрузки](#uploadings).

При перемещении файла между папками с одним и тем же атрибутом типа **«Список»** значение атрибута переносится вместе с файлом.

##### Блокировка файлов {#file-lock}

Чтобы защитить файл от изменений, откройте его контекстное меню и нажмите **«Заблокировать»**. Команда доступна с правом **«Редактирование»** на папку. Можно заблокировать несколько файлов одновременно, если каждый из них свободен. Если файл открыт для редактирования в Collabora, дождитесь окончания сессии. По значку замка видно, кто и когда заблокировал файл.

Заблокированный файл можно просматривать, скачивать и копировать при наличии соответствующих прав. Перед редактированием, загрузкой новой версии, переименованием, перемещением или удалением откройте контекстное меню и нажмите **«Разблокировать»**. Снять блокировку может любой редактор папки.

<p>
<img src="/release_notes/2026-21-docs-manual-lock.png" alt="Команда «Заблокировать» в меню двух выбранных файлов DOCS" width="1200" style="width: auto; height: auto; max-width: min(100%, 1200px);">
</p>

## 2. Подписание документов
### 2. Подписание документов {#signing}
#### Вкладки {.tabset}  
##### 2.1. Подписание ЭЦП
###### 2.1. Подписание ЭЦП  {#crypto_pro}

При пакетном скачивании файлов электронной подписи SIG можно выбрать до **1000 файлов** за одну операцию.

> Для подписания документов из раздела **Документы** применяются [Настройки → Сервисы → ЭЦП](/docs/settings#services)
{.is-warning}
  
Для подписания документов необходимо установить плагин [КриптоПро](https://cryptopro.ru/).

1\. Чтобы подписать несколько документов, поставьте галочки напротив файлов и нажмите “Подписать”. Для подписания одного документа нажмите ПКМ →  Подписать.

2\. Выберите нужный сертификат из списка, способ подписания (встроенная подпись доступна только для PDF файлов) и нажмите “Подписать”. Все выбранные файлы будут подписаны.
  
Чтобы посмотреть подписи файла, нажмите иконку в столбце “Подпись”. В открывшемся окне Вы можете скачать файл со всеми подписями или отдельную подпись каждого пользователя в формате SIG.

![files_signing.gif](/sgnl_docs/docs_documents/files_signing.gif =50%x)

##### 2.2. Подписание ручное
###### 2.2. Подписание ручное  {#faximile}  

> В SIGNAL DOCS доступно подписание документов с помощью ручной подписи, которую можно вставить из файла изображения или нарисовать прямо в сервисе. Все созданные подписи сохраняются для повторного использования
{.is-info}

Откройте файл, который планируете подписать и в верхнем углу выберите инструмент "Подписать" - "Ручная подпись"
>Ручная подпись доступна только с PDF файлами
{.is-warning}
  
![faximile_start.png](/sgnl_docs/docs_documents/faximile_start.png)  
  
В открывшемся меню будут доступны все ранее созданные подписи, а также 2 инструмента:
  1. Загрузить подпись как файл с компьютера
  2. Создать подпись в SIGNAL DOCS
  
![faximile_mpdal.png](/sgnl_docs/docs_documents/faximile_mpdal.png)  
![faximile_drawing.png](/sgnl_docs/docs_documents/faximile_drawing.png)  
  
После выбора файла подписи нажмите подтвердить и выберите место размещения подписи на листе, а также настройте ее масштаб. Также будет открыто окно со всеми подписями в документе. Вы можете располагать одну или несколько подписей на разных листах, управляя ими через это окно.
  
![faximile_position.png](/sgnl_docs/docs_documents/faximile_position.png)  
  
После того как все подписи размещены нажмите "Завершить" в окне создания подписей. Будет создана новая версия файла, а в колонке "Подпись" появится запись о вашей факсимиле  
  
![faximile_finish.png](/sgnl_docs/docs_documents/faximile_finish.png)  
  
  
  
## 3. Фильтрация
###### 3. Фильтрация {#filters}
  
<details class="signal-video is-info" style="margin: 1em 0; border-left: 4px solid #64b5f6;">
<summary style="cursor: pointer; padding: 0.55em 0.8em;"><strong>Видео. Фильтры, поля и атрибуты</strong> · 12:34</summary>
<iframe src="https://rutube.ru/play/embed/711c787788f1e03131a05563ba28599c?autoplay=false" title="Фильтры, поля и атрибуты" width="100%" loading="lazy" allow="fullscreen; picture-in-picture" allowfullscreen style="display: block; max-width: 960px; min-height: 180px; aspect-ratio: 16 / 9; border: 0;"></iframe>

[Открыть на RUTUBE](https://rutube.ru/video/711c787788f1e03131a05563ba28599c/) · [Telegram](https://t.me/signal_docs/259) · [YouTube](https://youtu.be/FnXnPphpW18) · [VK](https://vkvideo.ru/video-223002264_456239058)

</details>
  
Для работы с файлами доступна панель быстрых фильтров, расположенная в верхней части экрана, а также фильтры по атрибутам и поисковая строка

При активации быстрого фильтра  отображаются файлы в выбранной папке, соответствующие запросу.

![quick_filters.png](/sgnl_docs/docs_documents/quick_filters.png )

Условные обозначения:

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXdl1qxRXYvWnau_9CTvQuQSIr55tuUG-7X1z1a8sFPvQGW4TmGa-DCTm5v7OUoeg7mbLN369-3Gf421oUKkvXaQ9pkrEt4-EpNlm8l1keIJfIyNDe1IXVsTYxhqhokkBWFOp32bOSjR7qqFR4gtFQ?key=Vis5mNfFGhcjlsBry-oKGw =70%x)

Фильтры по дня и по форматам можно использовать одновременно. Например, найти файлы формата PDF, загруженные за последнюю неделю.

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXeSvKFz2UUSpqY4Fse4Owgit-POdvXcBT_KL78IUV2BK44prCTCv0wcohxuj0UUbcdAYPX5jmVeBQ1yiWU8_9n88RLC8702pnf3h6PVpqp5aqiJcOpLqpwoqIdgN0dTLpJxhUBN-BDxezv_IU83TA?key=Vis5mNfFGhcjlsBry-oKGw =70%x)

  
  
  
  
  
  
  
## 4. Экспорт данных о файлах
###### 4. Экспорт данных о файлах {#export}
  
В SIGNAL DOCS можно экспортировать данные о всех файлах в проекте. Полученные данные можно использовать в аналитических целях.

Для экспорта данных перейдите в раздел документы, и в правом верхнем углу нажмите 

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXc9TsltLu2DO2dVWuZKilvc2LgqyygzW783VsCEXb_Gpc0jdMWhzxjQKErJYag-VrkFiqsMZ1nvlHrI0k5CUGUXRt04XyIXYIPyoM3RwqnrbfsYlG8ojZbMQhGQy1hE8A?key=3A7uOwmP0D1pvIhJPefBkZc9 )

 → Экспорт

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXcHE6zGoJSwiLu2f3AmYMS3uZ18yyGjj9x1YUW4-GFH0poaGuWCVh2XWEGpkeKMAil4Aw8tImaZNbXI2lC8VZspd58KMG4HpvnbJHoTZikM4Q0I4XKUfJ2QkFxmfmIQH7U?key=3A7uOwmP0D1pvIhJPefBkZc9 =70%x)

Результат:

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXfhSwUMPiVcWkJcWpEdkky2Yx6j5pDWNlK1-gIiWQtjiLjE5N5bHlrTwweNxR0zzyQWdk0U2Bl8IGd_HFwDrsF1mJiqwx-725yCwWDFlC71NUj87UYQvLpNitdvr59TFJM?key=3A7uOwmP0D1pvIhJPefBkZc9 =70%x)

  
  
  
  
## 5. Администрирование
###### 5. Администрирование {#admin}  
  
> Описанные здесь функции доступны только **Администратору проекта**
> {.is-warning}  
  
<details class="signal-video is-info" style="margin: 1em 0; border-left: 4px solid #64b5f6;">
<summary style="cursor: pointer; padding: 0.55em 0.8em;"><strong>Видео. Вход в проект и права доступа к папкам</strong> · 11:31</summary>
<iframe src="https://rutube.ru/play/embed/e03d00bc13f1ec5f9a5349f4e0cf0c23?autoplay=false" title="Вход в проект и права доступа к папкам" width="100%" loading="lazy" allow="fullscreen; picture-in-picture" allowfullscreen style="display: block; max-width: 960px; min-height: 180px; aspect-ratio: 16 / 9; border: 0;"></iframe>

[Открыть на RUTUBE](https://rutube.ru/video/e03d00bc13f1ec5f9a5349f4e0cf0c23/) · [Telegram](https://t.me/signal_docs/255) · [YouTube](https://youtu.be/m3YP_LYgpcM) · [VK](https://vkvideo.ru/video-223002264_456239057)

</details>
  
### Вкладки {.tabset}
#### 5.1. Создание структуры дерева
###### 5.1. Создание структуры дерева {#structure_tree}
Существует несколько способов для создания папок структуры в Вашем проекте:

**Способ 1. Вы можете создать папки вручную.**

Для этого нажмите ПКМ на папку → "Добавить папку"

![add_structure1.gif](/sgnl_docs/docs_settings/add_structure1.gif =50%x)

**Способ 2. Если у Вас есть структура проекта на компьютере, то Вы можете перенести ее в DOCS.**

При загрузке структуры с компьютера переносятся и пустые вложенные папки.

Перетащите вашу структуру из проводника в область DOCS

![add_structure_2.gif](/sgnl_docs/docs_settings/add_structure_2.gif =50%x)

**Способ 3. Папочную структуру также можно перенести в новый проект из предыдущего или типового проекта.**

Для этого удалите все папки в Вашем новом проекте. 
Далее нажмите ПКМ на папке "Файлы проекта" ➤ "Скопировать структуру папок".  
В открывшемся окне выберите из списка типовой проект и нажмите "Копировать". 
Таким образом, папочная структура будет скопирована из типового проекта в новый проект.

![add_structure3.gif](/sgnl_docs/docs_settings/add_structure3.gif =50%x)

**Системные папки** для документов замечаний и форм создаются из настроек соответствующего типа. В них автоматически сохраняются сгенерированные DOCX- и PDF-файлы и вложения форм. Их нельзя переименовать или переместить как обычные папки. Настройка папки и синхронизация её доступов выполняются в [типе замечания](/docs/issues#general) или [типе формы проекта](/forms/settings).

При перемещении или копировании папки без масок именования нельзя выбрать целевую папку с настроенными масками. Вложенную папку нельзя выбрать местом назначения при перемещении её родительской папки.

#### 5.2. Маски именования файлов
###### 5.2. Маски именования файлов {#naming-masks}

Откройте контекстное меню папки → **«Настройки»** → **«Настроить атрибуты и маски»**. Здесь можно задать правила имён файлов. Подробная инструкция по настройке, включая маски с атрибутами, приведена в статье [«Настройки проекта → Маски»](/docs/settings#masks). Для каждого правила укажите маску имени без расширения и одно или несколько расширений без точки, разделяя их запятой. Несколько правил для одного расширения задают допустимые варианты имени.

Например, для папки с проектной документацией можно использовать такой набор:

| Маска имени | Расширения | Примеры разрешённых файлов |
| --- | --- | --- |
| `АР-*` | `pdf, dwg` | `АР-План.pdf`, `АР-Фасад.dwg` |
| `КР-*` | `pdf, dwg` | `КР-Фундамент.pdf`, `КР-Перекрытие.dwg` |
| `Смета*` | `xls, xlsx` | `Смета-01.xls`, `Смета-02.xlsx` |
| `*` | `*` | Другие форматы с любым именем, например `Фото.png` |

![Несколько масок для разных расширений](/release_notes/2026-19-naming-masks.png =680x)

Символ `*` заменяет любое количество символов, `?` — один символ. Эти шаблоны поддерживаются и в расширениях: `doc*` подходит для `doc` и `docx`, а `xl?` — для `xls` и `xlt`. Отдельное расширение `*` задаёт правило для форматов, у которых нет специальных правил.

При загрузке система проверяет имя файла. В приведённом примере `Фото.pdf` не подходит: для PDF разрешены только имена с префиксами `АР-` или `КР-`. Правило для остальных форматов к PDF не применяется. Файл `Фото.png` проходит по общему правилу.

![Проверка имён и расширений при загрузке](/release_notes/2026-19-naming-validation.png =700x)

Файлы, не прошедшие проверку, отмечаются ошибкой. Исправьте имя в окне загрузки или измените файл на устройстве, прежде чем подтверждать его загрузку.

#### 5.3. Настройка прав доступа к папкам
###### 5.3. Настройка прав доступа к папкам {#access_folders}
  
<details class="signal-video is-info" style="margin: 1em 0; border-left: 4px solid #64b5f6;">
<summary style="cursor: pointer; padding: 0.55em 0.8em;"><strong>Видео. Создание проекта, добавление пользователей, права на папки и работа с файлами</strong> · 12:08</summary>
<iframe src="https://rutube.ru/play/embed/328b9099b6b7bea60e0235993cab47ab?autoplay=false" title="Создание проекта, добавление пользователей, права на папки и работа с файлами" width="100%" loading="lazy" allow="fullscreen; picture-in-picture" allowfullscreen style="display: block; max-width: 960px; min-height: 180px; aspect-ratio: 16 / 9; border: 0;"></iframe>

[Открыть на RUTUBE](https://rutube.ru/video/328b9099b6b7bea60e0235993cab47ab/) · [Telegram](https://t.me/signal_docs/194) · [YouTube](https://youtu.be/QwunTC_lYDo) · [VK](https://vk.com/wall-223002264_13)

</details>
  
В SIGNAL DOCS администраторы проекта могут давать различные права доступа пользователям и ролям на конкретные папки.

-   **Просмотр** \- пользователи могут только открывать и просматривать файлы в папках
-   **Скачивание** - пользователи получают возможность скачивать файлы из папок
-   **Загрузка** — пользователи могут загружать свои файлы в папку, а также заполнять, изменять и очищать значения атрибутов файлов в этой папке.
-   **Редактирование** - пользователи получают полный доступ на редактирование файлов в папке (удаление, переименование и т.д.)

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXcWQWZqiRxX7JS_D20YPLEFX7eV26pgTIHa7CeFRjB1lqkoocLLWfFkDwjHxHFt9suT83T5nc3DyxK7kv9WOPtZJPgEJ9JxOqgU8Ajc6ewir1BQCw9qH12RLgCGvhFvyJCXt1rHmbSD8C3skqHx?key=H_gsEk68-7fVudPNDTx0iQ =70%x)

**Способ 1. Настройки прав доступа через папочную структуру**

1. Чтобы зайти в настройки доступа, нажмите ПКМ напротив папки ➤ “Редактировать доступ”
2. В открывшемся окне нажмите "Добавить". Далее из списка выберите пользователя или роль и нажмите "Добавить". В одной роли могут находится несколько пользователей, например, Проектировщики. ([_см. Создание ролей_](/hub/admin#roles))
3. После добавления пользователей задайте им определенные права доступа на папку в столбце ПРАВА.  При этом, подпапки наследуют права доступа родительской папки.

![folder_permissions1.gif](/sgnl_docs/docs_settings/folder_permissions1.gif =50%x)
  
**Способ 2. Настройки прав доступа в настройках проекта**

1\. Перейдите в “Настройки” раздел “Права доступа”

2\. Строками является папочная структура проекта. Колонки отвечают за уровень доступа. В ячейках выберите роли, в соответствии с их доступом к папкам

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXdHl7VFjffKFYIRlREV8BTxmfCPoGAkhhmozKYOe491o4mWV2y-vcIGucf0Pt10fW9rJRoJXHoMSZGDJS3iIYKJjbaPboEGG4GO_v-3_uSGZPBdlEVRG2KMp1EBx7aclAs?key=H_gsEk68-7fVudPNDTx0iQ =80%x)


#### 5.4. Подписка на папки
###### 5.4. Подписка на папки {#subscribe}
Администратор проекта может подписать роль на папку для получения уведомлений об изменениях, которые произойдут в папке.

Для этого нажмите три точки → Настроить подписки → Добавить роль.

![add_subscribe1.gif](/sgnl_docs/docs_settings/add_subscribe1.gif =50%x)  
  
  
#### 5.5. Корзина
###### 5.5. Корзина {#trashbin}
Все удаленные файлы хранятся в корзине. Восстановить файлы может только администратор проекта.

1\. Перейдите в папку, где был удален файл, и в нижнем левом углу нажмите “КОРЗИНА”

![image-1691669998031.png](https://lh7-rt.googleusercontent.com/docsz/AD_4nXcoDdoDh85FsNzrf_TDPbu8UK6cs8Rl2lM4HwJ3Ot5n5KE2RPFKtXcuBkZCmYj09uBG0XQVvL_iN9ioLbgLAwSia6MEERtyoWiQ_QKVzRaI_Ty4UnvXeC5TbI4MFXSNBFIgzH2_k3t7UPwaL5SoJw?key=4G6B2ISZ0ztQv4QGxaT-0w =70%x)

2\. Появится список файлов, содержащихся в корзине, с информацией о том, кто и когда удалил файл. Для восстановления поставьте галочки напротив файлов и нажмите “Восстановить”. Для восстановления одного файла нажмите ПКМ ➤ Восстановить.

![image-1711962151947.png](https://lh7-rt.googleusercontent.com/docsz/AD_4nXcB1tIWMzu_j6fKQVrogfg9PGWuhoAJ_aodTC_Sn0Tvna8utkZgd-95HDNzQY8ntDuNXVwN9aTeDPntd0pfMtoiAKa_yyNeLs5SmT3YO8-Yd2Z2I3qZIx0pKdavk1mcqAlYVsZXcdKvORkHQimC?key=4G6B2ISZ0ztQv4QGxaT-0w =70%x)

3\. Для выхода из корзины снова нажмите “КОРЗИНА”

#
<sub>**[<   DOCS. Настройки проекта](/ru/docs/settings)     **|**     [DOCS. Работа в файлах   >](/ru/docs/viewers)**</sub>
