# Piezo-Konzept
Die folgende Seite dokumentiert unser Konzept für die Piezo-Schaltung.

---

## Recherche
<!--------------------Recherche Luka--------------------------------->
### Recherche Luka
**Einleitung**  
- Der Name "Piezo" kommt aus dem Griechischen und steht für Druck oder Spannung. Passend dazu benutzen wir den Begriff heute im Zusammenhang mit Piezoelektrizität. Piezoelektrizität bedeutet, dass elektrische Ladung durch mechanische Belastung entsteht. Diese Belastung wird durch bestimmte piezoelektrische Materialien aufgenommen und aufgrund verschiedener physikalischer Phänomene in elektrische Spannung umgewandelt. 
- Genauer (obwohl ich das nicht ganz verstanden habe): Zufällig orientierte Dipole richten sich durch thermische Einflüsse und Spannung aus. Werden die Elemente nun gestreckt, wird dieser Prozess beschleunigt. Dadurch entsteht beim mechanischen Belasten eine elektrische Spannung auf der Oberfläche der Piezo‑Elemente.  
- In unserem Fall nutzen wir bestimmte Piezo-Elemente aus Kunststoff, die auch PVDF-Folie (Polyvinylidenfluorid) genannt werden. Die Vorteile dieser sind hauptsächlich, dass sie im Gegensatz zu anderen Piezo-Elementen zäher sind und hohe Biegebelastungen aushalten können. Für unseren Anwendungsfall, bei dem die Piezo-Elemente im Schuh liegen, sind die PVDF-Folien daher bestens geeignet.

