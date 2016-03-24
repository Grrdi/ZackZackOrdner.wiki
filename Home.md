<html>
<head>
<title>ZackZackOrdner Hilfe</title>
<meta http-equiv="Content-Type" content="text/html; charset=iso-8859-1">
</head>
<body bgcolor="#FFFFFF" text="#000000">
<IMG SRC="ZackZackFensterBeispiel.jpg"  ALT="Fenster Beispiel" ALIGN=RIGHT>
<h1>ZackZackOrdner Hilfe</h1>
<h2>Einleitung</h2>
Das Objekt der Begierde ist hier der Ordner Alias Verzeichnis, nicht wie sonst ueblich die Datei.<br>
(Keinesfalls soll hier der Explorer nachprogrammiert oder gar ersetzt werden, sonder nur -- die nach Autorenmeinung vorhandene schlechte Ordnerhandhabung --  im Zusammenarbeits-Modell verbessert werden.)<br>
<br>
Schnelles auffinden von Ordnern fuer<br>
 - Speichern und Oeffnen Dialoge (Button2),<br>
 - das Oeffnen bzw. das Aendern des Pfades von Explorer- Fenstern (Button4),<br>
 - Kopier-Aktionen (Button5),<br>
ist die Aufgabe dieses Skriptes.<br>
<br>
Waehrend zentral unter den Buttons der Ordner-Suchbegriff eingegeben wird,
werden drunter schon die dazugehoerigen Pfade angezeigt (sofern sie geladen wurden bspw. mit: Menue | Start-Pfad | einlesen).<br>
Ganz oben wird nur der Pfad der Liste unten angezeigt, dessen Nummer im Feld Pfad Nr. steht.
Dieser Pfad wird bei den meisten Aktionen der Buttons verwendet: ( - von links nach rechts bzw. * im Explorer) <br>
<br>
 - (Button1)  aktualisiert den Pfad selbst --> <b>Klick-Empfehlung</b> oder <b>F5</b> bei jedem interessierenden Zwischenergebnis<br>
 - (Button2)  schnelle Ordnerauswahl in Datei-Auswahl-Fenstern des Betriebsystems <br>
 - (Button3)  Liste --> Clipboard <br>
 - (Button4)  Auswahl in einem (neuen) Explorer-Fenster oeffnen <br>
 - (Button5)  Kopieren/Verschieben von Datein, die in einem Explorer-Fenster vorher manuell markiert wurden
 und mit der Tastenkombination Control + C ins Clipboard gebracht wurden. (Kopie-Ziel ist die Auswahl also die Zeile ganz oben)<br>
 - (Button6)  Benutzerdefiniertes wenn benutzerspezifisches Skript Button6.ahk vorhanden.<br>
 <br>
 * (Button<i>Ordner</i>)  bei bestehendem aktivem Explorer-Fenster wird durch Klick auf <i>Ordner</i> das ZackZackOrdner-Fenster genau daueber geoeffnet. Das Ergebnis wird nach erfolgter Auswahl mittels (Button4) in das Explorer-Fenster genau darunter zuruckgeschrieben und das urspruengliche Explorer-Fenster wieder aktiviert. <br>
<br>
(Button <i>Ordner</i> ist der einzelne Button, der nur ueber aktivierten Explorer-Fenstern erscheint, er ist mit <i>Ordner</i> beschriftet)
<br>
Eine weitere wichtige Funktion "AutoPop" (wird beendet mit Button2) soll noch kurz gezeigt werden.<br>
Voraussetzung: Haken bei AutoPop° ist gesetzt. (° Nur in der Fortgeschrittenen-Ansicht sichtbar)<br>
Minimiere das ZackZackOrdner Fenster mit F4 und oeffne ein anders Programm, welches Speichern unter oder Datei oeffnen zulaesst. Mach dies und das ZackZackOrdner Fenster sollte aufspringen. dort kann nun wieder ein Ordner vorgewaehlt werden, der jedoch mit dem Button2 -> I direkt vor dem Dateiname eingefuegt wird.<br>
Falls dies beim gewaehlten Programm nicht (vollstaendig) funktioniert (z.B. IrfanView hat die FileSelect-Funktionalitaet auf Bilder optimiert und dadurch den Standart verlassen) kann auch <font size="-1">(nach dem erfolglos mit den Haken° unterm Button2 getestet wurde)</font> der -> Clip Button3 (oder noch gezielter Rechtsklick auf Nummer links vom gewuenschten Pfad: MausKontext-Meue | Set Clipboard)  verwendet werden um das Ergbnis in den Zwischenspeicher zu bringen, aus dem es dann manuell an die richtige Stelle kopiert werden kann.<br>
<br>
Da man ja am Ende doch heaufig eine Datei braucht wurde<br>
Menue | Edit8 | DateiSuche <br>
eingerichtet (Benoetigt: DateiSuche-Skript), diese Suche beginnt im Pfad, der im obersten Feld steht.<br>
Ueber das Zusatz-Feld kann gleich der Datei-Such-Begriff mitgegeben werden.<br>
Wenn der Datei-Such-Begriff mit Punkt endet, wird die Suche auch gleich im DateiSuche-Skript (natuerlich ohne den . am Ende) ohne die sonst noetige Enter-Taste durchgefuehrt.<br>
<br>
Diese Hilfe ist uebers Menue oder mit Taste F1 zu erreichen. Sie erstellt und oeffnet sich automatisch, wenn (noch) keine Datei Namens G:\80_Programme\GeKo2All\ZackZackOrdner\SchnellOrdner.ahk.htm vorhanden ist, also normalerweise beim Erststart.<br>
<h2>Installation</h2>
Kopiere den kompletten ZackZackOrdner an eine beliebige Stelle und starte SucheOrdner.exe.<br>
Im Fallle eines 32Bit Betriebssystems,
sind saemtliche Exe-Dateien (mit dem gruenen H rechts<IMG SRC="AutoHotkeyIcon.jpg"  ALT="Fenster Beispiel" ALIGN=RIGHT> ),
durch jeweils die gleiche AutoHotKey.exe fuer 32-Bit Systeme,
von AhkOrg.net Version 1.Hoechste, zu ersetzen
und so umzubenennen, dass alle Dateinamen wieder wie vorher sind.<br>
<br>
<IMG SRC="GeKoLi.jpg" WIDTH=37  HEIGHT=37 ALT="Haupt-Icon von SchnellOrdner.ahk" ALIGN=RIGHT>
Nach erfolgter Installation und gestartetem Program findet man zu dem Fenster siehe Bild ganz oben rechts auch noch pro Programm ein Icon im Tray-Menue.
Das Tray-Menue ist standartmaessig unten rechts links vom Datum. Meisst ist das Icon erst sichtbar wenn man das kleine weise dreieck,
welches auch als Pfeil nach oben gedeutet werden kann, mit der linken Maustaste klickt. Folgende Icons sollten sichtbar<br>
<IMG SRC="GeKoRe.jpg" WIDTH=37 HEIGHT=37 ALT="Icon von  TastWatch.ahk" ALIGN=RIGHT>
 - Haupt-Icon von SchnellOrdner.ahk (vorwiegend gelb) fuer das HauptProgramm<br>

 - Icon von TastWatch.ahk (vorwiegend blau)  fuer den Ordner Button und die Caps Caps ... Tab Tastatur-Bedinung<br>

