# Xiaomi базовый модуль UART+LED  

![XIAOMI_base](https://github.com/DIYZi/test/blob/main/images/xiaomi_HOMEd.jpg)

Начну с начала - зачем мне понадобилось делать подобный проект?
Так сложилось что за N лет у меня скопилось достаточно большое количество плат от шлюзов Xiaomi DGNWG05LM/ZHWG11LM (в основном от переделки таких шлюзов в SLS проект), и в тематических группах я часто встречал информацию о том что в таких шлюзах через несколько лет эксплуатации умирает БП. Учитывая большую распространенность таких шлюзов, я предположил что можно было бы дать вторую жизнь основной плате, сменив прошивку в ней и сделав плату переходник для питания и UARTа.На сегодня самый известный проект прошивки для данной платы шлюза это [***Openlumi***](https://openlumi.github.io/) альтернативная прошивка OpenWRT.

<div align="center">
<img src="https://github.com/DIYZi/test/blob/main/images/xiaomi_gate2.jpg"/>
<br>
Xiaomi DGNWG05LM/ZHWG11LM
<br><br>
</div>

Изобретать велосипед мне не понадобилось, в [***WIKI***](https://openlumi.github.io/wiki/) доступна вся информация о том где и какие контакты задействованы на плате шлюза для питания и прошивки. И за один вечер я создал проект платы переходника.

<div align="center">
<img src="https://github.com/DIYZi/test/blob/main/images/xiaomi_HOMEd_POWER.jpg"/>
<br>
<img src="https://github.com/DIYZi/test/blob/main/images/xiaomi_HOMEd_UART.jpg"/>
<br><br>
</div>

<div align="center">
<img src="https://github.com/DIYZi/test/blob/main/images/xiaomi_HOMEd_PCB.jpg"/>
<img src="https://github.com/DIYZi/test/blob/main/images/xiaomi_HOMEd_2.jpg"/>
<br><br>
</div>

Делал проект специально в формате такой же круглой платы, что бы разместить в круглом корпусе и платы точно вставали друг в друга бутербродом. На плате кроме микросхемы UARTa и dc-dc, установлен RGB светодиод для индикации состояния шлюза. Единственные 2 точки пайки на плате шлюза это 2 провода RX/TX(красный и черный).

<div align="center">
<img src="https://github.com/DIYZi/test/blob/main/images/xiaomi_HOMEd_1.jpg"/>
<br><br>
</div>

Подробно пересказывать про установку OpenWRT и другого софта на шлюз я не буду, все очень подробно описано в [***WIKI***](https://openlumi.github.io/wiki/) Openlumi проекта. Но расскажу про 3 важных момента:

* для сброса WiFi настроек у шлюза нужно нажать кнопку, держать нажатой от 8 до 14 секунд и отпустить (не дольше!)подробнее [***ТУТ***](https://openlumi.github.io/wiki/ru/faq/general/how-do-i-reset-the-gateway-to-the-factory-state.html)
* данная плата шлюза не является суперкомпьютером и поэтому не ждите от нее высокой скорости загрузки(1-2 минуты это норма)
* помните что память в шлюзе не предназначена для активной перезаписи, и если вы в Home Assistant/HOMEd будете сохранять историю со всех устройств, то очень велик шанс что она быстро умрет.



После нескольких лет эксплуатации разных релейных модулей у меня сформировались конкретные претензии к ним и четкое представление как оптимально исправить болячки подобных систем.

Ключевым по важности моментом я теперь считаю возможность отделить управляющую часть от исполнительной, реле должны быть самостоятельными устройствами с быстрым и простым демонтажем для замены/ремонта. 
Рассмотрим как пример мой проект 8х канального реле (фото ниже), и представим, что это устройство состоит из трех основных частей:

<div align="center">
<img src="https://github.com/DIYZi/test/blob/main/images/R8.jpg"/>
<br><br>
</div>

1. Источник питания (умирают достаточно часто). Быстро его не заменишь, он впаян на общей плате. И главное, что бы заменить, надо снять устройство с DIN рейки, отключив все провода и разобрать корпус. Потом выпаять блок питания, заказать новый, ждать N дней, а все это время 8 релейных линий висят в воздухе и не работают (можно конечно иметь весь модуль запасной).
2. Часть управления zigbee с логикой (почти никогда не умирает, так как защищена со всех сторон по всем линиям, включая и питание)
3. Сами реле, будь то механические или полупроводниковые (SSR), страдают чаще всего. Для замены так же требуется полное снятие устройства и разборка корпуса, за исключением редких случаев, когда реле на кроватях, требуется пайка (релюшки тоже можно иметь в запасе).

В итоге из своей практики эксплуатации таких zigbee реле я выделил два слабых места - это БП и реле. И как гласит простая наука математика, эти слабости надо выносить за скобки (наружу из общего корпуса устройства).

<div align="center">
<img src="https://github.com/DIYZi/test/blob/main/images/IO8x_6.jpg"/>
<br><br>
</div>

Согласитесь, в такой комбинации картина с ремонтом и обслуживанием радикально отличается в лучшую сторону. И в такой компоновке у нас появляется свобода выбора любых релейных модулей, коих на рынке электро-установочного оборудования представлено огромное многообразие!

<div align="center">
<img src="https://github.com/DIYZi/test/blob/main/images/IO8x_ALL.jpg"/>
<br><br>
</div>

## Что мы спрятали внутри и для чего

Устройство состоит из трех отдельных плат:

1. плата управления/индикации и uart (для прошивки CC2652)
2. плата с zigbee модулем СС2652
3. плата ввода/вывода и DC/DC преобразователя

<div align="center">
<img src="https://github.com/DIYZi/test/blob/main/images/IO8x_PCB.jpg"/>
<br><br>
</div>

На лицевой панели расположены:

* USB type-C разъем для загрузки прошивки в zigbee модуль
* зеленый индикатор наличия питания
* синий индикатор работы zigbee модуля
* зеленая кнопка (Join) для подключения устройства к zigbee сети (не задействована в стандартной прошивке DIO14)
* красная кнопка (SBL) для перевода zigbee модуля в режим загрузки прошивки (DIO15)
* черная кнопка (RST) для подключения устройства к zigbee сети 

<div align="center">
<img src="https://github.com/DIYZi/test/blob/main/images/IO8x_FD.jpg"/>
<br><br>
</div>

На второй плате рядом с zigbee модулем расположен разъем DEBUG для аварийной прошивки. А также на самом zigbee модуле присутствует ipx разъем для подключения внешней антенны при возникновении такой необходимости.

На третьей плате предусмотрена возможность смены релейного режима выхода на режим GPIO/sensors. Делается это с помощью пайки перемычек, как показано на фото ниже. Это позволяет использовать выходы этого модуля не только для управления реле, но и для подключения любых сенсоров поддерживаемых в конфигураторе прошивок [***PTVO***](https://ptvo.info/zigbee-configurable-firmware-features/). 

<div align="center">
<img src="https://github.com/DIYZi/test/blob/main/images/IO8x_PIN.jpg"/>
<br><br>
</div>

* для режима реле запаяны перемычки (1),(2) - свободны все перемычки группы(3)
* для режима GPIO/сенсоры запаяны перемычки в группе (3) - (1),(2) свободны

[![GitHub](https://img.shields.io/badge/GitHub-181717?logo=GitHub&logoColor=black&labelColor=white)](https://github.com/DIYZi/test/tree/main/files/Schematic_IO8x_relay.pdf) <sup>**- пример схемы подключения в режиме RELAY**</sup>

[![GitHub](https://img.shields.io/badge/GitHub-181717?logo=GitHub&logoColor=black&labelColor=white)](https://github.com/DIYZi/test/tree/main/files/Schematic_IO8x_sensor.pdf) <sup>**- пример схемы подключения в режиме GPIO с подключением восьми датчиков DS18B20**</sup>

<div align="center">
<img src="https://github.com/DIYZi/test/blob/main/images/IO8x_IN.jpg"/>
<br>
вот такой получился внешний вид у плат в сборе
<br><br>
</div>

## Виды питания и реле

Устройство питается от стабилизированного источника питания с напряжением от 5V до 24V, и потребляет ток до 0,2A.

<div align="center">
<img src="https://github.com/DIYZi/test/blob/main/images/IO8x_POWER.jpg"/>
<br><br>
</div>

Могу рекомендовать блоки питания компании [***MEAN WELL***](https://www.mean-well.ru/catalog/meanwell/HDR/) серия HDR-15 или HDR-30 с тем выходным напряжением, которым вы планируете питать и Ваши релейные модули.

На моих фото представлены несколько видов релейных модулей от компании [***ENMG relay store***](https://www.enjue.cc/en/pr.jsp?libId=-1&groupId=33), все подробности о них вы найдете в их каталогах. Так как я покупал эти модули исключительно для демонстрации и тестирования своего устройства, я не могу гарантировать их надежность и качество, но признаю, что ассортимент у них представлен действительно очень большой и цены лояльны.

<div align="center">
<img src="https://github.com/DIYZi/test/blob/main/images/IO8x_7.jpg"/>
<img src="https://github.com/DIYZi/test/blob/main/images/IO8x_8.jpg"/>
<br><br>
</div>

## Подключение устройства к системам умного дома

Перед подключением к своей zigbee сети установите и подключите устройство в том месте, где планируете его использовать.

Для инициализации режима спаривания устройства нужно:

1. включите режим сопряжение (join) на Вашем координаторе
2. подайте питание на устройство и после того, как загорится зеленый индикатор, нажмите подряд 4 раза черную кнопку RST на лицевой панели

***Если устройство не передает информацию или в last seen Вы видите, что оно долго не откликается, произведите повторное спаривание.***

Устройство полностью поддерживается в: 

* [***ZIGBEE2MQTT***](https://www.zigbee2mqtt.io/devices/ptvo.switch.html)(стандартный конвертер PTVO)
* [***ZHA***](https://www.home-assistant.io/integrations/zha/)(стандартные кластеры)
* [***HOMEd***](https://wiki.homed.dev/page/HOMEd)
* [***SLS HUB***](https://slsys.io/ru/action/supported_devices?device=228) (228 конвертер PTVO)
* [***SPRUT HUB***](https://wiki.spruthub.ru/)
* [***Yandex Zigbee HUB***](https://alice.yandex.ru/smart-home/hub)

<div align="center">
<img src="https://github.com/DIYZi/test/blob/main/images/IO8x_Z2M.jpg"/>
<br>
<img src="https://github.com/DIYZi/test/blob/main/images/IO8x_HZ.jpg"/>
<br>
<img src="https://github.com/DIYZi/test/blob/main/images/IO8x_SLS.jpg"/>
<br>
<img src="https://github.com/DIYZi/test/blob/main/images/IO8x_SPRUT.jpg"/>
<br>
<img src="https://github.com/DIYZi/test/blob/main/images/IO8x_YANDEX.jpg"/>
<br>
</div>

## Прошивка для устройства, как собрать ее и прошить

Прошивка для устройства собрана в конфигураторе [***PTVO***](https://ptvo.info/zigbee-configurable-firmware-features/), а актуальный релиз программы PTVO тут [***Latest download***](https://ptvo.info/download/ptvo-firmware-latest.zip)

<div align="center">
<img src="https://github.com/DIYZi/test/blob/main/images/IO8x_PTVO1.jpg"/>
<br><br>
</div>

[![GitHub](https://img.shields.io/badge/GitHub-181717?logo=GitHub&logoColor=black&labelColor=white)](https://github.com/DIYZi/test/tree/main/files/FW_IO8x_300925.rar) <sup>**- здесь можно скачать прошивку и конфиг файл для PTVO релиз режима RELAY**</sup>

[![GitHub](https://img.shields.io/badge/GitHub-181717?logo=GitHub&logoColor=black&labelColor=white)](https://github.com/DIYZi/test/tree/main/files/FW_IO8x_DS18B20_300925.rar) <sup>**- здесь можно скачать прошивку и конфиг файл для PTVO релиз режима GPIO с DS18B20**</sup>

<div align="center">
<img src="https://github.com/DIYZi/test/blob/main/images/IO8x_PTVO2.jpg"/>
<br>

***ВНИМАНИЕ!*** не забудьте при сборке новой прошивки проверить, что включен SBL и активировать его на пин **P15**, иначе прошивка через USB не будет больше доступна! И исправить это можно будет только с помощью специального программатора.
<br><br>
</div>

* Первый способ прошивки через встроенный USB-UART CH340 [***драйвер тут***](https://www.wch-ic.com/downloads/CH341SER_EXE.html), с помощью программы [***GW Multi tool***](https://github.com/xyzroe/ZigStarGW-MT/releases).<br>
* Второй способ прошивки через DEBUG JTAG контакты на плате. Как прошивать с помощью [***J-link V9-V11***](https://aliexpress.ru/item/1005004471916630.html) описано в статье на сайте проекта [***МОДКАМ***](https://modkam.ru/2019/08/08/proshivaem-ss2538-s-pomoshhju-j-link/).<br>

Для загрузки своей прошивки в устройство через USB требуется:

1. отключить устройства от сетевого питания! (обязательно физически!)
2. зажать и, не отпуская кнопку SBL, подключить к USB, и далее залить прошивку с помощью программы [***GW Multi tool***](https://github.com/xyzroe/ZigStarGW-MT/releases)

<div align="center">
<img src="https://github.com/DIYZi/test/blob/main/images/IO8x_FLASH.jpg"/>
<br>
после удачной прошивки Вы увидите вот такой результат
<br><br>
</div>

## Корпус и габариты

<div align="center">
<img width="100%" src="https://github.com/DIYZi/test/blob/main/images/IO8x_D2MG.jpg"/>
<br><br>
</div>

Платы устройства устанавливаются в [***корпус D2MG Gainta***]( https://www.gainta.com/d2mg.html) заводского изготовления с креплением на DIN рейку (ширина равна 2 DIN)

## Незаданные вопросы и ответы на них

1. какие реле можно использовать для LED освещения и как позаботиться о пусковых токах драйверов ваших осветителей (что бы контакты механических реле не залипли/сварились). 
    * [***Статья***](https://habr.com/ru/companies/wirenboard/articles/422197/) о пусковых токах разных потребителей (включая и бытовые Led лампочки).
    * [***Статья***](https://cs-cs.net/ostorozhno-svetodiody-pitanie-led-lamp) о последствиях для механических реле использования Led освещения.
    * [***Статья***](https://cs-cs.net/rele-ogranicheniya-puskovyx-tokov-led-lamp) про ограничение пусковых токов!
2. решение простое это ограничитель пусковых токов ([***первый***](https://www.meandr.ru/mrp-101-mrp-108), [***второй***](https://www.ozon.ru/product/modul-zashchity-kontaktov-mk-5-2-469062645/) , [***третий***](https://www.ozon.ru/product/modul-zashchity-kontaktov-mk-5-1-232778279/) пример)
3. решение не простое: использовать не механические реле с контактами, а твердотельные реле полупроводниковое SSR (например [***первое***](https://aliexpress.ru/item/1005004102024120.html) , [***второе***](https://aliexpress.ru/item/1005001338901682.html) , [***третье***](https://aliexpress.ru/item/1005004711123546.html) , [***четвертое***](https://aliexpress.ru/item/1005006781862404.html))
4. к устройству в режиме GPIO/SENSOR можно подключать и датчики I2C, и более того даже любых модулей поддерживаемых в конфигураторе прошивок [***PTVO***](https://ptvo.info/zigbee-configurable-firmware-features/)
5. фактически это zigbee платформа для Вашего творчества с восемью выходами GPIO, в заводском корпусе с креплением на DIN рейку и огромным выбором поддерживаемых модулей в [***PTVO***](https://ptvo.info/zigbee-configurable-firmware-features/)

## Вся документация и ссылки 

[![Aliexpress](https://img.shields.io/badge/Aliexpress-FF0000?logo=aliexpress&logoColor=FF0000&labelColor=white&color=FF0000)](https://aliexpress.ru/item/1005006402587288.html) <sup>**- здесь продаются реле DC5V/12V/24V питание, съёмные, NO/COM/NC до 6А тонкое DIN**</sup>

[![Aliexpress](https://img.shields.io/badge/Aliexpress-FF0000?logo=aliexpress&logoColor=FF0000&labelColor=white&color=FF0000)](https://aliexpress.ru/item/1005008124204643.html) <sup>**- здесь продаются реле SSR твердотельное DC5V/12V/24V питание, съёмные, до 4А на 220в DIN**</sup>

[![Aliexpress](https://img.shields.io/badge/Aliexpress-FF0000?logo=aliexpress&logoColor=FF0000&labelColor=white&color=FF0000)](https://aliexpress.ru/item/1005008156611317.html) <sup>**- здесь продаются реле DC24V питание, съёмные, до 5А очень маленький модуль DIN**</sup>

[![GitHub](https://img.shields.io/badge/GitHub-181717?logo=GitHub&logoColor=black&labelColor=white)](https://github.com/DIYZi/test/tree/main/files) <sup>**- Gerber/BOM/схема/Firmware для всех кто желает самостоятельно изготовить этот реле**</sup>

[![EasyEDA](https://img.shields.io/badge/EasyEDA-white?logo=EasyEDA&logoColor=white&labelColor=1765F6)](https://oshwlab.com/novgorod73/RFS_IO8x_CC2652) <sup>**- полный открытый проект на EasyEDA**</sup>

## Где можно обсудить и купить Zigbee DIY устройства

[![DIY&Zi](https://img.shields.io/badge/Telegram-2CA5E0?logo=Telegram&logoColor=2CA5E0&labelColor=white&color=2CA5E0)](https://t.me/Novgorod_DIYZi) <sup>**- Купить сделанные мной DIY Zigbee устройства**</sup>

[![ZigБазар](https://img.shields.io/badge/Zigбазар-FF0000?logo=zigbee&logoColor=FF0000&labelColor=white&color=FF0000)](https://t.me/zigbazar) <sup>**- Купить другие DIY Zigbee устройства**</sup>

[![ZigБазарим](https://img.shields.io/badge/Болталка-FF0000?logo=zigbee&logoColor=FF0000&labelColor=white&color=FF0000)](https://t.me/ZigBazarim) <sup>**- Обсудить любые DIY Zigbee устройства**</sup>

[**Вернутся в начало**](https://github.com/DIYZi/test/wiki)

> [!NOTE]
> Большая просьба, если Вы увидели ошибку или неточность в этом описании, сообщите [***мне***](https://t.me/Novgorod_DIYZi) о ней!