# **Phase 1: Grundlage für Infrastruktur der Web Applikation erstellen**

1.	Nötige Daten aus dem Diem Netzwerk ziehen
2.	Bei Bedarf Daten in einer externen Datenbank speichern
3.	Verbindung zwischen Datenbank und Web Applikation herstellen.
4.	Web Server zum Laufen bringen

# **Phase 2:  Datenzugriff durch lokales Netzwerk realisieren**
1.	Klassen für einzelne Objekte erstellen.
2.	SQL / JPQL Abfragen durch Repositories erstellen
3.	Service-Klassen zur bearbeitung von angefragten Daten erstellen.
4.	Controller Klassen (wahrscheinlich nur RESTController) 
# **Phase 3: Iteratives bearbeiten des Datenzugriffes**
1.	Service Klassen und Repositories erweitern für den Gebrauch des Frontends
2.	RESTController unterteilen in weitere RESTController mit anderen Request URLs
3.	Service Klassen für Statistiken erweitern
4.	Datenbankgröße begrenzen
# **Phase 4: Testen**
1.	Falls es einen MVC Pattern in Spring gibt, mit MvcMock testen, ansonsten RESTController testen um zu gucken, ob die Daten ankommen, die 
        man fordert
2.	Versuchen das Projekt auf einer anderen Maschinen zu hosten