bzw. zeitweise sichtbar<br>
 - Icon von Dir2Paths.ahk (vorwiegend weis) fuer die Cache-Befuellung mit den Start-Pfaden<IMG SRC="GeKoOb.jpg" WIDTH=37 HEIGHT=37 ALT="Icon von  Dir2Paths.ahk" ALIGN=RIGHT><br>

 - oder Optional  (vorwiegend gruen) fuer die PlugIns<br>

sein.<br>
Wer meint andere Icons haben zu moechten, der kann diese im Quelltext unter<br>
<code>Menu,Tray,icon,<i>NeuerDateiname.ico</i></code><br>
auswaehlen.<br>

<IMG SRC="AutoHotkeyIcon.jpg" ALT="Icon von  Button6.ahk" ALIGN=RIGHT><br>
Wenn man die Icons im Tray-Menue rechts-klickt sind <b>folgende Aktionen</b> moeglich:<br>
 - Open		-> zeigt an welche Quellzeilen gerade durchlaufen worden sind / die Variablenbelegung / die Hotkeys und mehr fuer die Fehlersuche.<br>
 - Help		-> zu AutoHotKey (<b>sehr empfehlenswert</b>, funktioniert nur mit installiertem AutoHotKey oder mit einer Kopie von AutoHotkey.chm im Skript-Verzeichnis) <br>
 - Windows Spy 	-> Fenster und Control-Infos  (funktioniert nur mit installiertem AutoHotKey oder mit einer Kopie von AU3_Spy.exe im Skript-Verzeichnis)<br>
 - Reload This Script 	-> <b>Neustart</b> <br>
 - Edit This Script 	-> nur fuer Programmiererfahrene (fuer Anfaenger ist AutoHotKey durch aus geeignet aber mit kleineren Projekten und besser Quellzeilen-Doku)<br>
 - Suspend Hotkeys<br>
 - Pause Script<br>
 - Exit 	-> zum <b>Beenden</b> von Skripten<br>

<h2>Wichtige hinweise</h2>
Die TastenKombination [Win] + [z] zeigt das ZackZackOrdner-Fenster an, dieser Hotkey ist immer Wirksam, egal welches Programm aktiv ist. Fast alle anderen Hotkeys, wie z. B. F4 der das Fenster wieder minimiert, wirken nur beim aktivierten Fenster<br>
<br>
Das Skript kann schon verwendet werden, solange noch der Cache befuellt wird. Nach Menue | Start-Pfad | aktualisieren sollte kurz gewartet werden, bis alle in einem eigenen Pozess laufenden Skripte Dir2Paths gestartet werden.<br>
<br>
Favoriten sind technisch gesehen zusaetzliche Kopien, die wegen des Sterns ganz links beim Sortieren nach vorne kommen. D.h. Favoriten sind doppelt vorhanden: die beim Einlesen erzeugte sternlose Variante, sowie die Bewertete Variante <br>
Es koennen auch mehrere Favoritensterne pro Eintrag fuer SuperFavoriten eingegeben werden.<br>
<br>
Bei sehr kurzen Suchstrings kann das Ergebnis unvollstaendig sein, Abhilfe Zahl im Feld° Abbruch nach [...] Iterationen erhoehen (bewirkt laengere Rechenzeiten).<br>
<br>
Befehlsdateien nicht vertrauenswuerdiger Herkunft bieten ein Gefaerdungspotential, vergleichbar einer *.BAT Datei, jedoch nur wenn sie eingelesen werden.<br>
D.h. nur vertrauenswuerdige Befehldateiten einspielen.<br>
<br>
Haken° zeige Dateien: In der ZackZackOrdner-eigenen Explorer-Ansicht im <b>Explorer-Feld</b> - deckungsgleich mit der Pfad-Liste (Edit5) - funktionieren <b>nur Maus-Aktionen</b>, die Tasten wirken auf ZackZackOrdner als waere die Explorer-lose-Ansicht also die Normal-Ansicht vorhanden. Das umschalten der Ansichten geschieht mit F7 oder ueber den Haken zeige Dateien.
Markiert wird im Explorer-Feld mit der linken Maustaste und ins Clipboard gebracht, geloescht oder sonstiges, mit Rechts-Klick auf eine der markierten Dateien / Ordner.
<font size="-2">Die Ignorierung der Tasten kann sich in zukuentigen Versionen aendern.</font><h2>AutoPop</h2>
<p>Das automatische oeffenen des ZackZackOrdner-Fensters bei Speicher...-Dialog-Fenstern
  des Betriebssystems </p>
<ol>
  <li>Speichern unter / Save as <img src="SaveAsDialog.jpg"  alt="Fenster Beispiel" align=RIGHT></li>
  <li>Kopie Speichern / Save a copy</li>
  <li>&Ouml;ffnen / open</li>
  <li>...</li>
</ol>
<p>wird hier <i><b>AutoPop</b></i> genannt. Bei solchen Fenstern draengt sich
  (bei gesetztem AutoPop-Haken°) ZackZackOrdner nach vorne um bei der Ordner-Wahl
  zu helfen. Diese Speicher...-Dialog-Fenster haben fast alle die Fenster-Klasse
  #32770. (Die Fensterklasse und viel mehr laesst sich mit AU3_Spy.exe ermitteln, siehe Absatz Installation)<br>
  Leider wird diese Fenster-Klasse nicht ausschlie&szlig;lich fuer Dialoge zum
  Speichern bzw. oeffnen verwendet.<br>
  Deshalb muss ZackZackOrdner erst lernen, <b>wann es nicht autopoppen soll</b>.<br>
  Zu kleine Fenster und Fenster Fenster ohne editierbares Feld koennen meist automatisch
  erkannt werden. <br>
  Dennoch bleiben Fenster uebrig die faelschlschlich als AutoPop-sinnvoll erkannt
  werden.<br>
  Deshalb koennen AutoPop-Ausnahme-Listen vom Benutzer individuell ergaenzt werden:</p>
<p>Menue | <samp>AutoPop</samp> | <samp>Ausnahmen bearbeiten</samp></p>
<p>Was hier einzutragen ist kann mit</p>
<p>Menue | <samp>AutoPop</samp> | <samp>AutoPop.log anzeigen</samp></p>
<p>ermittelt werden. Normalerweise ist der letzte Eintrag zwischen <samp>AutoPop:</samp>
  und <samp>%CRLF%</samp> zu uebernehmen, hier durch<br>
  <samp>???{Tabulator}???<br>
  </samp>dargestellt:</p>
<p><samp>AutoPop:???????????????????</samp><i>{Tabulator}</i><samp>????????????????????????
...</samp></p>
<p>Die ? vor dem Tabulator entsprechen dem Fenster-Titel und die ? danach dem
  Fenster-Text.<br>
  Allerdings sollte man beim uebernehmen mitdenken, schnell hat man sich AutoPop
  auch an eigentlich erwuenschten Stellen abgeschaltet. Wenn der Fenstertitel
  bspw. aus dem Dateiname besteht, der gerade bearbeitet wird, bringt eine Uebernahme
  hoechtens Schaden.</p>
