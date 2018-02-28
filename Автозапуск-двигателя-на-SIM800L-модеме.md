# Набор для сборки

![](https://github.com/martinhol221/SIM800L_DTMF_control/blob/master/img/shema.JPG)
[Схема в PDF](https://github.com/martinhol221/SIM800L_DTMF_control/blob/master/img/Shema.pdf)


## Детали который понадобятся

1. Печатная плата, самое сложное и одновременно простое


2. SMD компоненты для поверхностного монтажа

   * 4 резистора 39 Ком маркировка 393 или 3902
   * 4 резистора 11 Ком маркировка 113 или 1102
   * 10 резисторов 1  Ком маркировка 102
   * 1 резистор   10 Ком маркировка 103
   * 1 резистор  4,7 Ком маркировка 472
   * 1 перемычка с маркировкой 0
   * 3-4 конденсаторв 0.1 мкф
   * 1 линейный стабилизатор HT7333-A (с низким падением напряжения!!!)
   * 2 оптопары PC817

Расположение элементов на нижнем слое

![](https://github.com/martinhol221/SIM800L_DTMF_control/blob/master/img/1.7.6.bottom.jpg)

Расположение элементов на верхнем слое

![](https://github.com/martinhol221/SIM800L_DTMF_control/blob/master/img/1.7.6.top.jpg)

Красным выделены не обязательные элементы

2. DC-DC преобразователь настроенный на 4 вольта, заменен переменный резистор на постоянный сопротивлением в 27 Ком

![](https://github.com/martinhol221/SIM800L_DTMF_control/blob/master/img/DC-DC-Mini-27K.jpg)

3. Шунтирующие диоды 1N4007 - 6 штук

![](https://github.com/martinhol221/SIM800L_DTMF_control/blob/master/img/1N4007.jpg)

4. Транзисторы BD139 - 6 штук 

![](https://github.com/martinhol221/SIM800L_DTMF_control/blob/master/img/139.JPG)

5. Клеммники с шагом 5,08 мм - 10 штук

![](https://github.com/martinhol221/SIM800L_DTMF_control/blob/master/img/5.08.jpg)

6. Реле HJR1-2C L12V для антенны иммобилайзера

![](https://github.com/martinhol221/SIM800L_DTMF_control/blob/master/img/HJR1-2CL12V.jpg)

7. [Arduino Pro Mini  8Mhz 3.3V  с панелькой](https://ru.aliexpress.com/item/WAVGAT-Atmega328-3-3V-Version-Pro-Mini-Module-16M-For-Arduino-Compatible/32820596876.html?shortkey=nMnq26V7&addresstype=600)

и [USB-TTL конвертер на CH350G для прошивки](https://ru.aliexpress.com/store/product/CH340-module-instead-of-PL2303-CH340G-RS232-to-TTL-module-upgrade-USB-to-serial-port-in/1962508_32630048726.html?spm=a2g0v.12010615.0.0.14912efdqdlWSO) или [на CP2102 с линией DTR](https://ru.aliexpress.com/store/product/CJMCU-CP2102-MICRO-USB-to-UART-TTL-Module-6Pin-Serial-Converter-UART-STC-Replace-FT232-NEW/1962508_32741917243.html?spm=a2g0v.12010615.0.0.35d53394PKmAY4)

![](https://github.com/martinhol221/SIM800L_DTMF_control/blob/master/img/ArduinoProMini.jpg)

8. [GSM модем Sim800L на красной платке](https://ru.aliexpress.com/item/Free-Shipping-Smallest-SIM800L-GPRS-GSM-Module-MicroSIM-Card-Core-BOard-Quad-band-TTL-Serial-Port/32637906564.html?shortkey=QfQ3a2UF&addresstype=600) 

![](https://github.com/martinhol221/SIM800L_DTMF_control/blob/master/img/SIM.JPG)

9. Цифровой датчик температуры DS18B20, от 1 до 3, возможно увеличить число прошивкой до 20
Правильное подключение 
![](https://github.com/martinhol221/SIM800L_DTMF_control/blob/master/img/%2B3DS18B20.JPG)
![](https://github.com/martinhol221/SIM800L_DTMF_control/blob/master/img/Ds18B20.jpg)

Правильная пайка транзисторов и диодов

![](https://github.com/martinhol221/SIM800L_DTMF_control/blob/master/img/%2BBD139%2B1N4007.JPG)

Полуфабрикат
![](https://github.com/martinhol221/SIM800L_DTMF_control/blob/master/img/No%20modem.JPG)

[Выносная антенна, обязательна](https://ru.aliexpress.com/item/2dbi-3dbi-gsm-824-960Mhz-1710-1990Mhz-GSM-antenna-SMA-plug-male-connector-Aerial-1-5M/32228127548.html?shortkey=rMniUFRN&addresstype=600)
