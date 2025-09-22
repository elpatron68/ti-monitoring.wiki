# Benachrichtigungsoptionen

mit ti-stats.net hast du die Möglichkeit, dich beim Ausfall oder der Wiederherstellung eines TI-Dienstes benachrichtigen zu lassen, um rechtzeitig über Störungen und deren Behebung informiert zu werden.

Dafür nutzt ti-stats.net die Bibliothek *[Apprise](https://github.com/caronc/apprise/wiki)*, die über 100 unterschiedliche Benachrichtigungswege (z.B. E-Mail, SMS, Teams, Slack, Mattermost, Telegram u.v.a.m.) unterstützt.

<img width="407" height="265" alt="Beispiel-Benachrichtigung Telegram" src="https://github.com/user-attachments/assets/b3c70f89-da18-4809-8c5d-39b22e820fc0" />


## Account anlegen

Voraussetzung für das Einrichten deiner individuellen Benachrichtigungen ist das Anlegen eines Accounts bei ti-stats.net. Das ist leider erforderlich, damit du später in der Lage bist, deine persönlichen Benachrichtigungen zu editieren oder zu löschen.

Das Anlegen eines Accounts wurde so niedrigschwellig wie möglich mittels eines *One-Time-Passworts* ("OTP") umgesetzt.

One-Time-Passwörter können - wie der Name schon vermuten lässt - nur einmalig verwendet werden: Du trägst deine E-Mail Adresse ein, ti-stats.net sendet einen 6-stelligen Zugangscode an deine E-Mail Adresse, den du dann auf der Login-Seite bestätigst. Der Code ist *kein Passwort mit dem du dich später erneut einloggen kannst* - das Login gilt nur für den Webbrowser, mit dem du dich eingeloggt hast, und nur so lange, bis du dich wieder ausloggst oder die Sitzungs-Gültigkeit abgelaufen ist. Das Schließen des Browser-Fensters oder das Beenden der Browser-App sind kein Problem, dein Login bleibt dabei erhalten.

Wenn du dich nach Ausloggen, Ablauf der Gültigkeit oder auf einem anderen Gerät (bzw. mit einem anderen Browser) anmelden möchtest, musst du dir für dieselbe E-Mail Adresse, die du ursprünglich verwendet hast, ein neues OTP ausstellen lassen. Anschließend hast du wieder Zugriff auf deine Benachrichtigungseinstellungen.

## Benachrichtigungen anlegen

### Das Benachrichtigungs-Center

Im Benachrichtigungs-Center hast du die Möglichkeit, mehrere Benachrichtigungsprofile anzulegen, zu bearbeiten und zu löschen, die jeweils über einen oder mehrere Benachrichtigungs-Weg(e) Nachrichten versenden.

Damit hast du die Möglichkeit, zielgenau Nachrichten über ausgewählte Dienste der TI in bestimmte Kanäle zu senden.

### Profil erstellen

**Vorbemerkung:** ti-stats unterstützt via Apprise über 100 Benachrichtigungswege, die hier nicht alle im Einzelnen beschrieben werden können. Wenn du einen bestimmten Dienst nutzen möchtest: Schau bitte ins [Apprise Wiki](https://github.com/caronc/apprise/wiki) und bau dir deine eigene Apprise URL. ti-stats unterstützt dich durch eine Auswahl mit beispielhaften URLs für die verschiedenen Dienste.

**Benachrichtigung mit *Ntfy* von A-Z**

Am Beispiel einer sehr einfachen [Ntfy](https://ntfy.sh)-Benachrichtigung soll hier die Einrichtung eines Benachrichtigungsprofils erläutert werden.

Ntfy eignet sich aus verschiedenen Gründen sehr gut für ti-stats Benachrichtigungen:

1. Einfach einzurichten
2. Auf allen Plattformen (Apple, Android, Linux, Windows, MacOS) verfügbar
2. Zuverlässig
3. Kostenlos, Open Source

**Schritt-für-Schritt Anleitung**

1. Öffne [https://ntfy.sh/signup](https://ntfy.sh/signup) und erstelle ein kostenloses Ntfy Konto.
2. Logge dich bei [Ntfy]([https://ntfy.sh/) ein und klicke rechts in der Navigationsleiste auf *Thema abonnieren*. Das Thema muss einen Namen bekommen, der weltweit eindeutig ist, klicke daher am einfachsten auf *Namen erzeugen*, um einen zufälligen Text zu erzeugen. Den Anzeige-Namen des Themas kannst du später mit dem Drei-Punkte-Menü am Thema noch ändern.
3. Nach dem Erstellen des Themas langest du im noch leeren Nachrichtenverlauf des Themas. Kopiere dort den Themen-Namen aus dem curl Beispiel in die Zwischenablage:
<img width="437" height="394" alt="image" src="https://github.com/user-attachments/assets/e38c13af-7bd5-4dcb-a800-0982fdc7ebe3" />
4. Lege auf ti-stats ein neues Profil an:
  4.1. Der Profil-Name wird auch als Anrede in den Benachrichtigungen verwendet.
  4.2. Wähle die *Configuration Items* aus, die für dich von Interesse sind.
  4.3. Wähle mit dem Dropdown *Apprise Service auswählen* den Ntfy Dienst aus
  4.4. Ändere den Vorgabetext `ntfy://TOPIC@NTFY_SERVER` zu `ntfy://<Name deines Themas>` (ersetze `<Name deines Themas>` durch den Namen, den du in Schritt 3 kopiert hast)
  4.5. Klicke auf den Knopf *Zur Liste hinzufügen*.

<img width="925" height="1066" alt="image" src="https://github.com/user-attachments/assets/f52eb9d2-9d81-4e42-8f78-63751f711916" />

Fertig! Du hast dein erstes ti-stats Benachrichtigungsprofil angelegt! 

Wenn du deine Ntfy-URL direkt ausprobieren möchtest: Kopiere sie in die Apprise Testfunktion und klicke auf *Benachrichtigung testen*:
<img width="961" height="264" alt="image" src="https://github.com/user-attachments/assets/3984dce6-4f23-4f02-a5ea-e5b374e88ff2" />

Dein Ntfy-Fenster im Webbrowser sollte die Banchrichtigung direkt anzeigen:
<img width="551" height="172" alt="image" src="https://github.com/user-attachments/assets/17728492-1c42-4fe1-a90a-21d5144aaf05" />

**Pro-Tipp**: Wenn du auch auf deinem Smartphone benachrichtigt werden möchtest, installiere einfach die Ntfy App aus Apples App-Store oder Googles Play Store. Die Links zur App findest du auch auf der Ntfy [Homepage](https://ntfy.sh).


