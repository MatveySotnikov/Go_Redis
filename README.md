# Практическая работа 7
## Подключение и работа с Redis (set/get, TTL). Реализация простого кэша.
### *Выполнил:* Сотников М.Е. ЭФМО-01-25

<img width="1244" height="360" alt="RedisGOStart" src="https://github.com/user-attachments/assets/781e5adb-ec7d-4003-9486-f6880421ff46" />    


<img width="772" height="560" alt="SetTest" src="https://github.com/user-attachments/assets/0281db2b-d30b-401c-9666-5ecb1c934cfc" />    

Выполнение запроса GET в течение TTL

<img width="619" height="508" alt="GetTestValueTTL" src="https://github.com/user-attachments/assets/e99bba48-4d54-4f8a-ba91-77f08ad34ba0" />

Проверка TTL после 10 секунд (значение заданное в коде):    

<img width="707" height="515" alt="TTL" src="https://github.com/user-attachments/assets/a74f6dfd-1f54-4d73-b709-2437ff5c1f11" />    

Запрос вернул *-2*, что означает, что ключ уже не существует (TTL истёк), в ином случае он вернул бы *-1* (у ключа нет таймера испарения) или значение TTL в ms