<p>Hinweise:</p>
<ol>
  <li>In der Ausnahmeliste wird Gro&szlig;-/Klein-Schreibung unterschieden (sonst
    ist es bei ZackZackOrdner fast ueberall egal).</li>
  <li>Bei <samp>Fenster-Titel</samp> und <samp>Fenster-Text</samp> wird rechts
    weglassen wie eine Wildcard behandelt. D.h. mit dem Neueintrag<br>
    <kbd>A</kbd><i>{Tabulator}</i><kbd>A</kbd><br>
    wuerde man bei allen Fenstern deren Titel und Text mit <samp>A</samp> beginnen
    das Aufpoppen verhindern.<br>
    <kbd>A</kbd><br>
    dito ohne den Text zu beruecksichtigen.</li>
</ol>
In folgenden Dateien kann Einfuss auf AutoPop erfolgen<br>
G:\80_Programme\GeKo2All\ZackZackOrdner\SchnellOrdner.ahk.ausn<br>
fuer alle<br>
G:\80_Programme\GeKo2All\ZackZackOrdner\SchnellOrdner.ahk.CSTRD0024954433.ausn<br>
nur fuer Komputername CSTRD0024954433<br>
G:\80_Programme\GeKo2All\ZackZackOrdner\SchnellOrdner.ahk.GKORGE.ausn<br>
nur fuer Benutzername GKORGE<br>
C:\Users\GKORGE\AppData\Roaming\Zack\SchnellOrdner.ahk.ausn <br>
nur local fuer den Benutzer, Diese Datei wird auch mit Menue | <samp>AutoPop</samp> | <samp>Ausnahmen bearbeiten</samp> geoeffnet. Naeheres siehe oben.

<h2>Start-Pfad</h2>
Das Skript benoetigt wenigstens einen Start-Pfad, fuer die rekursive Ordnernamenssuche.
Die momentan wirksamen Start-Pfade sind ueber den waehlbaren Kontainer gezielt einstellbar.
Bei der Ersteinrichtung sollte ein Kontainer mit dem Namen  <br>
Haupt  <br>
eingerichtet und mit wenigstens einem Start-Pfad, z.B.: <br>
C:\* <br>
befuellt werden.
Dieser wird dann nach dem Programmstart automatisch aktiviert.
<h2>Tastatur-Bedienung</h2>
Das Programm hat eine maechtige Tastaturbedienung.
Voraussetzung: TastWatch muss gestartet (geschieht automatisch kurz nach Programmstart) und die Caps-Caps-Ueberwachung aktiviert (im Tray-Menue von TaskWatch oder durch Eingabe an beliebiger Stelle von "CapsspaCon ") sein und noch laufen.<br>
MerkHilfe:<br>
Caps + Caps[seitenverkehrt] + on + [Leerzeichen] --> Caps-Caps-Ueberwachung aktivieren<br>
Caps + Caps[seitenverkehrt] + off + [Leerzeichen] --> Caps-Caps-Ueberwachung deaktivieren<br>
Eine Kurze Einfuehrung erhaelt man via <br>
Menue | Macro | Befehlsliste <br>
oder  <br>
Caps Caps ll Tab<br>
dieser Text erscheint auch an die Hilfe angehaengt, wenn <br>
Caps Caps hilfe Tab<br>
folgt.<br>
Caps ist die Taste um Dauer-Grosschreibung ein oder auszuschalten.
Caps- und die Tabulatortaste befinden sich beide auf deutschen Tastaturen unterhalb der Esc Taste links oben. Alle Tasten werden nacheinander gedrueckt. <br>
Hinweis: die meisten Befehle koennen so auch eingegeben werden, ohne dem Aktiven Fremdprogramm den Fokus zu nehmen, d.h. ohne es zu unterbrechen, d.h. auch ohne Markierungen oder Sonstiges zu verlieren.<br>
<h2>Spezifische Buttons</h2>
ZackZackOrdner unterstuetz in der oberen Buttonreihe bis zu 5 weitere Buttons die je nach Gusto und Programmierkenntnissen funktionalisiert werden koennen.
Eine Leerdatei im Skriptverzeichnis mit dem Namen Button#.ahk (# ist durch 6,7,8,9...,10 zu ersetzen) genuegt um Diesen sichtbar zu machen.
Die Funktionalitaet kommt natuerlich erst mit Inhalt.<br>
Uebergabe-Parameter sind:<br>
Edit8<br>
Edit10<br>
Weitere Daten koennen mit der Befehls-Schnittstelle ausgetauscht werden.<br>
Mit Button#.Txt laesst sich der neue Buttton einfach beschriften.<br>
<br>
Bitte wenn sinnvoll folgende Regeln einhalten: <br>
 - In Feld 10 ist | wie Zeilenschaltung zu werten.<br>
 - HilfeDatei Button#.htm ins Skript-Verzeichnis stellen (Diese erscheint dann ein paar Zeilen Weiter)<br>

<h2>Tips und Tricks</h2>
Dieser Absatz ist Fuer PowerUser gedacht.<br>
Drag and Drop von Explorer-Dateien auf das ZackZackOrdner-Fenster bewirkt Aktionen, abhaengig vom fallengelassen Ort.<br>
Der Fallengelassene Ort besteht aus Fallengelassenem Control und momentan nur bei Edit5, den verwendeten Koordinaten.<br>
Jedes sichtbare Objekt im ZackZackOrdner-Fenster entspricht einem Control:<br>
 - die statischen Texte<br>
 - die Buttons inklusive ihrer Beschriftung<br>
 - die Edit-Felder<br>
 - die Haken inklusive ihrem Text<br>
 Wird kein Ckontrol getroffen, wird gewertet als waere Edit8 getroffen. Was weiterhin bewirkt dass die ankommenden Dateien zum Pfad von Edit kopiert oder verschoben werden.<br>
 Wird eine Zahl der Zahlen-Spalte links von den Pfaden von Edit5 getroffen, wird dahin kopiert oder verschoben.<br>
 Ist bei obigen Aktionen Quell und Zielpfad identisch wird eine Version (Kopie mit anhaengen von Zeitstempel) erzeugt.
 Es folgt eine Auswahl daraus moeglicher aktionen:<br>
  - Drag and Drop nach Edid8 ---> kopieren oder verschieben nach Edit8-Pfad<br>
  - Drag and Drop nach Statischer Text 7 ---> kopieren oder verschieben nach Pfad vom 7. Eintrag von Edit5<br>
  - Drag and Drop nach Statischer Text 3 ---> kopieren oder verschieben nach Pfad vom 3. Eintrag von Edit5<br>
  - ...<br>
