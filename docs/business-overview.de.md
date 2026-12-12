# Warehouse-as-Code – eine Einführung für den Fachbereich

*[Read this in English](business-overview.md)*

Diese Seite erklärt, worum es in der "Warehouse-as-Code"-Repo-Familie geht –
**ohne Code, YAML oder Technik-Jargon**. Sie richtet sich an alle, die
verstehen wollen, was hier beschrieben wird und warum, aber nicht selbst
Dateien darin bearbeiten. Für die technische Sicht (Entwickler:innen,
Architekt:innen) bleibt die jeweilige `README.md` der einzelnen Repos die
maßgebliche Quelle – diese Seite ist eine Landkarte, kein Ersatz dafür.

## Worum geht es hier eigentlich?

Man kann sich das Ganze wie einen **Bauplan** vorstellen, nicht wie ein
**Bautagebuch**.

- Ein Bauplan legt fest: Wo stehen die Wände, wo sind die Türen, welche
  Räume gibt es, welche Regeln gelten für den Umbau. Er ändert sich selten
  und wird sorgfältig geprüft.
- Ein Bautagebuch dagegen hält fest, was heute tatsächlich passiert: Wer
  ist gerade auf der Baustelle, welcher Raum ist gerade belegt, was wurde
  heute geliefert. Das ändert sich ständig.

Die Repos in dieser Familie sind ausschließlich **Bauplan** – sie
beschreiben, wie ein Lager aufgebaut sein soll und nach welchen Regeln es
arbeiten soll. Das tatsächliche Tagesgeschäft (aktueller Bestand, laufende
Aufträge, welcher Mitarbeiter gerade was tut) läuft im echten
Lagerverwaltungssystem (WMS) und wird hier bewusst **nicht** abgebildet.

Der Vorteil: Weil der Bauplan wie normaler Text in einem
Versionsverwaltungssystem liegt, ist jede Änderung nachvollziehbar,
review-fähig und maschinell auf Widersprüche prüfbar – genau wie bei einem
Bauplan, den mehrere Architekt:innen gemeinsam abstimmen müssen.

## Die vier Bausteine

Die Gesamt-"Landkarte" ist in vier Bereiche aufgeteilt. Jeder beantwortet
eine eigene Frage:

| Baustein | Beantwortet die Frage | In einfachen Worten |
|---|---|---|
| **Topology-as-Code** | Wie ist unser Lager aufgebaut? | Regale, Gänge, Automatikzellen (z. B. ein AutoStore-Raster), Türen – und welche Warenbewegungen zwischen welchen Bereichen grundsätzlich erlaubt sind. Außerdem die Regalstatik (was ein Feld und ein Fachboden tragen dürfen), die Reihenfolge der Wege durch die Gänge und die Prüfcodes auf den Platzetiketten. |
| **MasterData-as-Code** | Wie sieht ein Artikel aus? | Welche Angaben ein Artikel tragen muss: wie er verpackt ist (Stück → Karton → Palette), seine Barcodes, ob Charge, Mindesthaltbarkeitsdatum oder Seriennummer erfasst werden müssen, wie er gelagert werden muss (normal, gekühlt, tiefgekühlt), wem der Bestand gehört, wer ihn liefert, ob er saisonal oder auslaufend ist. Die enthaltenen Artikel sind Beispiele; der echte Artikelstamm liegt im laufenden System. |
| **OrderOrchestration-as-Code** | Wie wird ein Auftrag abgearbeitet? | Nach welchen Regeln ein eingehender Auftrag in Teilaufträge zerlegt wird, was passieren muss, damit er als erledigt gilt – und was bei fehlender Ware geschieht (nachliefern, Vorhandenes liefern, warten oder die Position stornieren). |
| **Allocation-as-Code** | Wo schauen wir zuerst nach, wenn wir Ware brauchen – und wohin kommt neue Ware? | In welcher Reihenfolge Lagerbereiche nach passendem Bestand durchsucht werden und nach welchem Prinzip ausgewählt wird (z. B. älteste Haltbarkeit zuerst). Außerdem die Einlagerregeln für ankommende Ware, Bereiche, die einem Bestandseigentümer vorbehalten sind, und die Form von festen Kommissionierplätzen und Sollmengen je Artikel und Bereich (mit Beispielen; die echten Zuordnungen liegen im laufenden System). |

Diese vier Bausteine bauen aufeinander auf. Ein Auftrag (Orchestrierung)
braucht einen Artikel (beschrieben durch die Artikelstruktur), der irgendwo im Lager gesucht wird
(Allocation), und die Ware bewegt sich anschließend entlang der erlaubten
Wege durch das physische Lager (Topologie):

```mermaid
flowchart LR
    OO["OrderOrchestration-as-Code<br/>Wie wird ein Auftrag zerlegt?"]
    MD["MasterData-as-Code<br/>Was lagern wir?"]
    AL["Allocation-as-Code<br/>Wo suchen wir zuerst?"]
    TO["Topology-as-Code<br/>Wie ist das Lager aufgebaut?"]

    OO -- "braucht Artikel aus" --> MD
    OO -- "Teilauftrag sucht Ware über" --> AL
    AL -- "durchsucht Bereiche aus" --> TO
    OO -- "Zielpunkt liegt in" --> TO
```

