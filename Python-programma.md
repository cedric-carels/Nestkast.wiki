Het Python-programma heet ``Webserver.py``

Wanneer een vogel het nestkast binnenkomt, zal de infrarood bewegingssensor beweging dedecteren en zal de cameraopname starten totdat er geen meer beweging is. Als er langer dan 5 minuten beweging is, stopt de camera met opnemen en begint opnieuw. Op die manier zijn de video's maximaal 5 minuten lang. De video's worden opgeslagen in de map ``/home/pi/Videos`` op de ownCloud-cloudopslagserver. Het python-programma draait continu op de Raspberry Pi.

## Uitbreiding nestkast
- tijdopname kan je langer maken
- wil je de temperatuur meten in het nestkast (gebruik van BMP280 of DHT11 of DHT22)
- led branden als vogel in nestkast zit
- wil je de lux meten buiten het nestkast

[Terug naar huis](https://github.com/cedric-carels/Nestkast/wiki)