Ebenso ist es moeglich das selbe aus dem eigenen Fenster heraus zu tun nach dem vorher der Haken zeige Dateien betaetigt wurde.<br>
Man muss sich dazu allerdings vor setzen des Hakens den momentan gewuenschten Zielpfad-Ort merken, der auch unsichtbar noch gueltig ist. <br>
D.h. QuellPfad-Ordner mit Nr. Wahl auswaehlen, ZielPfad-Ordner-Nummer merken, mittels Haken zeige Dateien oder F7 QuellPfad-Ordner anzeigen, Drag and Drop vom Internen Explorer zur gemerkten Nummer erzeugt besonders bildschirmplatz-spaarsame und effiziente Kopien bzw. Verschiebungen. Mittels Favoriten sind so auch uebersichtlich manuelle Ziel-Verteiler moeglich.<br>
Wichtiger hinweis: in der ZackZackOrdner-eigenen Explorer-Ansicht funktionieren nur Maus-Aktionen, die Tasten wirken auf ZackZackOrdner als waere die  Explorer-lose-Ansicht also die Normal-Ansicht vorhanden.<br>
Dies ist wichtig, wenn man das gerade gelernte von <br>
 + Drag and Drop +<br>
auf <br>
 + Dateien ins Cipboard bringen (via Mausbedienung der ZackZackOrdner-eigenen Explorer-Ansicht) und nach Ziel-Pfad-Aenderung (z.B. mit den Pfeiltasten) und abschliessendem Klick auf Button5 zum Kopieren / Verschieben +<br>
uebertraegt und somit eine weitere alternative Ausfuehruns-Methode fuer soeben gezeigtes erhaelt.<br>
<br>
Weitere Drag and Drop Ziele Folgen demnaechst z.B. die Buttons...<br>
<br>
<br>
<h3>Button6 Hilfe</h3>
Button6 ist beschriftet mit Gegenstand.
Damit koennen Gegenstaende angelegt werden, im Format welches OrdnungsdDB verwendet.
Dazu ist der Ort vorzuwaehlen. jeder Ordner entspricht einem Ort<br>
und der Gegenstand ins Zusatzfeld zu schreiben optional gefolgt von | Kategorie.<br>
<br>
<br>
Bei Betaetigung wird eine Datei erstellt deren Name aus dem Zusatz-Feld entnommen wird:<br>
 - Feld bis ausschliesslich | <br>
 - bzw. gesammtes Feld <br>
wenn kein | vorhanden.<br>
Sie wird erstellt im Ordner der in Edit8 (ganz oben) angezeigt wird.<br>
<br>
Der Datei-Inhalt setzt sich so zusammen<br>
1. Zeile --> Zusatzfeld [vor |]<br>
2. Zeile --> Zusatzfeld nach erstem | bis zum zweiten |]<br>
3. Zeile --> Edit8 ohne Bewertungstern also der Ort<br>
4. Zeile --> ... falls weiterer | vorhanden.<br>
...	falls weitere | vorhanden.<br>
<br>
Fortsetzung folgt<br>
z.B. zu:<br>
<pre>
 - Favoriten<br>
 - BefehlsDateien und sonstige interne Dateien muessen Unicode Formatiert sein, sonst bekommt man viele cinesisch aussehnede Zeichen zu sehen.<br>
 - GuiDropFiles (Aktion ist von der Loslasstelle abhaengig)<br>
 - IndividualMenue bei Rechtsklick auf nicht Edit Controls. (Speziell auf die Zahlen der Pfadnummerierung)<br>
 - Einbindung in andere Programme. z.B. OrdnungsDB<br>
 </pre>
<h2>Befehle</h2>
Im Prinzip ist fast jeder Klick auf einen Menue-Eintrag ein Befehl. Hier Sind jedoch die sich aus Buchstaben zusammensetzenden Befehle gemeint.
Einfaches lostippen im Suchfeld sind also auch schon Befehle, sie veraendern ja auch das Ergebnis.
Diese sind hiermit erwaehnt und auch nicht oder nur am Rande Gegenstand dieses Absatzes.<br>
Spezielle Eingaben, die einem Befehlsstring entsprechen sind hier gemeint.
Diese Eingaben sind nicht im zentralen Suchfeld moeglich, aber z.B. im Feld rechts davon.
Wenn Sie dort einen Befehl eingeben und mit einem Punkt abschicken,
versucht das Skript einen sinnvollen Befehl daraus abzuleiten.<br>
Geben Sie <code>ll.</code> gefolgt von <code>Hilfe.</code> ein (den . jeweils am Ende nicht vergessen),
dann sollte die Hilfe mit einer aktuellen Befehlsliste neu zusammengestellt und angezeigt werden.<br>
Wem da Aehnlichkeiten zur Tastatur-Bedienung oben auffallen, dem sei gesagt. dass nur die Eingabemethode sich verandert hat.<br>
Die Tastatur-Bedienung ist in jedem Fenster moeglich, benoetigt jedoch die Start-Sequenz:<br>
Caps Caps<br>
Die Eingabe im Befehlsfeld  benoetigt:<br>
den Fokus, <br>
kann dann aber sofort beginnen.<br>
Beim Befehl unterscheidet sich nichts.<br>
Die Schluss-Sequenz unterscheidet sich wieder, hier ist die Taste: <br>
Tab <br>
beziehungsweise das Zeichen:<br>
. <br>
notwendig.<br>
Der Vollstaendigkeit zuliebe sei noch erwaehnt, dass in Befehlsdateien°/-Variablen (° einzulesen via Menue | Macro | starten...),<br>
jede neue Zeile der Start-Sequenz entspricht,<br>
der ZeilenInhalt dem Befehl<br>
und das Zeilenende der Schluss-Sequenz entspricht.<br>
Oder einfacher ausgedrueckt, dass je Zeile ein Befehl erwartet wird.<br>
<br>
Die Befehle sind nicht auf ZackZackOrdner beschraenkt<br>
<code>e8notepad</code><br>
<code>Edit8Oeffnen</code><br>
startet z.B. den Betriebssystems-Editor.<br>
Deshalb nochmals der Hinweis: <b>nur vertrauenswuerdige Befehlsdateien verwenden</b><br>
<h3>BefehlsListe (HotKeyListe)</h3>

<pre>
Wenn vor der Hilfe-Datei-Erzeugung via F1 eine BefehlsListe via
Menue | Macro | Befehls-Liste
angefordert wurde.
erscheint hier in der Hilfe auch die Befehlsiste.
</pre>
</body><h3><a name="RegEx"></a>RegExMatch Suche</h3>

<p>Mit dem Haken <i>RegEx</i> unter dem Filter-Feld ist der RegEx-Filter erreichbar.
An dieser Stelle muss spaetestens der Unterschied der Felder <i>Suche</i> bzw. <i>Filter</i> erklaert werden:<br>
<i>Suche</i> sucht nur im OrdnerName, ist teilweise vorberechnet, (hier ist zumindest momentan kein RegEx direkt* moeglich) (*indirekt als Vorauswahl via Eingbe von ")" kann auch hier RegEx verwendet werden.)<br>
<i>Filter</i> filtert den OrdnerName inklusive Pfad, ist nicht vorbrechnet, kann optional  RegEx-filtern.<br>
</p>
<p>Inwischen ist die RegExWatch-Hilfe von der Standart-AutoHotKey-Hilfe, so gut geworden, dass ich Diese empfehle.
Die folgenden Zeilen jedoch fürs schnelle parat haben drinn lasse. Die Ausgesuchten Beispiele zu RegEx unten gehen jedoch speziell auf RegEx in ZackZackOrdner ein, sodas dies fuer Interessierte auch empfohlen wird.</p>
<p>
Folgender Text zu <i>RegEx</i> ist 1:1 uebernommen aus der Hilfe zu <i>SucheDateien</i>. d.h. dass hier nicht relevant ist, was zu folgenden Begriffen  erwaehnt wird:<br>
 - ersetzen<br>
 - $1<br>
 - $2<br>
 - $3<br>
 - $4<br>

