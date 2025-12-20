# Zigbee монитор качества воздуха AQM V1.3

![AQM](https://github.com/DIYZi/test/blob/main/images/AQM.jpg)

Монитор качества воздуха AQM, разработан исключительно для приблизительной оценки содержания вредных веществ в помещениях где мы находимся!!!

Устройство разработал [***Федор Лизунков***](https://github.com/slacky1965/). Вся документация опубликована на его GitHub [***air_quality_monitor_zrd***](https://github.com/slacky1965/air_quality_monitor_zrd/blob/main/README.md) (и именно здесь самое подробное описание работы устройства).

Моя версия **AQM V1.3**, является одной из нескольких реализаций его разработки.

Мой релиз ничем не хуже и не лучше версии "Air Quality Monitor" от Федора, просто я сделал свой релиз платы и корпуса.

## Что внутри гаджета?

* Монитор создан на базе экрана E-ink WeAct 4.2" (основная цель минимизировать выделяемое в корпус тепло)
* установлены следующие датчики:
    - углекислого газа CO2 [***"SCD40"***](https://sensirion.com/products/catalog/SCD40)
    - летучих органических соединений VOC [***"SGP40"***](https://sensirion.com/products/catalog/SGP40/)
    - температуры/влажности/атмосферного давления [***"BME280"***](https://static.chipdip.ru/lib/798/DOC059798074.pdf)
    - освещенности [***"BH1750"***](https://www.lcsc.com/datasheet/lcsc_datasheet_1811081611_ROHM-Semicon-BH1750FVI-TR_C78960.pdf)
* установлены часы реального времени [***"DS3231"***](https://www.elecrow.com/download/DS3231.pdf)
* для индикации режимов работы установлены 4 адресных светодиода [***"WS2812B"***](https://static.chipdip.ru/lib/554/DOC001554925.pdf)
* сердцем монитора является MCU от компании Tuya модель [***"ZTU"***](https://developer.tuya.com/en/docs/iot/ztu-module-datasheet?id=Ka45nl4ywgabp), на чипе TLSR8258F1KET32 фирмы Telink

<div align="center">
<img src="https://github.com/DIYZi/test/blob/main/images/AQM_PCB.jpg"/>
<br>

**вот такой внешний вид моего нового релиза платы**

<img src="https://github.com/DIYZi/test/blob/main/images/AQM_PCB_3D.jpg"/>
<br><br>
</div>
Основные отличия релизов:

1. под сенсоры SCD40/SGP40 в плате вырезаны окна (для минимизации теплового воздействия на них)
2. сенсор температуры и влажности BME280 перенесен (для минимизации теплового воздействия на него) 
3. сенсоры не касаются основной платы (минимальна теплопередача через плату и медные полигоны)
4. изменена схема питания монитора, ради минимизации нагрева воздуха в корпусе
5. рекомендую снять с плат сенсоров встроенный [***LDO 3.3V***](https://www.lcsc.com/datasheet/C5252899.pdf) и заменить перемычкой
6. сенсор освещенности BH1750 развернут лицом к свету
7. светодиоды перенесены на заднюю часть платы (тем самым исключаем засветку датчика освещенности)
8. модуль реального времени DS3231 разведен на плате с стандартной батарейкой CR2032
9. добавлен снизу второй USB разьем для питания монитора закрепленного на стене
 
## Рекомендации по сборке

<div align="center">
<img src="https://github.com/DIYZi/test/blob/main/images/AQM_SENS.jpg"/>
<br><br>
</div>

На сенсорах BH1750/SGP40/BME280 установлен [***LDO 3.3V***](https://www.lcsc.com/datasheet/C5252899.pdf), для исключения ненужных источников тепла, рекомендую удалить их на всех модулях и заменить перемычкой, как это сделано видно на модуле BH1750 (фото выше).

<div align="center">
<img src="https://github.com/DIYZi/test/blob/main/images/AQM_INK.jpg"/>
<br><br>
</div>

Желтый разьем на экране требуется запаять вровень с платой, или обрезать или сдвинуть штыри вровень (видно на фото выше). Это нужно сделать, так как в корпусе нет возможности в этом месте сделать выемку из за минимальной толщины последнего. Экран надежно фиксируется в корпусе путем расплавления паяльником посадочных штырей.

## Корпуса монитора и уличного внешнего датчика

<div align="center">
<img src="https://github.com/DIYZi/test/blob/main/images/AQM_case.jpg"/>
<br>

**Корпус монитора разработан с учетом простой печати без поддержек**

<img src="https://github.com/DIYZi/test/blob/main/images/AQM_ALL.jpg"/>
<br><br>
</div>

Идея корпуса для уличного датчика была взята с интернета, переделана система крепления основной части к кронштейну и оголовок который печатается отдельно.

## Питание монитора

> [!WARNING]
> При сборке монитора сначала отключить питание, потом разрешено подключение сенсоров!
---
**Устройство рассчитано на питание через USB Type-C напряжением 5 вольт и ток потребления составляет не более 0.6А!** 
* Не 9-20 вольт, а именно 5 вольт!
* подойдет любая стандартная зарядка для телефона с выходом 5 вольт и током до 2 ампер
* не рекомендуется, использовать ново-модные скоростные автоматические зарядные устройства

## Подключение к системам умного дома

**Для инициализации режима спаривания устройства требуется сделать следующее:**

Для сопряжения Монитора нужно нажать и удерживать нажатой кнопку более 5 секунд. Отпускать можно, когда светодиод погаснет и начнет мерцать красным светом. Время на сопряжение - полторы минуты (или пока мерцает светодиод). По истечению полутора минут Монитор перестает пытаться подключиться к сети.

***Если сопряжение прошло успешно, светодиод сообщит об этом, поморгав зеленым цветом три раза. Также на экране в позиции 2 появится иконка сети Zigbee.Если устройство не передает информацию или в last seen Вы видите что оно долго не откликается, произведите повторное спаривание.***

**Устройство полностью поддерживается в:** 

* [***ZIGBEE2MQTT***](https://www.zigbee2mqtt.io/devices/ptvo.switch.html) (встроенный конвертер)
* [***HOMEd***](https://wiki.homed.dev/page/HOMEd)

<div align="center">
<img src="https://github.com/DIYZi/test/blob/main/images/AQM_Z2M-1.jpg"/>
<br>
<img src="https://github.com/DIYZi/test/blob/main/images/AQM_Z2M-2.jpg"/>
<br>
<img src="https://github.com/DIYZi/test/blob/main/images/AQM_HOMED.jpg"/>
<br>
</div>

## Видео гайд про это устройство, а также вся техническая документация

[![AQM_V1](https://img.shields.io/badge/YouTube-4A4A4A?logo=YouTube&logoColor=FF0000&labelColor=white&color=4A4A4A)](https://www.youtube.com/watch?v=AZQebhlUAYw&t)  <sup>**- подробное видео о первом релизе устройстве от популярного блогера SGH**</sup>

[![GitHub](https://img.shields.io/badge/GitHub-181717?logo=GitHub&logoColor=black&labelColor=white)](https://github.com/DIYZi/test/tree/main/files) <sup>**- Gerber/BOM/Schematic/Firmware для всех кто желает самостоятельно изготовить этот устройство**</sup>

[![EasyEDA](https://img.shields.io/badge/EasyEDA-white?logo=EasyEDA&logoColor=white&labelColor=1765F6)](https://oshwlab.com/novgorod73/telink-watermeter-zigbee) <sup>**- Full open source project on EasyEDA**</sup>
 
## Где можно обсудить и купить Zigbee DIY устройства

[![DIY&Zi](https://img.shields.io/badge/Telegram-2CA5E0?logo=Telegram&logoColor=2CA5E0&labelColor=white&color=2CA5E0)](https://t.me/Novgorod_DIYZi) <sup>**- Купить сделанные мной DIY Zigbee устройства**</sup>

[![ZigБазар](https://img.shields.io/badge/Zigбазар-FF0000?logo=zigbee&logoColor=FF0000&labelColor=white&color=FF0000)](https://t.me/zigbazar) <sup>**- Купить другие DIY Zigbee устройства**</sup>

[![ZigБазарим](https://img.shields.io/badge/Болталка-FF0000?logo=zigbee&logoColor=FF0000&labelColor=white&color=FF0000)](https://t.me/ZigBazarim) <sup>**- Обсудить любые DIY Zigbee устройства**</sup>

[**Вернуться в начало**](https://github.com/DIYZi/test/wiki)

> [!NOTE]
> Большая просьба, если Вы увидели ошибку или неточность в этом описании, сообщите [***мне***](https://t.me/Novgorod_DIYZi) о ней!









На фото сверху стандартный счетчик [***ITELMA***](https://www.ozon.ru/product/schetchik-holodnoy-vody-itelma-wfk24-d110-impulsnyy-vyhod-s-distantsionnym-schityvaniem-162783335/) импульсный выход (Геркон) 1 имп.= 10 литрам

Допустимо использование счетчика [***ITELMA***](https://www.ozon.ru/product/schetchik-holodnoy-vody-itelma-130mm-impulsnyy-1-litr-1-impuls-bez-kmch-1489437309/) с 1 имп.= 1 литру, особенно в разрыв систем очистки воды с специальными [***фитингами***](https://www.ozon.ru/product/fiting-pryamoy-perehod-dlya-filtra-vody-trubka-1-4-vnutrennyaya-rezba-1-2-s-klipsoy-fiksatorom-1162419052/) для подключения трубок от систем фильтрации.

<div align="center">
<img src="https://github.com/DIYZi/test/blob/main/images/ZTU_WM_1IMP.jpg"/>
<br><br>
</div>

Еще один альтернативный способ использования, это снимать показания с приборов учета расхода газа типа [***BK-G4/G6***](https://www.ozon.ru/product/bk-g4t-ulichnyy-s-termokorrektorom-rasko-gazelektronika-vhod-gaza-levyy-rezba-1-1-4-prokladki-v-1599100225/)и аналогичных у которых предусмотрен штатный геркон и магнитик в механическом счетном устройстве.

<div align="center">
<img src="https://github.com/DIYZi/test/blob/main/images/ZTU_WM_GAS.jpg"/>
<br><br>
</div>

На сайтах 3D проектов есть [***модели кронштейнов***](https://www.thingiverse.com/thing:2749173) для изготовления геркона для подобных счетчиков.

## Начинка у Watermetr V2.2

<div align="center">
<img src="https://github.com/DIYZi/test/blob/main/images/ZTU_WM_PCB.jpg"/>
<br><br>
</div>

Особенно рассказывать о элементах на плате нечего, Zigbee модуль [***ZTU TUYA***](https://developer.tuya.com/en/docs/iot/ztu-module-datasheet?id=Ka45nl4ywgabp), LED индикатор режимов работы, кнопка для подключения устройства и принудительных репортов, два холдера под батареи типа АА, и разъем для подключения приборов учета и сенсоров протечки.

<div align="center">
<img src="https://github.com/DIYZi/test/blob/main/images/ZTU_WM_PIN.jpg"/>
<br>

**1 вход(горячая-HOT), 3 вход(холодная-COLD), 2 вход(протечка1-LEAK), 4 вход(протечка2-LEAK), G-GND входа это общие для каждого канала**

<img src="https://github.com/DIYZi/test/blob/main/images/ZTU_WM_LEAK.jpg"/>
<br><br>
</div>

[![Aliexpress](https://img.shields.io/badge/Aliexpress-FF0000?logo=aliexpress&logoColor=FF0000&labelColor=white&color=FF0000)](https://aliexpress.ru/item/1005006054473394.html) <sup>**- здесь продаются сенсоры протечки для Watermetr**</sup>

## Потребление или насколько Watermetr долгожитель?

Устройство питается от 3V - две батарейки формата АА и потребление во сне не превышает 2,4мкА.
Так как устройство батарейное и является Endом, основное время оно спит и просыпается только по импульсу (замыканию) на входах или по внутреннему таймеру 300 сек.(не меняется), или по нажатию кнопки репорта.

<div align="center">
<img src="https://github.com/DIYZi/test/blob/main/images/ZTU_WM_CURRENT.jpg"/>
<br>
</div>

**На фото выше тест проводился и рассчитывался так:**
* за 300 сек. = 5 минут было инициировано 5 замыканий входов и при этом мы получили 6 лет 7 мес. расчетный срок работы 
* 1 замыкание = 1 импульс = 1 минута = 10 литрам воды при стандартном учетном устройстве
* 60 замыканий = 60 импульсов = 60 минут = 600 литров =0,6 м3
* 1440 замыканий = 1440 импульсов = 1440 минут = 24 часа = 1 день = 14.4 м3
* 365 дней = 5256 м3
* 6 лет = 31536 м3 = 31 536 000 литров воды 

Взяв в среднем 10 литров воды в минуту скорость потока из крана, чтобы тратить как у меня в тесте, **ВОДА ДОЛЖНА ТЕЧЬ ПОСТОЯННО 24/7** и при таком расходе Watermeter проработает от одного комплекта батареек АА примерно 6 лет (гарантировано не менее 2х лет).

## Подключение к системам умного дома

**Перед спариванием устройства:**
1. расположите счетчик импульсов как можно ближе к координатору
2. включите режим сопряжение (join) на координаторе
3. вставьте комплект новых батареек

**Для инициализации режима спаривания устройства требуется сделать следующее:**
* в только что прошитом счетчике, сразу при подаче питания инициализируется режим спаривания, если устройство не подключается, то нажмите 5 раз подряд кнопку
* после окончания интервью, что бы прилетели первые данные нажмите однократно кнопку репорта
* если устройство не прошло полностью интервью, то нужно зажать кнопку на 5 сек. или подключить по новой

***Если устройство не передает информацию или в last seen Вы видите что оно долго не откликается, произведите повторное спаривание.***

**Устройство полностью поддерживается в:** 

* [***ZIGBEE2MQTT***](https://www.zigbee2mqtt.io/devices/ptvo.switch.html) (встроенный конвертер)
* [***ZHA***](https://www.home-assistant.io/integrations/zha/) (стандартные кластеры без внешнего квирка)
* [***HOMEd***](https://wiki.homed.dev/page/HOMEd)
* [***SLS HUB***](https://slsys.io/ru/action/supported_devices?device=228) (334 конвертер)
* [***SPRUT HUB***](https://wiki.spruthub.ru/)

<div align="center">
<img src="https://github.com/DIYZi/test/blob/main/images/ZTU_WM_Z2M.jpg"/>
<br>
<img src="https://github.com/DIYZi/test/blob/main/images/ZTU_WM_MQTT_ZHA.jpg"/>
<br>
<img src="https://github.com/DIYZi/test/blob/main/images/ZTU_WM_HOMED_SPRUT.jpg"/>
<br>
<img src="https://github.com/DIYZi/test/blob/main/images/ZTU_WM_SLS.jpg"/>
<br>
</div>

Если у вы хотите напрямую соединить через BIND ваш привод на кран (или реле управления приводом) и Watermetr, то на фото ниже видно, как это сделать на примере Zigbee2mqtt.

<div align="center">
<img src="https://github.com/DIYZi/test/blob/main/images/ZTU_WM_BIND.jpg"/>
<br>
</div>

## Видео гайд про это устройство, а также вся техническая документация

[![WM_V1](https://img.shields.io/badge/YouTube-4A4A4A?logo=YouTube&logoColor=FF0000&labelColor=white&color=4A4A4A)](https://www.youtube.com/watch?v=Qx5vEigRpzk&t)  <sup>**- подробное видео о первом релизе устройстве от популярного блогера Павла**</sup>

[![WM_V2](https://img.shields.io/badge/YouTube-4A4A4A?logo=YouTube&logoColor=FF0000&labelColor=white&color=4A4A4A)](https://www.youtube.com/watch?v=anAxn_XcyiA&t)  <sup>**- подробное видео о втором релизе устройстве от популярного блогера Павла**</sup>

[![ProgTelink](https://img.shields.io/badge/YouTube-4A4A4A?logo=YouTube&logoColor=FF0000&labelColor=white&color=4A4A4A)](https://www.youtube.com/watch?v=KFSKom9YRvw&t)  <sup>**- подробное видео о том как сделать программатор для TeLink из TB-03F-KIT и как прошивать, от популярного блогера SGH**</sup>

[![GitHub](https://img.shields.io/badge/GitHub-181717?logo=GitHub&logoColor=black&labelColor=white)](https://github.com/DIYZi/test/tree/main/files) <sup>**- Gerber/BOM/Schematic/Firmware для всех кто желает самостоятельно изготовить этот устройство**</sup>

[![EasyEDA](https://img.shields.io/badge/EasyEDA-white?logo=EasyEDA&logoColor=white&labelColor=1765F6)](https://oshwlab.com/novgorod73/telink-watermeter-zigbee) <sup>**- Full open source project on EasyEDA**</sup>
 
## Где можно обсудить и купить Zigbee DIY устройства

[![DIY&Zi](https://img.shields.io/badge/Telegram-2CA5E0?logo=Telegram&logoColor=2CA5E0&labelColor=white&color=2CA5E0)](https://t.me/Novgorod_DIYZi) <sup>**- Купить сделанные мной DIY Zigbee устройства**</sup>

[![ZigБазар](https://img.shields.io/badge/Zigбазар-FF0000?logo=zigbee&logoColor=FF0000&labelColor=white&color=FF0000)](https://t.me/zigbazar) <sup>**- Купить другие DIY Zigbee устройства**</sup>

[![ZigБазарим](https://img.shields.io/badge/Болталка-FF0000?logo=zigbee&logoColor=FF0000&labelColor=white&color=FF0000)](https://t.me/ZigBazarim) <sup>**- Обсудить любые DIY Zigbee устройства**</sup>

[**Вернуться в начало**](https://github.com/DIYZi/test/wiki)

> [!NOTE]
> Большая просьба, если Вы увидели ошибку или неточность в этом описании, сообщите [***мне***](https://t.me/Novgorod_DIYZi) о ней!