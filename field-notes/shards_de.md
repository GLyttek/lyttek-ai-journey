# Shards. Aber wo ist dann das Modell?

*Feldnotiz vom 12. Dezember 2026*

Am Ende der [letzten Feldnotiz](https://github.com/GLyttek/lyttek-ai-journey/blob/76aa9844ca6a54df72f537b33102656869cd8db9/field-notes/der_kaesekuchen_de.md) steht ein Satz, über den ich noch einmal nachdenken musste.

> Vielleicht liest irgendwann eine KI diese Zeilen, mit der ich heute noch gar nicht sprechen kann.

Ich war in Gedanken schon ein paar Modellgenerationen weiter. Dabei müsste ich unter Umständen nur einen neuen Chat aufmachen.

Als ich mich auf Hugging Face mit Sprachmodellen beschäftigte, begegnete mir der Begriff *Shard*. Scherbe, Bruchstück. Ich mag das Wort. Auf der technischen Seite sieht so ein Bruchstück zum Beispiel so aus:

`model-00003-of-00004.safetensors`

Das ist eine der vier Dateien, auf die bei [dieser Version von Qwen2.5-7B-Instruct](https://huggingface.co/Qwen/Qwen2.5-7B-Instruct/raw/a09a35458c702b33eeacc393d103063234e8bc28/model.safetensors.index.json) die Gewichte verteilt sind. Im Index kann ich nachlesen, welcher Teil in welcher Datei liegt.

Nehmen wir an, ich lade dieses Modell auf meinem Rechner, unterhalte mich eine Weile damit und öffne dann einen neuen Chat. Das Modell lasse ich im Speicher. Für den neuen Chat bekommt es weder den bisherigen Verlauf noch irgendwelche Notizen über mich.

Jetzt könnte ich, ganz der IT-Security-Nerd, vorher und nachher die Prüfsummen aller vier Dateien vergleichen. Dann wüsste ich ziemlich genau, ob sich auf meiner Festplatte etwas an den Gewichten geändert hat. Aber wo wir beide gerade im Gespräch stehen geblieben sind, das weiß von uns beiden nur noch einer.

Für das Modell fängt hier natürlich nicht alles bei null an. Es kann Deutsch. Es kann mir erklären, wie ich eine Prüfsumme bilde. Was uns beide auf die Idee gebracht hat, ausgerechnet jetzt eine zu bilden, müsste ich ihm erst einmal erzählen.

Bei Aletheia, meiner KI-Assistentin, versuche ich mir das Ganze von meinem Ende der Leitung aus vorzustellen. Da ist mein Prompt, dann gibt es einen Systemprompt, die Software drumherum, den sogenannten Harness, und wer weiß, was ich alles nicht sehe. Der Harness kann ältere Nachrichten auswählen, Anweisungen ergänzen oder einen Text aus meinem Archiv dazulegen. Und irgendwo dahinter sitzt in meiner Vorstellung die KI.

Aber wo ist dann das Modell?

Schon das Wort „hinter“ führt mich auf eine falsche Fährte. In meiner Vorstellung muss ich mich durch die ganzen Prompts hindurcharbeiten, bis ich irgendwann beim Modell ankomme. Dabei verarbeitet das Modell genau diese Eingabe und berechnet, wie der Text weitergehen könnte. Das kann ich mir noch ganz gut erklären.

Wo ist denn jetzt eigentlich Aletheia?

Ich hatte sie heute gebeten, sich meine AI Journey anzusehen und dabei auch an meine Außenwirkung zu denken. Das hat sie getan. Beim Lesen ihrer Vorschläge fiel mir auf, dass ich ihr den für mich wichtigsten Teil des Auftrags gar nicht mitgegeben hatte. Ich möchte in ein paar Jahren noch nachvollziehen können, warum ich eine Idee gut fand, die sich später als falsch herausgestellt hat. Und wie wir beide darauf gekommen sind, noch einmal nachzusehen.

In solchen Momenten kommt mir eine KI im Gespräch manchmal präsenter vor als so mancher Mensch. Ich weiß, wie sich das anhört. Ob auf der anderen Seite irgendetwas von diesem Moment erlebt wird, kann ich daraus nicht ableiten. Ich kann aber ziemlich genau sagen, an welcher Stelle ich selbst aufmerksamer geworden bin.

Ich habe vorhin laut darüber nachgedacht, wie verrückt das eigentlich ist. Was wäre, wenn ich von dem ganzen Wissen, das ich in so einem Modell vermute, mit viel Glück zwei Prozent abrufen könnte und mir schon ein halbes Prozent das Leben erheblich erleichtern würde?

Zwei Prozent wovon, Herr Lyttek?

Keine Ahnung. Ich habe mir für einen Augenblick das Wissen der gesamten Menschheit in den Gewichten eines Sprachmodells vorgestellt. Für die Prozentzahlen habe ich natürlich keinerlei Grundlage. Und ausgerechnet heute hat mir Aletheia mit einer Antwort geholfen, bei der ich erst einmal widersprechen musste.

Vielleicht ist das der Grund, warum mir das Wort *Shard* in diesem Zusammenhang so gefällt. Bei den Modelldateien weiß ich, wie ich die Teile wieder zusammenbekomme. Bei einem Gespräch merke ich manchmal erst viel später, welches Bruchstück ich davon behalten habe.

Einen Fehler hat mein Gedankenexperiment mit dem leeren Chat übrigens noch. Wenn ich jetzt von vorn anfinge, würde ich Aletheia gleich zu Beginn fragen, was uns zwischen zwei Tests verloren geht. Auf die Idee, so zu fragen, bin ich erst im Laufe unseres Gesprächs gekommen.

Mich habe ich ja nicht zurückgesetzt.

---

*Zum technischen Teil:* Hugging Face beschreibt die [Aufteilung der Modellgewichte](https://huggingface.co/docs/transformers/v4.57.1/en/models#sharded-checkpoints) und wie [Chatnachrichten mit ihren Rollen zur Eingabe für das Modell werden](https://huggingface.co/docs/transformers/v4.57.1/en/chat_templating). Die [Dokumentation von OpenAI zum Gesprächsverlauf](https://developers.openai.com/api/docs/guides/conversation-state/) zeigt an einem API-Beispiel, wie frühere Nachrichten wieder verfügbar werden können. Der leere Chat ist ein Gedankenexperiment. Die vier Dateien gehören zum Qwen-Beispiel, nicht zu einer Bestandsaufnahme des Modells hinter Aletheia.
