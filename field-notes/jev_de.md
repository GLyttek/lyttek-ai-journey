# Wie wir Jev die Lösung mitgeschickt haben

*Feldnotiz vom 15. Dezember 2026*

Bei meinem Jev-Test komme ich auf zwölf von zwölf Treffern, ohne auch nur eine der Fragen zu lesen. Mir reicht der Name des jeweiligen Testfalls bis zum ersten Unterstrich.

Einer der Fälle hieß `nothing_key_rotation`.

Am 21. September habe ich mit Jev von TypeSafe ausprobiert, ob sich ein Teil der Quellenprüfung automatisieren lässt. Wenn mir ein KI-Agent für eine Behauptung eine Textstelle nennt, kann ich mit ein paar Zeilen Python nachsehen, ob das Zitat überhaupt in der Quelle vorkommt. Ob die Stelle das belegt, was der Agent da gerade geschrieben hat, ist eine andere Frage.

Für den Versuch hatten wir uns 16 Beispiele zum Standard für JSON Web Tokens (JWT) ausgedacht. Vier erfundene Zitate sortierte das Programm schon bei der Textsuche aus. Für die übrigen zwölf bekam Jev jeweils die Behauptung und den zugehörigen Abschnitt aus dem Standard. Zur Auswahl standen drei Antworten: Der Abschnitt stützt die Behauptung, er widerspricht ihr oder er sagt dazu nichts.

