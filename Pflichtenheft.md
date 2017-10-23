# 1. Zielbestimmung 
## 1.1 Musskriterien 
1. Die Software muss dem Anwender einfach und unkompliziert zur Verfügung gestellt werden (Browser/App)
2. Der User hat die Möglichkeit, sich in einem eigenen Arbeitsbereich bewegen zu können (Login/UCP)
3. Der User kann Dokumente hochladen und diese anderen Benutzern zur Bearbeitung freigeben (Upload/Rechtemanagement)
4. User können sich als Autoren oder/und Korrektoren und weitere Attribute klassifizieren (Profil)
5. User können andere User anhand ihrer Attribute suchen und filtern (Userübersicht)
6. User können Projekte anhand angehängter Attribute suchen (Dokumentenmanagement)
7. User können andere User über interne Kommunikationsmittel kontaktieren (PN-System)

## 1.2 Wunschkriterien 
1. User können Abwesenheiten dokumentieren (Kalenderfunktion)
2. Für Dokumenten können Fristen festgesetzt werden
3. Dokumente können verschlüsselt hochgeladen werden und die Schlüssel sicher an den Empfänger übermittelt werden
4. Dokumente können serverseitig signiert werden
5. Dokumente können mehreren Autoren gehören, so dass diese gemeinsam daran arbeiten können
6. Texte können dokumentenunabhängig hochgeladen und in diversen (korrekturfähigen) Formaten (PDF, odt, doc(x)) heruntergeladen werden
7. Korrektoren können einen Kurztest absolvieren, der ihre Orthographiekenntnisse automatisch einstuft
8. Korrektoren können Autoren auf ihre Kritikfähigkeit hin bewerten
9. Autoren können Korrektoren auf ihre Effizienz hin bewerten

## 1.3 Abgrenzungskriterien 
1. Dokumente sollen keiner großen Masse zur Verfügung gestellt werden können (Publishing)
2. Plattform dient nicht der Dokumenterstellung (Edit-Funktion)

# 2. Produkteinsatz 
## 2.1 Anwendungsbereiche 
Die Software soll nach ihrer Fertigstellung dazu dienen, dass Autoren Testleser und Korrektoren für ihre Texte finden und über die Plattform sicher Texte und Anmerkungen austauschen können, sowie den Arbeitsfortschritt ihrer Werke dokumentieren können. 

## 2.2 Zielgruppen 
Zielgruppe sind sowohl **(Hobby)Autoren** wie auch **Testleser, Korrektoren und Lektoren**, welche Texte suchen, die sie gerne korrentkurlesen würden und die ihren Vorlieben entsprechen. 

## 2.3 Betriebsbedingungen 


# 3. Produktumgebung 
## 3.1 Software 
Die Software ist als Webanwendung geplant, über die über den Browser zugegriffen werden kann.

## 3.2 Hardware 
Als Hardware für den Zugriff werden Geräte mit einem Betriebssystem benötigt, welches einen Browser zur Verfügung stellt.

## 3.3 Produktschnittstellen 
Schnittstellen zu anderen Produkten sind nicht geplant.
(Yubikey? PGP? Google-Authenticator? Jugendschutzsoftware?)

# Produktfunktionen 
## 4.1 Login
Besucher der Seite bekommen ein Formular, in dem sie Einwahldaten (Benutzername, Passwort) eingeben müssen, um in den eigenen Bereich zu gelangen. Damit einher geht eine **Session-Verwaltung**.

## 4.2 Profil-Bearbeitung
Innerhalb seiner Session hat ein angemeldeter Benutzer die Möglichkeit, sein Profil in verschiedenen Punkten anzupassen.
+ Angezeigter Benutzername
+ Alter (sichtbar/unsichtbar/Range z. B. 20 - 30)
+ Emailadresse (unsichtbar)
+ Betaleser/Korrektor (ja/nein)
++ Bevorzugte Genres, Textarten, Textlängen, Themen
+ Autor (ja/nein)
+ Abwesenheiten

## 4.3 Projekt-Erstellung (Autoren only)
Der angemeldete Benutzer kann innerhalb seines Bereichs eigene Projekte mit folgenden Attributen erstellen:
+ Titel 
+ Veröffentlichungsziel (Keine Veröffentlichung, Internet, Verlag, Selfpublishing)
+ Rating (Ab 6, Ab 12, Ab 16, Ab 18, 18+)
+ Status (In Planung, In Arbeit)
+ Geplante Länge des Textes
+ 
+ Genre
+ Textart
+ Thema
+ Anzahl gesuchter Betaleser/Betaleser gesucht?
+ Co-Autoren

## 4.4 Projekt-Bearbeitung (Autoren only)
Die bei der Projekt-Erstellung gewählten Attribute können vom zugehörigen Benutzer hier verändert werden.

## 4.5 Projekt-Verwaltung
Eine Übersicht aller Projekte, an denen der angemeldete Benutzer, ob als Autor oder Betaleser, beteiligt ist. 
Pro Projekt sollen die dem User zugeordneten Dokumente und der jeweilige Status angezeigt werden.
Liegt zu einem Projekt ein Angebot eines Betalesers vor, soll dieses dem zugehörigen Autor beim zugehörigen Projekt angezeigt werden. 
Liegt eine Anfrage von einem Autor für eine Korrektur vor, soll dieses oberhalb der Liste angezeigt werden.

## 4.5 Dokumenten-Upload (Projektintern)
Innerhalb eines Projekts können Dokumente hochgeladen werden, die dem Projekt zugeordnet werden und innerhalb diesem zugänglich sind.

## 4.6 Dokumenten-Zuweisung (Projektintern)
Dokumente können verschiedenen Korrektoren, die dem Projekt bereits angehören, inklusive Zielsetzung und Frist zugewiesen werden.

## 4.7 Korrektor-Suche (Projektintern)
Anhand der gewählten Projekt-Attribute werden die registrierten Betaleser abgeglichen und eine Liste derer, die den Anforderungen entspricht, wird erstellt. Die Projekt-Attribute können noch mit folgenden Kriterien ergänzt werden:
+ Korrekturschwerpunkt (Charaktere, Plot, Logik, Aufbau, Form)

## 4.8 Projekt-Suche (Betaleser only)
Anhand der eigenen Korrektur-Vorlieben (Genre, Textlänge, Textart, Korrekturschwerpunkt) wird eine Liste an ausgeschriebenen Projekten ausgegeben, bei denen man sich als Korrektor einschreiben kann.

## 4.9 Kontakt-Funktion
Plattform intern können Benutzer sich gegenseitig Freitext-Nachrichten zusenden.

## 4.10 Meldung
Private Nachrichten, Dokumente und Anfragen können gemeldet werden, falls ein Regelverstoß vermutet wird.


# 5. Produktdaten 

# 6. Produktleistungen

# 7. Benutzeroberfläche

# 8. Qualitäts-Zielbestimmungen 

# 9. Globale Testszenarien und Testfälle 
## 9.1 Testfall 1 
## 9.2 Testfall 2 usw. 

# 10. Entwicklungsumgebung 
## 10.1 Software 
## 10.2 Hardware 
## 10.3 Entwicklungsschnittstellen 

# 11. Ergänzungen