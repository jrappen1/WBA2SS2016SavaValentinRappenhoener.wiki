    User :
    {
        "id":"",
        "nick":"",
        "name":"",
        "geburtsdatum":"",
        "studiengang":"",
        "wohnort":"",
        "studierort":"",
        "merkzettel":[],    // wars. nur IDs (artikelID)
        "bewertungen":[],
        "article":[],       // nur IDs (artikelID)
        "sucht":[]          // liste von Gesuchen
        "msgBekommen":[],
        "msgVerschickt":[]
    }

    Bewertungen:
    {
        "skala":"",     // Zahl
        "inhalt":"",    // Der Text
        "creator":""    // Ref auf anderen Benutzer (ID)
    }

    Merkzettel:
    {
        "artikelID":""  // Ref auf die ID
    }

    Nachricht:
    {
        "sender":"",    // UserID
        "reciver":"",   // UserID
        "msg":"",
        "date":"",
        "status":""     // gelesen, nicht gelesen
    }

    Gesuche:
    {
        "userID":"",
        "category":"",
        "schlagwoerter":[],
        "beschreibung":""
    }

    Artikel:
    {
        "userID":"",
        "id":"",
        "name":"",
        "category":"",
        "schlagwoerter":[],
        "beschreibung":"",
        "status":""         // Verfügbarkeit
    }
