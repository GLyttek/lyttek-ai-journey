# Nordlicht: Die richtige Quelle stand am falschen Punkt

*22. November 2026 · Feldnotiz aus der Arbeit an meiner lokalen Lernanwendung.*

Auf der Seite „Prüfungstag“ in Nordlicht stehen Hinweise, die ich vor einer Prüfung noch einmal nachlesen möchte. Zu jedem Hinweis gehört die Stelle, an der ich die Vorgabe nachschlagen kann. Beim Durchgang im Anwendungsfenster fiel auf, dass Quellen beim falschen Hinweis standen.

Ich hätte die Quellenliste einzeln durchgehen können und den Fehler dabei leicht übersehen. Eine Quelle darf schließlich für mehrere Hinweise gelten. Die Funktion, die die Liste für die Anzeige aufbereitete, entfernte doppelte Einträge. Die Oberfläche ordnete die verbliebenen Zeilen nach ihrer Position zu.

Nehmen wir ein vereinfachtes Beispiel. Die ersten beiden Hinweise beziehen sich auf dieselbe Fundstelle, der dritte auf eine andere.

| Hinweis | Angefordert | Nach dem Entfernen doppelter Zeilen |
|---|---|---|
| 1 | A | A |
| 2 | A | B |
| 3 | B | Zeile fehlt |

A und B sind beide da. Wer nur prüft, ob alle angeforderten Quellen vorkommen, bekommt ein sauberes Ergebnis. Ausgerechnet unter Hinweis 2 steht jetzt eine andere Quelle. Im ungünstigsten Fall lese ich dort eine plausible Vorgabe nach, die für diesen Punkt gar nicht gilt.

Für die Seite habe ich die Aufbereitung so ändern lassen, dass jeder angeforderte Eintrag seine eigene Zeile behält. Der ergänzte Regressionstest gibt die Folge A, B, A hinein. Er prüft, ob drei Zeilen zurückkommen und die erste mit der dritten übereinstimmt. Das ist der belegte Test im lokalen Entwicklungsstand. Für die Anzeige selbst würde ich außerdem A, A, B durchspielen und unter jedem Hinweis die zugeordnete Fundstelle prüfen.

Bei einem KI-generierten Bericht habe ich dasselbe Problem eine Ebene früher. In einem [Versuch mit synthetischen Protokolleinträgen](../docs/17_one_minute_early.md) nannten beide Modelle die richtigen Belegnummern und vertauschten trotzdem die zeitliche Reihenfolge. In Nordlicht lag der Fehler im Programm. Dafür brauchte es kein Sprachmodell.

Wenn ich an der Quellenanzeige etwas ändere, interessiert mich deshalb, welche Stelle ich öffne, wenn ich unter **diesem** Hinweis auf die Quelle klicke.

[Zur Übersicht](../README.md)
