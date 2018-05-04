# Fortgeschrittenen Kurs raspberry pi -TAG1- VHS Esslingen

Heute beschäftigen wir uns mit dem WLAN. Wir verbinden uns mit einem Access Point und bauen selber einen Access Point auf.

## Über WLAN mit dem Netzwerk verbinden

### 1. Schritt: Mit WLAN manuel verbinden

Vorraussetzung: keine LAN Kabel eingesteckt.

1. `ifconfig` oder neu `ip link` zeigt uns, dass wir keine Verbindung mit dem WLAN haben
2. Wir schauen uns die Konfigurationsdatei für WLAN an:

   ```bash
   sudo nano /etc/wpa_supplicant/wpa_supplicant.conf
   ```

   in der Datei steht noch nicht viel.
3. Rechts in der Menüleiste ist das Zeichen für WLAN
   den Access Point aussuchen, mit dem man sich verbinden möchte.
4. Klick darauf öffnet ein Fenster zur Eingabe des WLAN Passworts. Dort geben wir das Passwort ein. Die Verbindung mit dem WLAN Access-Point baut sich auf. Das sehen wir auch an den Informationen im WLAN Icon im Menü.
5. Wir schauen wieder in die WLAN Konfigurtationsdatei. Die Informationen zur Verbindung mit dem Accesspoint stehen hier im Klartext. Das ist nicht so schlimm, das kann nur sudo sehen.

### 2. Schritt: WPA GUI Verbindung mit Oberfläche

Es gibt auch noch ein Zusatzpaket mit dem die Konfiguration und das Scannen der WLAN Umgebung einfacher geht. Es hat eine grafische Oberfläche.

```bash
sudo apt-get install wpagui
...
wpa_gui &
```

`wpa_gui` gibt uns alle wichtigen Befehle in einer schönen Oberfläche.

## WLAN Router aufbauen

### Was ist ein WLAN Router
Der WLAN Router stellt ein Verbindung von eurem Internet zu euren WLAN Geräten wie Handys oder PCs her.

Dazu muss er mehrere Aufgaben ausführen. Z.B muss er die WLAN Anfragen verarbeiten und weiterleiten. Er muss allen angemeledeten WLAN Geräten eine internet Adresse zuweisen. Um dies alles machen zu können wird weitere Software benötigt.

### Links
Es gibt eine tolle Lösung, die wir verwenden können.
https://github.com/damiencaselli/rpi3-hotspot.git

### Software installieren

    sudo apt-get install hostapd dnsmasq

**hostapd**
Host Access Point Deamon. Dieser Deamon (Hintergrund Prozess) macht alles, dass euer Raspberry pi ein WLAN Access Point ist.

**dnsmasq**
Domain Name System: Dieses Paket dient dazu IP Adressen zu vergeben und die Namen der angemeldeten Handys und PCs zu verarbeiten.

### Software konfigurieren

1. **dhcpcd conf ändern**

   Normalerweise werden alle Internet Schnittstellen des raspberry pi vom Deamon `dhcpcd` verwaltet. Dieser organisiert eine IP Adresse für die Internet Schnittstelle. Deshalb müssen wir der SW sagen, dass dies für unsere WLAN Schnittstelle nicht gemacht werden muss.

   Mit `sudo nano /etc/dhcpcd.conf` die Konfigrationsdatei öffnen. Darin müssen wir am Ende folgendes eintragen:

   `denyinterfaces wlan0`
   
2. **WLAN Adapter mit statischer IP Adresse versehen**

   Der WLAN Adapter des raspberry pi muss eine stabile/statische IP Adresse bekommen, die sich nicht verändert. Dazu müssen wir in der Konfigurationsdatei `/etc/network/interfaces` den Bereich `wlan0` ändern.

   ```bash
   sudo nano /etc/network/interfaces

   allow-hotplug wlan0  
   iface wlan0 inet static  
         address 192.168.10.1
         netmask 255.255.255.0
         network 192.168.10.0
         broadcast 192.168.10.255
         #    wpa-conf /etc/wpa_supplicant/wpa_supplicant.conf
   ```

   Speichern und den DHCP Deamon neu starten.

   ```bash
   sudo service dhcpcd restart
   sudo ifdown wlan0
   sudo ifup wlan0
   ```

   Jetzt kannst Du prüfen, ob der WLAN Adapter auch deine neue staische IP Adresse hat.

   ```bash
ifconfig
   ```

