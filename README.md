# Система Агрегации Погоды

**Выполнил:** Антипов Арсений Павлович, ИВТ 1.2, 4 курс  

---

## Установка

1. **Запуск RabbitMQ** через Docker Compose:
```bash
docker-compose up -d
```
Доступ к веб-интерфейсу: [http://localhost:15672](http://localhost:15672)  
Логин/пароль: `admin/admin`

![alt text](image.png)

---

## Сборка и запуск сервисов

1. **Weather API Service** (порт 8080):
```bash
cd weather-api-service
mvn spring-boot:run
```

2. **Weather Consumer Service** (порт 8081):
```bash
cd weather-consumer-service
mvn spring-boot:run
```

3. **Weather Aggregator Service** (порт 8082):
```bash
cd weather-aggregator-service
mvn spring-boot:run
```

---

## Использование

1. Откройте `weather-frontend/index.html` в браузере.  
2. Введите список городов, например: `"London, Paris, New York"`.  
3. Нажмите кнопку **Get Forecast**.  
4. Дождитесь отображения результатов в таблице.

![alt text](image-1.png)

---

## Архитектура системы

- **Frontend**  
  Отправляет HTTP POST запрос в API Service с перечнем городов.

- **Weather API Service**  
  - Разбивает запрос на отдельные сообщения.  
  - Отправляет сообщения в очередь RabbitMQ `weather.request.queue`.  
  - Ожидает агрегированный ответ из `weather.aggregated.queue`.  

- **Weather Consumer Service**  
  - Слушает `weather.request.queue`.  
  - Вызывает OpenWeatherMap API для получения погоды.  
  - Отправляет результаты в `weather.response.queue`.  

- **Weather Aggregator Service**  
  - Слушает `weather.response.queue`.  
  - Агрегирует данные по Correlation ID.  
  - Отправляет итоговый отчёт в `weather.aggregated.queue`.  

- **API Service**  
  Получает агрегированный отчёт и возвращает его клиенту через HTTP.

---

