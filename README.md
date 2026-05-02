

--- Запуск

docker compose up --build -d



--- Проверка

curl http://localhost

и

curl http://localhost/abc


--- Остановка

docker compose down



Nginx слушает порт 80 и публикует его на хост.
При получении запроса на / nginx проксирует его через внутреннюю Docker-сеть.
Python-сервер отвечает строкой Hello from Effective Mobile!.
Nginx возвращает ответ клиенту.
