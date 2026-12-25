# SQLi-CSRF-XSS Lab


Изолированная лаборатория по безопасности веб-приложений на **Flask** и **SQLite**. На примерах поиска, входа в систему и чата проект показывает, как SQL-инъекция, Login CSRF и Stored XSS влияют на доступ к данным.

[Архитектура](#1-архитектура-и-компоненты) · [Риски](#8-оценка-риска) · [Исправления](#9-как-исправить) · [OWASP и CWE](#10-owasp-и-cwe)

> [!WARNING]
> Стенд содержит намеренно уязвимое приложение. Используйте его только в изолированной учебной среде с тестовыми данными.

<details>
<summary><strong>Содержание</strong></summary>

1. [Архитектура и компоненты](#1-архитектура-и-компоненты)
2. [Структура проекта](#2-структура-проекта)
3. [Окружение стенда](#3-окружение-стенда)
4. [Тестовые роли](#4-тестовые-роли)
5. [Границы доступа](#5-границы-доступа)
6. [Что проверяет лаборатория](#6-что-проверяет-лаборатория)
7. [Скриншоты](#7-скриншоты)
8. [Оценка риска](#8-оценка-риска)
9. [Как исправить](#9-как-исправить)
10. [OWASP и CWE](#10-owasp-и-cwe)

</details>

---

## 1. Архитектура и компоненты

Браузер пользователя и браузер бота обращаются к приложениям через nginx. Он выбирает сервис по заголовку `Host`.

```mermaid
flowchart TD
    user["Браузер пользователя"] --> proxy["nginx"]
    bot["Браузер администратора · Playwright"] --> proxy
    proxy --> app["target · Flask"]
    proxy --> site["attacker · Flask"]
    app --> db[("SQLite")]
```

| Сервис | Технологии | Назначение |
| --- | --- | --- |
| `target` | Flask, Jinja2, SQLite | Основное приложение с профилями, поиском и чатом |
| `attacker` | Flask | Отдельный учебный сайт и журнал событий |
| `nginx` | Nginx | Обратный прокси для обоих сайтов |
| `admin-bot` | Playwright, Headless Chrome | Моделирует просмотр чата администратором |

## 2. Структура проекта

<details>
<summary><strong>Открыть дерево каталогов</strong></summary>

```text
xss-csrf-lab/
├── docker-compose.yml
├── nginx/
│   └── nginx.conf
├── target/
│   ├── Dockerfile
│   ├── requirements.txt
│   ├── app.py
│   ├── static/style.css
│   └── templates/
├── attacker/
│   ├── Dockerfile
│   ├── requirements.txt
│   ├── server.py
│   ├── static/style.css
│   └── payloads/
├── admin-bot/
│   ├── Dockerfile
│   ├── requirements.txt
│   └── bot.py
├── screenshots/
├── .gitignore
├── SECURITY.md
└── README.md
```

Шаблоны в `target/templates/` отвечают за общий макет, вход, профиль, поиск, чат и панель администратора.

</details>

## 3. Окружение стенда

| Параметр | Значение по конфигурации проекта |
| --- | --- |
| Docker-сеть | `xlab` |
| Локальный адрес nginx | `127.0.0.1:80` |
| Домены | `target.lab` и `evil.lab` |
| Контейнеры | `xlab-target`, `xlab-attacker`, `xlab-nginx`, `xlab-admin-bot` |
| Атрибуты сессионной cookie | `HttpOnly=True`, `SameSite=Lax` |
| Интервал просмотра чата ботом | 25 секунд |

---

## 4. Тестовые роли

| Роль | Назначение | Доступ к чату | Доступ к секрету |
| --- | --- | :---: | :---: |
| `user` | Обычный пользователь | Нет | Нет |
| `support` | Сотрудник поддержки | Да | Нет |
| `admin` | Администратор | Да | Да |

## 5. Границы доступа

- **Профиль.** Шаблоны профиля и панели администратора выводят поле `bio` с автоматическим экранированием Jinja2.
- **Чат.** Сервер проверяет роль пользователя. Для роли `user` он возвращает `403 Forbidden`.
- **Секрет.** Приложение получает значение `FLAG_VALUE` из окружения. В SQLite его нет. Сервер разрешает чтение только роли `admin`.

## 6. Что проверяет лаборатория

| Участок приложения | Контрольный вопрос | Критерий исправления |
| --- | --- | --- |
| Поиск · SQL Injection | Как приложение передаёт поисковую строку в SQLite? | Строка передаётся параметром, структура SQL остаётся неизменной |
| Вход · Login CSRF | При каких условиях приложение меняет активную сессию? | Сервер отклоняет запрос без действительного CSRF-токена и сохраняет текущую сессию |
| Чат · Stored XSS | Как браузер отображает сохранённое сообщение? | В режиме обычного текста разметка отображается буквально для каждой роли |

> [!NOTE]
> Проверка роли ограничивает доступ к чату. Безопасный вывод сообщений нужен и для пользователей, которым этот доступ разрешён.

## 7. Скриншоты

<details>
<summary><strong>Развернуть иллюстрации · каталог <code>screenshots/</code> · 7 файлов</strong></summary>

| Материал | Файл |
| --- | --- |
| Результаты поиска | `screenshots/01-sqli-union.png` |
| Интерфейс чата для поддержки | `screenshots/02-chat-support.png` |
| Структура DOM в чате | `screenshots/03-chat-dom-xss.png` |
| Журнал событий в браузере | `screenshots/04-collector-flag.png` |
| Журнал событий в терминале | `screenshots/04-collector-flag-terminal.png` |
| Логи бота и состояние контейнеров | `screenshots/05-bot-logs.png` |
| Дополнительные логи бота и nginx | `screenshots/06-bot-logs.png` |

### 7.1. SQLi UNION — получение токена поддержки
![SQLi UNION](screenshots/01-sqli-union.png)

### 7.2. Login CSRF — сессия `support` в чате
![Chat as support](screenshots/02-chat-support.png)

### 7.3. Stored XSS в DOM чата
![DOM XSS](screenshots/03-chat-dom-xss.png)

### 7.4. Эксфильтрация флага — веб-лог коллектора
![Collector log](screenshots/04-collector-flag.png)

### 7.5. Эксфильтрация флага — терминал
![Collector terminal](screenshots/04-collector-flag-terminal.png)

### 7.6. Логи `admin-bot` и состояние контейнеров
![Bot logs](screenshots/05-bot-logs.png)

### 7.7. Дополнительные логи бота и nginx
![Bot logs extra](screenshots/06-bot-logs.png)

</details>

---

## 8. Оценка риска

| Риск | CWE | Ориентировочная оценка | Возможные последствия |
| --- | --- | ---: | --- |
| SQL Injection | [CWE-89](https://cwe.mitre.org/data/definitions/89.html) | 7,5–8,6 | Раскрытие данных пользователей и служебных записей |
| Login CSRF | [CWE-352](https://cwe.mitre.org/data/definitions/352.html) | 6,5–7,4 | Непреднамеренная смена активной учётной записи |
| Stored XSS | [CWE-79](https://cwe.mitre.org/data/definitions/79.html) | 8,1–9,0 | Выполнение постороннего JavaScript в браузере пользователя |
| **Совокупный риск** | — | **≈ 9,8** | Раскрытие защищённых данных и действия с правами администратора |

В описании стенда приведены предварительные оценки. Версия CVSS и векторы расчёта не указаны, поэтому независимо воспроизвести баллы по этим данным нельзя.

## 9. Как исправить

### 9.1. SQL Injection

Передавайте поисковую строку отдельно от текста SQL. В этом примере SQLite подставляет значения вместо двух маркеров `?`.

```python
cur = conn.execute(
    "SELECT id, username, bio FROM users WHERE username LIKE ? OR bio LIKE ?",
    (f"%{q}%", f"%{q}%"),
)
```

### 9.2. Login CSRF

- Принимайте запросы на смену сессии только методом `POST`.
- Включите `CSRFProtect` из Flask-WTF и проверяйте CSRF-токен на сервере.
- Проверяйте происхождение запроса по `Origin` и при необходимости по `Referer`.
- Для чувствительных сессий рассмотрите `SESSION_COOKIE_SAMESITE = "Strict"`.
- Ограничьте вход для роли `support` согласно правилам доступа приложения.

### 9.3. Stored XSS

Для обычных сообщений оставьте автоматическое экранирование Jinja2 включённым. Удалите фильтр `safe` из шаблона чата.

```jinja
<div class="chat-body">{{ m['body'] }}</div>
```

Если чат поддерживает HTML, разрешите только необходимые элементы и атрибуты. Для очистки разметки используйте, например, `nh3` на сервере или DOMPurify в браузере.

Дополнительную защиту даёт политика Content Security Policy (CSP).

```http
Content-Security-Policy: default-src 'self'; script-src 'self'; object-src 'none'; base-uri 'self'; frame-ancestors 'self'
```

### 9.4. Доступ к секрету и роли

- Проверяйте роль `admin` на сервере при каждом обращении к защищённым данным.
- Храните секрет в переменной окружения или в менеджере секретов.
- Регистрируйте обращения к защищённым данным без записи самих секретов в журнал.

### 9.5. Дополнительная защита

Ограничьте частоту запросов и настройте мониторинг подозрительных событий. Для дополнительной фильтрации трафика можно использовать ModSecurity с OWASP Core Rule Set.

---

## 10. OWASP и CWE

### OWASP Top 10 · 2021

- [A01 — Broken Access Control](https://owasp.org/Top10/2021/A01_2021-Broken_Access_Control/)
- [A03 — Injection](https://owasp.org/Top10/2021/A03_2021-Injection/)
- [A07 — Identification and Authentication Failures](https://owasp.org/Top10/2021/A07_2021-Identification_and_Authentication_Failures/)

### Common Weakness Enumeration

- [CWE-89 — SQL Injection](https://cwe.mitre.org/data/definitions/89.html)
- [CWE-352 — Cross-Site Request Forgery](https://cwe.mitre.org/data/definitions/352.html)
- [CWE-79 — Cross-Site Scripting](https://cwe.mitre.org/data/definitions/79.html)
