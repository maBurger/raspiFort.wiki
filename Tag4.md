# Tag 4 VHS raspbery pi Kurs für Fortgeschrittene

An diesem Tag wollen wir einen sehr populären Internet Dienst nutzen, um unseren raspberry pi mit unserem Handy zu verbinden.

Der Dienst heißt IFTTT - **IF** **T**his **T**han **T**hat auf Deutsch Wenn Dies Dann Das. In diesem Dienst werden Aktionen mit Reaktionen verknüpft. Zum Beispiel kann man eine Aktion asuführen sobald ein Nachricht auf twitter empfangen wird, oder auf instagram ein neues Foto veröffentlicht wird.

Die Plattform findest Du unter folgendem Link: [IFTTT](http://ifttt.com)

IFTTT veruscht viele unterschiedliche Dinge miteinander zu verbinden.

## Projektidee
Im letzten Teil des Kurs haben wir über python die Hardware des HAT angesprochen. Dabei hast Du auch auf Knopfdruck reagiert. Dabei hast Du eine LED angemacht. Diesesm Mal wollen wir bei Knopfdruck eine Nachricht auf Deinem Handy erscheinen lassen.

## Vorraussetzungen
Damit wir das zusammenbekommen brauchen wir einige Komponenten

1. eine Software auf dem raspberry pi, der bei Kopfdruck aktiv wird
2. einen Account auf der Plattform IFTTT
3. die IFTTT App auf deinem Handy

Schritt für Schritt werden wir das jetzt zusammenbauen.

## Projekt Anleitung Schritt für Schritt

### IFTTT Account
Du brauchst nicht mehr als eine eMail Adresse.

1. Gehe auf http://ifttt.com
2. Trage Deine eMail in das Feld "Enter your eMail" ein und klicke auf Get started
3. Lege Dein Passwort fest und merke es Dir gut. Wir brauchen das immer wieder.
4. Bravo, schon fertig. Jetzt hast Du einen Account.
5. Service einrichten. Du brauchst den Service ***Webhooks***. Einfach danuch suchen.
6. New Applet
Was ist ein Applet? ein IFTTT-Applet ist eine Wenn dies dann das Vorschrift. Mit einem Applet wird eine Aktion mit einer anderen Aktion verknüpft.
Lass  uns loslegen und dein erstes eigens Applet erstellen.
7. *+This* den Auslöser hinzufügen (jetzt suchst Du das Wenn aus)
Bitte auf das *+This* clicken. Es gibt ganz viele unterschiedliche Auslöser für Dein Applet, z.B. twitter, eMails, facebook, ...
Bitte gib in das Suchfeld **webhooks** ein. Eine Kachel bleibt übrig. Bitte daraufklicken.
8. **webhook** einrichten
Was ist ein webhook?? In wikipedia gibt es diese [Erklärung](https://de.wikipedia.org/wiki/WebHooks). Das hört sich kompliziert an.
9. Receive a Webrequest
Jetzt richtest Du eine Adresse auf dem Server ein, die nur Du kennst und ansprechen kannst.
Als Name für deinen Auslöser wähle "vhs_kurs" und clicke *Create Tigger*. Damit hast Du den ersten Teil der App definiert.
10. *+That* jetzt definiert, Du was passieren solle, also das *Dann*. Bitte clicke auf **+Than**.
11. Wie gibt es ganz viele unterschiedliche Möglichkeiten und Dinge, die ausgelöst werden können.
Such bitte nach **Notification**. Das ist eine Nachricht auf der IFTTT Handy App.
12. *Einfache Notifaction* senden. Wir wollen einen ganz einfachen Satz schicken, deshalb reicht die einfache Notification (linke Box clicken)
13.   

### IFTTT Handy App

### raspberry pi Software



