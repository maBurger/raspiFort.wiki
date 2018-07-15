# Tag 2 VHS raspberry pi Kurs für Fortgeschrittene

## WLAN Router einrichten

Die folgende Methode habe ich angelehnt an die gute Beschreibung von Wesley Brooks [link auf somesquaers](https://somesquares.org/blog/2017/10/Raspberry-Pi-router/) geschrieben.

Wir müssen viele unterschiedliche Komponenten auf dem raspberry installieren. Fangen wir an.

### hostapd - Access Point Software
Dieses Paket macht einen WLAN Access Point aus Deinem raspberry pi.

1. Die Installation des Pakets

```bash
sudo apt install hostapd
```

2. Wie alle Pakete und Dienste musst Du dies jetzt konfigurieren. D.h. der Dienst (engl. Daemon) muss gesagt bekommen was er tun soll und wie er das tun soll.
Dazu eine neue Datei anlegen:

```bash
sudo nano /etc/hostapd/hostapd.conf
```

Die folgenden Zeilen mit Copy&Paste in das neue File kopieren.

```
interface=wlan0
ssid=der_name_deines_WLAN_AP
hw_mode=g
channel=7
ht_capab=[HT40][SHORT-GI-20][DSSS_CCK-40]
wmm_enabled=0
macaddr_acl=0
auth_algs=1
wpa=2
ignore_broadcast_ssid=0
wpa_passphrase=deinPasswort
wpa_key_mgmt=WPA-PSK
wpa_pairwise=TKIP
rsn_pairwise=CCMP
```

Bevor Du die Datei speicherst noch die **ssid** und das **wpa_passphrase** ändern. Speichern mit `<STRG> + O` (das ist ein Oh) und den Editor beenden `<STRG> + X`.

3. Wenn der hostapd Dienst automatisch gestartet wird, dann sucht er eine Kpnfiguration. Wir müssen dem Dienst sagen wo unsere neue Datei aus Schritt 2. liegt.

```bash
sudo nano /etc/default/hostapd
```

Darin die Zeile suchen die mit dem folgenden Text beginnt:

```
#DAEMON_CONF=
```

Du musst den Pfad zu Konfiguration aus 2. einfügen. Das muss dann so aussehen:

```
DAEMON_CONF='/etc/hostapd/hostapd.conf'
```

`<STRG> + O`, `<STRG> + X` beenden

Uff der Schritt ist fertig

### dnsmasq - DHCP Dienst
Der DHCP Dienst vergibt IP Adressen an die Geräte, die sich an Deinem Access Point anmelden. So bekommt jedes Handy, das sich einloggt eine eigene IP Adresse.

1. Installation des dnsmasq Pakets

```bash
sudo apt install dnsmasq
```

2. Jetzt wieder die Konfiguration dieses Dienst
3. 
