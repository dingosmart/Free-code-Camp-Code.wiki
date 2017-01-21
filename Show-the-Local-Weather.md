program: http://codepen.io/Ponomariov/pen/appZQW

# Objective

Build a CodePen.io app that successfully reverse-engineers this: http://codepen.io/AdventureBear/full/yNBJRj.

#Rules/ Правила
1. Don't look at the example project's code on CodePen. Figure it out for yourself.(Ага, ага :]...)
2. You may use whichever libraries or APIs you need.
3. Reverse engineer the example project's functionality, and also feel free to personalize it.


#User Stories:
Используй то, что под рукою и не ищи себе другое.
In software development and product management, a user story is a description consisting of one or more sentences in the everyday or business language of the end user or user of a system that captures what a user does or needs to do as part of his or her job function.
Total:
 1. As a user, I can see the weather in my current location. 
 2. As a user, I can see an icon depending on the temperature.
 3. As a user, I see a different background image depending on the temperature (e.g. snowy mountain, hot desert).
 4. As a user, I can push a button to toggle between Fahrenheit and Celsius.

#Дополнительно, что можно использовать:

Видео как всё собрать видеоролик https://www.youtube.com/watch?v=dzDxPXd28fM
На Github: https://github.com/Rafase282/My-FreeCodeCamp-Code/wiki/Zipline-Show-the-Local-Weather

#почитать - посмотреть
[angular](http://campus.codeschool.com/courses/shaping-up-with-angular-js/level/1/section/1/video/1)http://campus.codeschool.com/courses/shaping-up-with-angular-js/level/1/section/1/video/1
#работающий прототип:
http://codepen.io/jtan3/pen/wgKzRZ

Для просмотра JSON  данных надо установить расширение в гугл хроме https://github.com/gildas-lormeau/JSONView-for-Chrome [просмоторщик JSON](https://github.com/gildas-lormeau/JSONView-for-Chrome)
API для погоды

Качать тут [тута](https://github.com/gildas-lormeau/JSONView-for-Chrome)

#источники данных погоды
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



#Стандартные элементы: 
### голова
`<head>
  <meta charset="UTF-8">
  <title>Local Weather</title>
  <link rel='stylesheet prefetch' href='http://maxcdn.bootstrapcdn.com/bootstrap/3.3.5/css/bootstrap.min.css'>
  <link rel='stylesheet prefetch' href='https://maxcdn.bootstrapcdn.com/font-awesome/4.4.0/css/font-awesome.min.css'>
  <link rel="stylesheet" href="css/style.css">
</head>
`
### Футер
`
 <footer>
    <p>Copyright © Alex Ponomariov 2017. All Rights Reserved</p>
  </footer>
`

## Полезные скрипты:

  `<script src='http://cdnjs.cloudflare.com/ajax/libs/jquery/2.1.3/jquery.min.js'></script>
  <script src='http://maxcdn.bootstrapcdn.com/bootstrap/3.3.5/js/bootstrap.min.js'></script>
  <script src="js/index.js"></script>`

перевод килопаскалей в мм ртутного столба: http://www.aqua-calc.com/convert/pressure/hectopascal-to-millimeter-of-mercury