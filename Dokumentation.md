## Vorwort
Diese Dokumentation soll einen Einblick in das WBA2 - Projekt „Share your stuff“ des SS2016 geben und auf die Aufgabenstellungen der Workshops eingegangen werden, wo zunächst ein REST - Dienstanbieter (Service) auf Basis von nodeJS konzipiert und erstellt wurde und der Test nur mit einem commandline Interface stattgefunden hat. Anschließend wird der interne Aufbau und die Funktionalität des Dienstnutzers beschrieben, der aus einem NodeJS - basierten Web Server besteht und einen Browser als Schnittstelle nutzt. Anschließend folgt als Fazit eine kritische Reflexion des Erreichten und Nicht-Erreichten. 

##Aufgabenstellung und Ziel

Der Workshop soll die zentralen Konzepte der Datenmodellierung, synchrone sowie möglichst asynchrone Interaktion durch praktische Umsetzung mit aktuellen Werkzeugen auf nodeJS - Basis vertiefen, die unten stehender Referenzarchitektur entspricht.
Die Abgabe des Codes erfolgt mittels GitHub, sodass die Commit - Operationen der einzelnen Teammitglieder zu den jeweiligen Diensten nachvollziehbar sind.
**Im Detail:
1. Vom Web Service bereitgestellten Dienste in Form einer Tabelle spezifizieren, die zur Implementation des Dienstanbieters benötigt werden

2. Fertigstellung des Web Services mit den zuvor spezifizierten Ressourcen der REST - Architektur

3. Drei Use - Cases definieren für den Dienstnutzer des Projektes

4. Realisierung des Dienstnutzers

Hinweis: In der Dokumentation wurde eine andere Nummerierung vorgenommen.


##Exposé und Projektidee - Share your Stuff

Im Folgenden wird auf die Ideenfindung eingegangen wobei zu Beginn der Projektarbeit noch zwei weitere Vorschläge gemacht wurden. Zum Einen eine Applikation, die den Benutzer davor warnen soll wenn es in Gummersbach zu Schauern kommt, sowie einer Mitfahrgelegenheit zwischen Gummersbach und Köln. Diese wurden allerdings verworfen, da bei der Umsetzung eventuelle Risiken bezüglich der zu lösenden Aufgabenstellungen gekommen wären. 
Allerdings sei ebenso vorab gesagt, dass manche Dienste nicht implementiert wurden, sodass der Umfang des Systems den Rahmen des temporalen Möglichen nicht sprengen. 
  
Problemszenario:
Günther hat bald ein Blinddate. Er will sein schönstes frisch gewaschenes Hemd bügeln. Aber er besitzt kein Bügeleisen. Gabriel schon. Er will am Wochenende campen, braucht dafür aber einen Wasserkocher. Welch Zufall, dass Günther einen hat. Jetzt wäre es klasse, wenn die zwei zueinander finden und sich austauschen könnten.
Lösungsansatz:
Die Applikation hilft Günther und Gabriel nun, das Problem zu lösen. Sie können entweder ein Gesuch oder ein Gebot online stellen und so Tauschpartner innerhalb des Standortes Gummersbach finden.

**Dienstanbieter Dienste:**
* anlegen neuer Artikel
* Kommentarfunktion
* Volltextsuche der Artikel-Namen
* Filtern der Rezepte nach einzelnen Kategorien
* teilen mit Freunden
* Freunde einladen
  * mit Freunden kommunizieren (Message)
  * Artikelliste anlegen
* Artikeliste durch weitere Artikel erweitern

**Anwendungslogik:**
* kategorisieren
* favorisieren
* teilen
* eigene Artikel einfügen
* Artikel und User kommentieren, bewerten
* Artikelliste bearbeiten, hinzufügen, löschen
* User kann Nachrichten abrufen, verfassen und verschicken und löschen

## Use Cases

### Artikel einstellen

