# IT-Service-Dashboard

Das IT-Service-Dashboard ist ein persönliches Lernprojekt, das einen einfachen Ablauf im IT-Support abbildet. Ziel war es, die praktische Webentwicklung zu üben und besser zu verstehen, wie IT-Anwendungen Geschäftsprozesse unterstützen.

[Live-Demo öffnen](https://emilytsague.github.io/IT-SERVICE-DASHBOARD/) · [Lokal starten](#lokal-starten) · [Funktionen prüfen](#funktionen-prüfen)

![IT-Service-Dashboard mit Ticketstatistik und Formular](dashboard.png)

## Funktionen

- Support-Tickets erstellen, suchen, filtern und löschen.
- Tickets den Kategorien Hardware, Software oder Netzwerk zuordnen.
- Die Priorität auf Niedrig, Mittel oder Hoch setzen.
- Den Status zwischen Offen, In Bearbeitung und Erledigt wechseln.
- Ticketzahlen nach Status im Dashboard sehen.
- Die Anwendung auf verschiedenen Bildschirmgrößen nutzen.

## Technische Umsetzung

Die Anwendung verwendet HTML5, CSS3 und JavaScript. Jedes Ticket enthält einen Titel, eine Kategorie, eine Priorität, einen Status und ein Erstellungsdatum. Die Tickets werden in einem Array verwaltet und mit der Browser-API `localStorage` gespeichert. Beim Neuladen oder erneuten Öffnen im selben Browser stehen die gespeicherten Tickets wieder zur Verfügung.

## Lokal starten

Klone das Repository oder lade es als ZIP herunter. Öffne anschließend `index.html` in einem Browser. Die Anwendung benötigt keine zusätzlichen Abhängigkeiten und kein Konto. Die Tickets bleiben im Speicher des verwendeten Browsers.

## Funktionen prüfen

| Schritt | Erwartetes Ergebnis |
|---|---|
| Ein Ticket mit Titel, Kategorie und Priorität erstellen | Das Ticket erscheint als „Offen“ und der Zähler steigt. |
| Zweimal auf „Status ändern“ klicken | Der Status wechselt zu „In Bearbeitung“ und anschließend zu „Erledigt“. Die Zähler werden aktualisiert. |
| Nach dem Titel suchen und nach Status oder Priorität filtern | Nur passende Tickets erscheinen. |
| Die Seite neu laden | Das Ticket und sein Status bleiben erhalten. |
| Ein Ticket löschen und bestätigen | Das Ticket verschwindet und die Zähler ändern sich. |

## Lernziele

- Einen IT-Supportprozess modellieren.
- Mit JavaScript-Funktionen, Arrays und Objekten arbeiten.
- Die Benutzeroberfläche über das DOM aktualisieren und Eingaben über Ereignisse verarbeiten.
- Daten nach Suchbegriffen, Status und Priorität filtern.
- Eine kleine Webanwendung strukturieren und eine responsive Oberfläche gestalten.

Das Projekt wird im Rahmen meines Lernens in der Programmierung und IT-Beratung weiterentwickelt.

**Autorin:** Emily Tsague · **Studienfach:** Wirtschaftsinformatik