## Ein Beispieltag im Lager

Am besten wird das Zusammenspiel an einem konkreten (vereinfachten)
Beispiel deutlich, wie es auch in den Repos als Anschauungsbeispiel
hinterlegt ist:

1. Ein Kunde bestellt zwei Artikel in einer Bestellung.
2. Einer der Artikel liegt im automatisierten Bereich (AutoStore), der
   andere im manuell bedienten Bereich. Weil beide Bereiche unterschiedlich
   funktionieren, wird der Auftrag in zwei Teilaufträge aufgeteilt.
3. Für jeden Teilauftrag wird – nach den hinterlegten Such-Regeln –
   passender Bestand gefunden.
4. Die Ware bewegt sich entlang der erlaubten Wege zu ihrem jeweiligen
   Zielpunkt.
5. Sobald beide Teilaufträge fertig sind, greift eine Regel, die sie zu
   einem gemeinsamen Versandauftrag zusammenführt.

```mermaid
flowchart TD
    A["Kunde bestellt 2 Artikel"] --> B["Auftrag wird in 2 Teilaufträge\naufgeteilt (Automatik / manuell)"]
    B --> C1["Teilauftrag 1: Automatikbereich"]
    B --> C2["Teilauftrag 2: manueller Bereich"]
    C1 --> D1["Passende Ware wird gesucht\n(Such-Reihenfolge & Auswahlregel)"]
    C2 --> D2["Passende Ware wird gesucht\n(Such-Reihenfolge & Auswahlregel)"]
    D1 --> E1["Ware bewegt sich zum Zielpunkt\n(erlaubte Wege im Lager)"]
    D2 --> E2["Ware bewegt sich zum Zielpunkt\n(erlaubte Wege im Lager)"]
    E1 --> F["Beide Teilaufträge fertig"]
    E2 --> F
    F --> G["Zusammenführung zu einem\ngemeinsamen Versandauftrag"]
```

Jeder Pfeil in diesem Bild entspricht einer Regel, die irgendwo in einem
der vier Bausteine hinterlegt ist – aber niemand muss dafür die Regel
selbst lesen, um den Gesamtablauf zu verstehen.

## Was ein Planer heute beschreiben kann

Die Bausteine oben sind bewusst kurz gehalten. Genauer kann ein
Logistikplaner heute schon Folgendes beschreiben – jeweils als Regel, die
automatisch geprüft wird, bevor sie im laufenden System ankommt:

**Das Lager (Topology)**
- Lagerbereiche mit Regalen, Gängen, Ebenen und einzelnen Plätzen, aus
  einem Raster erzeugt statt einzeln eingetippt.
- Regalstatik: wie viel ein Feld (der Raum zwischen zwei Rahmen) und ein
  Fachboden insgesamt tragen dürfen. Das laufende System wiegt die Ware
  und vergleicht das gewogene Gewicht mit diesen Grenzen – ein
  berechnetes Gewicht wird bewusst nicht verwendet.
- Die Grundlage für die Wege: die Reihenfolge der Gänge und der Plätze im
  Gang und von welchen Enden ein Gang befahren werden kann. In welche
  Richtung tatsächlich gelaufen wird, entscheidet das laufende System.
- Den Prüfcode auf jedem Platzetikett, je Platz gepflegt (meist per Script
  eingespielt, z. B. aus dem Etikettendruck).
- Lagerbedingungen je Bereich (normal, gekühlt, tiefgekühlt), damit
  Kühlware nur in Kühlbereiche geplant wird.

**Die Artikel (MasterData)** – je Artikelkategorie, gezeigt an Beispielartikeln
- Verpackungsstufen mit Barcodes und dem Ladungsträger je Stufe.
- Ob Charge, Mindesthaltbarkeitsdatum oder Seriennummer erfasst werden
  müssen, und die Mindestrestlaufzeit beim Wareneingang.
- Den Bestandseigentümer, für Lager mit Ware mehrerer Kunden (z. B. bei
  einem Logistikdienstleister).

**Die Aufträge (OrderOrchestration)**
- Wie Aufträge zerlegt (z. B. nach Lagertechnik) und wieder
  zusammengeführt werden.
- Was bei Fehlmengen passiert, je Auftragsart, und welche Alternativen ein
  einzelner Auftrag wählen darf.

**Bestandssuche und Einlagerung (Allocation)**
- Wo zuerst gesucht wird und nach welchem Prinzip.
- Wohin ankommende Ware soll: z. B. nächster freier Platz, neben vorhandenen
  Bestand desselben Artikels, nahe am Auslagerpunkt.
- Bereiche, die einem Bestandseigentümer vorbehalten sind, feste
  Kommissionierplätze mit Nachschubgrenzen und Sollmengen je Artikel und
  Bereich (meist das Ergebnis einer Slotting-Analyse, per Script
  eingespielt).

