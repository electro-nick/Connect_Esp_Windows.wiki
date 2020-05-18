Welcome to the Connect_Esp_Windows wiki!

Для начала необходимо инициализировать Класс UDP для общения с ESP.
Первое что необходимо это прописать айпи адрес на которм сидит ESP, и порт для общения.

**UDP udp = new UDP("192.168.0.187", 4210);**

Далее у нас открывается 3 метода и 1 перегрузка.

1. **void Send(String key, int value)**
2. **void Send(String key, String value)**
3. **String GetData(String key)**
4. **ServerData GetServerData()**

Тут у 4 метода тип возвращаемых данных указан как класс **ServerData **, в нем просто указана переменная булевого типа, а именно состояние включения **power**