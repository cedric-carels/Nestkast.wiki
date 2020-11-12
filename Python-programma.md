Het Python-programma heet ``Webserver.py``

Wanneer er binnen in de nestkast activiteit (beweging) is, zal de infrarood bewegingssensor deze beweging detecteren. De camera begint de beelden op te nemen en zal stoppen als er geen beweging meer is.

Indien de beweging in de nestkast langer duurt dan 5 minuten, stopt de camera heel even zodat het bestand kan worden bewaard op de ownCloud server. Daarna start de camera opnieuw met een opname. 

Dit houdt in dat de videobestanden maximum 5 minuten duren en dat deze bestanden dus minder groot zijn dan bij een continu opname.

De videobestanden worden opgeslagen in de map ``/home/pi/Videos`` op de ownCloud-cloudopslagserver. 

Het python-programma draait continu op de Raspberry Pi.

## Uitbreiding programmatie
- Wijziging tijdopname (korter of langer)
- Meting van temperatuur in de nestkast (gebruik van BMP280 of DHT11 of DHT22)
- Licht (led) laten branden bij beweging in nestkast
- Meting van lux buiten nestkast

[Terug naar huis](https://github.com/cedric-carels/Nestkast/wiki)
