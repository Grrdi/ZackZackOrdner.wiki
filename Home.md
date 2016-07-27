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
<br>
Schnelles auffinden von Ordnern, ist die Aufgabe dieses Skriptes.
Waehrend oben unter den Buttons der Ordner-Suchbegriff eingegeben wird,
werden drunter schon die dazugehoerigen Pfade angezeigt (sofern sie geladen wurden bspw. mit: Menue | Start-Pfad | einlesen)
Ganz oben wird nur der Pfad der Liste unten angezeigt, dessen Nummer im Feld Nr. Wahl steht.
Dieser Pfad wird bei den Aktionen der obenstehenden Buttons verwendet: ( - von links nach rechts bzw. * im Explorer) <br>
<br>
 - (Button1)  aktualisiert den Pfad selbst --> <b>Klick-Empfehlung</b> oder <b>F5</b> bei jedem interessiernenden Zwischenergebnis<br>
 - (Button2)  schnelle Ordnerauswahl in Datei-Auswahl-Fenstern des Betriebsystems <br>
 - (Button3)  Pfad oben (ein Klick) oder Pfad-Liste (zwei Klicks) --> Clipboard <br>
 - (Button4)  Auswahl in einem neuen Explorer oeffnen <br>
 - (Button5)  Kopieren/Verschieben von Datein, die in einem Explorer-Fenster vorher manuell markiert wurden (Kopie-Ziel ist die Auswahl also die Zeile ganz oben)<br>
 - (Button6)  Benutzerdefiniertes wenn benutzerspezifisches Skript Button6.ahk vorhanden.<br>
 <br>
 * (Button<i>Ordner</i>)  bei bestehendem aktivem Explorer-Fenster wird durch Klick auf <i>Ordner</i> das Fenster ZackZackOrdner geoeffnet. Das Ergebnis wird nach erfolgter Auswahl mittels (Button4) in das Explorer-Fenster zuruckgeschrieben. <br>
<br>
(Button <i>Ordner</i> ist der einzelne Button, der nur ueber aktivierten Explorer-Fenstern erscheint, er ist mit <i>Ordner</i> beschriftet)
<br>
AutoPop ist inzwischen deaktiviert, mit der Tastenkombination [Win] + [n] ruft man ersatzweise ZZO auf.<br>
Eine weitere wichtige Funktion war "AutoPop" (wird beendet mit Button2) soll noch kurz gezeigt werden.<br>
Voraussetzung: Haken bei WinWait ist gesetzt.<br>
Minimiere das ZackZackOrdner Fenster mit F4 und oeffne ein anders Programm, welches Speichern unter oder Datei oeffnen zulaesst. Mach dies und das ZackZackOrdner Fenster sollte aufspringen. dort kann nun wieder ein Ordner vorgewaehlt werden, der jedoch mit dem Button2 -> I direkt vor dem Dateiname eingefuegt wird.<br>
Falls dies beim gewaehlten Programm nicht (vollstaendig) funktioniert kann auch nach dem erfolglos mit den Haken unterm Button2 getestet wurde, der -> Clip Button3 verwendet werden um das Ergbnis in den Zwischenspeicher zu bringen, aus dem es dann manuell an die richtige Stelle kopiert werden kann.<br>
<br>
<br>
Diese Hilfe ist uebers Menue oder mit Taste F1 zu erreichen. Sie erstellt und oeffnet sich automatisch, wenn (noch) keine Datei Namens E:\GeKo2All\ZackZackOrdner\SchnellOrdner.ahk.htm vorhanden ist, also normalerweise beim Erststart.<br>
<h2>Wichtige hinweise</h2>
Die TastenKombination [Win] + [z] zeigt das ZackZackOrdner-Fenster an, dieser Hotkey ist immer Wirksam, egal welches Programm aktiv ist. Fast alle anderen Hotkeys, wie z. B. F4 der das Fenster wieder minimiert, wirken nur beim aktivierten Fenster<br>
<br>
Das Skript kann schon verwendet werden, solange noch der Cache befuellt wird. Nach Menue | Start-Pfad | aktualisieren sollte kurz gewartet werden, bis alle in einem eigenen Pozess laufenden Skripte Dir2Paths gestartet werden.<br>
<br>
Favoriten sind technisch gesehen zusaetzliche Kopien, die wegen des Sterns ganz links beim Sortieren nach vorne kommen. D.h. Favoriten sind doppelt vorhanden: die beim Einlesen erzeugte sternlose Variante, sowie die Bewertete Variante <br>
Es ist vorgesehen auch mehrere Favoritensterne pro Eintrag fuer SuperFavoriten zu unterstuetzen. Das Anlegen und Sortieren funktioniert auch schon. Beim entfernen von Favoritensternen muss momentan noch manuell nachgeholfen werden.
<br>
Bei sehr kurzen Suchstrings kann das Ergebnis unvollstaendig sein, Abhilfe Zahl im Feld Abr. erhoehen (bewirkt laengere Rechenzeiten).<br>
<br>
Befehlsdateien nicht vertrauenswuerdiger Herkunft bieten ein Gefaerdungspotential, vergleichbar einer *.BAT Datei, jedoch nur wenn sie eingelesen werden.<br>
D.h. nur vertrauenswuerdige Befehldateiten einspielen.<br>
<br>

