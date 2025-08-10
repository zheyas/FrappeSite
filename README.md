# FrappeSite

FrappeSite — это локальная установка Frappe/ERPNext, развернутая с помощью `frappe-bench`.  
Проект содержит код и конфигурацию для разработки и тестирования приложений на базе Frappe Framework.

## 📦 Стек технологий
- [Frappe Framework](https://frappeframework.com/)
- Python 3.11
- PostgreSQL
- Redis
- Node.js + Yarn

## 🚀 Установка

> Перед началом убедитесь, что у вас установлены Python, Node.js, Redis и MariaDB.

1. Клонируйте репозиторий:
```
git clone git@github.com:zheyas/FrappeSite.git
cd FrappeSite
```
2. Установите зависимости и клонируйте репозиторий:
```
pip install -r requirements.txt
bench init frappe-bench
```
3. Создайте новый сайт:
```
bench new-site mysite.local
```
4. Запустите сервер разработки:
```bench start```

## 📂 Структура проекта
```
frappe-bench/
│
├── apps/           # Установленные приложения
├── sites/          # Сайты с их конфигурацией
├── logs/           # Логи сервера
└── config/         # Конфигурационные файлы bench
```
## 🛠 Полезные команды
```
bench start                   # Запустить сервер разработки
bench --site mysite.local install-app erpnext  # Установить ERPNext
bench update                  # Обновить все приложения
bench migrate                  # Применить миграции
```
## 📜 Лицензия
Автор: Ясаков Е. М.