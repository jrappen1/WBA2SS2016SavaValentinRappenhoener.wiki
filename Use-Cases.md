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
##Artikel auf Merkliste eintragen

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