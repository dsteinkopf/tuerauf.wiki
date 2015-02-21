# Tür auf

Die Tür (z.B. die Haustür) mit dem Handy auf Knopfdruck öffnen!

Im Kern steht ein Arduino, der an einem Output-Pin an ein Relais angeschlossen ist und damit die Tür öffnet.
Ziel ist es, dass ich Personen meines Vertrauens ermöglichen möchte, über die App die Tür zu öffnen. Dies soll natürlich so sicher sein, dass niemand sonst Zugriff hat.

## Aufbau

* **Arduino** (mit Relais) zum Tür öffnen. Nicht von "außen" (Internet) erreichbar.
  enthält eine einfache PIN-Logik. Die PINs (4 Ziffern) werden nur hier gespeichert. Der Benutzer muss sie sich merken. Dadurch entsteht auch dann ein zusätzlicher Schutz für den Fall des Handy-Verlusts.

* **Web-Server** mit PHP-Logik. Von "außen" (Internet) erreichbar.
  enthält Logik zum Registrieren der Benutzer-Apps. Reicht erfolgreich authentifizierte Aufrufe an den Arduino weiter.
 + nur Zugriffe, die das APPSECRET (s.u.) enthalten, werden bearbeitet.

* **App**
   wird mit Hilfe eines App-Links der Form tuerauf:///?https%3A%2F%2Fmeinedomain.top%2Ftuerauf%2F/APPSECRET konfiguriert. Damit wird eingestellt, dass der Webserver unter https://meinedomain.top/tuerauf/ zugreift, welcher durch das APPSECRET geschützt ist. Die App speichert folgendes persistent:
 + APPSECRET, um überhaupt auf den Server zugreifen zu können
 + Einen geheimen Key ("installationID") des Users, der den User beim Server identifiziert und authentifiziert.
 + NICHT gespeichert: Die Geo-Koordinaten, wo sich die Tür befindet.
 + NICHT gespeichert: Die PIN des Users. (Derzeit 2015-02 wird sie noch gespeichert, das ist ein Fehler)

## Verwendung der App

Folgende Schritte sind nötig, um die App zu verwenden:
* App installieren
* Konfig-Link im Handy anklicken (s.o.)
* App beim Server registrieren: (vgl. https://github.com/dsteinkopf/tuerauf/blob/public/php/register_user.php)
  + Klick auf Zahnrad; Name
  + gewünschte PIN eingeben
  + "Speichern" klicken: App ruft BASEURL/register_user.php?appsecret=APPSECRET&installationid=ii1&name=nn1&pin=1111 auf.
* Server-Admin muss Benutzer freischalten (ggf. vorher mündliche Rücksprache):
  + Admin zeigt User an: BASEURL/register_user.php?appsecret=APPSECRET&showusers=ADMINSECRET
  + Admin aktiviert neue User:
    BASEURL/register_user.php?appsecret=APPSECRET&showusers=ADMINSECRET&activateallnew=ADMINSECRET
  + Admin schickt PINs an arduino, indem er auf dem dort erzeugten Link klickt, der den Arduino direkt anspricht und ihm die PINs übermittelt.
* Benutzer begibt sich in die Nähe der im Server gespeicherten Koordinaten und ruft die App auf.