</p><pre>
------------------------------------------------- uebernommen aus Hilfe zu Suche Dateien ---------------------------------------------
Die Steuerzeichen:
	\.*?+[{|()^$
benötigen davor ein \ wenn´s normale Zeichen sein sollen

WildCards:
. 	repräsemtiert genau ein Zeichen
.*	repräsemtiert 0 bis viele beliebige Zeichen

Bedeutung der Steuerzeichen:
*	Das zeichen vor * darf 0 bis viele Zeichen mal vorkommen
?	Das zeichen vor ? darf sein, muss aber nicht
+	Das zeichen vor + kann mehrfach vorkommen
^	Das nachfolgende Zeichen muss am Beginn stehen
$	Das zeichen vor $ muss am Ende stehen
(...|...)	oder	z.B. Ger(ae|ä)t	findet Gerät und Geraet
[...]	einzelne Zeichen in der Klammer müssen vorkommen
i)	groß/klein egal

Beispiele:
i)(gerd|korge|GeKo)	findet wenn enthält	gerd oder korge oder geko	groß/klein egal
i)(Manual|Handbuch|Beschreibung|Einf(ü|ue)hrung)	Ineinanderschachtelung möglich
^ItilZertKorge\.TIF$	findet exakt	ItilZertKorge.TIF
i)^ItilZertKorge\.TIF$	findet 	ItilZertKorge.TIF	groß/klein egal
</pre>
<a name="67089"></a> <span class="heading1a">Regul&#228;re Ausdr&#252;cke (Quelle:
  Macromedia Dreamweaver Hilfe)</span></p>

<p>
Regul&#228;re Ausdr&#252;cke sind Muster, die bestimmte Zeichenkombinationen im Text beschreiben. Mit regul&#228;ren Ausdr&#252;cken k&#246;nnen Sie im Suchvorgang bestimmte Konzepte definieren, wie beispielsweise "S&#228;tze, die mit dem Wort 'Die' beginnen" oder "Attributwerte, die eine Zahl enthalten". In der folgenden Tabelle werden die Sonderzeichen in regul&#228;ren Ausdr&#252;cken sowie ihre Bedeutung aufgelistet. Weiterhin enth&#228;lt die Tabelle konkrete Beispiele.
</p>

<p>
Wenn Sie eine Textzeichenfolge suchen m&#246;chten, die eines der aufgelisteten Sonderzeichen enth&#228;lt, stellen Sie dem Sonderzeichen einen Schr&#228;gstrich voran. Angenommen, Sie m&#246;chten das Sternchen im folgenden Satz suchen: <code>Dabei gelten bestimmte Bedingungen*</code>. In diesem Fall k&#246;nnte das Suchmuster folgenderma&#223;en aussehen: <b>Bedingungen\*</b>. Wenn Sie dem Sternchen keinen Schr&#228;gstrich voranstellen, werden alle Vorkommen von "Bedingungen" im Text gefunden, nicht nur die, auf die ein Sternchen folgt (au&#223;erdem werden die Begriffe "Bedingunge", "Bedingungenn" und "Bedingungennn" gefunden).
<table width="97%" border="1" cellpadding="6" cellspacing="0">
<tr valign=top>
<th align="left">Zeichen</th>
<th align="left">Entspricht</th>
<th align="left">Beispiel</th>
</tr>

<tr valign=top>
<td><p>^</p></td>
<td><p>Anfang der Eingabe oder Zeile</p></td>
<td><p><code>^T</code> entspricht "T" in "Tanzen und Singen", jedoch nicht in "Onkel Toms H&#252;tte"</p></td>
</tr>

<tr valign=top>
<td><p>$</p></td>
<td><p>Ende der Eingabe oder Zeile</p></td>
<td><p><code>h$</code> entspricht "h" in "hoch", nicht jedoch in "H&#246;he"</p></td>
</tr>

<tr valign=top>
<td><p>*</p></td>
<td><p>Das voranstehende Zeichen 0 Mal oder mehrmals</p></td>
<td><p><code>um*</code> entspricht "um" in "Raum", "umm" in "summen" und "u" in "Kugel"</p></td>
</tr>

<tr valign=top>
<td><p>+</p></td>
<td><p>Das voranstehende Zeichen 1 Mal oder mehrmals</p></td>
<td><p><code>um+</code> entspricht "um" in "Raum" und "umm" in "summen", es entspricht jedoch keiner Zeichenfolge in "Kugel"</p></td>
</tr>

<tr valign=top>
<td><p>?</p></td>
<td><p>Das voranstehende Zeichen h&#246;chstens 1 Mal (d. h., das voranstehende Zeichen ist optional).</p></td>
<td><p><code>bl?au</code> entspricht "blau" in "tiefblau" und "bau" in "vorbauen", es entspricht jedoch keiner Zeichenfolge in "schlau" oder "Umlaut"</p></td>
</tr>

<tr valign=top>
<td><p>.</p></td>
<td><p>Ein einziges Zeichen au&#223;er Zeilenvorschub </p></td>
<td><p><code>.ar</code> entspricht "tar" und "rar" im Satz "ein Star ist rar"</p></td>
</tr>

<tr valign=top>
<td><p>x|y</p></td>
<td><p>Entweder x oder y</p></td>
<td><p><code>FF0000|0000FF</code> entspricht "FF0000" in <code>BGCOLOR=#FF0000</code> und "0000FF" in <code>FONT COLOR=#0000FF</code></p></td>
</tr>

<tr valign=top>
<td><p>{n}</p></td>
<td><p>Genau n Vorkommen des voranstehenden Zeichens</p></td>
<td><p><code>e{2}</code> entspricht "ee" in "leer" und den beiden ersten "e" in "Seeelefant", es entspricht jedoch keiner Zeichenfolge in "Geld"</p></td>
</tr>

<tr valign=top>
<td><p>{n,m}</p></td>
<td><p>Mindestens n und h&#246;chstens m Vorkommen des voranstehenden Zeichens</p></td>
<td><p><code>F{2,4}</code> entspricht "FF" in "#FF0000" und den ersten vier "F" in "#FFFFFF"</p></td>
</tr>

<tr valign=top>
<td><p>[abc]</p></td>
<td><p>Beliebige der in Klammern eingeschlossenen Zeichen. Verwenden Sie einen Bindestrich, um einen Zeichenbereich anzugeben ([a-f] entspricht beispielsweise [abcdef]). </p></td>
<td><p><code>[e-g]</code> entspricht "e" in "Bett", "f" in "Fluss" und "g" in "ganz"</p></td>
</tr>

