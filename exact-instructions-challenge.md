# Exact Instructions Challenge – Gruppe 11

> Grundlage: Video *„Exact Instructions Challenge – THIS is why my kids hate me“* von Josh Darnit ([YouTube](https://www.youtube.com/watch?v=cDA3_5982h8)). Johnna und Evan schreiben eine Anleitung für ein Erdnussbutter-Marmelade-Sandwich, ihr Vater führt sie **wörtlich** aus.
>
> Team: Abdalla Ziad · Dragic Jason Mark · Götterer Bruno · Singh Navdeep

---

## 1. Drei Missverständnisse aus dem Video

### M1 · „Verteil es mit dem Buttermesser“ – unklarer Bezug

| | |
|---|---|
| **Ursprüngliche Anweisung** | Evan: Nimm eine Scheibe Brot und verteile es mit dem Buttermesser. |
| **Unerwartete Ausführung** | Der Vater streicht mit dem leeren Messer über das Brot. Auf dem Brot landet keine Erdnussbutter. |
| **Fehlende Information / stillschweigende Annahme** | Es fehlt, **was** verteilt werden soll. „Es“ bezieht sich für Evan auf die Erdnussbutter aus dem vorherigen Schritt, im Satz selbst steht aber nur das Brot. Evan nimmt an, dass der Ausführende den Zusammenhang selbst herstellt. |
| **Verbesserungsvorschlag** | Objekt ausdrücklich nennen, keine Pronomen über Schritte hinweg: *„Nimm mit dem Buttermesser Erdnussbutter aus dem Glas und verteile sie auf der Oberseite der ersten Brotscheibe.“* |

### M2 · „Etwas Erdnussbutter“ – vage Mengenangabe

| | |
|---|---|
| **Ursprüngliche Anweisung** | Johnna: Nimm mit dem Messer etwas Erdnussbutter. |
| **Unerwartete Ausführung** | Der Vater legt die Menge selbst aus („etwas“ heißt für ihn eine Menge) und nimmt nicht die Portion, die Johnna im Kopf hatte. |
| **Fehlende Information / stillschweigende Annahme** | Eine messbare Menge fehlt. Johnna nimmt an, dass „etwas“ für alle dasselbe bedeutet, nämlich die übliche Menge für ein Sandwich. |
| **Verbesserungsvorschlag** | Menge mit Maßeinheit oder Bezugsgröße angeben: *„Nimm etwa einen Esslöffel Erdnussbutter (so viel, dass die Brotoberseite dünn bedeckt ist).“* |

### M3 · „Überall verteilen“ – unklarer Geltungsbereich

| | |
|---|---|
| **Ursprüngliche Anweisung** | Evan: Verreib das Gelee überall auf der leeren Scheibe. |
| **Unerwartete Ausführung** | Der Vater verteilt das Gelee wirklich *überall*, nicht nur auf der Innenseite, und verweist darauf, dass genau das auf dem Zettel steht. |
| **Fehlende Information / stillschweigende Annahme** | Der Geltungsbereich fehlt: welche Seite und wie weit. Evan nimmt an, dass „überall“ selbstverständlich nur die Oberseite meint, die später im Sandwich innen liegt. |
| **Verbesserungsvorschlag** | Bereich und Grenze festlegen: *„Verteile das Gelee gleichmäßig auf der Oberseite der zweiten Scheibe, bis etwa 1 cm vor den Rand. Unterseite und Rand bleiben frei.“* |

**Muster hinter allen drei Fällen:** Die Kinder schreiben für jemanden, der ihr Vorwissen teilt. Der Ausführende hat dieses Vorwissen nicht oder nutzt es bewusst nicht, genauso wie ein Entwicklungsteam, ein Testteam oder ein System, das nur umsetzt, was dokumentiert ist. Die drei Fehlertypen (unklarer Bezug, vage Menge, unklarer Geltungsbereich) entsprechen typischen Mängeln von Anforderungen: Mehrdeutigkeit, fehlende Messbarkeit und Unvollständigkeit.

---

## 2. Transfer zum Study Buddy

### Ausgewählte Anforderung: REQ-001 · „The Seven-Day Rule“ (Originalentwurf aus D3)

> **REQ-001 (Original):** „Das System muss Studierende automatisch benachrichtigen, wenn sie sieben Tage lang nicht im Online Campus aktiv waren.“
>
> Quelle: [`requirements/repaired-requirements.md`](requirements/repaired-requirements.md), weiterentwickelt in [`requirements/final-requirements.md`](requirements/final-requirements.md) als REQ-001-F.

### Wie ein Entwicklungsteam sie „wie der Vater“ missverstehen könnte

| Formulierung | Wörtliche, aber unbeabsichtigte Umsetzung | Entspricht im Video |
|---|---|---|
| „aktiv“ | Als Aktivität zählt jeder Seitenaufruf, auch ein versehentlicher Klick. Oder umgekehrt: Nur abgeschlossene Lernaktivitäten zählen, und wer fleißig Skripten liest, gilt als inaktiv. | M1 – unklarer Bezug |
| „sieben Tage“ | 7 × 24 Stunden ab dem letzten Klick, gerechnet auch über Weihnachten, die lehrveranstaltungsfreie Zeit oder eine Prüfungswoche ohne Online-Aufgaben. | M2 – Menge ohne Bezugsgröße |
| „benachrichtigen“ | Eine E-Mail an die private Adresse, und zwar **jeden Tag erneut**, solange die Person inaktiv bleibt. | M3 – unklarer Geltungsbereich |
| „automatisch“ | Die Funktion ist für alle eingeschaltet und lässt sich nicht abstellen. Genau das kann als Überwachung wahrgenommen werden, was der Brief ausdrücklich vermeiden will. | M3 – unklarer Geltungsbereich |
| „Studierende“ | Auch Personen in Karenz, Unterbrechung oder mit bereits abgeschlossenen Lehrveranstaltungen bekommen Hinweise. | M1 – unklarer Bezug |

Jede dieser Umsetzungen erfüllt den Wortlaut von REQ-001 und verfehlt trotzdem das eigentliche Ziel: Studierende freundlich auf offene Lernaktivitäten hinzuweisen.

### Verbesserte Version als User Story

> **US-REQ-001:** Als **studierende Person, die Inaktivitätshinweise in ihren Study-Buddy-Einstellungen aktiviert hat**, möchte ich **nach N Kalendertagen ohne Anmeldung im Online Campus einen einzigen Hinweis im Online Campus erhalten, der meine offenen Lernaktivitäten nennt**, damit **ich ohne Druck wieder in mein Studium einsteigen kann und rechtzeitig sehe, was noch offen ist**.

**Begriffsfestlegungen (für diese Story):**

- **Aktivität** = erfolgreiche Anmeldung im Online Campus. Seitenaufrufe ohne Anmeldung, automatische Sitzungsverlängerungen und Zugriffe durch Dritte zählen nicht. *(Definition zur Bestätigung → QUESTION-001)*
- **N** = Anzahl Kalendertage ab dem Tag der letzten Anmeldung, 00:00 Uhr (Zeitzone Europe/Vienna). Der Wert wird mit den Stakeholder*innen festgelegt und ist ein konfigurierbarer Parameter, damit die Abnahme unabhängig vom finalen Wert prüfbar ist. *(→ QUESTION-001, QUESTION-009)*
- **Ausnahmezeiträume** = im Online Campus hinterlegte lehrveranstaltungsfreie Zeiten und eine von der Person gemeldete Studienunterbrechung. *(Verfügbarkeit der Daten → IT, QUESTION-002)*
- **Kanal** = Benachrichtigung im Online Campus, keine E-Mail und keine Push-Nachricht. *(→ QUESTION-007)*
- **Standard** = Funktion ist ausgeschaltet, bis die Person sie aktiviert (Opt-in). *(Entscheidung offen → QUESTION-005; bei Opt-out ändert sich nur AK 1)*

**Akzeptanzkriterien (Given / When / Then):**

1. **Gegeben** eine Person hat Inaktivitätshinweise **nicht** aktiviert, **wenn** sie N Kalendertage nicht angemeldet war, **dann** erhält sie keinen Hinweis.
2. **Gegeben** eine Person hat Inaktivitätshinweise aktiviert und hat mindestens eine offene Lernaktivität, **wenn** seit ihrer letzten Anmeldung N Kalendertage vergangen sind, **dann** erscheint genau **ein** Hinweis in ihren Online-Campus-Benachrichtigungen, der jede offene Lernaktivität mit Titel und Lehrveranstaltung nennt.
3. **Gegeben** der Hinweis aus AK 2 wurde ausgelöst, **wenn** die Person weiterhin nicht angemeldet ist, **dann** wird bis zur nächsten Anmeldung **kein weiterer** Hinweis ausgelöst.
4. **Gegeben** N Kalendertage ohne Anmeldung fallen vollständig oder teilweise in einen Ausnahmezeitraum, **dann** zählen die Tage im Ausnahmezeitraum nicht mit, und es wird kein Hinweis ausgelöst, bevor N Tage außerhalb von Ausnahmezeiträumen erreicht sind.
5. **Gegeben** eine Person hat keine offene Lernaktivität, **dann** wird kein Hinweis ausgelöst.
6. **Gegeben** ein Hinweis wurde ausgelöst, **dann** erhalten außer der betroffenen Person keine weiteren Personen (z. B. Lehrende, Studiengangsleitung) eine Information darüber.
7. Der Hinweis enthält keine Bewertung der Person (z. B. „Du bist inaktiv“), sondern nur die offenen Lernaktivitäten und einen Link zu den Einstellungen, in denen sich die Funktion abschalten lässt.

**Was präzisiert wurde:** Aus „aktiv“ wurde ein messbares Ereignis, aus „sieben Tagen“ ein definierter Zeitraum mit Startzeitpunkt und Ausnahmen, aus „benachrichtigen“ ein konkreter Kanal mit Häufigkeit und Inhalt, aus „automatisch“ eine Steuerung durch die Person selbst. Die noch offenen Werte sind nicht erfunden, sondern als Parameter oder offene Frage ausgewiesen und den zuständigen Stakeholder*innen zugeordnet (siehe [`final-requirements.md`](requirements/final-requirements.md)).

---

## 3. Reflexion

Wie beim Sandwich ist das größte Risiko nicht die falsche Anforderung, sondern das Wissen, das nur im Kopf der Schreibenden steht. Wörter wie „aktiv“, „etwas“ oder „überall“ wirken eindeutig, solange man sie selbst liest. Deshalb prüfen wir künftig jede Anforderung mit der Frage „Wie würde jemand sie umsetzen, der nur diesen Satz kennt?“ und machen sie erst über Begriffsdefinitionen und Akzeptanzkriterien wirklich überprüfbar.