3. **hostapd conf**

   In diesem Abschnitt werden wir den Deamon für den Access Point konfigurieren. Wir müssen eine neue Konfigurationsdatei anlegen

   `sudo nano /etc/hostapd/hostapd.conf`

   Die folgenden Zeilen kopieren und in den nano Editor einfügen:

   ```bash
# Das muss der Name des WLAN ADapters sein, die wir gerade konfiguriert haben
interface=wlan0

# Hardware Treiber nl80211
driver=nl80211

# Der Name des WLAN Access Points nach eurem Geschmack ändern
ssid=PI_vhs

# 2.4 Ghz Band verwenden
hw_mode=g

# Kanal 6 verwenden
channel=6

# 802.11n einschalten
ieee80211n=1

# WMM einschalten
wmm_enabled=1

# Hardware Einstellungen machen
ht_capab=[HT40][SHORT-GI-20][DSSS_CCK-40]

# Alle MAC Adressen annehmen
macaddr_acl=0

# WPA Verschlüsselung
auth_algs=1

# Den Access Point bekannt machen
ignore_broadcast_ssid=0

# WPA2 verwenden
wpa=2

# pre-shared key für die Verschlüsselung verwenden
wpa_key_mgmt=WPA-PSK

# das passwort für den Access Point mindesten 8 Zeichen
wpa_passphrase=1234567890

# Bessere Verschlüsselung wählen (AES statt TKIP)
rsn_pairwise=CCMP
   ```

   Wir können ausprobieren, ob die Konfiguration funktioniert
   `sudo /usr/sbin/hostapd /etc/hostapd/hostapd.conf` dann müsste unser Netzwerk auf dem Handy zu sehen sein. Wir können uns aber noch nicht mit dem WLAN Netz verbinden, dazu fehlen noch niche nächsten Schritte. Mit **CTRL+C** den Access Point Deamon beenden.

   Wir müssen `hostapd` noch mitteilen wo unsere Konfigurationsdatei steht, dass er sie beim booten finden kann. Dazu mit `sudo nano /etc/default/hostapd` die Konfigurationsdatei finden. Darin muss die Zeile

   ```bash
   #DAEMON_CONF="" # durch die nächste Zeile ersetzen werden
   DAEMON_CONF="/etc/hostapd/hostapd.conf"
   ```

5. **IP Address Vergabe dnsmasq**
   
   Jetzt kümmern wir uns darum, dass die Geräte, die sich bei unserem Access Point anmelden eine IP Adresse bekommen. Das machen wir mit der SW `dnsmasq`. DNS steht für Domain Name System und ist ein Übersetzungssystem zwischen sprechenden Rechner Namen und deren IP Adresse.

   Wie jetzt schon mehrmals müssen wir die `conf` Datei verändern. Als wir das Paket `dnsmasq` installiert haben wurde bereits eine Konfigurtationsdatei mitgeliefert. Diese ist so kompilziert, dass wir eine neue erstellen werden.

   Zuerst verschieben wir also die mitgelieferte Datei:

   ```bash
   sudo mv /etc/dnsmasq.conf /etc/dnsmasq.conf.orig  
   sudo nano /etc/dnsmasq.conf 
   ```

   So haben wir den nano Editor geöffnet und können gleich den Inhalt der neuen Konfiguration hineinkopieren. Dazu das folgende kopieren:

   ```bash
   interface=wlan0      # Hier muss das interface stehen, auf das gehört werden soll 
   listen-address=192.168.10.1 # Hier muss die IP Adresse des WLAN Adapters stehen
   bind-interfaces      # Bind to the interface to make sure we aren't sending things elsewhere  
   server=8.8.8.8       # Forward DNS requests to Google DNS  
   domain-needed        # Don't forward short names  
   bogus-priv           # Never forward addresses in the non-routed address spaces.  
   dhcp-range=192.168.10.10,192.168.10.150,12h # Adressbereich der verteilt werden kann.
   ```

   Das war dann auch schon alles.

6. **LAN und WLAN verbinden**
   
   Damit wir auch die Datenpakete im Raspberry pi austauschen können, müssen wir noch eine Verbindung zwischen dem WLAN adapter und dem Internet Adapter `eth0` herstellen. D.h. die Anfragen, die die Geräte im WLAN haben, müssen ans Internet geleitet werden und auch die Antworten zurück geschickt werden.

   Das nennt sich `package forwarding` und muss in der Basis Konfiguration eingestellt werden. Mit `sudo nano /etc/sysctl.conf` öffnen wir die entsprechnede Konfigurationsdatei zum schreiben.

   Das `#` von der Zeile mit `net.ipv4.ip_forward=1` entfernen. Damit wird die Kommentierung entfernt und die Funktion beim nächsten Boot aktiviert.

   ```bash
   sudo sh -c "echo 1 > /proc/sys/net/ipv4/ip_forward"
   ```

   Damit schalten wir die Funktion auch ohne reboot sofort ein.

   Um die Datenpakete zwischen den Geräten zu ermöglichen müssen wir das der Firewall von raspian sagen. Auf der Befehlszeile geht das folgendermaßen:

   ```bash
   sudo iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
   ```

   Um das auch nach einem Neustart aktiv zu haben müssen wir noch einmal an die Datei `/etc/network/interfaces` ran.

   ```bash
   # interfaces(5) file used by ifup(8) and ifdown(8)

   # Please note that this file is written to be used with dhcpcd
   # For static IP, consult /etc/dhcpcd.conf and 'man dhcpcd.conf'

   # Include files from /etc/network/interfaces.d:
   source-directory /etc/network/interfaces.d

   auto lo
   iface lo inet loopback

   iface eth0 inet manual

   allow-hotplug wlan0
   iface wlan0 inet static  
         address 192.168.10.1
         netmask 255.255.255.0
         network 192.168.10.0
         broadcast 192.168.10.255
         up /sbin/iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
         down /sbin/iptables -t nat -D POSTROUTING -o eth0 -j MASQUERADE
         #    wpa-conf /etc/wpa_supplicant/wpa_supplicant.conf
   ```

   Hier sind die beiden Zeilen `up /sbin/...` und `down /sbin/iptables ...` eingefügt worden. Sobald das wlan0 Gerät ein- oder ausgeschaltet wird, werden die entsprechenden Befehle ausgeführt.

   Damit haben wir alle Änderungen gemacht und es wird spannend.