<tr valign=top>
<td><p>[^abc]</p></td>
<td><p>Beliebige nicht in den Klammern eingeschlossene Zeichen. Verwenden Sie einen Bindestrich, um einen Zeichenbereich anzugeben ([^a-f] entspricht beispielsweise [^abcdef]).</p></td>
<td><p><code>[^aeiou]</code> entspricht "r" in "orange", "b" in "buchen" und "k" in "ok!"</p></td>
</tr>

<tr valign=top>
<td><p>\b</p></td>
<td><p>Eine Wortabgrenzung (beispielsweise ein Leerzeichen oder ein Zeilenumbruch)</p></td>
<td><p><code>\bb</code> entspricht "b" in "buchen", es entspricht jedoch nichts in "Lorbeer" oder "Snob"</p></td>
</tr>

<tr valign=top>
<td><p>\B</p></td>
<td><p>Eine Abgrenzung, jedoch keine Wortabgrenzung</p></td>
<td><p><code>\Bb</code> entspricht "b" in "Lorbeer", es entspricht jedoch nichts in "buchen"</p></td>
</tr>

<tr valign=top>
<td><p>\d</p></td>
<td><p>Eine beliebige Ziffer. Entspricht [0-9].</p></td>
<td><p><code>\d</code> entspricht "3" in "C3PO" und "2" in "Apartment 2G"</p></td>
</tr>

<tr valign=top>
<td><p>\D</p></td>
<td><p>Eine beliebiges Zeichen, das keine Ziffer ist Entspricht [^0-9].</p></td>
<td><p><code>\D</code> entspricht "S" in "900S" und "Q" in "Q45"</p></td>
</tr>

<tr valign=top>
<td><p>\f</p></td>
<td><p>Formularvorschub</p></td>
<td><p></p></td>
</tr>

<tr valign=top>
<td><p>\n</p></td>
<td><p>Zeilenvorschub</p></td>
<td><p></p></td>
</tr>

<tr valign=top>
<td><p>\r</p></td>
<td><p>Zeilenumbruch</p></td>
<td><p></p></td>
</tr>

<tr valign=top>
<td><p>\s</p></td>
<td><p>Ein beliebiges, einzelnes, nicht druckbares Zeichen, beispielsweise Leerzeichen, Tabulator, Formularvorschub oder Zeilenvorschub</p></td>
<td><p><code>\sbuchen</code> entspricht "buchen" in "jetzt buchen", es entspricht jedoch nichts in "verbuchen"</p></td>
</tr>

<tr valign=top>
<td><p>\S</p></td>
<td><p>Ein beliebiges, einzelnes, druckbares Zeichen</p></td>
<td><p><code>\Sbuchen</code> entspricht "buchen" in "verbuchen", es entspricht jedoch nichts in "jetzt buchen"</p></td>
</tr>

<tr valign=top>
<td><p>\t</p></td>
<td><p>Ein Tabulator</p></td>
<td><p></p></td>
</tr>

<tr valign=top>
<td><p>\w</p></td>
<td><p>Ein beliebiges alphanumerisches Zeichen, einschlie&#223;lich Unterstrich. Entspricht [A-Za-z0-9_].</p></td>
<td><p>g\w* entspricht "graue" in "der graue Hund" und sowohl "gro&#223;e" als auch "graue" in "der gro&#223;e graue Hund"</p></td>
</tr>

<tr valign=top>
<td><p>\W</p></td>
<td><p>Ein beliebiges Zeichen, nicht jedoch alphanumerisch. Entspricht [^A-Za-z0-9_].</p></td>
<td><p>\W entspricht "&#38;" in "Hinz &#38; Kunz" und "%" in "100 %"</p></td>
</tr>

<tr valign=top>
<td><p>&lt;Strg+Eingabetaste&gt; oder &lt;Umschalttaste+Eingabetaste&gt; (Windows) bzw. &lt;Strg+Zeilenschalter&gt;, &lt;Umschalttaste+Zeilenschalter&gt; oder &lt;Befehlstaste+Zeilenschalter&gt; (Macintosh)</p></td>
<td><p>Absatzmarken Stellen Sie sicher, dass Sie beim Durchf&#252;hren dieser Suche das Kontrollk&#228;stchen <b>Unterschiede bei Leerraum ignorieren </b>deaktivieren, wenn Sie keine regul&#228;ren Ausdr&#252;cke verwenden. Beachten Sie, dass dies einem besonderen Zeichen und nicht einem Zeilenumbruch entspricht. So entspricht es z. B. nicht dem Tag <code>&lt;br&gt;</code> oder dem Tag <code>&lt;p&gt;</code>. Absatzmarken werden im Dokumentfenster als Leerraum und nicht als Zeilenumbr&#252;che dargestellt.</p></td>
<td><p></p></td>
</tr>

</table>
<br>


<p></p>

