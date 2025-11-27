# laravel_test_jeleapps

Тестовое задание от jeleapps. Формулировка задачи - в файле task.md

## Особенности реализации

php - 8.1
Laravel - 10.10
СУБД - sqlite

Устанавливал php8.1-sqlite3 (сиcтемное расширение для php), без него не запустится.

## Как развернуть и запустить

1) скачать код из гит, установить php нужной версии, перейти в папку с проектом
2) ```composer install --optimize-autoloader --no-dev```
3) ```cp .env.example .env```
4) ```php artisan key:generate```
5) ```php artisan migrate```
6) ```php artisan serve``` для запуска дев-сервера

