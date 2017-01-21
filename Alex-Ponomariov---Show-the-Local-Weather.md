# Objective

Build a CodePen.io app that successfully reverse-engineers this: http://codepen.io/AdventureBear/full/yNBJRj.

#Rules/ Правила
1. Don't look at the example project's code on CodePen. Figure it out for yourself.
2. You may use whichever libraries or APIs you need.
3. Reverse engineer the example project's functionality, and also feel free to personalize it.

Друзья не трате время на написание громоздкого кода, разберитесь с импортом через angular  и добавьте новое поле, я добавил давление и пересчитываю его в мм. ртутного столба. Всем удачи.

#my project 

[Codepen project](http://codepen.io/Ponomariov/pen/VPPNLx)

***

#Дополнительно, что можно использовать:
Видео как всё собрать https://www.youtube.com/watch?v=dzDxPXd28fM

##API для погоды

yandex (XML)

статья с описанием - http://habrahabr.ru/post/233243/

Поулчаем список городов http://weather.yandex.ru/static/cities.xml https://pogoda.yandex.ru/static/cities.xml

По id города получаем погоду http://export.yandex.ru/weather-ng/forecasts/27612.xml?

скрипт реализации грабинга http://maarkus.ru/prognoz-pogody-dlya-sajta-cherez-api-yandeksa/

gismeteo (XML)

Закрытый API который можно раскрутить через моб. приложение В качестве базового урла используется http://services.gismeteo.ru/inform-service/

Остальные сайты

http://www.wunderground.com/weather/api/ они же weather.com они же поставляют погоду для гугла
https://api.accuweather.com/ - лично мне нравится точность их прогнозов в приложении на android
http://www.weather.ua/services/xml/ - открытый api без ограничений