<table>
 <tr>
  <td>Preconditions</td><td>der User muss eingeloggt sein,<br>eine Datenbank, die Artikel speichern kann, muss vorhanden sein</td>
 </tr>
 <tr>
   <td>Success End Condition</td><td>Artikel ist im System eingetragen</td>
 </tr>
 <tr>
  <td>Failed End Condition</td><td>Artikel ist nicht im System eingetragen</td>
 </tr>
 <tr>
  <td>Primary Actors</td><td>Anbieter</td>
 </tr>
 <tr>
  <td>Trigger</td><td>Anbieter möchte einen Artikel zum Tausch eintragen</td>
 </tr>
 <tr>
  <td>Beschreibung</td><td>1. Anbieter wählt Funktion "Artikel einstellen" aus<br>2. Formular zur Erstellung eines Artikels öffnet sich <br>3. Anbieter füllt Formular aus<br>4. Anbieter bestätigt seine Eingaben<br>5. System speichert den Artikel</td>
 </tr>
 <tr>
  <td>Extensions</td><td>5a. Serververbindung schlägt fehl: Client informiert Anbieter über Fehler und endet in Failed End Condition</td>
 </tr>
</table>

<br>
###Userregistration

<table>
 <tr>
  <td>Preconditions</td><td>eine Datenbank, die User speichert</td>
 </tr>
 <tr>
   <td>Success End Condition</td><td>User ist in der Datenbank eingetragen</td>
 </tr>
 <tr>
  <td>Failed End Condition</td><td>User wurde nicht in der Datenbank eingetragen</td>
 </tr>
 <tr>
  <td>Primary Actors</td><td>User</td>
 </tr>
 <tr>
  <td>Trigger</td><td>User möchte sich in der Tauschbörse anmelden</td>
 </tr>
 <tr>
  <td>Beschreibung</td><td>1. User nutzt Registrationsfunktion<br>2. User füllt Formular aus <br>3. User bestätigt Eingabe<br>4. System speichert User in Datenbank<br>5. System gibt User Registrationsbestätigung</td>
 </tr>
 <tr>
  <td>Extensions</td><td>2a. Einträge im Formular sind falsch und Client benachrichtigt User<br>2a1. Username schon vergeben<br>2a2. Email Adresse bereits vorhanden<br>4a. Serververbindung schlägt fehl: Client informiert User über Fehler und endet in Failed End Condition</td>
 </tr>
</table>


<br>
###Einloggen eines Users

<table>
 <tr>
  <td>Preconditions</td><td>Userdaten bereits in der Datenbank</td>
 </tr>
 <tr>
   <td>Success End Condition</td><td>User ist eingeloggt</td>
 </tr>
 <tr>
  <td>Failed End Condition</td><td>User ist nicht eingeloggt</td>
 </tr>
 <tr>
  <td>Primary Actors</td><td>User</td>
 </tr>
 <tr>
  <td>Trigger</td><td>User möchte sich einloggen</td>
 </tr>
 <tr>
  <td>Beschreibung</td><td>1. User nutzt Funktion "Login"<br>2. User gibt Logindaten ein <br>3. User bestätigt seine Eingabe <br> 4. System überprüft Eingabe<br> 5. System erlaubt User den Login</td>
 </tr>
 <tr>
  <td>Extensions</td><td>4a. Logindaten sind falsch: Client informiert User über Fehler und endet in Failed End Condition<br>5a. Serververbindung schlägt fehl: Client informiert User über Fehler und endet in Failed End Condition</td>
 </tr>
</table>

<br>
###Artikel auf Merkliste eintragen

