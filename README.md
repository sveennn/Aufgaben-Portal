# Aufgaben-Portal

**Tagesaufgaben im Team koordinieren · Microsoft Power Apps**

Ich habe das Aufgaben-Portal im Auftrag des Geschäftsführers eigens für das Verkaufsteam am Standort Arbon entwickelt.

Wenn bei einem Rundgang ein Regal aufgefüllt werden muss, lässt sich die Stelle im **Foto Portal** fotografieren und als Aufgabe erfassen. Das **MemoBoard** zeigt am Desktop, wer die Aufgabe übernimmt, bis wann sie fällig ist und ob sie erledigt wurde.

## Funktionen und Ablauf

### Foto Portal · Aufgaben unterwegs erfassen

| Einstieg | Neue Aufgabe | Aufgabenliste |
| --- | --- | --- |
| <img src="bilder/start.jpg" width="230" alt="Startbildschirm mit Foto- und Aufgabenfunktionen"> | <img src="bilder/aufgabe.jpg" width="230" alt="Formular mit Auftrag, Bemerkung, Foto, Label, Farbe und Ersteller"> | <img src="bilder/bereich.jpg" width="230" alt="Mobile Aufgabenliste mit Bereichsfiltern und Aufgabenkarten"> |

1. **Aufgabe erstellen** öffnen und im Feld **Auftrag** kurz festhalten, was zu tun ist. Unter **Bemerkung** können beispielsweise Gang und Regal ergänzt werden.
2. Über **Foto hinzufügen** die Stelle dokumentieren. Ein **Label** ordnet die Aufgabe einem Bereich zu. Farbe und Ersteller lassen sich beim Erfassen eintragen.
3. Unter **Aufgaben anzeigen** die eigene Abteilung auswählen. **Alle anzeigen** hebt den Filter auf. Die Karten zeigen unter anderem Auftrag, Foto und Erstellungszeit.

Über **Foto an Email** lässt sich ein Bild mit einer kurzen Notiz weitergeben. **Speichern & Schliessen** übernimmt die Notiz in die Nachricht.

| Fotoansicht vor dem Versand | Notiz zur E-Mail |
| --- | --- |
| <img src="bilder/mail.jpg" width="230" alt="Fotoansicht mit Schaltflächen für die Notiz und den E-Mail-Versand"> | <img src="bilder/notiz.jpg" width="230" alt="Eingabefeld für die Notiz zur Foto-E-Mail"> |

### MemoBoard · Tagesaufgaben am Desktop koordinieren

Die Seitenleiste zeigt die Zahl der Aufträge pro Label. Ein Klick auf einen Bereich filtert die Karten. Unter **Erledigte anzeigen** lassen sich abgeschlossene Aufgaben aufrufen.

![MemoBoard-Übersicht mit Kategorien, Aufgabenkarten und farbigen Fristen](bilder/board.jpg)

Im Detail lässt sich festhalten, wer eine Aufgabe bearbeitet. Dort kann das Team ein Bild ergänzen, Label und Farbe ändern, die Aufgabe erledigen oder drucken. Die Farben stehen für feste Fristen.

![Detailansicht einer Aufgabe mit Zuständigkeit, Bildanhang, Label und Frist](bilder/details.jpg)

| Rot | Gelb | Grün |
| --- | --- | --- |
| bis 10 Uhr | bis 12 Uhr | bis 19 Uhr |

| Neue Notiz | Labels verwalten |
| --- | --- |
| <img src="bilder/erfassen.jpg" width="520" alt="Leeres Desktop-Formular für eine Aufgabe mit Bemerkung und Bildanhang"> | <img src="bilder/labels.jpg" width="190" alt="Kategorien und Eingabefeld für ein neues Label"> |

## Eingesetzte Technologien

| Technologie | Einsatz im Projekt |
| --- | --- |
| Microsoft Power Apps | Mobiles Foto Portal mit Formular und Fotofunktion sowie MemoBoard für die Arbeit am Desktop. |
| Power Fx | Formeln für Eingaben, Bereichsfilter und die Anzeige von Fristen und Bearbeitungsstatus. |

## Mein Beitrag und Lernweg

Ich habe Foto Portal und MemoBoard für den Ablauf im Team entwickelt. Dazu gehörten die Erfassung mit Foto, die Zuordnung über Labels und die Darstellung der Fristen und Zuständigkeiten.

Beim Entwickeln habe ich mir Power Fx selbst beigebracht. Heute schreibe ich viele Formeln und Teile der App-Logik selbst. Microsoft Copilot hat mich bei konkreten Power-Fx-Fragen unterstützt.

## Projektstand

Das Repository ist eine Projektvorstellung mit leeren Formularen und ausgewählten Bedienansichten. Die Kamera war bei der Browseraufnahme ausgeschaltet. Die beiden Power Apps werden hier als Ablauf dokumentiert.