<br>
In<br>
E:\GeKo2All\ZackZackOrdner\SchnellOrdner.ahk.ausn<br>
findet Ihr Vorschlaege, falls euch zu oft das Fenster aufpoppt.<br>
Diese koennen auch hier wirksam gemacht werden:<br>

C:\Users\Gerd\AppData\Roaming\Zack\SchnellOrdner.ahk.ausn <br>

E:\GeKo2All\ZackZackOrdner\SchnellOrdner.ahk.VENUE8PRO3845.ausn<br>

E:\GeKo2All\ZackZackOrdner\SchnellOrdner.ahk.Gerd.ausn<br>
<h2>Start-Pfad</h2>
Das Skript benoetigt wenigstens einen Start-Pfad, fuer die rekursive Ordnernamenssuche.
Die momentan wirksamen Start-Pfade sind uber den waehlbaren Kontainer gezielt einstellbar.
Bei der Ersteinrichtung sollte ein Kontainer mit dem Namen  <br>
Haupt  <br>
eingerichtet und mit wenigstens einem Start-Pfad, z.B.: <br>
C:\* <br>
befuellt werden.
Dieser wird dann nach dem Programmstart automatisch aktiviert.
<h2>Tastatur-Bedienung</h2>
Das Programm hat eine maechtige Tastaturbedienung.
Eine Kuze Einfuehrung erhaelt man via <br>
Caps Caps ll Tab<br>
dieser Text erscheint auch an die Hilfe angehaengt, wenn <br>
Caps Caps hilfe Tab<br>
folgt.<br>
Voraussetzung: TastWatch muss gestartet sein (geschieht automatisch kurz nach Programmstart) und noch laufen. Caps ist die Taste um Dauer-Grosschreibung ein oder auszuschalten, Tab die Tabulatortaste beide Tasten befinden sich auf deutschen Tastaturen unterhalb der Esc Taste links oben. Alle Tasten werden nacheinander gedrueckt. <br>
Hinweis: die meisten Befehle koennen so auch eingegeben werden, ohne dem Aktiven Fremdprogramm den Fokus zu nehmen, d.h. ohne es zu unterbrechen, d.h. auch ohne Markierungen oder Sonstiges zu verlieren.<br>
<br>
<br>
<br>
<br>
Fortsetzung folgt<br>
z.B. zu:<br>
<pre>
 - Favoriten<br>
 - BefehlsDateien und sonstige interne Dateien muessen Unicode Formatiert sein, sonst bekommt man viele cinesisch aussehnede Zeichen zu sehen.<br>
 - GuiDropFiles (Aktion ist von der Loslasstelle abhaengig)<br>
 - Eigener Button und Funktionalitaet mit Button6.ahk bestimmbar<br>
 - IndividualMenue bei Rechtsklick auf nicht Edit Controls. (Speziell auf die Zahlen der Pfadnummerierung)<br>
 - Einbindung in andere Programme. z.B. OrdnungsDB<br>
 </pre>
