Het Python-programma heet ``Webserver.py``

Wanneer een vogel het nestkast binnenkomt, zal de infrarood bewegingssensor beweging dedecteren en zal de cameraopname starten totdat er geen meer beweging is. Als er langer dan 5 minuten beweging is, stopt de camera met opnemen en begint opnieuw. Op die manier zijn de video's maximaal 5 minuten lang. De video's worden opgeslagen in de map ``/home/pi/Videos`` op de ownCloud-cloudopslagserver. Het python-programma draait continu op de Raspberry Pi.

Wil jij het tijd langer maken, dat is mogelijk.
- Om python-programma aanpassen moet je eerst ``sudo nano Webserver.py`` in typen
- Ga dan naar ``while True`` en zoek naar ``if teller >= 300 and record >= 1:``
- Het getal ``300`` kan je aanpassen wat je wenst, let op het getal is in seconde
- 1 min = 60sec
- 5 min => 5x60sec = 300sec


[Terug naar huis](https://github.com/cedric-carels/Nestkast/wiki)
