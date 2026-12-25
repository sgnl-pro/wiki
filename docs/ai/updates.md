---
title: DOCS. ИИ-ассистент — История изменений
description: История изменений ИИ-ассистента в DOCS
published: true
date: 2026-09-23T08:28:18.472Z
tags: docs
editor: markdown
dateCreated: 2026-09-23T08:16:10.468Z
---

<summary style="font-size: 16px; color: #0D47A1; background: #E3F2FD; border-radius: 7px; border: 1px solid #64B5F6; display: flex; gap: 10px; padding: 5px 16px; display: block; margin-top: 10px;">
<span style="flex-grow: 1;"><a href="/docs/ai" onclick="event.stopPropagation();" style="color: inherit; text-decoration: none;">См. также основную статью <b>DOCS. ИИ-ассистент</b></a></span>
</summary>

> Здесь перечислены основные изменения. Для получения подробностей нажмите на номер версии.
{.is-info}

**Обозначения**
:fire: — новые возможности
:sparkles: — доработки функционала
:hammer_and_wrench: — исправление ошибок

----
**[2026.23](/general/updates/2026-23)** ^24.12.2026^

:sparkles: При [проверке PDF](/docs/ai#pdf-check) ассистент учитывает страну проекта и сверяет ссылки на нормы с подключённой базой нормативных документов. Неподтверждённые ссылки получают пометку «не сверено».

----
**[2026.22](/general/updates/2026-22)** ^08.12.2026^

:fire: Добавили [проверку PDF](/docs/ai#pdf-check) с разбором находок и сохранением замечания, [вопросы по BIM-моделям](/docs/ai#bim-questions) и [создание HTML-отчётов](/docs/ai#html-reports) по данным проекта.

:sparkles: Использование ИИ оплачивается со [счёта компании](/hub/admin#company-billing).

----
**[2026.17](/general/updates/2026-17)** ^14.09.2026^

:fire: Добавили встроенные и пользовательские скиллы, а также инструкции проекта в папке `.DOCS-AGENT`. Администратор может настроить правила проекта в `AGENTS.md` и добавить собственные команды в папку `skills`.

----
**[2026.15](/general/updates/2026-15)** ^17.08.2026^

:sparkles: Увеличили ежедневный лимит ИИ-ассистента до 400 тыс. токенов на пользователя.

----
**[2026.12](/general/updates/2026-12)** ^02.07.2026^

:fire: Реализовали ИИ-ассистента SIGNAL DOCS для работы с проектом и ответов по функционалу системы.