<table>
 <tr>
  <td>Preconditions</td><td>der User muss eingeloggt sein,<br>der Artikel muss in der Datenbank vorhanden sein</td>
 </tr>
 <tr>
   <td>Success End Condition</td><td>Artikel ist in der Merkliste des Users eingetragen</td>
 </tr>
 <tr>
  <td>Failed End Condition</td><td>Artikel ist nicht in der Merkliste eingetragen</td>
 </tr>
 <tr>
  <td>Primary Actors</td><td>User</td>
 </tr>
 <tr>
  <td>Trigger</td><td>User möchte sich einen Artikel für später merken</td>
 </tr>
 <tr>
  <td>Beschreibung</td><td>1. User sucht gewünschten Artikel<br>2. User nutzt Funktion "merken" <br>3. System fügt Artikel der Merkliste des Users hinzu</td>
 </tr>
 <tr>
  <td>Extensions</td><td>3a. Serververbindung schlägt fehl: Client informiert User über Fehler und endet in Failed End Condition</td>
 </tr>
</table>


<br>
###Bewerten eines Users

<table>
 <tr>
  <td>Preconditions</td><td>Userprofile sind angelegt,<br>ein Tausch hat stattgefunden zwischen den Usern, wodurch Bewertfunktion freigeschaltet wird,<br>User ist eingeloggt</td>
 </tr>
 <tr>
   <td>Success End Condition</td><td>Bewertung des Users wurde im System gespeichert</td>
 </tr>
 <tr>
  <td>Failed End Condition</td><td>schriftliche Rezension und/oder Punktvergabe nicht im System eingetragen</td>
 </tr>
 <tr>
  <td>Primary Actors</td><td>User</td>
 </tr>
 <tr>
  <td>Trigger</td><td>User möchte einen anderen User bewerten</td>
 </tr>
 <tr>
  <td>Beschreibung</td><td>1. User nutzt Funktion "bewerten"<br>2. User gibt Feedback und Bewertung für den anderen User ein <br>3. User bestätigt seine Eingabe <br> 4. System fügt die Bewertung der Bewertungsliste des Users hinzu</td>
 </tr>
</table>

##Dokumentation des Services
**1. REST Spezifikation Angabe der Ressourcen, der dafür vorgesehenen http Verben und deren Semantik**

Ein Web Service realisiert verteilte Anwendungen durch plattformunabhängige Software Komponenten. Die unten aufgeführten Ressourcen, wurden definiert und die eine Beziehung zueinander haben, im System miteinander verknüpft.

##Spezifikation REST Webservice