<p>
Verwenden Sie Klammern, um Gruppen innerhalb des regul&#228;ren Ausdrucks zu bilden und sp&#228;ter aufzurufen. Verwenden Sie $1, $2, $3 usw. (das Dollarzeichen im Feld <b>Suchen</b>, den Schr&#228;gstrich im Feld <b>Ersetzen</b>) um auf die erste, zweite, dritte usw. eingeklammerte Gruppe zu verweisen. Wenn Sie beispielsweise nach "(\d+)\/(\d+)\/(\d+)" suchen und diese Zeichenfolge durch "$2/$1/$3" ersetzen, werden Datum und Monat in einem Datum vertauscht, das Schr&#228;gstriche enth&#228;lt (so wird das amerikanische Datumsformat in das europ&#228;ische Datumsformat umgewandelt).<br>
-------------------------------------------- Ende uebernommen aus Hilfe zu Suche Dateien ---------------------------------------------
<h3>Ausgesuchte Beispiele</h3>
<p>
Zur Erinnerung der Filter filtert im kompletten Pfad waehrend die Suche auf den OrdnerName beschraenkt ist.
Fuer die RegEx Filterung muessen beide Haken unterm Filter-Feld gehakt sein.
<p>
<table border="1">
  <tr>
    <td><b>RegEx Suchfilter</b></td>
    <td><b>Wirkung</b></td>
     <td><b>&nbsp;</b></td>
  </tr>
  <tr>
    <td><pre>i)Heisse[^\\]*$</pre></td>
    <td>entspricht der Standart -Suche nach <samp>Heisse</samp></td>
    <td>ist jedoch um Potenzen langsamer. Dies liegt daran wie intern bei der Suche vorgegangen wird. Bei Heisse in der Suche werden nur die Objekte die Heisse enthalten richtig angefasst. Bei Heisse im Filter muss alles durchgenudelt werden und dass noch mit einem wesentlich aufwendigeren Algoritmus.<br> <code>[^\\]*</code> bedeutet beliebig haeufiges vorkommen von nicht \<br><code>$</code> bedeutet Zeilenende. </td>
  </tr>
  <tr>
    <td><pre>i)Bilder[^\\]*$|Filme[^\\]*$</pre></td>
    <td>findet Bilder oder Filme im Ordnername</td>
    <td>An diesem Beispiel kann anschaulich gezeigt werden, dass ein zusaetzlicher Eintrag im Suche-Feld von <code>Bilder</code> bei kleinen Abbruch-Zahlen sogar mehr Ergebnisse (allerdings nur noch diejenigen die <code>Bilder</code> enthalten) bringen koennen. Dies ist leicht erklaerbar weil <pre>i)Bilder[^\\]*$|Filme[^\\]*$</pre> alleine gegen die Abbruchbedingung stoesst.
	Mit <code>Bilder</code> werden jedoch nur relevante Suchstellen bearbeitet und die Abbruchstelle wird erst spaet oder garnicht erreicht.</td>
  </tr>
  <tr>
    <td><pre>i)^\**.˸\\boot.*$|^\**.:\\boot.*$</pre></td>
    <td>findet nur wenn der erste Unterordner eines Drives mit Boot beginnt.</td>
    <td><code>i)^\**.:.boot.*$</code> Die rechts von | stehende Alternative reicht aus, da hier die Unschaerfe mit dem hochgestellten Doppelpunkt nicht wirksam wird. Siehe auch unter Bekannte Fehler Item <i>vom Suchfilter werden die Drives solo ...</i> </td>
  </tr>
  <tr>
    <td><pre>i)^\**.˸\\boot\\.*$|^\**.:\\boot\\.*$</pre></td>
    <td>findet nur wenn der erste Unterordner eines Drives Boot lautet.</td>
    <td>Die 2. Alternative reicht auch hier aus.</td>
  </tr>
  <tr>
    <td><pre>i)^\**.:\\.*boo.*$</pre></td>
    <td>entspricht der Standart -Filterung nach <samp>boo</samp></td>
    <td>Oder schlicht <code>i)boo</code> <br>Hinweis: RegEx ist etwas langsamer.</td>
  </tr>
  <tr>
    <td><pre>i)^\**.:\\Progra</pre> bei gleichzeitiger Suchfeldeingabe: Temp</td>
    <td>Findet mindestens die Temp und die Temp<font size="-2">lates</font> UnterOrdner von Progra<font size="-2">m Files</font> und Progra<font size="-2">mData</font> </td>
    <td><code>^</code> vom Zeilenanfang, ist hier nicht zwingend<font size="-2">, weil : nur nach eine Drive vorkommt, sollte jedoch das Filtern beschleaunigen.</font><br><code>\**</code> wegen eventuellen Favoriten Sternen<br><code>.:</code> fuer den Drive inklusive :<br><code>\\</code> fuer den Backslash</td>
  </tr>
</table><h2>Haftungsausschluss</h2>
<p>Es wird keinerlei Haftung für Schäden
die durch dieses Programm entstehen können übernommen.
Die Benutzung erfolgt auf eigene Gefahr!</p>
<p>Besondere Vorsicht ist bei Befehlsdateien unbekannter Herkunft geboten.</p><pre>VersionsHistorie

0.110	AutoPop Fehler mit leeren Feldern in .ausn Files behoben
	AutoPop Log aussagekraeftig gemacht.
0.111	Hilfe zu AutpPop erstellt
0.112	GuiDropFile auf Button 2 wird unterstuetzt: File Landet im selben Edit-Feld wie beim betaetigen von Button 2 die Auswahl (also Edit8) landet.
0.113	GuiDropFiles auf Button 2 wird unterstuetzt: Dito fuer mehrere Files.
	VersionsHistorie implementiert.
0.114	Befehle implementiert
	Edit82Send:	;	Sendet Inhalt von Edit8, wie auf Tastatur eigegeben.
	Edit82Clip:	;	schreibt Inhalt von Edit8 ins Clipboard
	Edit52Clip:	;	schreibt Inhalt von Edit5 ins Clipboard
	Clip2Edit5:	;	schreibt Inhalt vom Clipboard in Edit5 und Festigt
0.115	unnoetiges run %A_Temp% entfernt
0.116	Button6 auchbei nicht installiertem AHK zugaenglich gemacht
	GuiDropFiles fuer Button6 vorbereitet, benoetigt GuiDropFilesButton6.ahk und .exe
0.117	Der Start-Pfad selbst wird nun auch angezeigt nach dem einlesen.
0.118	Hilfe um Ausgesuchte RegEx Suchfilter ergaenzt.
0.119	RegEx BeratungsFormular erstellt.
0.120	RegEx BeratungsFormular aktiviert bei:
		Edit7 changes und Haken RegEx und letzes Absenden vom Formular muss 4 Sekunden vorbei sein.
0.121	OrdnerNamensListe in den Cache aufgenommen
0.122	RegEx Vorauswahl fur das Suche-Feld eingerichtet. Zu erreichen via Eingabe von ) ins Suchfeld.
	Am Eingabe-String alles lassen bis auf den Tabulator
	Beenden mit einer bis zu 2-stelligen Ergebnisauswahl in Form einer Integer-Zahl, die ganz rechts anzufuegen ist.
0.123	3 HotStrings *§* \§\ :§: implementiert um die Zeichen ° ► ˸ direkt eingeben zu koennen.
	Diese sind auch ausserhalb des ZackZackOrdner-Fensters benutzbar, sofern sie von den Fremd-Fenstern verdaut werden.
	Leider verdaut das ZackZackOrdner-interne Fenster RegEx BeratungsFormular den Hochgestellten ˸ nicht und ignoriert ihn.
	(Falls jemand ne Loesung kennt, dies fuer die Standart InputBox von AutoHotKey zu beheben, bitte beim Autor melden)
0.124	Hilfe korrigiert und ergaenzt.
0.125	TastWatch um zusaetzlichen Ausgang Pfeiltaste Rechts erweitert.
	nun kann mit bspw. Caps Caps Bagslash Right das Zeichen ► an das Control mit dem Fokus gesendet werden
	bei                ...  ...  :        ...    kommt      ˸       die hochgestellte Variante
	bei                ...  ...  m        ...    klappt das Kontextmenue bzw. das rechte MausTastenMenue auf (die AppKey-Taste fehlt auf einigen Tastaturen).
0.126	BeiExtender.???.ahk ermoeglicht Aktionen die ausgefuehrt werden, wenn es zum momentanen Ordner in Edit8 eine pasende Datei OrdnerPfad.??? gibt.
0.127	Primitv-Beipiel BeiExtender.jpg.ahk implementiert, weches immer wenn ein Ordner mit Bild (mit gleichem Name wie der Ordner nur um .jpg ergaenzt) ausgewaehlt wurde
	poppt dieses jpg-Bild kurz in Fensterbreite auf und wird verleinert noch eine kurze Weile angezeigt.
0.128	Temporaere Anzeige "Wo bin ich in Ordner Hierarchie" verbessert:
	Von Zeige-UnterOrdner auf Zeige-Drueber-Selbst-Unter (3. Eintrag vom Edit8 Menue) umgestellt,
	nun kann temporaer (wie im Explorer nur umstaendlicher) auch nach oben und unten gehangelt werden.
	Diese Funktion eignet sich bspw. vor dem setzen von Favoriten, weshalb sie umbenannt auch ueber das Favoriten-Menue erreichbar ist:
	Zeige temp Pos in Ordner-Struktur
	Hinweis: Der Suchbegriff wird nicht mit veraendert, d.h. Aktualisieren bewirkt (bis auf die geaenderte Auswahl im Feld Nr. Wahl)
	den Zustand wie vorher, egal wo man sich temporaer hingehangelt hat.
