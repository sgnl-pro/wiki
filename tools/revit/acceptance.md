---
title: TOOLS. Приемка
description: 
published: true
date: 2026-12-14T06:49:23.526Z
tags: tools
editor: markdown
dateCreated: 2025-09-21T13:25:49.821Z
---

<sub>**[<   TOOLS FOR REVIT. Утилиты  ](/ru/tools/revit/attachments)     **|**     [TOOLS FOR REVIT. Расчеты   >](/ru/tools/revit/calculations)**</sub>

---

**Завершить / Принять / Запланировать**

> Используя команды Завершить (Completed), Принять (Accepted) и Запланировать (Planned) можно присвоить соответствующий статус зафиксированным элементам.
{.is-info}


1\. Нажмите на панели Приемка ➤ Завершить/Принят/Запланировать

![image-1683718600854.png](https://lh7-rt.googleusercontent.com/docsz/AD_4nXfkdckRPkArBhtix038IbvDqGxLb1WDpiTYtiOA77Y82JXo5USW2XCsb0wDRxzuvt91xMBbudF0rx_JoD7_rGr7n1zrEqIeQWvfQGO-iuWOQJ_9Ugsu3Tr0wBGLCNzXLoc5Lg0acgqbELblXetyWQ?key=kt81iM3ciLODUbgJqU2iyw)

-   **Завершить** - дата фактического выполнения.
-   **Принять** - дата согласования/оплаты по КС-2,3.
-   **Запланировать** - плановая дата с назначением исполнителя.

2\. Выберите элементы, которым необходимо присвоить статус, и в верхнем левом углу нажмите Готово

![image-1683718612910.png](https://lh7-rt.googleusercontent.com/docsz/AD_4nXfUNapwvOQvqyd_RhwbYKC3gNRE5FcT57s0ARiMX1MAkkut_J48ntyjsTUzG6RTw0MKRmYlBqMvIgQUTqMXCzINz6lO2NpZtbSLqdpaHViVdolqqLipif0FPvXzrUjnAtstSS4nZ5_lc2x87ya2?key=kt81iM3ciLODUbgJqU2iyw)

Окна настроек команд Завершить/Принять/Запланировать выглядят одинаково

![image-1683718622450.png](https://lh7-rt.googleusercontent.com/docsz/AD_4nXf6xKBzlKod5PbxUHPadihbuK2edD7butUlslal7vYwyo-DbvYhtE7DPdL4PLXWLPBuPAONxl2PeuvGTD91eApJp4gG9mTCcRyKx7q-sI4YAHUfhRlz9_wu4T-oYMrWMrq0lPVvosJCb6KiNbapIQ?key=kt81iM3ciLODUbgJqU2iyw)

-   ***В строке “Дата”*** укажите дату завершения/принятия/планирования работы
-   ***В строке “Вид работ”*** выберите из списка вид работы, связанный с элементом. Работы можно добавлять двумя способами - ручной ввод или импорт таблицы Excel (см. подробнее [_“Настройка видов работ”_](https://youneedawiki.com/app/page/1VLLM1r4mzBWKsvB90kmVSEVMfyjC_VjQR_IxxNFA1vU))
-   ***В строке “Исполнитель”*** выберите из списка компанию, которая выполняет заданный вид работ. Компанию можно добавить в Настройках плагина SIGNAL (см. подробнее [_“Настройка компаний”_](https://youneedawiki.com/app/page/1l_0I3loQfdUGXJWHqzABCsQgMWznCp-ySLnfe8o2w8A))
-   ***В строке “Установить стадию возведения”*** укажите стадию возведения “Выполнено”. После этого, фактически выполненные элементы на стройплощадке появятся на виде “3. Строительная модель (Navisworks)”
-   ***Кнопка “Очистить свойства”*** удаляет значения S параметров у выбранных элементов

3\. После присвоения статуса в свойствах выбранных элементов в разделе “Строительство” появляются соответствующие параметры “S Completed”, “S Accepted” и “S Planned”.  Так же появляются параметры:

*“S Work”* - Наименование работы;

*“S Unit”* \- Единицы измерения;

*“S Color”* \- Цвет;

*“S Contractor”* \- Исполнитель;

*“S Quantity”* - Количественная характеристика, вычисляемая в зависимости от единиц измерения.

![image-1703226605429.png](https://lh7-rt.googleusercontent.com/docsz/AD_4nXd4M0cJj1H_7PkkH6o2W74mgV5WuMGSptE0K1VQQ3tcNU5tZQj0KrkURTNQNZrrFsACn14c6HhWfIWhOTlbJG5-ndh4ECvmB8cnctElN6WIANUU4pLelrKLW6Mmo32LlU5qnR-02gdE8YxAfhofjg?key=kt81iM3ciLODUbgJqU2iyw)

Создаются виды  “3D S Completed”, “3D S Accepted” и “3D S Planned”, на которых цветом отмечены элементы соответствующего статуса (Completed - Зеленый, Accepted - Фиолетовый, Planned - Синий)

![image-1683718795331.png](https://lh7-rt.googleusercontent.com/docsz/AD_4nXdPisY8jB6-D6vp5srfA9Ba-sCs83CbtFN_bm4jgqH5rkyyLnIm-9hFBLe-Z2G2pUWNyD3rRQxVgO10nRgs3ey8yiSEk4ZBh2pkAJV5WHO3HlZm8rNf5xGT1uudFcEdtgw61Jafxozq1k9Hfrqn?key=kt81iM3ciLODUbgJqU2iyw)
  
## Назначение вида работ {#work-type}

Команда «Вид работ» записывает вид работ элементам без указания даты завершения. Например, одному элементу можно назначить монтаж конструкции, а дополнительным слоям — гидроизоляцию или отделку. Список работ предварительно настраивается на панели SIGNAL, а список исполнителей — в настройках плагина.

1. На панели «Приемка» откройте меню «Вид работ» и выберите основной вид работ или слой 1–4.
2. Выберите элементы в модели и нажмите «Готово».
3. В открывшемся окне выберите вид работ и при необходимости исполнителя, затем подтвердите выбор. Если у всех выбранных элементов уже указан одинаковый вид работ, он отображается в окне; при разных значениях отображается «Разные виды работ». Можно оставить имеющиеся виды работ и изменить только исполнителя.

В выбранный слой записываются вид работ, единицы измерения и, если выбран, исполнитель. Для основного слоя также рассчитывается количество в зависимости от единицы измерения. Если исполнитель не выбран, ранее записанное значение не изменяется. Кнопка «Очистить свойства» очищает вид работ, единицы измерения и исполнителя выбранного слоя. Раскраска применяется, если она включена в настройках.

### Завершение работ по слоям

Чтобы зафиксировать выполнение конкретного слоя, в меню «Завершить» выберите основной вариант или соответствующий слой 1–4, затем укажите дату и необходимые сведения. Выбор слоя позволяет вести даты завершения и виды работ для разных слоёв одного элемента отдельно.

#
<sub>**[<   TOOLS FOR REVIT. Утилиты  ](/ru/tools/revit/attachments)     **|**     [TOOLS FOR REVIT. Расчеты   >](/ru/tools/revit/calculations)**</sub>