**Energie-Erzeugung durch Laufen**  
- Werden die Piezo-Elemente in einen Laufschuh eingebaut, kann Energie aus der mechanischen Belastung dieser Elemente beim Laufen gezogen werden. Hierbei ist es wichtig zu verstehen, wie der Fuß beim Laufen aufkommt, bzw. wo der Energiegewinn am höchsten wäre.
- In Grafik [1](https://www.mdpi.com/sensors/sensors-23-05841/article_deploy/html/images/sensors-23-05841-g002-550.jpg) der [wichtigsten Quelle](https://www.mdpi.com/1424-8220/23/13/5841) dieser Recherche kann man erkennen, dass unter dem großen Fußzeh (Hallux), den oberen Enden der Mittelfuß-Knochen (Metatarsus-Köpfchen) und der Ferse (Tarsus) die größte vertikale Belastung eines Schuhs beim Stillstand liegt.
<p align="center">
  <img src="https://github.com/user-attachments/assets/ed426ac7-234f-4734-b135-60aecb9908ee" 
       alt="grafik" 
       width="550" 
       height="262">
</p>  

- Unter Bewegung zeigt uns Grafik [2](https://www.mdpi.com/sensors/sensors-23-05841/article_deploy/html/images/sensors-23-05841-g005-550.jpg), dass die vertikale Belastung abhängig von der Laufgeschwindigkeit ist: An der Ferse und kurz vor dem "Toe-out" ist die Energie am höchsten (11-5 Pace ungefähr), bei höheren Lauftempos wandert der Peak eher in den Mittelfuß (ab 5 Pace).
<p align="center">
  <img src="https://github.com/user-attachments/assets/f2a43b3c-6097-4629-a0e7-96672cdb70a2"
       alt="grafik"
       width="550"
       height="336">
</p>


**Energiefluss**  
1. Der Energiefluss beim Erzeugen von Strom mithilfe von Piezo-Elementen beginnt damit, dass das Aufsetzen und Bewegen der Beine elastische Energie auf den Schuh übertragt
2. Diese Energie wird im zweiten Schritt in die Piezo-Elemente übertragen, die gedehnt oder komprimiert werden.
3. Dadurch entsteht in Schritt drei ein elektrisches Potential auf der Oberfläche der Elemente. 
4. Zum Schluss kann diese Energie genutzt oder gespeichert werden. Dabei ist es wichtig, die entstandene Wechselspannung in eine Gleichspannung umzuwandeln, um einen Kondensator oder eine Batterie aufladen zu können. Die resultierende Energie kann maximiert werden, indem der Schaltkreis und das Spannungslevel optimiert werden.

**Platzierung und Aufbau der Piezo-Elemente**  
In der oben genannten Quelle wurde ebenfalls beschrieben, welche Möglichkeiten bereits getestet wurden einen Laufschuh mit Piezo-Elemente zu versehen. Das beinhaltet:
- Flat Plate: 
    - Piezo-Elemente werden übereinander gelegt und unter der Innensohle eingebaut.
    - In Reihe geschaltet ist die Ausgangsspannung höher, parallel die Stromstärke.
    - Ergebnisse waren in einem Beispiel: ±60 Volts höchste Spannung and 1.1 mW durchschnittliche Energie bei 1Hz Lauffrequenz.
- Curved Structures:
    - Ist meistens effizienter als "Flat Plate", da die Piezo-Elemente mehr belastet werden.
    - Die Piezo-Folien werden dafür auf einem vorgebogenen Plastikstück befestigt, das in den Schuh eingebettet wird.
    - Diese Struktur ist auch entgegengesetzt übereinander möglich.
    - Eine weitere Möglichkeit sind wellenartige Strukturen, die um die Piezo-Folien gelegt werden und bei Belastung zusammengedrückt werden.
- Cantilever und Flextensional Strukturen wurden auch besprochen, erzeugen auch relativ viel Energie, aber sind für dieses Projekt zu kompliziert oder aufwendig.

**--> Ergebnis: Was sollten wir also testen, um den größtmöglichen Ertrag aus unseren Piezo-Elementen zu ziehen?**  
Sobald die PVDF-Folien angekommen sind, sollten wir folgendes testen:
- Anordnung der Piezo-Elemente: übereinander, nebeneinander
- Platzierung (x-Achse): Ballen, Mittelfuß, Ferse, Zwischenräume
- Platzierung (y-Achse): Zwischen Innensohle und Sohle, innerhalb der Sohle
- Struktur: gerade, Plastikbogen, doppelter Plastikbogen, Wellen-Struktur
Dabei müssen wir einen Kompromiss zwischen Energieerzeugung, Machbarkeit und Passfähigkeit (v.a. was die Größe der Struktur betrifft) finden.

**--> Ergebnis: Aufbau der Piezo-Schaltung**  
<img width="1372" height="auto" alt="grafik" src="https://github.com/user-attachments/assets/3c33a88a-6a68-4cc3-904e-5fff259c23b5" />

<!--------------------Recherche Yasin--------------------------------->
### Recherche Yasin

---

<!--------------------Ergebnisse der Recherchen--------------------------------->
## Zusammenfassung des geplanten Vorgehens 
TODO

## Schaltplan
Vorläufiger Schaltplan, soweit größtenteils von Uli abgesegnet:  
[schaltplan_piezo.zip](https://github.com/user-attachments/files/27975435/schaltplan_piezo.zip)


## Wahl der Bauteile
### Piezo-Elemente
- 7x LDT1-028K PIEZO SENSOR (Datenblatt: [ENG_DS_LDT_with_Riveted_Leads_A1.pdf](https://github.com/user-attachments/files/27433660/ENG_DS_LDT_with_Riveted_Leads_A1.pdf))
- 1x SparkFun Energy Harvester Breakout - LTC3588 (Datenblatt: [35881fc.pdf](https://cdn.sparkfun.com/datasheets/BreakoutBoards/35881fc.pdf))

## Aufbau Piezo-Elemente im Schuh
Wir haben die Piezo-Elemente wellenartig in die Sohle eingebaut und parallel verschaltet. Die Sohle haben wir mit Klebeband fixiert, da Heißkleber und doppelseitige Klebestreifen nicht genug kleben.

<img width="300" alt="Sohle 1" src="https://github.com/user-attachments/assets/50d94e59-a8fd-4dd9-9216-11f67fab9560" />
<img width="300" alt="Sohle 2" src="https://github.com/user-attachments/assets/0424f5b7-c3ee-474e-8ac2-a8f236afa0d9" />

---

<!--------------------Literatur--------------------------------->
### Literaturverzeichnis
Die meisten Quellen zur Piezo-Recherche (evtl. nur etwas nachgeschlagen) können in unserer Zotero Bibliothek unter [Embedded_piezofly/piezo_recherche](https://www.zotero.org/groups/6541528/embedded_piezofly/collections/6R3HDRBG/collection) gefunden werden.