0.129	nun sollten bis zu 10 Bewertungssterne auch einzeln loeschbar sein.
0.130	Hilfe zum Traymenue zugefuegt.
0.131	Hilfe fuer Poweruser um Tips und Tricks ergaenzt.
0.132	HTTP:// Pfade an einigen Stellen unterstuetzt (vorraussichtlich fehlen noch einige aber provisorisch funktioniert einiges).
	Der Haken "Zeige Dateien" muesste nun heissen "zeige Dateien, Ordner oder die Internet-Seite". Wird vorausichtlich "zeige Inhalt"
	"Explorer Select" auf http-Links oeffnet jetzt den Browser mit der verlinkten Seite (selctiert aber nichts) (wie "Explorer" und "oeffnen" dies schon laenger machten).
0.133	bei nicht existierendem Pfad wird der 1. Buchstaben vom aktuellen Pfad von Edit5 statt garnichts markiert.
	Wenn ein internet-Protokoll z.B. http: vorkommt, welches vom IE angezeigt werden kann, wird nicht geprueft,
	sondern existent voraus gesetzt und die Markierung voll angezeigt.
0.134	https:// wird wieder unterstuetzt
0.135	Ruecksetzen fast (nicht OnTop) aller Haken und Edit Felder implementiert.
0.136	RechtsKlick ins fenster auf ein nicht anderweitig belegtes Control bzw. auf kein Control bewirkt Ruecksetzen fast (nicht OnTop) aller Haken und Edit Felder. Der Kontainer bleibt.
0.137	Fehler bei Drives un Favoriten behoben
0.138	Haken Zeige Dateien in Zeige Inhalte umbenannt
0.139	Nicht mehr aktive Controls versteckt.
0.140	Beginner-Ansicht / Fortgeschrittenen-Ansicht via Menue | Optionen | Einstellungen waehlbar.
	Default: Beginner-Ansicht
0.142	!Fav Ordner Fehler beseitigt
0.143	Tastatur-Umleitung nach CapsLock CapsLock von Dauer-An auf zuschaltbar (Tray-Menue von TastWatch) umgestellt, da zu oft versehentlich ausgeloesst.</pre><pre>Bekannte Fehler

-	auf dem 2.Monitor funzd Rechtsklick auf Pfadnummern Zahlen-Spalte nicht.
-	allgemein sind die Fensterberechnungen noch nicht auf Mehrmonitorbetrieb ausgelegt.
	Diese Problematig wird erst nach einer Stabilisierungs-Phase (wenn nicht mehr laufend neues implementiert wird) in Angriff genommen.
-	Folgefehler vom Mehrmonitorbetriebs_Fehler: wenn der 2. Monitor groesser als der Haupt-Monitor und das Quell-Explorer-Fenster groesser als auf Monitor 1 passend,
	dann kann nach betaetigen des Button Ordner, das ZackZackOrdner-Fenster, nicht die Positionen vom Quell-Explorer-Fenster uebernehmen.
	Dadurch klappt dann auch das Rueckschreiben mit Button4 nicht, sondern es wird ein weiteres Explorerfenster mit dem gewuenschten Pfad geoeffnet.
-	vom Suchfilter werden die Drives solo (c: d: e: ...) nicht durchgelassen wenn der : verwendet wird. z.B. bei Filter c: wird c: selbst nicht mehr durchgelassen.
	Dieser Fehler wird voraussichtlich performance bedingt bestehen bleiben.
	Hintergund : ist im Dateiname nicht erlaubt, deshalb wird intern im Dateiname fuer Drives der hochgestellte ˸ verwendet.
	In Pfaden die mit dem Drive beginnen ist dies nicht notwendig und auch nicht sinnvoll.
	Wenn die einzelnen solo-Drives wirklich ungefiltert sein muessen, z.B. fuer eine automatische Weiterverarbeitung in Befehlsskripten.
	dann kann man das gewuenschte Ergebnis wahrscheinlich mit einem RegEx-Filter der Bauweise
	von		i)c:|c˸		bis		i)\**c˸.*|\**c:.*
	hinbekommen fur c ist der Buchstabe des Drives oder wenn alle gewuenscht sind ein . einzusetzen.
	Dieser Filter
	i)^\**.˸.*$|^\**.:.*$
	sollte (ungenuegend geprueft) bis auf die wesentlich laengere Rechenzeit neutral (wie nicht gesetzt) sein,
	wenn sich die Abarbeitungreihenfolge so verhaelt wie ich sie erwarten wuerde. Dabei bedeuten:
	^ filtere von ZeilenBeginn 	\ interpraetiere das naechste Zeichen nicht als Befehl sonder nimm es so wie es dasteht
 	* nehme bel. Anzahl des vorigen Zeichens bzw. Befehlskonstruktes 	| trennt Alternativen 	$ das Zeichen/Befehlkonstrukt endet direkt vor dem Zeilenende
	i) Gross-Buchstaben oder Klein-Buchstaben egal

-	Die Ordner des ZackZackOdner-eigenen Caches verhalten sich beim Suchen und filtern ebenfalls nicht immer wie erwartet.
	Auch hier ist keine Behebung geplant.
	Hilfreich kann sein zu wissen dass in Cache-Dateinamen 	 ˸ statt :		 ► statt \		° statt *	 verwendet wird.
-	Die blaue Markierung ist nicht immer im Feld welches von Nr. Wahl eingestellt wurde.
	Dies passiert genau dann wenn der zu Markierende Bereich in einem Pfad weiter oben enthalten ist.
	Da man hierbei jedoch meisst auf den besseren Favoriten-Pfadeintrag mit * hingewiesen wird, bin ich unschluessig ob hier nachgebessert wird.
	Hinweis: dass die Markierung nur bei noch vorhandenen Objekten erscheint ist so gewollt.
-	Das Abbr. Feld wurde urspruenglich bei erfolgtem Abbruch, also eventuell unvollstaendigen Suchergebnis groesser.
-	Warscheinlich aus dem selben Grund funktioniert auch das Feld AutoAb nicht mehr.
	Zur Behebung wird eventuell ein ganz anderer Weg eingeschlagen werden, da der alte Weg eh nicht berauschend war.
-	Der Hotstring :§: wird vom RegEx BeratungsFormular ignoriert. (naeheres siehe VersionsHistorie 0.123)
-	Der automatische Start der Hilfe nach Neu-Installationen funktioniert nicht zuverlaessig.
-	Allgemein bestehen noch ein paar interne Herausforderungen, welche die Timer betreffen.
	Wenn ZackZackOrdner mal nicht richtig reagiert, kann das Entfernen der Timerhaken WinWait und EdWa Abhilfe bringen,
	es wird jedoch in solchen Faellen immer ein Neustart von ZackZackOrdner empfohlen.
	Nach einem Neustart 10Sekunden warten, dass sich die Timer austoben koennen, ist momentan (Version 0.123) auch empfehlenswert.</pre>`
