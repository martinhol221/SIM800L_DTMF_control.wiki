

[Скетч](https://github.com/martinhol221/SIM800L_DTMF_control/blob/master/Autostart_Citroen_V3.1.ino) для загрузки в Arduino Pro Mini (8Mhz/3.3v)

## Как выглядит устройство управление реле
![](https://github.com/martinhol221/SIM800L_DTMF_control/blob/master/img/Arduino%2BSim800l.JPG)

## Как подключается устройство
![](https://github.com/martinhol221/SIM800L_DTMF_control/blob/master/img/autostart.jpg)

## Как это работает прошивка

Ардуино слушает виртуальный серийный порт получая и отправляя АТ команды от модема и в модем.

Управляет реле через переключенные транзисторы.

Каждых 10 секунд читает температуру с датчиков DS18B20 обновляя переменные `TempDS0, TempDS1, TempDS2` и моргает светодиодом.

Каждые 5 минут открывает GPRS соединение и отправляет пакет вида:
 
`#80-00-00-XX-XX-XX#SensorName`

`#Temp1#12.05`

`#Temp2#24.01`

`#Temp2#15.03`

`#Vbat#13.01`

`#Uptime#7996`

`##`

## Какие функции поддерживает