<h2>Befehle</h2>
Im Prinzip ist fast jeder Klick auf einen Menue-Eintrag ein Befehl. Hier Sind jedoch die sich aus Buchtaben zusammensetzenden Befehle gemeint.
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
Befehle koennen derzeit auf folgende Arten in das Programm gelangen:
 - manuelle Tastatureingabe
 - Macro-Datei
 - Macro Variable

Zu den untenstehenden automatisch generierten Befehlen kommen noch folgende hinzu:
nach der Startsequez 2 maliges druecken der Caps-Lock-Taste wird die weitere Eingabe
bis zur eingabe der Schussequenz Tabulator-Taste vom Proramm verarbeitet:

 - wenn keine nachfolgende Befehle eingegeben werden wird einfach ins suchfeld weitergeleitet.
 - # eine einzelne Ziffer wird als Wunsch interpraetiert das oberste Ausgabefeld zu bestimmen.
 - #* eine Einzelziffer gefogt von Freitext schreibt direkt in das durch # bestimmte Edit-Feld
 - b# b gefolgt von einer Einzelziffer, ist wie wenn der betreffende Button mit der Maus gewahlt wuerde.
 - c?# Haken aendern via Tastatur, nur fuer Experten
 - e#* gleich wie #* mit vorangestelltem e
 Dito etwas grafischer:
 ----------------------------------------------------------------------------------------------------------------------------
; #		->	Edit3						[1:9]								Die # landet in der Nummern-Auswahl (Edit4)
; #*		wie		e#*
; b#	->	Buttonclick					b[1:5]								Der Button mit der Nummer # wird gedrueckt
; c?#	->	Checkbox					c[a|b|c|d|e|f|g|h|j|k]][0:9][0||1]	Die Checkbox mit der ID aus einem Buchtabe und # wird gehakt 1 oder enthkt 0
; e#*	->	Edit	* = Freritext		e[1:9]*								Das Edit mit der Nummer # wird mit dem Text * befuellt.
; andere->	Edit2						*{rest}								Die Suche also Edit2 wird mit * befuellt (* ohne diejenigen die drueber herausgefischt wurden)

BeispielZenario: Sie sind in einem anderen Programm taetig und benoetigen einen Ordner.
Caps Caps a Tab				macht das Zack-Fenster sichtbar. Sie wissen noch im Ordnername kommt Kind vor
Caps Caps kind Tab			es werden ale Ordner die *kind* enthalten angezeigt. Der an 7. Stelle angezeigte Ordner sei der gewunschte
Caps Caps 7 Tab				nun koennen Sie viele weitere Aktionen damit duchfuehren.

Caps Caps b4 Tab			Beispielhaft sei das oeffnen mit dem Explorer gezeigt.

Hinzu kommen:
 - VariablenZuweisungen mit = und mit := 		wie sie auch in den .awpf Dateien verwendet werden koennen.
 - Funkionsaufrufe mit §VarFuersErgebnis§FunktionsName§UbergabeVar1$Uebergabevar2...

 Eine Liste der Funtionen gibt es derzeit noch nicht, die Funktionen koennen jedoch im Quelltext an der Form
 Funktionsname(mit oder ohne kommagetrennte Uebergabevariablen)
 {
	Unterprogrammzeilen
	return MitOderOhneRueckgabeVar
 }
 erkannt werden.
Unten ist eine Automatisch aus dem Quelltext generierte Befehls-Liste fuer Experten.
Diese via Tastatur zu starten, birgt Risiken, bei denen der Schaden nicht zwangsweise auf Programmeigene Inhalte beschraenkt bleiben muss.

P.S. in der Folgenden Befehls-Liste wurden urspruenglich technisch bedingt Kommas durch doppelte Leerzeichen ersetzt, bzw. mit Punkten umgangen. Eventuell sind solche Passagen noch vorhanden.

Legende der Liste unten:

