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

Подробно пересказывать процедуру установку OpenWRT и другого софта на шлюз я не буду, все очень подробно описано в [***WIKI***](https://openlumi.github.io/wiki/) Openlumi проекта. 

Но расскажу про 3 важных момента:

* для сброса WiFi настроек у шлюза нужно нажать кнопку, держать нажатой от 8 до 14 секунд (не дольше!) и отпустить, подробнее [***ТУТ***](https://openlumi.github.io/wiki/ru/faq/general/how-do-i-reset-the-gateway-to-the-factory-state.html).
* данная плата шлюза не является суперкомпьютером и поэтому не ждите от нее высокой скорости загрузки(1-2 минуты это норма)
* помните что память в шлюзе не предназначена для активной перезаписи, и если вы в установленном Home Assistant/HOMEd будете сохранять историю со всех устройств, то очень велик шанс что она быстро умрет.

## Вся документация и ссылки

[![xiaomi_gw_hack](https://img.shields.io/badge/Telegram-2CA5E0?logo=Telegram&logoColor=2CA5E0&labelColor=white&color=2CA5E0)](https://t.me/xiaomi_gw_hack) <sup>**- Телеграмм группа проекта XIAOMI hack**</sup>

[![GitHub](https://img.shields.io/badge/GitHub-181717?logo=GitHub&logoColor=black&labelColor=white)](https://github.com/DIYZi/test/tree/main/files) <sup>**- Gerber/BOM/схема/3D-case для всех кто желает самостоятельно изготовить этот проект**</sup>

[![EasyEDA](https://img.shields.io/badge/EasyEDA-white?logo=EasyEDA&logoColor=white&labelColor=1765F6)](https://oshwlab.com/novgorod73/xiaomi-base) <sup>**- полный открытый проект на EasyEDA**</sup>

## Где можно обсудить и купить Zigbee DIY устройства

[![DIY&Zi](https://img.shields.io/badge/Telegram-2CA5E0?logo=Telegram&logoColor=2CA5E0&labelColor=white&color=2CA5E0)](https://t.me/Novgorod_DIYZi) <sup>**- Купить сделанные мной DIY Zigbee устройства**</sup>

[![ZigБазар](https://img.shields.io/badge/Zigбазар-FF0000?logo=zigbee&logoColor=FF0000&labelColor=white&color=FF0000)](https://t.me/zigbazar) <sup>**- Купить другие DIY Zigbee устройства**</sup>

[![ZigБазарим](https://img.shields.io/badge/Болталка-FF0000?logo=zigbee&logoColor=FF0000&labelColor=white&color=FF0000)](https://t.me/ZigBazarim) <sup>**- Обсудить любые DIY Zigbee устройства**</sup>

[**Вернутся в начало**](https://github.com/DIYZi/test/wiki)

> [!NOTE]
> Большая просьба, если Вы увидели ошибку или неточность в этом описании, сообщите [***мне***](https://t.me/Novgorod_DIYZi) о ней!