7. **Reboot und Test**
   
   Jetzt bleibt uns der `reboot` und der Test. Sehen wir den Accesspoint und können wir uns mit dem Handy einloggen?


## Hilfreiche andere Befehle

### dnsmasq vergebene IP Adressen

Mit einem Blick in die folgende Datei können wir sehen welche Geräte sich mit unserem WLAN verbunden haben und welche IP Adressen sie bekommen haben.

    less /var/lib/misc/dnsmasq.leases


### iwlist
Untersuchung welche Accesspoints in der Nähe sind

    sudo iwlist wlan0 scan
    wlan0     Scan completed :
          Cell 01 - Address: 24:65:11:66:28:35
                    Channel:1
                    Frequency:2.412 GHz (Channel 1)
                    Quality=51/70  Signal level=-59 dBm  
                    Encryption key:on
                    ESSID:"FRITZ!Box"
                    Bit Rates:1 Mb/s; 2 Mb/s; 5.5 Mb/s; 11 Mb/s; 6 Mb/s
                              9 Mb/s; 12 Mb/s; 18 Mb/s
                    Bit Rates:24 Mb/s; 36 Mb/s; 48 Mb/s; 54 Mb/s
                    Mode:Master
                    Extra:tsf=0000000000000000
                    Extra: Last beacon: 90ms ago
                    IE: Unknown: 0009465249545A21426F78
                    IE: Unknown: 010882848B960C121824
                    IE: Unknown: 030101
                    IE: Unknown: 0706444520010D14
                    IE: Unknown: 2A0100
                    IE: Unknown: 32043048606C
                    IE: Unknown: 2D1ACE111BFFFF000000000000000000008000000000000000000000
                    IE: Unknown: 331ACE111BFFFF000000000000000000008000000000000000000000
                    IE: Unknown: 3D1601000500000000000000000000000000000000000000
                    IE: Unknown: 341601000500000000000000000000000000000000000000
                    IE: Unknown: 4A0E14000A002C01C800140005001900
                    IE: Unknown: 7F050100000000
                    IE: Unknown: DD180050F2020101010003A4000027A4000042435E0062322F00
                    IE: Unknown: DD0900037F01010000FF7F
                    IE: Unknown: DD0C00040E010102010000000000
                    IE: IEEE 802.11i/WPA2 Version 1
                        Group Cipher : CCMP
                        Pairwise Ciphers (1) : CCMP
                        Authentication Suites (1) : PSK

## iwconfig
Mit iwconfig bekommt man detailierte Informationen zum WLAN Adapter

    pi@buge:~ $ iwconfig
    wlan0     IEEE 802.11bgn  ESSID:"WLAN_BUGEII"
          Mode:Managed  Frequency:2.412 GHz  Access Point: C0:25:06:22:DD:00
          Bit Rate=65 Mb/s   Tx-Power=31 dBm
          Retry short limit:7   RTS thr:off   Fragment thr:off
          Power Management:on
          Link Quality=56/70  Signal level=-54 dBm
          Rx invalid nwid:0  Rx invalid crypt:0  Rx invalid frag:0
          Tx excessive retries:0  Invalid misc:0   Missed beacon:0

    lo        no wireless extensions.

    eth0      no wireless extensions.

##WLAN Device aus und einschalten

Ausschalten mit

    sudo ifdown wlan0

Einschalten mit

    sudo ifup wlan0


## Links
Um einen WLAN Router aufzubauen:
+ https://frillip.com/using-your-raspberry-pi-3-as-a-wifi-access-point-with-hostapd/
+ http://elinux.org/RPI-Wireless-Hotspot

Wollen wir eine WLAN Bridge aufbauen dann kann die folgende Anleitung weiterhelfen:
+ https://www.elektronik-kompendium.de/sites/raspberry-pi/2002161.htm
