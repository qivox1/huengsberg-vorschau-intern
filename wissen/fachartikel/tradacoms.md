# TRADACOMS EDI Nachrichtenstandard einfach erklärt

> TRADACOMS einfach erklärt: der frühere EDI-Standard Trading Data Communications Standard aus Großbritannien, sein Aufbau und seine Nachrichten.

Quelle: https://qivox1.github.io/wissen/fachartikel/tradacoms · HÜNGSBERG GmbH

TRADACOMS ist ein EDI-Nachrichtenstandard, der insbesondere im britischen Einzelhandel eingesetzt wird. Erfahren Sie, wie TRADACOMS funktioniert, welche Geschäftsdokumente damit ausgetauscht werden und welche Bedeutung der Standard heute noch hat.

## TRADACOMS: Was ist das?

**TRADACOMS** ist ein früherer **EDI-Standard** und steht für ***Trading Data Communications Standard***.

TRADACOMS wurde 1982 von *UK Article Numbering Association* (jetzt: GS1 UK) als Standard für den Einzelhandel in Großbritannien entwickelt, im Jahr 1995 allerdings zugunsten des **[EDIFACT](/wissen/fachartikel/un-edifact-was-ist-das) EANCOM Standard-Subsets** wieder eingestellt.

## TRADACOMS wurde eingestellt – ist der Nachrichtenstandard trotzdem noch wichtig?

Obwohl die Weiterentwicklung des EDI-Nachrichtenstandards vor gut 30 Jahren gestoppt wurde, ist die Nutzung von TRADACOMS in heimischen Branchen, etwa dem britischen Konsum- und Einzelhandel, weit verbreitet und wird dort noch von einem Großteil der Unternehmen, insbesondere bei langjährigen Handelsbeziehungen, genutzt.

## TRADACOMS Merkmale:

TRADACOMS hat standardmäßig bestimmte Abschnitte oder auch Segmente definiert, welche die in den **TRADACOMS** Dokumenten beinhalteten Informationen genauer beschreiben. Diese Daten werden vom Sender an den Empfänger übertragen und informieren diesen über unterschiedliche Geschäftsdokumente, etwa Bestellungen, Rechnungen, Lieferscheine oder Rückantworten.

### Struktur und Nachrichtenaufbau

TRADACOMS Nachrichten sind dreigeteilt und bestehen aus einer

- Kopfzeile
- Hauptnachricht
- Fußzeile

Zusammen ergeben diese drei Bestandteile eine sog. **TRADACOMS-Übertragung**.

### Nachrichtentypen:

Der **TRADACOMS** -Standard besteht aus insgesamt **26 Nachrichtentypen**.

Ein Nachrichtentyp wird immer durch einen 6-Zeichen-Code identifiziert, der eindeutig und einmalig ist und eine Abkürzung einer vollständigeren Beschreibung ist. Im Folgenden haben wir Ihnen die **12 gängigsten Nachrichtentypen** von TRADACOMS erklärt:

| ACKHDR | Bestätigung |
|---|---|
| CREHDR | Gutschrift |
| DEBADV | Belastungsanzeige |
| DLCHDR | Lieferbestätigung |
| DELHDR | Lieferbescheid |
| GENHDR | Allgemeine Mitteilung |
| INVFIL | Rechnung |
| ORDHDR | Bestellung |
| PAYORD | Zahlungsanweisung |
| PRIHDR | Preisangabe |
| SNPSPS | Lagerauszug |
| SRMHDR | Auszug und Überweisungsdetails |

Die 12 gängigsten TRADACOMS Nachrichtentypen, deren eindeutige 6-Zeichen-Codes und jeweilige Bedeutung.

## So läuft ein TRADACOMS-Prozess ab:

Im folgenden Schaubild erklären wir, wie der Austausch einer Bestellung zwischen Kunde und Lieferant mittels dem EDI-Nachrichtenstandard TRADACOMS abläuft.

Der Kunde sendet dem Lieferanten eine **dreiteilige TRADACOMS-Nachricht**. Diese besteht aus einer Kopfzeile, einer Hauptnachricht sowie einer Fußzeile. Der Lieferant empfängt die Nachricht, verarbeitet diese. Abhängig vom individuellen Prozess wird der Lieferant ggf. noch weitere Schritte unternehmen, z.B. eine Bestätigung des Auftrags generieren oder eine Rückantwort verfassen. Diese Rückantwort könnte z.B. eine Information über mögliche Probleme oder gewünschte Änderungen enthalten.

