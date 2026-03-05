# GENKAI — сайт в стиле 85gb.ru

Структура:
- **/** (index.html) — резюме
- **/cases/** — кейсы
- **/articles/** — статьи
- **/glossary/** — нейрословарь
- **/item.html?type=case|article|glossary&slug=...** — страница материала
- **/admin/login.html** — вход в админку
- **/admin/index.html** — дашборд
- **/admin/content.html** — список материалов
- **/admin/content-new.html** — создание
- **/admin/content-edit.html?type=...&id=...** — редактирование

Данные: `data/cases.json`, `data/articles.json`, `data/glossary.json`. Материалы из админки сохраняются в localStorage (для всех — экспорт JSON и добавление в репозиторий).

Пароль админки по умолчанию: `genkai2025` (менять в admin/login.html).
