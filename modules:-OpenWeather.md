The OpenWeather module requests weather data from the openweathermap.org [Current Weather](https://openweathermap.org/current) and [3-hour Forecast 5 days](https://openweathermap.org/forecast5) API.

![image](https://user-images.githubusercontent.com/20579136/174462155-4bf035d4-3b27-46fe-8050-e0de9968456e.png)

You need to provide your own [API Key](https://openweathermap.org/appid) (appid), and set your location data. If you use the panel together with [nwg-shell](https://github.com/nwg-piotr/nwg-shell), the module will initially try to use the location you set in the shell Night Light settings. You may use languages supported by the openweather service, as described [here](https://openweathermap.org/current#multi). Few of them have their appropriate translations in the module UI, however. Feel free to submit your language to [this directory](https://github.com/nwg-piotr/nwg-panel/tree/master/nwg_panel/langs).

![image](https://user-images.githubusercontent.com/20579136/174462169-33a03392-f3fb-4a04-aac8-f81612d9999a.png)

The `Module ID` value in the very bottom identifies the files used to cache your weather and forecast data, placed in your tmp directory. If you use more than one OpenWeather module instance (1 per panel allowed), you'll have more tmp files. Their names will be suffixed with the module id value.

Colorful weather icons come from **Modern Weather Icon Pack** at [www.dovora.com](https://www.dovora.com/resources/weather-icons), licensed under the [Creative Commons Attribution-ShareAlike 4.0 International License](http://creativecommons.org/licenses/by-sa/4.0/).