;	auskommentiert
...::	HotKey (... kann auch als Befehl vewendet werden)
...:	Label (... entspricht dem Befehlsname)
#	1. Zeichen ist die Win Taste
^	1. Zeichen ist die Strg Alias Ctrl Taste
!	1. Zeichen ist die Alt Taste
+	1. Zeichen ist die Shift Alias Umsch Taste

z.B.
##::	ist der HotKey [Win]+[#]

geplant, mit auflisten der Funktionen:
...(..)	Funktionen	(OutVar§...§.. entspricht dem Aufrufbefehl)
################################### Befehlsliste #######################################
##::	; wie  klicken von Ordner im TastWatch Programm zur Ordnerwahl; Ordner ist der bei Explorefenstern zusaetzlich erscheinende Button.
##::	ist der HotKey [Win]+[#] 
#a::	;  deaktiviert	druecke Win + a um das 2. Wort zu markieren
#b::	; deaktiviert		; druecke Win + b um die erste und die letzte markierte Position zu erhalten.
#F2::	; springe in Edit4 Befehlsentgegennahme und markiere alles zum ueberschreiben. 
#F3::	; springe in Edit7 Filter und markiere alles zum ueberschreiben.
#z::	; hole minimiertes Fenster
#ß::	; Fehlersuche ListLines
#ä::	; fuer Fehlersuche gibt mehr Meldungen aus
#ö::	; Zeigt temporaer den Ordner und die Unterordner von Edit8 in Edit5 an. Der Rest von Edit5 entfaellt.
#ü:: 	;	fuer die Fehlersuche, zeigt zeitnah listvars 
...:	Label (... entspricht dem Befehlsname)
...::	HotKey (... kann auch als Befehl vewendet werden)
2:
2b2:
^+::	; kopiere oder verschiebe Pfade, vom Clipboard nur wenn ClipboardChange stattgefunden, zum Pfad in Edit8. Dafuer steht eine Minute zur Verfuegung.
^-::	; kopiere oder verschiebe Pfade die bereits im Clipboard stehen.
^o:: 	;	Start-Pfad hinzufuegen
A:	; aktiviere GuiWin
Akt:											; Fenster nicht konsequent Aktiv
AktSetzen:
AuAb:												; Autoabbruch nach Default 20 Schleifen
Auto_indoto_Markierte_Datei_Pfade_Versioniere_CabinetWClassDirectUIHWND3:
AutoLoadBearbeiten:
AutoPopAusnahmenBearbeiten:
AutoPopLogAnzeigen:
b2:
BefehlsVariableAusfuehren:						; je Zeile ein Befehl in der Variablen BefehlsMacro
BeispielZenario: Sie sind in einem anderen Programm taetig und benoetigen einen Ordner.
BereiteVorDir2Paths:	; erstellt Dir2Path.ahk und kopiert die Dir2Path-Dateien an die benoetigten Orte. Der Dir2Path-Quelltext ist vollstaendig in der Variablen Dir2Paths dieses Skriptes gespeichert. Sodass die Dir2Path.ahk bei Bedarf erzeugt werdden kann.
BeschaeftigtAnf:	; haken setzen bei beschaeftigt
BeschaeftigtEnd:	; haken entfernen bei beschaeftigt
bs2:
BsAn:	; Checkbox fuer Button2 bewirkt Backslash anhaengen bei true
Button10:
Button11:
Button12:
Button13:
Button14:
Button15:
Button1:
Button2:
Button3:
Button4:
Button5:
Button6:	; Button6, dessen Sichtbarkeit und Nutzbarkeit vom Vorhandensein von Button8.ahk und von der optionalen Button6.txt Befehlsdatei im %A_ScriptDir% abhaengt.
Button7:
Button8:
Button9:
C:\* <br>
C:\Users\Gerd\AppData\Roaming\Zack\SchnellOrdner.ahk.ausn
ClipWaitPathes2Edit8:	; kopiere oder verschiebe Pfade, vom Clipboard nur wenn ClipboardChange stattgefunden, zum Pfad in Edit8. Dafuer steht eine Minute zur Verfuegung.
Container:
ContainerAnlegen:
ContainerLoeschen:
DataOrdnerOeffnen:					
DefaultEinstellungenHerstellen:
DelCache:
DiesenBefehlsDateiPfadAusfuehren:							; je Zeile ein Befehl in der Datei mit dme Pfad DieserBefehlsDateiPfad
Down100:	; blaettert 100 Zeilen in der PfadListe Edit5 nach unten. Dito fuer die Folgenden Down#
Down10:
Down11:
Down12:
Down13:
Down14:
Down15:
Down16:
Down17:
Down18:
Down19:
Down1:
Down20:
Down2:
Down30:
Down3:
Down40:
Down4:
Down50:
Down5:
Down60:
Down6:
Down70:
Down7:
Down80:
Down8:
Down90:
Down9:
Down:
Down::	; 	eine Zeile runter bei den Pfadmarkierungen
Down::
Durch:
Durchs:
Durchsichtig:
Edit10:	; aufgerufen vom ZackZsackOrdner-Gui bei Veraenderung von Edit10 (Zusatz)
Edit10Festigen:	; wird nach der Veraenderung der Variablen Edit3 benoetigt, dass diese auch im Gui angezeigt wird (Edit3 ist Nr. Wahl)
Edit1:																; PfadAnzeigeZaehler (so viele Pfade, wuerden bei gross genugem Fenster angezeigt)
Edit2:																; (wichtigstes Eingabefeld)
Edit31F2:	; Edit3 --> 1 gefolgt von springe in Edit4 Befehlsentgegennahme und markiere alles zum ueberschreiben. 
Edit3:																; PfadNummernEingabe
Edit3Festigen:	; wird nach der Veraenderung der Variablen Edit3 benoetigt, dass diese auch im Gui angezeigt wird (Edit3 ist Nr. Wahl)
Edit4:													; war fuer PfadNummernAnzeige vorgesehen ; Ist anderweitig verwendbar.
Edit5:																; Anzeige deer Pfade
Edit5Festigen:	; wird nach der Veraenderung der Variablen Edit5 benoetigt, dass diese auch im Gui angezeigt wird (Edit5 ist Pfade)
Edit5UpDown:
Edit6:																; Schleifenabbruch Nummern Eingabe
Edit7:																; Filter ueber Ges. Pfad (langsam)
Edit8:																		; Die EinzelpfadAusgabe (wichtigstes Ausgabefeld)
Edit8Explorer:	; ubergibt Edit8 an den Explorer
Edit8ExplorerEingebunden:	; ruft RLShift auf
Edit8ExplorerSelect:	; ubergibt Edit8 an den Explorer mit der Aufforderung Edit8 zu Selektieren bzw. markieren.
Edit8Festigen:	; wird nach der Veraenderung der Variablen Edit3 benoetigt, dass diese auch im Gui angezeigt wird (Edit3 ist Nr. Wahl)
Edit8NeuerOrdner:
Edit8Oeffnen:
Edit8Umbenennen:	; benennt den Ordner auf den Edit8 zeigt um in die Auswertung von Edit10
Edit8ZeigeUnterOrdner:	; Zeigt temporaer den Ordner und die Unterordner von Edit8 in Edit5 an. Der Rest von Edit5 entfaellt. Ruft dazu auch ZeigeAnstattUnterordnerEdit8 auf.
Edit9:																		; Anzeige voN der automatisch  hochschalttenden Abbrruchs-Nummer
EdWa:	; veraltete Checkbox -> gesezt lassen											; Warten auf eingehende Befehle von Tastatur, Datei oder Variable	
Einstellungen:
EinstellungenLaden:
EinstellungenSichern:
Ex:
Explorer:
ExplorerPfadEingeben:
ExpSel:
F10::	; fuer Fehlersuche
F1::	; gib die Hilfe aus.
F2::	; springe in Edit2 Suche und markiere alles zum ueberschreiben. P.S. anhaengen von \*, an den Suchstring, zeigt bei existierendem Such-Ergebnis, die Unterordner an.
F3::	; springe in Edit3 Nr. Wahl und markiere alles zum ueberschreiben.
F4::	; minimiert das ZackZsackOrdner-Gui		; 	fuer Befehsdateien bitte die Alternative GuiWinMin verweenden
F5::	; wie betaetigen von Button1 -> zum aktualisieren einiger Edit-Felder. funktionierte virtuell geklickt nicht immer 100-Prozentig. Reproduzierbare Nichtaktualisieungen bitte melden KorgeG@web.de
F6::	; wie betaetigen von Button2 -> zum einfuegen des WunschOrdners ins Speichern unter bzw Oeffnen-Feldes des Fremdprogramms
F7::	; Toggle Explorer-Fensteransicht <---> Pfadlisten-Ansicht
F8::	; wie betaetigen von Button4 Explorer
F9::	; fuer Fehlersuche
F9::	; wie betaetigen von Button5 Copy-Move
Farbe:
FavoritenOrdnerOeffnen:
FavoritOeffnen:
FavoritSpeichern:
FensterHtmlInfos:
FiCa: 	; Checkbox Historisch bedingt es wird nur noch gehakt unterstuetzt				; FileCache (Es wird nur noch AN unterstuetzt) AUS war Variablen-Cache
FolgePosOfHwnd:	; verschiebt das ZackZsackOrdner-Gui, sodass es die Positionen vom Edit4-Control des Fensters Gegenstaende einnimmt. BefehlsName wird noch geandert zu FolgePosOfGegenstaendeEdit4Hwnd
geplant:
GetAWinInfosHtml:
Glas:
GuiClose:
GuiContextMenu:	; wird vom Gui aufgerufen wenn rechte Maustaaste im Guibereich gedrueckt wurde. Ruft das betreffende Menue auf.
GuiDropFiles:
GuiSetSize:
GuiSize:
GuiSubmit:	; Speichert die Inhalte der Steuerelemente (vom ZackZsackOrdner-Gui) in ihre zugeordneten Variablen und versteckt das Gui.
GuiSubmitNohide:	; Speichert die Inhalte der Steuerelemente (vom ZackZsackOrdner-Gui) in ihre zugeordneten Variablen.
GuiWin12:	; Verkleinert das Gui auf 1/2
GuiWin23:
GuiWin32:	; Vergroesert das Gui auf 3/2 sofern Platz
GuiWinMin:	; minimiert das ZackZsackOrdner-Gui 
GuiWinRestore:
GuiWinWaitActive:	; Warted bis das ZackZsackOrdner-Gui aktiv ist, maximal eine Sekundee
Hilfe:
Hinweis: die meisten Befehle koennen so auch eingegeben werden, ohne dem Aktiven Fremdprogramm den Fokus zu nehmen, d.h. ohne es zu unterbrechen, d.h. auch ohne Markierungen oder Sonstiges zu verlieren.<br>
HwndButton1:
HwndButton2:
HwndButton3:
HwndButton4:
HwndButton5:
HwndEdit10:	; aufgerufen vom ZackZsackOrdner-Gui bei Veraenderung von Edit10 (Zusatz)
HwndEdit1:															; Hauptabhaengig vom SuchEingabeFeld und der Abbrruchs-Nummer
HwndEdit2:															; SuchEingabeFeld Filter ueber Ordnername (schnell)
HwndEdit3:
HwndEdit4:
HwndEdit5:
HwndEdit6:
HwndEdit7:
HwndEdit8:
HwndEdit9:
HwndHwndCheckE0:
HwndHwndCheckE5:
IeAnz:	; Toggle IeAnz und ist reserviert fuer Wintitelaenderung ZackZackOrdner <---> ZackZackDateien
IeControl: ; wenn IeAnz --> Aktiviert die Explorer-Ansicht. Verschiebt dazu die betroffenen Controls.
IfMainGuiMinRestore:
ImmerDown:	; 	eine Zeile runter bei den Pfadmarkierungen
ImmerUp:	; 	eine Zeile hoch bei den Pfadmarkierungen
Info:
IntegerMenuHandler:	; wird von GuiContextMenu aufgerufen bei Rechtsklicks auf ein Gui-Control dessen Bennenung als Integer interpraetiert werdene kann. Fuer die Zeilen-Nummern-Zahlen links vom Edit5.
KopiereOderVerschiebeFilesAndFolders2Edit8:
KopiereOderVerschiebeFilesAndFolders:
LangsamDemoToggle:
LeseAWPFEin:
LeseEin:
ListLabels:
LL:
LV:
m11:	; ruft Menu-Spalte 1 Eintrag 1 des GuiMenues auf. Hier Menue | Datei | Autoload bearbeiten. 	Dito fuer die Folgenden m##.
m12:
m13:
m14:
m15:
m16:
m21:
m22:
m23:
m24:
m25:
m26:
m27:
m28:
m31:
m32:
m33:
m34:
m35:
m36:
m37:
m41:
m42:
m43:
m44:
m51:
m52:
m53:
m54:
m55:
m61:
m62:
m63:
m64:
m65:
m71:
m72:
m73:
m81:
m82:
m83:
m84:
m91:
m92:
m93:
MenuHandler:	; wird von GuiContextMenu aufgerufen bei Rechtsklicks ins Gui.
Min:											; Fenster nach Befehl und nach 20s Inaktivitaet minimieren
MinFestigen:	; funzt ned		wird nach der Veraenderung der Variablen Min benoetigt, dass diese auch im Gui angezeigt wird (Haken Mi)
MinSetzen:	; variable Min <-- 1
MinTimerSetzen:
MinTinmer:										; Timer zur Minimierungs-Ueberwachung
MinusStern:
MusterDateienErzeugen:
NeueWurzelHinzufuegen:
NeueWurzelHinzufuegenBeiVorhandenemWurzelName:
NeuStarten:						; hier alle Enden Sammeln und noch speichernswertes pruefen...
ODE:
OnClipboardChange:
OnTop:											; Fenster nicht konsequent On Top 
OnTopFestigen:	; wird nach der Veraenderung der Variablen OnTop benoetigt, dass diese auch im Gui angezeigt wird (Haken To)
OnTopSetzen:
Pause:	; Pausiert das Skript
PlusStern:
R:
RechsClickAufControl:
RegEx:												; Suchmodus REGEX
Rekursiv:
RLShift:	; Toggle Explorer-Fensteransicht <---> Pfadlisten-Ansicht
RunTastWatch:	; erstellt und kopiert und startet TastWatch.ahk bzw. -exe . Der TastWatch-Quelltext ist vollstaendig in der Variablen TastWatch dieses Skriptes gespeichert. Sodass die TastWatch.ahk bei Bedarf erzeugt wird.
SA:	; aktiviere GuiWin
SASize:		; wird bei jeder Fensterbewegung aufgerufen
sb2:
Schlafe200:
SDE:
SeEn:	; Checkbox fuer Button2 bewirkt OK nachsenden bei true Default deqaktiviert
SelfActivate:	; aktiviere GuiWin
SelfMin:	; minimiert das ZackZsackOrdner-Gui		; 	fuer Befehsdateien bitte die Alternative GuiWinMin verweenden
SelfWinMin:	; minimiert das ZackZsackOrdner-Gui		; 	fuer Befehsdateien bitte die Alternative GuiWinMin verweenden
SelfWinRestore:
SendeZuSendendeString: 
SendeZuSendendeStringOhneFenster:
ShowGuiHwndInEdit4:	; zeigt die eindeutige ZackZsackOrdner-Gui-Hwnd im Feld Edit4 an
SitzungsEinstellungenBearbeiten:
SitzungsEinstellungenEinlesen:
SitzungsEinstellungenMerken:
SkriptOrdnerOeffnen:
SrLi:	; Checkbox fuer Button2 bewirkt Links-Sprung bei true
StaOrdnerBefehlsDateiPfadOeffnen:
StarteDiesesWurzelSkriptOderAlternative:
StartPfadEinlesen:
SucheInEdit5Markieren:
SucheMenuHandler:	; wird von GuiContextMenu aufgerufen bei Rechtsklicks auf das Gui-Control Suche
SuFi:												; Suchmodus NORMAL
SufiAn:
SufiAus:
SuFiMenuHandler:	; wird von GuiContextMenu aufgerufen bei Rechtsklicks auf das Gui-Control SuFi
SuspendOff:	; Hotkeys <-- ausser Betrieb
SuspendOn:	; Hotkeys <-- in Betrieb
SWM:	; minimiert das ZackZsackOrdner-Gui		; 	fuer Befehsdateien bitte die Alternative GuiWinMin verweenden
SWR:
TestumgebungErzeugen:
TimerEditUebernahme:						; Warten auf eingehende Befehle von Tastatur, Datei oder Variable
UnterordnerEdit8: ; UnterordnerEdit8 <-- ermittelt die UnterOrdner von Edit8
Up100:	; blaettert 100 Zeilen in der PfadListe Edit5 nach oben. Dito fuer die Folgenden Up#
Up10:
Up11:
Up12:
Up13:
Up14:
Up15:
Up16:
Up17:
Up18:
Up19:
Up1:
Up20:
Up2:
Up30:
Up3:
Up40:
Up4:
Up50:
Up5:
Up60:
Up6:
Up70:
Up7:
Up80:
Up8:
Up90:
Up9:
Up:
Up::	; 	eine Zeile hoch bei den Pfadmarkierungen
Up::
UserSelBefehlsDateiPfadAusfuehren:
VomVaterDir:	; Edit7 <-- den Ordner der Edit8 enthaelt.
VomVaterVaterDir:	; Edit7 <-- den Ordner ueber dem Ordner der Edit8 enthaelt.
VomVaterWin:	; liest vom (Vater-)Explorer-Fenster den Pfad aus und verwendet ihn als Suchmuster fuer Edit7
Voraussetzung: Haken bei WinWait ist gesetzt.<br>
Voraussetzung: TastWatch muss gestartet sein (geschieht automatisch kurz nach Programmstart) und noch laufen. Caps ist die Taste um Dauer-Grosschreibung ein oder auszuschalten, Tab die Tabulatortaste beide Tasten befinden sich auf deutschen Tastaturen unterhalb der Esc Taste links oben. Alle Tasten werden nacheinander gedrueckt. <br>
W12:	; Verkleinert das Gui auf 1/2
W23:	; Verkleinert das Gui auf 2/3
W32:	; Vergroesert das Gui auf 3/2 sofern Platz
WarteSpeicherOeffnen:
WB:	; wird vom Gui bei aenderung vom IE-Control aufgerufen. Ist momnetan ohne Funktion.
WirksameAutoPopAusnahmenAnzeigen:
WiWa:	; Checkbox fuer Autopopp bei true												; Timer fuer Speichern unter bemerkenn und verarbeiten
WL:	; Send #{Left}
WoAn:	; Checkbox fuer die Suche nur vom Wortanfang
WR:	; Send #{Right}
WurzelAktualisieren:	; geplant	Einzelnen Start-Pfad aktualisieren.
WurzelContainerAnlegen:
WurzelContainerErzeugenAnzeigen:
WurzelContainerOeffnen:
WurzelContainerUebersichtErzeugenAnzeigen:
WurzelContainerUebersichtOeffnen:
WurzelHinzuFuegen:
WurzelLoeschen:	; loescht die zum Start-Pfad gehoerende Wurzel Datei %ZuLoeschendeWurzelDotTxt% selbst und den darin verlinkten Inhalt des Start-Pfad-Caches. Bei zu erfragendem Start-Pfad.
WurzelLoeschenBeiVorhandenerWurzelTxt:	; loescht die zum Start-Pfad gehoerende Wurzel Datei %ZuLoeschendeWurzelDotTxt% selbst und den darin verlinkten Inhalt des Start-Pfad-Caches. Bei bereits bekanntem Start-Pfad.
WurzelnAktualisieren:	; Die StartPfade des Kontainers %SkriptDataPath% werden neu eingelesen.
WurzelVonDateiHinzuFuegen:
zaehle:
ZeigeAnstattUnterordnerEdit8:	; Zeigt temporaer den Ordner und die Unterordner von Edit8 in Edit5 an. Der Rest von Edit5 entfaellt. Wird von Edit8ZeigeUnterOrdner aufgerufen
ü:
</pre>
</body>
