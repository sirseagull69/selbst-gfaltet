# Willkommensserie (Brevo-Automation)

Drei Mails nach der Bestätigung der Anmeldung (Double-Opt-in). Absender „Selbst gfaltet <fragen@selbstgfaltet.de>“, Antworten gehen an dieselbe Adresse.

| Mail | Wann | Datei | Betreff | Vorschautext |
|---|---|---|---|---|
| 1 | sofort nach Bestätigung (Brevo „Finale Bestätigungs-E-Mail“) | `willkommen.html` | Willkommen! Hier ist dein Startpaket | Dein Startpaket mit dem origami-Bauplan wartet schon auf dich. |
| 2 | 3 Tage nach Mail 1 | `willkommen-2-einstieg.html` | Wo fang ich eigentlich an? | Ohne Studium, ohne Vorwissen: der Einstieg, den ich mir selbst gewünscht hätte. |
| 3 | 7 Tage nach Mail 1 | `willkommen-3-frage.html` | Was willst du bauen? | Eine Frage, ein Satz Antwort. Ich les jede Mail selbst. |

Einrichten in Brevo: Automation mit Auslöser „Kontakt zur Liste hinzugefügt“ (die Newsletter-Liste nach Double-Opt-in), dann Warten 3 Tage → Mail 2, Warten 4 Tage → Mail 3. Kontakte, die schon vor dem Start angemeldet waren, bekommen die Serie nicht (Auslöser greift nur für neue).

Regeln: keine Emojis, kein Spruch von Ori doppelt (auch nicht mit den Artikeln), nur Links auf die Seite und `fragen@`, das Startpaket nur in Mail 1.
