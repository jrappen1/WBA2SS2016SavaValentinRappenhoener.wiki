# Use Cases

## Artikel einstellen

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
##Userregistration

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
  <td>Extensions</td><td>2a. Einträge im Formular sind falsch und Client benachrichtigt User<br>            1. Username schon vergeben<br>            2. Email Adresse bereits vorhanden<br>4a. Serververbindung schlägt fehl: Client informiert User über Fehler und endet in Failed End Condition</td>
 </tr>
</table>


<br>
##Einloggen eines Users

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