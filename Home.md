# IKEA VINDRIKTNING CO2/TVOC/PM2.5 Zigbee датчик

<div align="center">
<img  width="50%"  src="https://github.com/DIYZi/IKEA_VINDRIKTNING_Zigbee/blob/main/images/ikea-wiki.jpg"/>
</div>

---

Однажды вечером одному очень талантливому программисту пришла в голову идея. Он захотел добавить в свой умный дом датчик качества воздуха IKEA VINDRIKTNING. В датчике штатно был только сенсор мелких частиц PM1006 (PM2.5, PM1, PM10). В процессе реализации этого проекта в эту же коробочку ему захотелось добавить и другие сенсоры такие как SGP40, SCD40 (VOC, СO2, температура, влажность воздуха).

Создателем этого проекта является "EfektaLab" он же [Джон Гудман](https://t.me/EfektaLab)

подробное описание в статье на [Habr](https://t.me/EfektaLab) и [GITHUB](https://github.com/smartboxchannel/IKEA-VINDRIKTNING_ZIGBEE_I_II_III)

---
## Что именно я изменил и главное почему?

Какие желания и возможности хотелось воплотить в своем релизе датчика:

  1. максимально упростить монтаж платы в корпусе для новичков
  2. максимально уменьшить количество точек пайки, всего 3 провода!
  3. упростить установку/замену сенсоров SCD40/41 VOC SGP40 без пайки

В статье у разработчика очень подробно все описано, повторять здесь все описание не вижу смысла. Остановлюсь подробнее только на монтаже своей версии.

<div align="center">
<img width="50%" src="https://github.com/DIYZi/IKEA_VINDRIKTNING_Zigbee/blob/main/images/wiki1.jpg"/>
<br>
плата вид сверху, справа и слева стрелками указаны черные подписанные разъёмы для сенсоров, белый разъем это питания 5V и данные от PM1006<br><br>
<img width="50%" src="https://github.com/DIYZi/IKEA_VINDRIKTNING_Zigbee/blob/main/images/wiki2.jpg"/>
<br>
5 контактов для программирования модуля CC2530<br><br>
<img src="https://github.com/DIYZi/IKEA_VINDRIKTNING_Zigbee/blob/main/images/wiki3.png"/>
<br>
принципиальная схема платы<br><br>
<img width="50%" src="https://github.com/DIYZi/IKEA_VINDRIKTNING_Zigbee/blob/main/images/wiki4.jpg"/><img width="50%" src="https://github.com/DIYZi/IKEA_VINDRIKTNING_Zigbee/blob/main/images/wiki4_1.jpg"/>
<br>
полностью собранный модуль без сенсоров и с правильно установленными сенсорами SCD40/SGP40<br><br>
</div>

## Где и что нужно и можно купить

[![PCB](https://img.shields.io/badge/плата-FF0000?logo=zigbee&logoColor=FF0000&labelColor=white&color=FF0000)](https://zigbee-shop.ru/catalog/goods/1982) <sup>**- плата IKEA VINDRIKTNING_2 @Novgorod_DIYZi 1.6мм**</sup>

[![SCD40](https://img.shields.io/badge/SCD40-FF0000?logo=zigbee&logoColor=FF0000&labelColor=white&color=FF0000)](https://zigbee-shop.ru/catalog/goods/1696) <sup>**- модуль датчика CO2 SCD40 400-2000 ppm**</sup>

[![SGP40](https://img.shields.io/badge/SGP40-FF0000?logo=zigbee&logoColor=FF0000&labelColor=white&color=FF0000)](https://zigbee-shop.ru/catalog/goods/1745) <sup>**- модуль датчика качества воздуха VOC SGP40**</sup>

[![Zigbee](https://img.shields.io/badge/CC2530PA2-FF0000?logo=zigbee&logoColor=FF0000&labelColor=white&color=FF0000)](https://zigbee-shop.ru/catalog/goods/1101) <sup>**- модуль Zigbee EBYTE E18-MS1PA2**</sup>

Более того по этим ссылкам Вы можете приобрести весь набор деталей для сборки этой платы!

<div align="center">
<img src="https://github.com/DIYZi/IKEA_VINDRIKTNING_Zigbee/blob/main/images/wiki5.jpg"/>
<br>
средняя цена на сенсоры SCD40 и SGP40 <br><br>
<img src="https://github.com/DIYZi/IKEA_VINDRIKTNING_Zigbee/blob/main/images/wiki5_1.jpg"/>
<br>
3х контактный разъем и провод для подключения модуля к плате<br><br>
</div>


## Сборка монтаж платы в корпус датчика

<div align="center">
<img src="https://github.com/DIYZi/IKEA_VINDRIKTNING_Zigbee/blob/main/images/wiki6.jpg"/>
<br>
полностью собранный с установленными сенсорами и кабелем подключения <br><br>
<img src="https://github.com/DIYZi/IKEA_VINDRIKTNING_Zigbee/blob/main/images/wiki7.jpg"/>
<br>
3 точки пайки для 3 проводов на плате датчика IKEA VINDRIKTNING, красный/+5V, черный/GND, желтый/REST<br><br>
<img src="https://github.com/DIYZi/IKEA_VINDRIKTNING_Zigbee/blob/main/images/wiki6_1.jpg"/>
<br>
монтаж модуля в корпусе датчика IKEA VINDRIKTNING<br><br>
<img src="https://github.com/DIYZi/IKEA_VINDRIKTNING_Zigbee/blob/main/images/wiki10.jpg"/>
<br>
данная плата собиралась мной в большом количестве и протестирована неоднократно не одной сотней клиентов<br><br>
</div>

## Питание датчика

Питается  модернизированный датчик IKEA VINDRIKTNING через USB Type-C, напряжение 5V и ток потребления не более 0,5А. Подойдет любая стандартная зарядка для телефона с выходом 5 вольт и током до 2 ампер.

> [!WARNING]
> устройство рассчитано на питание через USB Type-C, напряжением 5 вольт и ток потребления составляет не более 0.5А! Не 9-20 вольт, а именно 5 вольт! Пожалуйста, не используйте модные скоростные автоматические зарядки они могут создавать помехи для работы Zigbee!

## Видео гайд по сборке и настройке а также вся документация

[![VINDRIKTNING](https://img.shields.io/badge/YouTube-4A4A4A?logo=YouTube&logoColor=FF0000&labelColor=white&color=4A4A4A)](https://www.youtube.com/watch?v=Z4zTWqhuwpY)  <sup>**- Сборка и интеграция датчика IKEA VINDRIKTNING в умный дом Home Assistant**</sup>

[![GitHub](https://img.shields.io/badge/GitHub-181717?logo=GitHub&logoColor=black&labelColor=white)](https://github.com/DIYZi/IKEA_VINDRIKTNING_Zigbee/tree/main/images) <sup>**- Gerber/BOM/схема для желающих самостоятельно изготовить данный датчик**</sup>

[![EasyEDA](https://img.shields.io/badge/EasyEDA-white?logo=EasyEDA&logoColor=white&labelColor=1765F6)](https://oshwlab.com/novgorod73/ikea-vindriktning2-zigbee) <sup>**- полный проект на EasyEDA**</sup>

[![IKEA](https://img.shields.io/badge/IKEA_3d-ffd700?logo=ikea&logoColor=ffd700&labelColor=0057b7&color=ffd700)](https://grabcad.com/library/ikea-vindriktning-1) <sup>**- 3D модель для печати корпуса IKEA VINDRIKTNING**</sup>

 
---

## Где можно обсудить и купить Zigbee DIY устройства

[![DIY&Zi](https://img.shields.io/badge/Telegram-2CA5E0?logo=Telegram&logoColor=2CA5E0&labelColor=white&color=2CA5E0)](https://t.me/Novgorod_DIYZi) <sup>**- Купить сделанные мной DIY Zigbee устройства**</sup>

[![ZigБазар](https://img.shields.io/badge/Zigбазар-FF0000?logo=zigbee&logoColor=FF0000&labelColor=white&color=FF0000)](https://t.me/zigbazar) <sup>**- Купить другие DIY Zigbee устройства**</sup>

[![ZigБазарим](https://img.shields.io/badge/Болталка-FF0000?logo=zigbee&logoColor=FF0000&labelColor=white&color=FF0000)](https://t.me/ZigBazarim) <sup>**- Обсудить любые DIY Zigbee устройства**</sup>

[**Вернутся в начало**](https://github.com/DIYZi/IKEA_VINDRIKTNING_Zigbee/wiki)

> [!NOTE]
> Большая просьба, если Вы увидели ошибку или неточность в этом описании, сообщите [***мне***](https://t.me/Novgorod_DIYZi) о ней!