# Fortgeschrittenen Kurs raspberry pi -TAG3- VHS Esslingen

Heute beschäftigen wir uns mit dem GPIO Port, um damit elektronische Bauteile anzusteueren.

## GPIO Schnittstelle

GPIO steht für General Purpose Input Output. Es handelt sich um elektrische Kontakte, die direkt mit dem Prozessor verbunden sind und von diesem beeinflusst werden. D.h. der Prozessor kann diese Kontakte auf "High" also 3.3V oder "Low" 0V setzen. Wenn ein PIN als Input = Eingang gesetzt ist, dann kann man von außen den Zustand des Prozessors ändern.
Mit dieser Logik können MSR "Messen Steuern Reglen" Aufgaben gelöst werden.

Der Raspberry 2 und 3 hat 40 unterschiedliche PINs. Wir können sie getrennt voneinander ansteueren.

Jetzt ist natürlich wichtig, dass wir die PINs voneinander unterscheiden können.

### Pinbelegung

![Pinbelegung Raspberry](https://github.com/maBurger/raspiFort/wiki/assets/Pi-GPIO-header.png "Pinbelgeung")
![Pinout](https://github.com/maBurger/raspiFort/wiki/assets/raspberry-pi-pinout.png "Pinout")

Nummerierung der PINs. Links oben rechts oben und dann weiter nach unten immer von links nach rechts.

GPIO -- einfacher Schalter "High" and "Low"
andere Funktionen wie z.B. TX - RX serial Interface

[Interactive Pinout](http://pinout.xyz/)

**Besonderheit der PIN Nummerierung** Es gibt zwei unterschiedliche Nummerierungen. Einmal ist es die Nummer des PINs des Processors (der Prozesor ist vom Typ BCM2835, deshalb heißt das Nummerierungsschema BCM). Diese Nummern werden wir in unseren Programmen verwenden.
Die anderen Nummern zählen die Pins einfach durch

## python Programmierung

Mit python kannst Du die GPIO PINs ohne Probleme ansteuren und abfragen. Es gibt auch hier wieder unterschiedliche Möglichkeiten:

* RPi.GPIO
* wiringPi
* gpiozero

### Vorbereitungen

## Hardware -- LED Schaltung

LED steht für Light Emitting Diode. Auf Deutsch eine Leuchtdiode. Wenn Strom durch die LED fließt, dann beginnt sie zu leuchten. Die Eigenart einer Diode ist, dass nur in einer Richtung der Strom durchgelassen wird. Man muss also bei den Anschlüssen auf die richtige Polung achten.

![LED Schaltsymbol](https://github.com/maBurger/raspiFort/wiki/assets/LEDSymbol.png "Schaltsymbol einer Leuchtdiode")

![Anode und Katode](https://github.com/maBurger/raspiFort/wiki/assets/LED_A_K.jpg "Aussehen einer LED")
Der positive Seite einer LED heißt Anode und hat einen langen Fuss.
Die negative Seite einre LED heiß Kathode und hat einen kurzen Fuss.

### Library gpiozero

#### LED ansteuern - an / aus

![LED Verbindung](https://github.com/maBurger/raspiFort/wiki/assets/led1.png "LED Verbindung")

```python
from gpiozero import LED
from time import sleep

led = LED(25)

while True:
    led.on()
    sleep(1)
    led.off()
    sleep(1)
```

#### LED dimmen

![PWM Pulsweitenmodulation](https://github.com/maBurger/raspiFort/wiki/assets/pwm.gif "Schnell aus und ein schalten.")
PWM - Pulsweiten Modulation erklären

```python
from gpiozero import PWMLED
from time import sleep

led = PWMLED(25)

while True:
    led.value = 0  # off
    sleep(1)
    led.value = 0.5  # half brightness
    sleep(1)
    led.value = 1  # full brightness
    sleep(1)
```


```python
from gpiozero import PWMLED
from signal import pause

led = PWMLED(25)

led.pulse()

pause()
```

#### LED Fortschittsanzeige

```python
from gpiozero import LEDBarGraph
from time import sleep

graph = LEDBarGraph(25, 8, 7, pwm=True)

graph.value = 1/10
sleep(1)
sleep(1)
graph.value = -3/10
sleep(1)
graph.value = 9/10
sleep(1)
graph.value = 95/100
sleep(1)
```

#### Ampel - Steuerung

Programmiere eine Ampelsteuerung, die die Lichter zeitlich richtig ansteuert.

## 1-wire Bus

[1-Wire Schnittstelle](https://de.wikipedia.org/wiki/1-Wire)

### Schaltung mit Temperatursensor

Der Baustein DS18S20 ist ein einfacher Temperatursensor. Er integriert einen Temperatur-Sensor, einen Analog-Digital Wandler und eine 1-Wire Interface. Wir können auf ganz einfacher Art und Weise die Temperatur messen.

Da man mehrere Sensoren an den selben 1-Wire Bus anschließen kann hat jeder Sensor eine eindeutige Nummer. Das wird später wichtig.

### Vorbereitungen

Der raspberry noch keine Unterstützung für den 1-Wire Bus. Das müssen wir zuerst einschalten. Das machen wir im Linux Kernel.

1-Wire einschalten /boot/config.txt

    dtoverlay=w1-gpio,gpiopin=4,pullup=on

kernel module laden

    sudo modprobe w1-gpio pullup=1
    sudo modprobe w1-therm

Kernel Module bei jedem Neustart laden /etc/modules

    # /etc/modules
    w1-gpio pullup=1
    w1-therm

### Über System auslesen

    cat /sys/bus/w1/devices/10-xxxx/w1_slave

### python auslesen

```python
    #!/usr/bin/python
    # -*- coding: utf-8 -*-

    import re, os, rrdtool, time

    # function: read and parse sensor data file
    def read_sensor(path):
        value = "U"
        try:
            f = open(path, "r")
            line = f.readline()
            if re.match(r"([0-9a-f]{2} ){9}: crc=[0-9a-f]{2} YES", line):
                line = f.readline()
                m = re.match(r"([0-9a-f]{2} ){9}t=([+-]?[0-9]+)", line)
                if m:
                    value = str(float(m.group(2)) / 1000.0)
            f.close()
        except IOError as e:
            print time.strftime("%x %X"), "Error reading", path, ": ", e
        return value
```

## ThingSpeak

ThingSpeak ist eine kostenlose Internet of Things Plattform IoT. Wir können dort auf sehr einfache Art und Weise Messwerte speichern, auswerten und wieder exportieren.
Daneben gibt es noch ganz viele andere Möglichkeiten.

Jetzt wollen wir aber einen Account einrichten.

### Account einrichten

1. [ThingSpeak IoT Plattfrom](https://thingspeak.com/)
2. **Get Startetd For Free**
3. **Create Account**
4. Gib deine **eMail Adresse** ein. Diese muss funktionieren, da Du später eine eMail von ThingSpeak bekommst. In der eMail ist ein Link mit dem Du Deinen Account aktivieren musst.
5. **User ID** kannst Du Dir aussuchen wie Du möchtest.
6. Das **Passwort** musst Du Dir natürlich merken.
7. **First Name** Dein Vorname
8. **Last Name** Dein Nachname
9. **Continue**

### Kanal einrichten

1. **New Channel**
2. **Name** für den Kanal vergeben
3. **Description** eine kurze Beschreibung
4. **Field1** uns genügt ein Feld, in das wir die Temperatur schreiben wollen.
5. **Make Public** darf nicht ausgewählt sein, sonst ist Dein Kanal öffentlich zugänglich.
6. **Save Channel** damit wird Dein Kanal angelegt und wir können Daten dorthin schreiben.

### API Key

Im Kanal ist der Reiter `API Keys` ganz wichtig. Dort findest Du den Key den Du unten in das Python Script eintragen musst. Das ist der `Write API Key`


### Temperatur Messwerte in der Cloud speichern

```python
#! /usr/bin/python3

import re
import time
import urllib.parse
import urllib.request


def SendHTTPMessage(Value):
    url = "https://api.thingspeak.com/update"

    params = urllib.parse.urlencode({'field1': Value, 'key': 'changeToYourAPIKey'})
    params = params.encode('utf-8')

    req = urllib.request.Request(url, params)
    req.add_header('User-agent', 'Temp Logger VHS Technikschule')

    f = urllib.request.urlopen(req)
    jsonstr = f.read()
    # print(jsonstr)


# function: read and parse sensor data file
def read_sensor(path):
    value = "U"
    try:
        f = open(path, "r")
        line = f.readline()
        if re.match(r"([0-9a-f]{2} ){9}: crc=[0-9a-f]{2} YES", line):
            line = f.readline()
            m = re.match(r"([0-9a-f]{2} ){9}t=([+-]?[0-9]+)", line)
            if m:
                value = str(float(m.group(2)) / 1000.0)
        f.close()
    except IOError as e:
        print(time.strftime("%x %X"), "Error reading", path, ": ", e)
    return value


# define pathes to 1-wire sensor data
pathes = (
    '/sys/bus/w1/devices/yourTemperatureChipID/w1_slave',
)

if __name__ == "__main__":
    value = read_sensor(pathes[0])
    # print('Temp: {}'.format(value))
    SendHTTPMessage(value)
```

## Cron - wiederholdende Aufgaben

Mit dem cron dienst werden Befehle und scirpts eingerichtet, die regelmäßig gestartet werden sollen. Wie zum Beispiel die Termperatur in die ThingSpeak Plattform zu schreiben.
Die Befehle, die ausgeführt werden sollen, müssen in die Datei crontab geschrieben werden. Jede Zeile enthält einen Befehl. Über insgesamt sieben Spalten wird genau definiert wann ein Script ausgeführt werden soll.

Dies sind die sieben Spalten:

Nummer | Spalte | Bedeutung
-------|--------|-----
1 | min | gibt die Minuten an (0 - 59) oder */(0 - 59)
2 | hour | gibt die Stunden an (0 - 23)
3 | day | gibt den Tag im Monat an (1 - 31)
4 | month | gibt den Monat an (1 - 12)
5 | weekday | gibt den Wochentag an (0 - 7, 0 und 7 bedeuten Sonntag)
6 | user | gibt an, für welchen Benutzer das Kommando ausgeführt werden soll (oft root)
7| command | enthält das auszuführende Kommando

Ein Beispiel das das script `/home/pi/myscript` jeden Tag um 12:00 ausführt.

    0  12  *  *  *  pi /home/pi/myscript

Der `*` steht als Platzhalter für alle möglichen Werte.

Mit dem Befehl `crontab` wird das cron File geschrieben. Dazu musst Du

    crontab -e

eingeben. Für jede Aufgabe musst Du eine neue Zeile eingeben.

    crontab -l  zeigt Dir die aktuellen Befehle


Wenn Du das python script zum Lesen der Temperatur mit dem Namen `/home/pi/src/tools/temp/readTemp.py` gespeichert hast, dann kannst Du mit dem folgenden Befehl alle 5 Minuten einen Temperatur Messwert an ThingSpeak in Deinen Kanal schicken:

    */5  * * * * root /usr/bin/python3 /home/pi/src/tools/temp/readTemp.py

# Links

## Hardware
* [pi-gpio-how-to](http://raspberrypiguide.de/howtos/raspberry-pi-gpio-how-to/)
* [sparkfun LED tutorial](https://learn.sparkfun.com/tutorials/light-emitting-diodes-leds)
* [wikipedia LED](https://de.wikipedia.org/wiki/Leuchtdiode)
* [PWM Pulsweitenmodulation](https://de.wikipedia.org/wiki/Pulsweitenmodulation)

## python
* [RPi.GPIO](https://pypi.python.org/pypi/RPi.GPIO)
* [wiringPi](http://wiringpi.com/)
* [gpiozero](https://gpiozero.readthedocs.io/en/v1.3.1/index.html)