## Einen Standort zusammensetzen

Jeder Baustein wird für sich gepflegt. Ein kurzes **Standort-Manifest** je
Standort (in diesem Repo) sagt, welche Teile zusammengehören: welcher
Lageraufbau, welche Artikelstruktur, welche Auftragsarten – und welches
Gebäude jede Auftragsart bedient.

Jede Änderung wird dann automatisch über alle vier Bausteine geprüft, zum
Beispiel: Gibt es jedes Ziel, das eine Auftragsart nennt, in ihrem
Gebäude? Gibt es jeden Beispielartikel, den eine Regel nennt, in den Artikeldefinitionen?
Diese Prüfung läuft zusätzlich einmal täglich, weil eine Änderung in einem
Baustein einen anderen brechen kann, ohne dass dort jemand etwas ändert.

## Warum ist das auf vier getrennte "Baupläne" verteilt?

Weil die vier Fragen unterschiedlich oft beantwortet werden müssen und von
unterschiedlichen Personen:

- **Die physische Struktur** (wo stehen die Regale) ändert sich selten –
  nur bei einem Umbau – und wird entsprechend streng geprüft.
- **Die Prozessregeln** (z. B. wie ein Auftrag gesplittet wird, oder in
  welcher Reihenfolge Bestand gesucht wird) ändern sich häufig, weil
  Logistikplanung darauf reagiert – dafür ist die Prüfung bewusst
  lockerer.
- **Die Artikelstruktur** (welche Angaben ein Artikel trägt, und die
  Regeln je Artikelkategorie) ändert sich selten. Die Artikel selbst
  ändern sich pro neuem Produkt – deshalb liegen sie im laufenden System,
  nicht hier.

Diese Trennung ist bewusst so gewählt, dass niemand versehentlich eine
seltene, folgenreiche Änderung (z. B. an der Lagerstruktur) mit einer
alltäglichen Änderung (z. B. einer neuen Such-Regel) vermischt.

## Wichtig: Was hier **nicht** beschrieben wird

Genau wie ein Bauplan nicht zeigt, wer heute durch welche Tür geht, zeigen
diese Repos **nicht**:

- den echten Artikelstamm (hier stehen nur die Artikelstruktur und
  einige Beispielartikel),
- den tatsächlichen aktuellen Lagerbestand,
- laufende, echte Aufträge und ihren Live-Status,
- welche konkrete Aufgabe gerade welchem Mitarbeiter oder Fahrzeug
  zugewiesen ist,
- Personaleinsatzplanung,
- Hofmanagement (Lkw, Rampen, Zeitfenster),
- die Optimierung, welcher Artikel an welchem Platz am effizientesten
  liegt (Slotting) – nur ihr Ergebnis (Sollmengen je Artikel und
  Bereich) kann hinterlegt werden.

All das lebt im echten, laufenden Lagerverwaltungssystem – nicht in diesen
Repos. Das ist eine bewusste Entscheidung, keine Lücke.

## Woran wird noch gearbeitet?

- Es gibt nur die **Such-Strategie** für Bestand (Allocation-as-Code) – der
  tatsächliche Bestands- und Reservierungs-Zustand selbst ist bewusst
  nirgends in dieser Repo-Familie abgebildet.
- Die **Wellen-/Batch-Planung** (wie mehrere Aufträge gebündelt
  abgearbeitet werden) ist noch gar nicht angefasst.
- Der automatische Abgleich prüft auch tiefere Konsistenzregeln – z. B.
  "ein Artikel, der gekühlt gelagert werden muss, darf nicht in einen
  normal temperierten Bereich eingelagert werden". Bisher prüft er sie
  nur gegen die Beispielartikel; für einen echten Standort braucht es
  einen Export des echten Artikelstamms aus dem laufenden System.
- Aufgeschrieben und bewusst zurückgestellt, bis es einen konkreten
  Bedarf gibt: Betriebsart je Richtung (nur Einlagern / nur Auslagern, im
  Betrieb umschaltbar), das Inventurverfahren, ABC-Klassifizierung,
  Stücklisten und Kits sowie Regeln je Lieferant oder Kunde.

## Wo finde ich mehr?

- Die technische Übersicht und der aktuelle Stand aller Bereiche:
  [`README.md`](../README.md) dieses Repos.
- Für Details zu einem einzelnen Baustein: die jeweilige `README.md` in
  [`Topology-as-Code`](https://github.com/rhinos07/Topology-as-Code),
  [`MasterData-as-Code`](https://github.com/rhinos07/MasterData-as-Code),
  [`OrderOrchestration-as-Code`](https://github.com/rhinos07/OrderOrchestration-as-Code)
  und [`Allocation-as-Code`](https://github.com/rhinos07/Allocation-as-Code).
- Um tatsächlich ein WMS-Runtime gegen diese Repos zu entwickeln:
  [`wms-implementation-guide.md`](wms-implementation-guide.md) (Englisch)
  – das technische Gegenstück zu dieser Seite.