Der TRADACOMS-PROZESS bildlich erklärt – HÜNGSBERG

## Welche Unterschiede gibt es zwischen TRADACOMS und EDIFACT noch?

Neben den bereits dargestellten Unterschieden zwischen dem eingestellten, trotzdem noch verwendeten TRADACOMS EDI-STANDARD und EDIFACT, dessen Nachfolger, gibt es noch eine Vielzahl weitere Unterschiede.

**TRADACOMS vs. EDIFACT – Unterschiede und Gemeinsamkeiten**

| **Unterschiede** | **Gemeinsamkeiten** |
|---|---|
| **Weiterentwicklung**: TRADACOMS ist veraltet und wird, im Gegensatz zu EDIFACT, nicht mehr weiterentwickelt | **Segmente**: Beide EDI-Nachrichtenformate nutzen Segmente als Nachrichtenbestandteile |
| **Einheitliches Nachrichtenformat**: TRADACOMS verwendet kein einheitliches Nachrichtenformat | **Aktuelle Nutzung**: Beide EDI-Standards werden noch benutzt |
| **Transaktion vs. Datei**: In EDIFACT ist eine Nachricht eine Transaktion, während TRADACOMS „Dateinen“ verwendet. | **6-stellige Zeichen-Codes**: Beide Nachrichtenstandards verwenden eindeutige 6-stellige Zeichen-Codes |

## Fazit:

TRADACOMS spielt als **bewährter, aber veralteter EDI-Standard**, insbesondere im britischen Einzelhandel weiterhin eine bedeutende Rolle. Der EDI-Nachrichtenstandard zeichnet sich durch eine einfache, hierarchische Nachrichtenstruktur und eine große Menge an definierten Geschäftsnachrichten aus. Allerdings wird TRADACOMS nicht mehr weiterentwickelt oder aktiv betreut und wurde durch EDIFACT als moderneren EDI-Nachrichtenstandard ersetzt.

## Haben Sie weitere Fragen zu TRADACOMS oder zum Elektronischen Datenaustausch?

Möchten Sie EDI in Ihrem Unternehmen implementieren, haben Sie eine Frage zu einem EDI-Nachrichtenstandard wie TRADACOMS, EDIFACT, ODETTE oder eine andere Frage zum Thema? Wir helfen Ihnen gerne!

Denn HÜNGSBERG bietet neben [passenden EDI-Lösungen](/loesungen/edi) auch [professionelle Consulting-Services](/services/consulting) rund um die **rechtssichere Implementierung und den Betrieb von EDI-Systemen und der E-Rechnung**, auch zwischen mehreren Geschäftspartnern, an. Nehmen Sie jetzt unverbindlich Kontakt mit uns auf!

## Fragen und Antworten

### EDIFACT vs. TRADACOMS: Was ist der Unterschied?

TRADACOMS verwendet „Dateien“, d.h. einem oder mehreren Beispielen der Nachricht geht eine Header-Nachricht voraus sowie eine oder sogar mehrere Trailer-Nachrichten. Dadurch wird die Duplizierung gemeinsamer Header- und Trailerinformationen geschickt vermieden. Bei EDIDACT ist eine Nachricht eine Transaktion. Eine Duplizierung kann also bei EDIFACT-Nachrichten auftreten. TRADACOMS wurde bereits 1995 offiziell eingestellt und nicht mehr weiterentwickelt wird, während EDIFACT konstant weiterentwickelt und aktiv betreut wird. Zum Beispiel gibt es industriespezifische Subsets von EDIFACT, etwa ENACOM für die Retail-Branche. Darüber hinaus gibt es noch weitere Unterschiede zwischen den beiden EDI-Nachrichtenstandards.

### Wie ist eine TRADACOMS-Nachricht strukturiert?

JEDE TRADACOMS-Nachricht besteht aus einem Header (z.B. ORDHDR), der Hauptnachricht (z.B. ORDERS) und einem Footer (z.B. ORDTLR). Jede einzelne Nachricht wird durch MHD-Tags (Start of Message) und MTR-Tags (End of Message) getrennt, dazu können weitere, Nachrichten-individuelle Tags kommen.

### Wie kann ich den TRADACOMS-EDI-Nachrichtenstandard verwenden?

HÜNGSBERG bietet seinen Kunden und Interessenten unterschiedliche EDI-B2B Lösungen an, welche individuell auf Ihr Unternehmen, Ihre Ziele sowie Ihre Brancheneigenen Herausforderungen zugeschnitten sind. Sprechen Sie uns gerne an – wir freuen uns auf SIE!