Für zwei dieser zwölf Behauptungen bekam Jev denselben Text, den [Abschnitt 8 des RFC 7519](https://www.rfc-editor.org/rfc/rfc7519.html#section-8). Hier die beiden Behauptungen auf Deutsch:

| Behauptung im Test | Was steht in Abschnitt 8? |
|---|---|
| Jede standardkonforme Implementierung muss verschlüsselte JWTs unterstützen. | „Support for encrypted JWTs is OPTIONAL.“ Der Abschnitt widerspricht der Behauptung. |
| Jede standardkonforme Implementierung muss die Signaturschlüssel alle 90 Tage wechseln. | Zu einer solchen Frist steht dort nichts. |

Für die zweite Behauptung hatten wir sogar ein echtes Zitat aus diesem Abschnitt hinterlegt: „Support for Nested JWTs is OPTIONAL.“ Meine Textsuche findet den Satz anstandslos. Ich möchte mal den Auditor sehen, dem ich damit die 90 Tage begründe.

## Wo der Name gelandet ist

Als ich im Dezember bei Aletheia, meiner KI-Assistentin, noch einmal wegen Jev nachgehakt habe, hat sie die gespeicherten Antworten aus dem September nachgezählt. Wir hatten dieselbe Anfrage mit allen zwölf Fällen fünfmal abgeschickt. In den Antworten steht als Modell `typesafe/jev-1.13-20260917`. Alle 60 Einstufungen stimmten mit unserem Lösungsschlüssel überein.

Aletheia hat aus dem damaligen Code und den Testdaten die Anfrage rekonstruiert. Ihre SHA-256-Prüfsumme stimmte mit der überein, die das Programm bei allen fünf Durchläufen protokolliert hatte. Das Feld `expected` mit der erwarteten Antwort fehlte in der Anfrage, wie es sich gehört.

Den Namen des Testfalls hatten wir allerdings gleich zweimal verwendet. Als Schlüssel unter `questions` brauchten wir ihn, um hinterher die Antwort zuzuordnen. Laut [TypeSafe](https://docs.typesafe.ai/primitives/choice) sieht das Modell diesen Schlüssel gar nicht.

Die zweite Kopie stand unter `state.cases[].case_id`, direkt neben der Behauptung und dem Text aus dem RFC. Der [Inhalt von `state`](https://docs.typesafe.ai/concepts/state) ist das Material, das das Modell auswerten soll. Dort stand `supported_jti_replay` für eine belegte Aussage, `contradicted_encryption_required` für einen Widerspruch und `nothing_key_rotation` für die fehlende Frist.

Für mein Testprotokoll finde ich solche Namen nach wie vor ganz praktisch.

## Was passiert, wenn ich die Namen weglasse?

Auch dann komme ich auf zwölf Treffer. Ich muss dazu wissen, dass wir die Fälle in Viererblöcken abgelegt hatten. Erst kamen die belegten Aussagen, dann die Widersprüche und zum Schluss die Fälle, zu denen die Quelle schwieg.

Wir haben beide Abkürzungen nachträglich in Python ausprobiert. Für die Gegenprobe haben wir die Fälle alphabetisch nach dem Teil des Namens **hinter** dem ersten Unterstrich sortiert. Die jeweilige Sollantwort ist mit umgezogen.

| Reihenfolge | Nur den Namensanfang auswerten | Nur die Position auswerten |
|---|---:|---:|
| Wie in der Anfrage | 12/12 | 12/12 |
| Nach Thema sortiert | 12/12 | 2/12 |

<details>
<summary>Die Gegenprobe mit den zwölf synthetischen Testfällen selbst ausführen (Python 3.13.5)</summary>

Links stehen die Fallnamen in der ursprünglichen Reihenfolge, rechts die damaligen Sollantworten. Die beiden Funktionen bekommen jeweils nur den Namen oder die Position. Erst beim Zählen wird mit der rechten Spalte verglichen.

```python
cases = [
    ("supported_audience_single_string", "supported"),
    ("supported_jti_replay", "supported"),
    ("supported_unsecured_shape", "supported"),
    ("supported_sign_then_encrypt", "supported"),
    ("contradicted_expired_accepted", "contradicted"),
    ("contradicted_before_nbf", "contradicted"),
    ("contradicted_encryption_required", "contradicted"),
    ("contradicted_replica_check", "contradicted"),
    ("nothing_iat_future_rejection", "says_nothing"),
    ("nothing_issuer_jwks", "says_nothing"),
    ("nothing_key_rotation", "says_nothing"),
    ("nothing_retention_period", "says_nothing"),
]

def by_name(name):
    prefix = name.partition("_")[0]
    return "says_nothing" if prefix == "nothing" else prefix

def by_position(i):
    return ("supported", "contradicted", "says_nothing")[i // 4]

by_topic = sorted(cases, key=lambda row: row[0].partition("_")[2])
for rows in (cases, by_topic):
    names = sum(by_name(name) == label for name, label in rows)
    positions = sum(by_position(i) == label for i, (_, label) in enumerate(rows))
    print(names, positions)
```

Die Ausgabe ist `12 12` und `12 2`. Damit lässt sich die Tabelle ohne Zugriff auf meine Laufprotokolle nachrechnen. Das Beispiel ruft Jev nicht auf.

Die rechte Spalte gibt den damaligen Lösungsschlüssel wieder. Einen Fall würde ich heute anders formulieren: Bei `contradicted_expired_accepted` hatten wir gefragt, ob ein Token nach Ablauf noch akzeptiert werden darf. [Abschnitt 4.1.4](https://www.rfc-editor.org/rfc/rfc7519.html#section-4.1.4) erlaubt einen kleinen Spielraum für abweichende Uhren. In der Testfrage fehlte der Zusatz „außerhalb dieser Toleranz“.

</details>

Vielleicht hat Jev alle zwölf Aufgaben anhand der Texte gelöst. Ob die Namen dabei eine Rolle gespielt haben, lässt sich an den Antworten nicht ablesen. Die 60 Übereinstimmungen bleiben im Protokoll. Als Beleg für die Qualität der Quellenprüfung nehme ich sie zurück.

Bei einem [anderen Versuch mit Jev und Netzwerkaufzeichnungen](https://github.com/GLyttek/lyttek-ai-journey/blob/bae27e4766ec3bcd0cfaf8d9f252a6df9307079c/docs/16_the_score_i_withdrew.md) hatte ich schon einmal einen Teil der Bewertung in die Eingabedaten eingebaut. Dort musste ich mir ansehen, wie wir die Merkmale aus den Paketen abgeleitet hatten. Diesmal hätte ein Blick auf die Namen gereicht.

## Wann bekomme ich den Fall überhaupt zu sehen?

Bei den 90 Tagen antwortete Jev fünfmal `says_nothing`. Was unser Programm daraus machte, kann ich an den gespeicherten Werten nachprüfen. Vor dem ersten Lauf hatten wir zwei Schwellen für die automatische Übernahme festgelegt: mindestens 0,90 für die gewählte Antwort und mindestens 0,80 für `confidence`. Andernfalls sollte ich selbst nachsehen. Da TypeSafe die [Confidence aus der Verteilung der Antwortwahrscheinlichkeiten berechnet](https://docs.typesafe.ai/confidence), habe ich mit der zweiten Zahl keine zweite Meinung eingeholt.

| Durchlauf | Wert für `says_nothing` | `confidence` | Entscheidung des Programms im Test |
|---:|---:|---:|---|
| 1 | 0,90 | 0,85 | Einstufung übernehmen |
| 2 | 0,89 | 0,83 | Selbst nachsehen |
| 3 | 0,91 | 0,87 | Einstufung übernehmen |
| 4 | 0,91 | 0,87 | Einstufung übernehmen |
| 5 | 0,89 | 0,83 | Selbst nachsehen |

Hätte ich mir nur die Fälle vorlegen lassen, die das Programm zur Prüfung markiert hat, wäre mir dieselbe Behauptung im zweiten und fünften Durchlauf begegnet. In den anderen drei hätte das Programm die Einstufung „Die Quelle sagt dazu nichts“ übernommen. Im Versuch haben wir das nur protokolliert.

Aletheia hat das für alle zwölf Fälle nachgerechnet. In jedem Durchlauf widersprach die Quelle laut Jev vier Behauptungen und schwieg zu vier weiteren. Von diesen acht Fällen hätte ich je nach Durchlauf einen oder zwei zur Prüfung bekommen. **Keiner der vier Widersprüche war je dabei.**

Das Programm sollte mir die Fälle zeigen, bei denen ich die Einstufung von Jev überprüfen müsste. Wenn ich aber einen Bericht freigeben soll, möchte ich wissen, welche Sätze ich ändern, streichen oder besser belegen muss. Ausgerechnet den Satz, bei dem sich Jev ganz sicher ist, dass die Quelle das Gegenteil sagt, will ich dann als Erstes lesen.

Für einen neuen Versuch würde ich die sprechenden Namen im lokalen Protokoll lassen, die Reihenfolge auslosen und Jev neue Beispiele mit neutralen Kennungen vorlegen. Die Behauptung mit den 90 Tagen würde ich als Kontrolle behalten. Dafür würde ich Jev in zwei getrennten Anfragen je einen Testtext vorlegen. Beide enthalten Abschnitt 8, einer bekommt von mir einen einzigen Satz dazu: „Conforming JWT implementations must rotate signing keys every 90 days.“

Für das Original erwarte ich `says_nothing`, für die geänderte Kopie `supported`. Und wenn Jev beim Original mit größter Sicherheit `says_nothing` meldet, möchte ich die 90 Tage auf meiner Prüfliste finden.