| Ressource  | Methode  | Semantik  | content-type(req)  | content-type(res)  |
|---|---|---|---|---|
| /user/*  | GET  | Listet alle Benutzer/Freunde auf  | text/plain  | application/json  |
| /user/*  | POST |  Anlegen eines neuen Benutzers | application/json  | application/json  |
| /user/{id}  | GET   | Zurückgeben der Information über andere Benutze  |  application/json|application/json   |
|/user/{id} |PUT  | Aktualisiere Benutzer  | application/json  | application/json  |
| /user/{id}  |  DELETE	 | löschen eines Benutzers  | application/json	  | application/json  |
| /user/{id}/Bewertung	  |  GET | Bewertung eines Benutzers anschauen  |  /text/html | /text/html  |
| /user/{id}/Bewertung	  | PUT  |Aktualisiere Bewertung  | application/json  | application/json  |
|/user/{id}/Bewertung | POST  | Bewerten eines Benutzers| /text/html    | /text/xml   |
| /user/{id}/Bewertung   | DELETE | Löschen der eigenen vergebenen Bewertung  |  application/json | application/json|
|  /user/{id}/article   | GET    |  Listet alle Artikel auf   | application/json    |  application/json  |
| /user/{id}/article    |  POST   |  Anlegen eines neuen Artikels   | application/json    | application/json   |
|/user/{id}/article/{id}   |GET	     |  Bestimmten Artikel abrufen	   | application/json	    |  application/json	  |
| /user/{id}/article/{id}   |  PUT   | Artikel aktualisieren    | application/json    |application/json    |
|  /user/{id}/article/{id}   | DELETE    |Löschen der Artikel     | application/json	    | application/json	   |
| /user/Merkzettel/article    |  POST	|  Merken eines Artikels für später   |  application/json   |  application/json|
| /user/Merkzettel/article    |  GET    |  Ausgabe des Merkzettels   |  application/json   |  application/json|
| /user/Merkzettel/article/{id}    |   DELETE  |Löschen eines gemerkten Artikels     | application/json    |application/json |
| /category   |  GET | Kategorien erhalten	    |  application/json	   | application/json|
| /user/{id}/message/{id}    | GET |  abrufen der Nachrichten	   | application/json	    | application/json	   |
| /user/{id}/message/{id}    | PUT |  aktualisieren der Nachrichten|  application/json	   |  application/json	  |
| /user/{id}/message/{id} |  POST   | Nachricht verfassen  |  /text/html |  /text/html |
|  /user/{id}/message/{id}   |  DELETE   |  Löschen der Nachricht   |  application/json	  | application/json   |


##Dokumentation des Dienstnutzers

**Beschreibung der Anwendungslogik und der Datenhaltung**

Die Logik des Dienstnutzers besteht im Wesentlichen darin, als Vermittler zwischen Dienstgeber und dem Browser zu fungieren. Dabei werden anwendungsrelevante Daten vom Server verarbeitet, wie z.B. wenn ein POST - Befehl auf eine Ressource gesendet und daraufhin an den Dienstgeber weitergeleitet wird. 
Ursprünglich wurde überlegt verschiedene Funktionalitäten in die Anwendungslogik zu implementieren. Unter Anderem das „Teilen“ oder favorisieren der Artikel. Diese beiden Ideen wurden schließlich verworfen, da der damit zusammenhängende Aufwand zu groß geworden wäre. 
Während der Umsetzung wurde folgende Methode implementiert:

_**Bewertung unter einem Artikel abgeben**_
Die Nutzer können nach dem Ausleihen der angebotenen Gegenstände eine Bewertung des anderen Users abgeben. Dabei werden auf dem Profil der User die ersten zehn aktuellsten Bewertungen angezeigt.

Die Daten werden auf den Servern der jeweiligen Dienste, Dienstanbieter und Dienstnutzer, gespeichert.

**Präsentationslogik**

Bei der Umsetzung der Präsentationslogik wurden vielerlei Werkzeuge verwendet. Dabei geht es im Allgemeinen um die Darstellung der Geschäftsobjekte. 
Zum Frontend gehören zum einen die Frameworks CSS sowie Bootstrap, die im Umgang mit HTML bedingt sind, um das Styling und Layout gemäß der Webseite umsetzen zu können. Ferner wurden noch andere Methoden angewandt, um die Ressourcen sichtbar zu machen:

`Faye - ermöglicht das Veröffentlichen und „subscriben“ verschiedener Nachrichten`

`http Request - Methode um Anfragen zu stellen, die dem Client ermöglichen sollen, 				Dateien abzurufen, Formular abzusenden`


##Dokumentation zum Prozess

**Vorgehensweise und Irrwege**

Im Folgenden soll der Arbeitsprozess im Verlauf des Projektes beschreiben und aufgetretene Schwierigkeiten aufgezeigt werden.

Das Vorgehen orientiert sich zu großen Teilen an den Meilensteinen des Workshops. Während dieser Termine reichte die Zeit jedoch nicht, um ein zufriedenstellendes Ergebnis zu erreichen, weshalb hauptsächlich außerhalb der Termine gearbeitet wurde.

Der Prozess zur Erstellung und Bearbeitung des Projektes kann in die folgenden Phasen eingeteilt werden:

_**1.	Ideenfindung**_
Für die Realisierung eines Projektes benötigt man eine passende Idee.  
Das System sollte nach den Prinzipien von REST (Representational State Transfer) entwickelt werden.  Die Auswahl fiel auf einen Tauschservice, vorrangig für Studenten.

**_2.	Dienstanbieter und Dienstnutzer_**
Auf die Idee folgt die Implementierung. Die Definition der erforderlichen Ressourcen des Systems und deren Implementierung als auch Nutzung wurden zuerst umgesetzt. Dies wurde beispielsweise durch die Erstellung einer Tabelle für die Ressourcen und ihre HTTP-Methoden und deren Code-Umsetzung verwirklicht. Anschließend wurde der Dienstnutzer realisiert.

_**3.	REST-Konformität**_
Da die REST-Prinzipien als Vorgabe galten, galten diese als Orientierung und mussten berücksichtigt werden.

_**4.	Client Umsetzung**_
Um dem System eine Basis zu liefern, wurde eine Webseite gewählt. So können sämtliche Funktionen präsentiert und ausgeführt werden. Diese galt es zu erstellen und gestalten.

Während der Umsetzung gab es einige Irrwege und Probleme, die zu bewältigen waren. Optimal wäre hier die Reihenfolge nach den Meilensteinen des Workshops.

Eine Schwierigkeit bestand darin, mit den neuen Prinzipen und Techniken umzugehen. Beispielsweise benötigte die Umsetzung des Dienstanbieters mittels der HTTP-Methoden mehr Zeit, da die vorgegebene Datenbank (Redis) für alle Gruppenmitglieder unbekannt war.  
Aufgrund dieser und weiterer Probleme befand sich das System in ständiger Weiterentwicklung.

Eines dieser weiteren Probleme war die finale Verknüpfung aller Bestandteile. Aufgrund von unzureichenden Informationen benötigte dies sehr viel Zeit, was zur Schmälerung der umgesetzten Funktionalitäten zu einem bestimmten Zeitpunkt führte.

Der größte „Irrweg“ war somit der Umgang mit neuen, komplexen Thematiken wie REST und Redis.


###Fazit

Im Folgenden soll das Projekt kritisch reflektiert werden. 
Dabei ist zu sagen, dass das Projekt zum derzeitigen Zeitpunkt noch nicht abgeschlossen ist, da der Arbeitsaufwand nicht im Bereich des Möglichen lag. Die erwähnten Komplikationen (siehe Irrwege) führten zu einem massiven Zeitverlust. 
Rückblickend wäre es mit einem besseren Management zu einem besseren, eleganteren Ergebnis gekommen, sprich eine direkte Arbeitsteilung während zunächst eine Aufgabe von jedem Mitglied gelöst wurde. Dies erschwerte eine zügige Zielführung. 
Außerdem ist zu sagen, dass zwar eine Masse an Material, sowohl bildlicher als auch schriftlicher Präsenz, zur Verfügung stand, aber trotzdem ein hohes Maß an Selbststudium erforderlich war. In den angebotenen Feedback Terminen kam ein wenig Unmut auf, da die von uns gestellten Fragen nicht zureichend beantwortet wurden und deshalb Stagnation im Entwicklungsprozess vorherrschte.  

Des Weiteren werden nachträglich noch Funktionen implementiert und die Dokumentation weitergeführt sowie vervollständigt.

Letztendlich sind wir der Meinung, dass das Projekt mittelmäßig umsetzbar war aufgrund der Abhängigkeit von der genannten Zeit und dem Workload.

#Arbeitsmatrix

| Aktivität | Alisa Sava |  Jacquelyn Rappenhöner | Lena Valentin |
|-----------|----------------|-------------|---------------------|
| Projektidee | 33.33% | 33.33% | 33.33% |
| Exposé | 30% | 40% | 30% | 
| Wiki | 40% | 20% | 40% |
| Implementierung des Dienstanbieters | 40% | 20% | 40% |
| Implementierung Dienstnutzer | 70% | 20% | 10% |  
|Webseite | 10% | 10%| 80% | 
| Dokumentation | 0% | 75% | 25% |
| Github | 33.33% | 33.33% | 33.33% |
