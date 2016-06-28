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
