##Table of contents

1. **[Hinweis](#notice)**
2. **[Installation](#Installation)**
3. **[Configuration](#Configuration)**
4. **[Exports Modules](#ExportsModules)**
  * **[A-10C.lua](#A-10C)**
  * **[SU-25T.lua](#SU-25T)**
5. **[Generic Radio for DCS-Modules](#Generic)**
6. **[Help functions](#Help)**
7. **[Errormessages](#Errormessages)**
8. **[Additional infos](#infos)**
9. **[Create your own export-file for DCS](#Create)**
  * **[mainpanel_init.lua](#mainpanel_init)**
  * **[devices.lua](#devices)**
  * **[clickabledata.lua](#clickabledata)**
10. **[Which data come now where?](#data)**
11. **[Speciall functions of all the different devices](#Speciall)**

<a name="Notice" />
##Hinweis##

Dies ist ein universell einsetzbares Export Script für DCS.
Es wird der gleichzeitige Export von Daten an verschiedene Software(Hardware)-Tools ermöglicht.

Zur Zeit werden folgende Export-Formate unterstützt.
* D.A.C. (DCS Arcaze Connector) ([DAC in GitHub](https://github.com/s-d-a/DAC)) um die Arcaze USB Controller anzusprechen (http://wiki.simple-solutions.de/en/products/Arcaze/Arcaze-USB)
* HawkTouch in der Version 1.5/1.6 (http://forums.eagle.ru/showthread.php?t=71729) mit der [neuen GaugePack.dll](https://github.com/s-d-a/HT)
* HELIOS in der Version 1.3.19 (http://www.gadrocsworkshop.com/helios/) (Unterstützt nur die DCS Module A-10C, Ka-50 und im Eingeschränkten Umfang die SU-25T und die Flaming Cliffs Flugzeuge)

und andere Software/Hardware die ihre Daten über eine UDP Netzwerkverbindung bekommen und die Daten in einem Key=Value Format verarbeiten.

Das Export Script Paket ist in zwei grobe Bereiche unterteilt.
Einmal in das Script „Export.lua“ unter dem Pfad „%USERPROFILE%\Saved Games\DCS\Scripts\“

`C:\Users\<USER>\Saved Games\DCS\Scripts\Export.lua`

Und dann noch der Order „ExportsModules“ mit den jeweiligen Einstellungen für die DCS Module, unter dem Pfad „%USERPROFILE%\Saved Games\DCS\ExportsModules\“

`C:\Users\<USER>\Saved Games\DCS\ExportsModules\`

In der Datei „Export.lua“ werden die Grundsätzlichen Einstellungen getätigt.
Im Ordner „ExportsModules“ befinden sich die einzelnen Dateien für die DCS Module, z.B. „A-10C.lua“. Hier werden jeweils die Einstellungen für die einzelnen Module getätigt.

Die zu exportierenden Module lassen sich recht einfach erweitern. Dazu müssen nur alle Informationen über die zu exportierenden Daten in einer neuen Datei geschrieben werden. Diese Datei muss unter dem Namen des entsprechenden Moduls im Ordner „ExportsModules“ gespeichert werden. Wie die Dateien aufgebaut sein müssen steht weiter unten, oder ist in den bereits vorhandenen Dateien dokumentiert.

Das Export Script unterstützt den Einzel- und Mehrspieler-Modus, sowie das Wechseln der Flugzeuge während die Simulation läuft (RAlt + J).

---
<a name="Installation" />
##Installation##
>**WICHTIG**:
Von eventuell vorhandenen Dateien bitte vorher eine Sicherheitskopie machen.

Temporäres Entpacken des Zip-Archiv auf dem Desktop.

Kopieren der beiden enthaltenen Ordner „Scripts“ und „ExportsModules“ in den Dateipfad „%USERPROFILE%\Saved Games\DCS\“

`C:\Users\<USER>\Saved Games\DCS\`

---
<a name="Configuration" />
##Konfigurieren##
>**WICHTIG**:
Zum Editieren der LUA Dateien bitte einen vernünftigen Editor benutzen, z.B. [Notepad++](http://notepad-plus-plus.org/)

Im oberen Bereich der installierten „Export.lua“ Datei befinden sich die Grundlegenden Einstellungen für den Export.

Default Einstellungen:

```lua
-- for GlassCockpit Software
gES_GlassCockpitExport = true -- false for not use
gES_GlassCockpitHost = "127.0.0.1" -- IP for HELIOS
gES_GlassCockpitPort = 9089        -- Port for HELIOS 
gES_GlassCockpitSeparator = ":"
gES_GlassCockpitType = 2           -- 1 HELIOS, 2 HawgTouch

-- for example D.A.C. or SIOC
gES_HARDWAREExport = true -- false for not use
gES_HARDWARE = {}
-- first hardware
gES_HARDWARE[1] = {}
gES_HARDWARE[1].Host = "127.0.0.1" -- IP for hardware 1
gES_HARDWARE[1].SendPort = 26026 -- Port for hardware 1
gHARDWARE[1].Separator = ":"

-- secound to n hardware
--gES_HARDWARE[2] = {}
--gES_HARDWARE[2].Host = "127.0.0.1" -- IP for hardware 2
--gES_HARDWARE[2].SendPort = 9092 – Port for hardware 2
--gES_HARDWARE[2].Separator = ";"

-- D.A.C. can data send 
gES_HARDWAREListner = true          -- false for not use 
gES_HARDWAREListnerPort = 26027         -- Listener Port for D.A.C. 

gES_ExportInterval = 0.1 
gES_ExportLowTickInterval = 1 
gES_ExportModulePath = lfs.writedir().."ExportsModules\\" 
gES_LogPath = lfs.writedir().."Logs\\Export.log" 
gES_Debug = true
```
Der Konfigurationsblock ist in 4 Bereiche unterteilt.

Der erste Bereich ist für Glascockpit Software wie HELIOS oder HawgTouch.

Die Variable „gES_GlassCockpitExport“ gibt an, ob Daten an eine Glascockpit Software exportiert werden sollen.
Hier kann „true“ oder „false“ angeben werden.

Die Variable „gES_GlassCockpitHost“ gibt an, an welche IP Adresse die Daten geschickt werden sollen.
Hier kann die IP Adresse „127.0.0.1“ (für localhost) oder eine andere gültige IP Adresse des Zielrechners angeben  werden.

Die Variable „gES_GlassCockpitPort“ gibt an, an welchen Port die Daten geschickt werden sollen.
Der angegebene Port (1625) ist der HawgTouch Default-Port und sollte nicht geändert werden.

Die Variable „gES_GlassCockpitType“ gibt an um welche Glascockpit Software es sich handelt. 
1 bedeutet HELIOS und 2 bedeutet HawgTouch.


Der zweite Bereich ist für die Hardware, an die Daten exportiert werden sollen.
Es ist mögliche mehre IP Adressen und Ports für unterschiedliche Hardware anzugeben.

Die Variable „gES_HARDWAREExport“ gibt an ob Daten an (alle) Hardware Ansteuerungssoftware exportiert werden sollen.
Hier kann „true“ oder „false“ angeben werden.

Die Zeilen
```lua
gES_HARDWARE[1] = {}
gES_HARDWARE[1].Host = "127.0.0.1" -- IP for hardware 1
gES_HARDWARE[1].SendPort = 26026 -- Port for hardware 1
gES_HARDWARE[1].Separator = ":"
```
enthalten die Daten für den ersten Hardware Export.

Die Zeile „gES_HARDWARE[1] = {}“ darf nicht verändert werden.

Die Variable „gES_HARDWARE[1].Host“ gibt an, an welche IP Adresse die Daten geschickt werden.
Hier kann die IP Adresse „127.0.0.1“ (für localhost) oder eine andere gültige IP Adresse des Zielrechners angeben werden.

Die Variable „gES_HARDWARE[1].SendPort“ gibt an, an welchen Port die Daten geschickt werden sollen.
Der Port „26026“ ist der Default-Port von D.A.C. und brauch nicht geändert werden.
Wird der Port trotzdem geändert, muss dies auch innerhalb der D.A.C. Konfiguration getan werden.

Die Variable „gES_HARDWARE[1].Separator“ gibt das Trennzeichen zwischen den einzelnen Key=Value Paaren an.
Für D.A.C. Ist das Default-Trennzeichen der Doppelpunkt „:“, ansonsten sind alle Zeichen außer das Gleichzeichen „=“ erlaubt.

Für einen weiteren Hardware Export werden diese 4 Zeilen noch einmal unter den bereits vorhanden eingetragen und um die jeweiligen Daten ergänzt.

>**WICHTIG**:
Wichtig dabei ist, dass die Zahl in den Eckigen Klammern durch die nächst höhere ersetzt wird.

Beispiel:
```lua
gES_HARDWARE[2] = {}
gES_HARDWARE[2].Host = "192.168.0.14" -- IP for hardware 2
gES_HARDWARE[2].SendPort = 9090 -- Port for hardware 2
gES_HARDWARE[2].Separator = ";"
```

Auf dieser Art und Weise können fast unbegrenzt viele verschiedene Hardware/Software Kombinationen angesprochen werden.

Der dritte Bereich betrifft den Daten Empfang von D.A.C.

Die Variabel „gES_HARDWAREListner“ gibt an ob Daten empfangen und verarbeitet werden sollen. 
Mögliche Werte sind „true“ und „false“.

Die Variable „gES_HARDWAREListnerPort“ gibt den Port an, auf dem das Export Script die Daten von D.A.C. Empfängt. 
Der Port „26027“ ist der Default-Port von D.A.C. und brauch nicht geändert werden.


Der vierte Bereich gibt allgemeine Werte vor und braucht in der Regel nicht geändert werden.

Die Default-Werte sind wie folgt:
```lua
ES_ExportInterval = 0.1 
gES_ExportLowTickInterval = 1 
gES_ExportModulePath = lfs.writedir().."ExportsModules\\" 
gES_LogPath = lfs.writedir().."Logs\\Export.log" 
gES_Debug = false
gES_FirstNewDataSend = true 
gES_FirstNewDataSendCount = 5 
gES_genericRadioHardwareID = 1
```

Und die einzelnen Werte bedeuten folgendes:

gES_ExportInterval: gibt das Intervall an, in der die Zeitkritischen Daten aktualisiert werden (Default 0.1)

gES_ExportLowTickInterval: gibt das Intervall an, in der die anderen Daten aktualisiert werden (Default 1). Das gES_ExportLowTickInterval ist erreicht wenn das gES_ExportInterval so oft aufgerufen wurde, das die Werte gES_ExportInterval und gES_ExportLowTickInterval gleich sind.

gES_ExportModulePath: gibt den Pfad zu den Modul-Definitionen an

gES_LogPath: gibt den Pfad für die Log-Datei an

gES_Debug: gibt an ob Daten geloggt werden sollen, Daten werden durch die Funktion „WriteToLog()“ in die Log-Datei geschrieben.

gES_FirstNewDataSend: gibt an ob alle Export-Daten nach dem Start der Simulation noch einmal neu versendet werden sollen, dies ist wichtig falls nach dem Start keine Initialdaten vorliegen.

gES_FirstNewDataSendCount: gibt an ab wann die Export-Daten noch einmal gesendet werden sollen, der Wert ist keine Zeitangabe sondern ein Zähler der zählt wie oft das Export-Script Daten geliefert hat.

gES_genericRadioHardwareID: gibt die HardwareID an unter der das Generische Funkgerät von D.A.C. Erreichbar ist. Der Wert sollte zum Index von gES_HARDWARE[X] für D.A.C. Passen.

>**WICHTIG**:
Alle Angaben bei der Konfiguration müssen in dem Vorgegeben Format angegeben werden.

Das Export-Script kann auch Daten von HELIOS oder D.A.C. Empfangen und diese dann an DCS weiterreichen.
Dieses Feature wird leider nur für vollwertige DCS Module unterstützt.

Beispiele für exportierte Daten der A-10C:
HELIOS:
```lua
53d7fc73*33=0.0020:35=0.0020:47=0.0009:63=0.0091:70=0.3267:78=0.7042:82=0.6889:281=0.0599:4=0.4315:83=0.6902:12=-0.0585:14=0.0040:18=0.0164:20=-0.0492:23=-0.8279:24=-0.0746: 34=0.0457:36=0.0432 :48=0.6310:64=-0.0102:76=0.2628:80=0.7058:84=0.2269:88=0.8235: 73=0.3262:77=0.2635:85=0.2290:89=0.8235:648=0.6138:647=0.9025:2051=0.0000;0.3000;0.48475:2029=0.00;0.00;0.0102:2090=0.02;0.92;0.91821 

53d7fc73*33=0.0025:35=0.0025:47=0.0019:63=0.0101:70=0.3573:78=0.6417:82=0.6345:281=0.0616:4=0.4446:83=0.6361:12=-0.0573:14=0.0047:18=0.0173:23=-0.7070:24=-0.0247:34=0.0467: 36=0.0447:48=0.6219: 
64=-0.0114:76=0.2243:80=0.6436:84=0.2016:88=0.8245:73=0.3569:77=0.2252:85=0.2041: 89=0.8245:648=0.5650:647=0.7801:2051=0.0000;0.3000;0.43930:2029=0.00;0.00;0.0112: 2090=0.03;0.93;0.93496 
```

DAC:
```lua
53d7fc73*178=1:179=1:181=1:182=1:191=1:480=1:481=1:482=1:483=1:484=1:485=1:486=1:487=1:488=1:489=1:490=1:491=1:492=1:493=1:494=1:495=1:496=1:497=1:498=1:499=1:500=1:501=1:502=1:503=1:504=1:505=1:506=1:507=1:508=1:509=1:510=1:511=1:512=1:513=1:514=1:515=1:516=1:517=1:518=1:519=1:520=1:521=1:522=1:523=1:524=1:525=1:526=1:527=1:540=1:541=1:542=1:606=1:610=1:614=1:616=1:618=1:619=1:620=1:659=1 :660=1:661=1:663=1:664=1:665=1:730=1:731=1:732=1:737=1 

53d7fc73*404=1 

53d7fc73*404=0 

53d7fc73*404=1:2005=10600 

53d7fc73*404=0
```

---
<a name="ExportsModules" />
##ExportsModules##

Der Ordner „ExportsModules“ enthält die einzelnen Modul spezifischen Dateien, z.B. A-10C.lua oder Su-25T.lua .

In diesen Dateien sind alle Exportierbaren Daten der jeweiligen Module aufgeführt.


Hier ein paar exemplarische Beispiele für ein DCS und ein Flaming Cliffs Modul.

<a name="A-10C" />
###A-10C.lua###

Die A-10C ist ein voll durch simuliertes DCS Modul. Diese Module beinhalten sehr genau simulierte einzelne Systeme und ein anklickbares Cockpit.
Daraus resultiert, dass bei diesen Modulen sämtliche Informationen einzelner Geräte oder Anzeigen ausgegeben werden können.

Grundsätzlich sind die Dateien für die DCS Module in mehre Blöcken unterteilt.

```lua
gES_GlassCockpitConfigEveryFrameArguments
gES_GlassCockpitConfigArguments
ProcessGlassCockpitDCSConfigHighImportance()
ProcessGlassCockpitDCSConfigLowImportance()
ProcessHARDWAREConfigHighImportance()
ProcessHARDWAREConfigLowImportance()
genericRadio()
```

Die ersten beiden Blöcke sind Variablen und enthalten die Informationen welche Daten an die Glascockpit Software geschickt werden.

Der Inhalt der Variablen ist wie folgt aufgebaut:

```lua
[4] = "%.4f",       -- AOA
```

DCS ID: 4
Ausgabe Format: "%.4f" bedeutet eine Fließkommazahl mit 4 Nachkommastellen
Als Kommentar: AOA (als Beschreibung was der Wert für Daten angibt)

Unter der ID 4 ist bei der A-10C der AOA Wert gelistet und für die Glascockpit Software wird das Ganze als Fließkommazahl mit 4 Nachkommastellen ausgegeben.
Bei der Glascockpit Software kommt das ganze also als „4=0.5486“ an.

Die Variable „gES_GlassCockpitConfigEveryFrameArguments“ enthält die Informationen zu den Zeitkritischen Werten, z.B. die Werte der Instrumente und Statuslampen.

Die Variable „gES_GlassCockpitConfigArguments“ enthält die Informationen zu den sonstigen Werten, z.B. Schalterstellungen.

Die beiden Funktionen „ProcessGlassCockpitDCSConfigHighImportance“ und „ProcessGlassCockpitDCSConfigLowImportance“  können Informationen zu Werten enthalten die erst errechnet oder mit speziellen Funktionen ermittelt werden.
Des weiteren enthalten diese Funktionen unterschiedliche Blöcke für die verschiedenen Glascockpit Software Versionen.
Zum Beispiel werden hier die Funkfrequenzen ermittelt.

```lua
local lUHFRadio = GetDevice(54) 
SendData(2000, string.format("%7.3f", lUHFRadio:get_frequency()/1000000))
```

Die erste Zeile erzeugt eine lokale Variable mit den Informationen des Gerätes mit der ID 54, dies ist in der A-10C das UHF Radio.
Die Device ID stehen in der „devices.lua“ Datei, im Pfad „...\Eagle Dynamics\DCS World\Mods\aircraft\A-10C\Cockpit\Scripts\“

In der zweiten Zeile werden die Daten ausgelesen, umgerechnet, formatiert und mit der Funktion SendData an die Glascockpit Software übertragen.
SendDaten(): ist die Funktion, mit der die Daten an die Glascockpit Software übertragen werden.
2000: ist der Key unter dem die Glascockpit Software die Daten empfängt/erwartet
string.format(): ist eine LUA Funktion mit der Daten Formatiert werden können (mehr dazu in der offiziellen [LUA Dokumentation](http://www.lua.org/manual/5.1/manual.html#pdf-string.format) )
„%7.3f“: der angegebene Wert wird als Fließkommazahl mit 7 Stellen vor und drei Stellen nach dem Komma ausgegeben.
lUHFRadio:get_frequency(): es wird die Spezial Funktion get_frequency() des UHF Radio Devices aufgerufen, diese Funktion gibt die aktuell eingestellte Frequenz des Funkgerätes als Dezimalzahl in Hz zurück
/1000000: die Frequenz des Funkgerätes wird durch 1000000 geteilt um die Frequenz in MHz zu ermitteln

Die Funktion „ProcessGlassCockpitDCSConfigHighImportance“ wird öfters aufgerufen als die Funktion „ProcessGlassCockpitDCSConfigLowImportance“ und eignet sich daher eher für Zeitkritische Werte.

Die beiden Funktionen „ProcessHARDWAREConfigHighImportance“ und „ProcessHARDWAREConfigLowImportance“ entsprechen den beiden oben genannten Funktionen und sind für die Ausgabe an die Hardware zuständig.

Hier werden die entsprechenden Daten aus dem Simulator ausgelesen, gegebenenfalls noch einmal aufgearbeitet und dann an die Hardware ausgegeben.

Alle hier bereits eingetragen Datenabfragen/Ausgaben werden an die erste, in der „Export.lua“ Datei eingetragene Hardware gesendet.
Dies ist im Normalfall ein Arcaze USB Controller, der die Daten über die DAC Software bekommt.
Aus diesem Grund werden hier nur Daten ausgegeben, die mit einem Arcaze USB Controller darstellbar sind. Dies sind LEDs und 7 Seqment-Displays.


Ein Beispiel für die Daten Ermittlung und Übertragung.

```lua
SendDataHW("404",  mainPanelDevice:get_argument_value(404)) -- MASTER_WARNING_LAMP
```

SendDataHW(): ist die Funktion, mit der die Daten an die Hardware übertragen werden.
„404“: ist der Key unter dem D.A.C. die Daten empfängt/erwartet, dieser Key ist bereits in der A-10C Konfigurationsdatei für DAC hinterlegt

mainPanelDevice:get_argument_value():
mainPanelDevice enthält alle Daten des Flugzeuges, die Daten können aber nur über die Spezial Funktion get_argument_value() abgefragt werden.

404: ist die ID mit der die Funktion get_argument_value() weiß welche Daten abgefragt werden sollen.
Die ID kann aus den beiden Glascockpit Software Variablen „gES_GlassCockpitConfigEveryFrameArguments“ und „gES_GlassCockpitConfigArguments“ übernommen werden. Gegebenenfalls findet sich auch noch weitere IDs in der LUA Datei „mainpanel_init.lua“ im Pfad „...\Eagle Dynamics\DCS World\Mods\aircraft\A-10C\Cockpit\Scripts\“.

Die Funktion „SendDataHW()“ kennt noch einen dritten optionalen Parameter, nämlich die ID an welcher Hardware die Daten geschickt werden sollen.

```lua
SendDataHW("404",  mainPanelDevice:get_argument_value(404), 2)
```

Hier werden die gleichen Daten, wie oben beschrieben, an die zweite, in der „Export-lua“ Datei eingetragene, Hardware gesendet.

Zusätzlich werden innerhalb der beiden Funktionen „ProcessHARDWAREConfigHighImportance“ und „ProcessHARDWAREConfigLowImportance“ Daten ermittelt, aufbereitet und ausgegeben die nicht über „mainPanelDevice:get_argument_value()“ abfragbar sind.
Dies hier zu erklären würde den Rahmen dieser Installations- und Konfigurationsanleitung sprengen.
Für weitere Informationen schaut den kommentieren Programmcode an.

Die Funktion  „genericRadio“ wird später in der Dokumentaion ausführlich erklärt.

Alle DCS Modul Dateien sind ähnlich aufgebaut und ausreichend kommentiert.
Zusätzlich sind alle für DAC interessanten Ausgaben bereits eingetragen, sodass die Dateien im Regelfall nicht bearbeitet werden brauchen.


<a name="SU-25T" />
###Su-25T.lua###

Die Su-25T entspricht einem Flaming Cliffs Modul und wird hier stellvertretenden für alle bereits verfügbaren Flaming Cliffs Flugzeuge beschrieben.

Die Flaming Cliffs Flugzeuge unterscheiden sich nicht nur in der Simulationstiefe und dem Handling von den vollwertigen DCS Modulen, sondern auch in dem Umfang der Daten die von diesen Flugzeugen exportiert werden können.

Aus diesem Grund sind die Dateien für die Flaming Cliffs Flugzeuge anders aufgebaut als z.B. die Datei der A-10C.

Die Su-25T Datei besteht aus 4 großen Blöcken und diversen Hilfsfunktionen.

```lua
ProcessGlassCockpitFCHighImportanceConfig()
ProcessGlassCockpitFCLowImportanceConfig()
ProcessHARDWAREConfigHighImportance()
ProcessHARDWAREConfigLowImportance()
```

Die ersten beiden Funktionen enthalten Informationen zu den Daten die an die Glascockpit Software geschickt werden.

HELIOS kann leider nur einen kleinen Umfang an Daten der Flaming Cliffs Flugzeuge verarbeiten.
Hierbei handelt es sich vor allem um die Werte der Analog Instrumente.
HawgTouch kann dagegen (fast) alle Flaming Cliffs Daten verarbeiten.

Diese Werte werden über DCS eigene Funktionen ermittelt, gegebenenfalls noch umgerechnet und dann die Glascockpit Software ausgegeben.
Die Umrechnung muss erfolgen, da die DCS Export Funktionen für Flaming Cliffs alle Daten im Europäischen/Russischen Format ausgeben (Metrische Angaben), aber HELIOS und HawgTouch erwartet hier Daten teils im Amerikanischen Format.


Beispiele, siehe die Konfigurationsdateien.


Die beiden Funktionen „ProcessHARDWAREConfigHighImportance“ und „ProcessHARDWAREConfigLowImportance“ enthalten die Informationen zu den Daten die an die Hardware ausgegeben werden.

Die Daten werden von den DCS eigenen Funktionen in Funktionsgruppen oder nach Geräten ausgegeben.
Aus diesem Grund wurden einzelne Geräte spezifische Funktionen erzeugt die die jeweiligen Daten der Flugzeuge aufarbeiten und ausgeben.

Zum Beispiel gibt die Funktion SPO15RWR() die Informationen des SPO-15 Radar Warnsystems zurück.
Mit Hilfe dieser Informationen ist es möglich ein authentisches SPO-15 nach zubauen.

Alle Geräte spezifische Funktionen haben einen optionalen Parameter, nämlich die Hardware ID an die die Daten gesendet werden sollen.

Zum Beispiel sendet der Funktionsaufruf „SPO15RWR(2)“ die Daten des SPO-15 an die, in der „Export.lua“ Datei eingetragenen, 2. Hardware.

Wie auch bei den DCS Modulen sind hier bereits alle Datenabfrage hinterlegt die mit Hilfe von DAC an den Arcaze USB Controller übertragen werden können.

Alle Flaming Cliffs Dateien sind ähnlich aufgebaut und ausreichend Kommentiert.

Leider besitzen die US Flugzeuge aus Flaming Cliffs viele Anzeigen mit Display, sodass nicht so viele Daten wie bei den Russischen Flugzeugen über die Hardware ausgegeben werden können.
Als Beispiel sei hier das Radar Warn-System genannt, das in den US Flugzeugen die Informationen auf eine Art Monitor darstellt.


---
<a name="Generic" />
##Generisches Funkgerät für die DCS Module##

Für einige der DCS Module existiert ein „Generisches Funkgerät“ (genericRadio) in Form eines speziellen Funktion innerhalb des Export Scriptes.

Mit Hilfe des Generischen Funkgerätes lassen sich die verschiedenen Funkgeräte eines Flugzeuges über eine Hardware bedienen.

Diese Funktion arbeitet ausschließlich mit DAC zusammen, da hier einige spezielle Funktionen von DAC und des Arcaze USB Controllers benutzt werden.

Folgende Hardware wird vorausgesetzt:

* 1 x Arcaze USB-Controller
* 1 x Display Driver 3 oder 32
* 1 x 8fach Display Board mit 8 Displays (7 Segmentanzeigen) 
oder 1 x 2fach und 1 x 6fach Display Board  mit 8 Displays
* 1 x Stufen-Drehschalter mit mindestens 3 Positionen
* 3 x Taster
* 4 x Drehencoder
Optional
* 3 x Low current LED

Über den Drehschalter wird das Funkgerät ausgewählt welches dargestellt und/oder konfiguriert werden soll.

Einer der Taster ist zum aktivieren/deaktivieren des Funkgerätes. In der Regel wird darüber die Stromversorgung eingeschaltet.

Auf dem Display wird mit den ersten beiden Stellen der Preset Channel angezeigt (sofern vorhanden), auf den restlichen 6 Anzeigen erscheint die Frequenz.

Sofern das Funkgerät die Möglichkeit hat zwischen einer Manuellen Frequenzeingabe und der Auswahl eines Preset Channels zu wählen, lässt sich über eine weitere Taste dazwischen umschalten. Wurde die Preset Channel Einstellung aktiviert, erscheint im Display die jeweilige Frequenz des Preset Channels (dies entspricht nicht der Anzeige in der Simulation).

Die dritte Taste ist für die Aktivierung der Rauschunterdrügung (Squelch) da.

Die vierte Taste ist zum laden oder speichern von Preset Channels da (abhängig vom Modul und Funkgerät).

Ein Drehencoder stellt den Preset Channel ein.

Zwei Drehencoder sind für die Frequenz Einstellung zuständig, wobei der eine die Ziffern vor dem Komma und der andere die Ziffern nach dem Komma einstellt.

Der vierte Drehencoder ist für die Lautstärkeregelung zuständig.

Über die drei LEDs kann der Power, der Preset und der Squelch Status des Funkgerätes angezeigt werden.


Teilweise unterstützen einige Funkgeräte nicht alle Funktionen des Generischen Funkgerätes, manchmal ist es auch anders herum.


Bei den Einstellungen innerhalb von DAC ist zu beachten, dass die drei Taster (Power, Preset, Squelch) und der Drehschalter keinen Off Wert senden.

Die vier Drehencoder müssen auf einen Wertebereich von 0.0 bis 2.0 eingestellt werden, die Schrittweite muss 0.1 betragen.



---
<a name="Help" />
##Hilfsfunktionen##

In den einzelnen Modul Exportdateien befinden sich diverse (teils auskommentierte) Beispiele, mit speziellen Funktionen die so nicht von LUA bereitgestellt werden.
Diese Funktionen sind innerhalb der „Export.lua“ Datei definiert und beschrieben.

Eine der wichtigsten Funktionen zum Überprüfen von Daten ist die Funktion „dump()“.
Die Funktion „dump()“ ist ähnlich der Funktion var_dump() aus PHP und gibt Informationen zu dem übergeben Wert zurück.
„dump()“ kann mit allen LUA Typen umgehen und gibt detaillierte Informationen zu den einzelnen Werten zurück.

Dies kann wie folgt aussehen, z.B. Ausgabe der Variable „gES_HARDWARE“ ( dump(gES_HARDWARE) ).

```lua
{
    [1] = {
        [Host] = string: "127.0.0.1"
        [Separator] = string: ":"
        [SendPort] = number: "26026"
    }
    [2] = {
        [Host] = string: "127.0.0.1"
        [Separator] = string: ";"
        [SendPort] = number: "9092"
    }
}
```

Man kann hier erkennen wie der Inhalt der Variable „gES_HARDWARE“ aufgebaut ist.
Bei den einzelnen Werten wird auch immer der Typ der Daten und die Daten selber angeben.

Die ist wichtig, falls unklar ist wie die Daten weiter zu verarbeiten sind.

Die Funktion „dump()“ lässt sich am sinnvollsten mit der Funktion „WriteToLog()“ einsetzen.
„WriteToLog()“ schreibt die übergeben Daten in die Export.log Datei.

Z.B. WriteToLog(dump(gES_HARDWARE))

---
<a name="Errormessages" />
##Fehlermeldung##

Gibt es einen Fehler in einer der LUA Dateien, erscheint beim Start des Simulators eine entsprechende Fehlermeldung in der „DCS.log“ Datei.

Beispiel:

```lua
...
00027.643 ERROR   Lua::Config: Call error LuaExportActivityNextEvent:[string "C:\Users\...\Saved Games\DCS\Ex..."]:327: attempt to compare number with table 
stack traceback: 
    [C]: ? 
    [string "C:\Users\...\Saved Games\DCS\Ex..."]:327: in function 'StatusLamp' 
    [string "C:\Users\...\Saved Games\DCS\Ex..."]:151: in function 'ProcessHARDWARELowImportance' 
    [string "C:\Users\...\Saved Games\DCS\Sc..."]:251: in function <[string "C:\Users\...\Saved Games\DCS\Sc..."]:192>.
...
```

der Fehlermeldung wird der (fast vollständige) Pfad zu der betreffenden Datei angegeben.
Dann folgt die Zeilennummer in der der Fehler aufgetreten ist.
Danach gibt es eine mehr oder weniger genaue Fehlerbeschreibung.

Die Zeilen darunter geben an, welche Funktionen aufgerufen wurden bis der Fehler auftrat.

Anhand dieser Informationen kann der Fehler lokalisiert und behoben werden.


---
<a name="infos" />
##Informationen##

Weiterführende Informationen zum Thema LUA gibt es auf der LUA Homepage unter [http://www.lua.org/manual/5.1/](http://www.lua.org/manual/5.1/)


Informationen zu den Devices oder den IDs der Werte finden sich in den Dateien „device.lua“ und „mainpanel_init.lua“ im Pfad „...\Eagle Dynamics\DCS World\Mods\aircrafts\<MODUL>\Cockpit\Scripts\“.


Informationen zu den DCS Flaming Cliffs Export Funktionen gibt es unter [http://lockon.co.uk/en/dev_journal/lua-export/](http://lockon.co.uk/en/dev_journal/lua-export/)


---
<a name="Create" />
##Erstellen einer Exportdatei für ein DCS Modul am Beispiel der A-10C##

Öffnen des folgenden Ordners: 
"...\Eagle Dynamics\DCS World\Mods\aircraft\A-10C\Cockpit\Scripts\" 

Dort sind die drei folgenden Dateien von Interesse: 

* devices.lua 
* mainpanel_init.lua 
* clickabledata.lua 

Die Dateien enthalten folgende Inhalte: 
<a name="mainpanel_init" />
#####mainpanel_init.lua
Enthält alle Anzeigen und Lampen, in der Regel sind die auch alle verständlich bezeichnet. 

z.B. 
```lua
-- Gauges 
-- Standby Attitude Indicator 
SAI_Pitch = CreateGauge() 
SAI_Pitch.arg_number = 63 
SAI_Pitch.input = {-math.pi / 2.0, math.pi / 2.0} 
SAI_Pitch.output = {-1.0, 1.0} 
SAI_Pitch.controller = controllers.SAI_Pitch 
```

Hier sind folgende Informationen von Interesse: 
SAI_Pitch: Als Bezeichnung des Gerätes und des damit angezeigten Wertes zu gebrauchen.
SAI_Pitch.arg_number = 63: Die 63 ist die ID unter der die Daten später abgefragt werden .
SAI_Pitch.output = {-1.0, 1.0}: -1.0, 1.0 der Wertebereich der zurückgegeben Daten .
<a name="devices" />
#####devices.lua
Enthält die Device Bezeichnungen und die dazugehörigen IDs (es kann vorkommen das die Ids im Kommentar nicht stimmen, dann einfach von oben durch zählen). 

z.B. 
```lua
devices["ELEC_INTERFACE"] = counter()--1 
...
```

ELEC_INTERFACE: Elektrisches Interface, hat die ID 1 

<a name="clickabledata" />
#####clickabledata.lua

Enthält alle Informationen zu den Tastern, Schaltern, Drehschalter und Drehregler. 
Meistens befindet sich am Anfang der Datei ein Block mit Funktionsbeschreibungen, hier werden die einzelnen Schalter Ausführungen beschrieben. 
Einträge mit der Bezeichnung "Cover" sind uninteressant, das sind nur die Schalter-Abdeckungen. 

z.B. 
```lua
-- Left MFCDI 
elements["PNT-BTN-MFD-L-01"] = {class = {class_type.BTN}, hint = _("OSB 1"), device = devices.MFCD_LEFT, action = {device_commands.Button_1}, stop_action = {device_commands.Button_1}, arg = {300}, arg_value = {1.0}, arg_lim = {{0.0, 1.0}}, use_release_message = {true} } 
```

Hier sind folgende Informationen von Interesse: 
class_type.BTN: bedeutet dass es sich um einen Button handelt, diese Information ist nur für das Verständnis interessant. 

_("OSB 1"): Das ist die Englische Bezeichnung die angezeigt wird, wenn man mit der Maus im Cockpit über den Button geht. Diese Bezeichnung sollte als Teil der Beschreibung genutzt werden. 

devices.MFCD_LEFT: Das Device zum dem der Button gehört, ist das Linke MFCD (MFCD_LEFT). Den Device Namen als Teil der Beschreibung nehmen. Über den Device Namen bekommt man aus der Datei „device.lua“ die Device ID. 

arg = {300}: die 300 ist die ID unter der man den aktuellen Wert des Button auslesen kann. Dies ist in einigen Situationen von Interesse. 

action = {device_commands.Button_1}: Die 1 aus Button_1 ist von Interesse. Gelegentlich hat der Schalter bei stop_action eine andere Button Nummer, dann muss sich diese auch noch gemerkt werden. 

arg_value = {1.0}: Das ist der Wert der gesendet wird, wenn der Button gedrückt wird. 

arg_lim = {{0.0, 1.0}: Das ist der mögliche Wertebereich, also 0.0 wenn der Button nicht gedrückt ist und 1.0 wenn der Button gedrückt ist. 

oder

```lua
elements["PNT-MFCD-L-ADJ-UP"] = {class = {class_type.BTN}, hint = _("Moving Map Scale Adjust Increase"), device = devices.MFCD_LEFT, action = {MFCD_ADJ_Increase}, stop_action = {MFCD_ADJ_Stop}, arg = {320}, arg_value = {1.0}, arg_lim = {{0.0, 1.0}}, use_release_message = {true} } 
```

Dies ist ein Wipptaster am Linken MFCD, im groben ist es ähnlich wie oben, außer folgende Dinge: 

action = {MFCD_ADJ_Increase}: MFCD_ADJ_Increase ist eine Variable, über die Suche in der Datei findet man die passenden Button Nummer dazu, in diesem Fall 21. 

stop_action = {MFCD_ADJ_Stop}: MFCD_ADJ_Stop ist auch eine Variable, diesmal enthält sie die Nummer 23 

oder 

```lua
elements["PNT-LVR-MFD-L"] = {class = {class_type.TUMB, class_type.TUMB}, hint  = _("DAY/NIGHT/OFF"), device = devices.MFCD_LEFT, action = {device_commands.Button_36, device_commands.Button_36}, arg = {325, 325}, arg_value = {0.1, -0.1}, arg_lim = {{0.0, 0.2}, {0.0, 0.2}}} 
```

class_type.TUMB: TUMB steht hier für rotieren, also ein Drehschalter. 

_("DAY/NIGHT/OFF"): Hier sieht man drei Bezeichnungen. Wenn man den Schalter kennt, dann weiß man das der auch nur drei Schaltstellungen hat. 

arg = {325, 325}: Zweimal die ID des Drehschalters, da er ja nach links und recht gedreht werden kann. 

arg_value = {0.1, -0.1}: Das sind die Werte die beim betätigen gesendet werden. Nach links drehen 0.1 und nach rechts drehen -0.1 

arg_lim = {{0.0, 0.2}, {0.0, 0.2}}: 0.0 bis 0.2 ist der mögliche Wertebereich des Schalters. 0.0 ist der Startwert, wie schon bei arg_value gesehen, wird entweder 0.1 aufgerechnet oder abgezogen. Also sind die möglichen Werte 0.0, 0.1 und 0.2, das entspricht auch den drei beschrieben Schaltstellungen. 

oder

```lua
-- CMSP 
elements["PNT-LEV-CMSP-BRT"] = default_axis_limited(_("Adjust Display Brightness"), devices.CMSP, device_commands.Button_9, 359, 0.1, false, false, {0.15, 0.85}) 
```

default_axis_limited: Ist der Funktionsname der den Schalter, oder in diesem Fall der Drehregler, beschreibt. 

Hier muss man sich die Funktion anschauen um zu sehen welcher Wert welchen Zweck hat. 

```lua
function default_axis_limited(hint_,device_,command_,arg_,gain_,updatable_,relative_, _arg_lim) 
	 
	local relative = false 
	if relative_ ~= nil then 
		relative = relative_ 
	end 

	local gain = gain_ or 0.1 
	return  {	 
				class 		= {class_type.LEV}, 
				hint  		= hint_, 
				device 		= device_, 
				action 		= {command_}, 
				arg 	  	= {arg_}, 
				arg_value 	= {1}, 
				arg_lim   	= {_arg_lim}, 
				updatable 	= {updatable_}, 
				use_OBB 	= false, 
				gain		= {gain}, 
				relative    = {relative},  
			} 
end 
```

_("Adjust Display Brightness"): ist die Beschreibung des Drehreglers. 

devices.CMSP: Das Device zu dem der Drehregler gehört, hier das CMSP. 

device_commands.Button_9: Wieder die Button Nummer. 

359: Ist der Wert von arg, also die ID unter der man den aktuellen Wert des Drehreglers abfragen kann. 

0.1: Ist der Wert von gain, dies bedeutet bei einem Drehregler dass der Wert je nach Drehrichtung um 0.1 erhöht oder verringert wird. 
 
false, false: Diese Werte sind uninteressant. 

{0.15, 0.85}: Sind die Werte von arg_lim, also der mögliche Wertebereich des Drehreglers. In diesem Fall von 0.15 bis 0.85, das sind bei einer Genauigkeit von 0.1 70 mögliche Werte. 
<a name="data" />
###Welche Daten kommen nun wohin? ###

Alle IDs (arg_number) aus der mainpanel_init.lua Datei kommen in die "gES_GlassCockpitConfigEveryFrameArguments" Variable (vom Typ Table) in der Export Datei (basierend auf Empty-DCS.lua). 

Das dazugehörige Format ergibt sich aus dem angegeben Wertebereich, ist aber meistens eine Fließkommazahl.

Als Beschreibung (in Form eines Kommentars) wird die Bezeichnung der Anzeige angegeben.

```lua
[216] = "%0.1f",	-- APU_FIRE
```

Die IDs können auch schon in der "ProcessHARDWAREConfigHighImportance" Funktion eingetragen werden.

Siehe das dortige Beispiel.

Die Selben IDs kommen auch in die dazugehörige D.A.C. XML Datei (basierend auf Empty-DCS.xml) in den "DCS_ID" Bereich. 

Den leeren Datenblock als Vorlage vorher ein paar Mal kopieren. 

```xml
<DCS_ID> 
	<ExportID>216</ExportID> 
	<Description>APU_FIRE</Description> 
	<ExportIDWithDescription>216 - APU_FIRE</ExportIDWithDescription> 
	<Type>Lamp</Type> 
</DCS_ID> 
```

Type ist hier „Lamp“ angegeben, da es sich bei „APU FIRE“ um eine Statuslampe handelt.
Durch die Angabe des Types erscheint der Parameter innerhalb von D.A.C. auf dem entsprechenden Tab für Lampen (LEDs).

Als weiterer Type ist „Display“ vorgesehen. Dieser Type ist nur für 7-Segment-Anzeigen vorgesehen (z.B. Funk Frequenzen), damit die Einträge auf dem Display Tab erscheinen.


Alle Schalter/Regler IDs aus der "clickabledata.lua" Datei kommen in die "gES_GlassCockpitConfigArguments" Variable (vom Typ Table) in der Export Datei (basierend auf Empty-DCS.lua). 

Das dazugehörige Format ergibt sich aus dem angegeben Wertebereich, ist aber meistens eine Fließkommazahl.

Als Beschreibung wird die Bezeichnung der Anzeige angegeben.

```lua
[101] = "%.1f",    -- PTR-EXT-STORES-JETT (mergency Jettison External Stores) 
```

Die Selben Daten kommen auch in die dazugehörige DAC XML Datei (basierend auf Empty-DCS.xml) in den "Clickabledata" Bereich.

Den leeren Datenblock vorher ein paar Mal kopieren.

Hier wird es aber ein wenig komplizierter.

In <ID></ID> kommt eine fortlaufende Zahl rein, beginnend bei 1. 

In <DeviceID></DeviceID> kommt die zum Gerät passende Device ID aus der "devices.lua" Datei, z.B. 12. 

In <ButtonID></ButtonID> kommt die zugehörige Button Nummer, z.B. 1. 

In <Discription></Discription> kommt eine passende Beschreibung was der Schalter macht. 

```xml
<Clickabledata> 
	<ID>1</ID> 
	<DeviceID>12</DeviceID> 
	<ButtonID>1</ButtonID> 
	<Discription>Emergency Jettison External Stores</Discription> 
	<Type>Switch</Type>
</Clickabledata> 
```

Als Type ist hier „Switch“ angegeben, da es sich bei „Emergency Jettison External Stores“ um einen Schalter handelt.

Durch die Angabe des Types erscheint der Parameter innerhalb von DAC auf dem entsprechenden Tab für Schalter (Switch). 

Als weiterer Type ist „Rotary“ vorgesehen. Dieser Type ist nur für Achsen vorgesehen (z.B. default_axis_limited), damit die Einträge auf dem Encoder oder ADC Tab erscheinen.


Alle Device IDs aus der "devices.lua" Datei kommen in den "Devices" Block, am besten in der Reihenfolge wie sie auch in der Device.lua Datei stehen. 

```xml
<Devices> 
	<DeviceID>12</DeviceID> 
	<Discription>IFFCC</Discription> 
</Devices>
```

---
>**HINWEIS**:
Alle Daten können auch innerhalb von D.A.C. im „MasterData“ Tab in den entsprechenden Tabellen eingetragen werden.
<a name="Speciall" />
###Spezial Funktionen der einzelnen Devices###

Einige Devices in dem simulierten Flugzeug haben spezielle Funktionen mit denen bestimmte Werte ausgelesen werden können.

Um diese Funktionen zu finden muss einmalig der folgende Codebereich aktiviert werden (Kommentarzeichen entfernen am Ende der „ProcessHARDWAREConfigLowImportance“ Funktion).
```lua
local ltmp1 = 0 
for ltmp2 = 1, MAX-ID, 1 do 
    ltmp1 = GetDevice(ltmp2) 
    WriteToLog(ltmp2..': '..dump(ltmp1)) 
    WriteToLog(ltmp2..' (metatable): '..dump(getmetatable(ltmp1))) 
end
``` 
MAX-ID muss durch die höchste ID aus der device.lua Datei ersetzt werden.

Dann starte man das Spiel mit dem entsprechenden Modul, am besten so dass das Flugzeug mit gestarteter Maschine auf dem Rollfeld steht.
Es reicht wenn das Spiel nur ein paar Sekunden läuft, dann kann die Simulation wieder beendet werden.

Nun befindet sich in der Export.log Datei („C:\Users\<USER>\Saved Games\DCS\Logs\Export.log“) eine lange Liste an möglichen Funktionen.

Hier als Beispiel ein Auszug des Logs bei der A-10C. 
Es handelt sich nur um ein paar Beispieldaten zum verdeutlichen des Aufbaues.
```lua
46: { 
    [link] = userdata: 0000000083285608 
} 

46 (metatable): { 
    [__index] = { 
        [listen_event] = "function: 000000008EEE7360, C function" 
        [listen_command] = "function: 000000008EEE72C0, C function" 
        [performClickableAction] = "function: 000000008EEE7310, C function" 
        [SetCommand] = "function: 000000008EEE7270, C function" 
    } 
} 

47: { 
    [link] = userdata: 0000000083367118 
} 

47 (metatable): { 
    [__index] = { 
        [get_sideslip] = "function: 000000008EEEA3C0, C function" 
        [performClickableAction] = "function: 000000008EEE9E30, C function" 
        [get_bank] = "function: 000000008EEEA320, C function" 
        [listen_event] = "function: 000000008EEE9E80, C function" 
        [get_pitch] = "function: 000000008EEEA070, C function" 
        [listen_command] = "function: 000000008EEE9DE0, C function" 
        [SetCommand] = "function: 000000008EEE9D90, C function" 
    } 
} 
``` 

Als erstes steht immer die Devices ID, des abgefragten Gerätes.
Der erste Daten Block gibt mögliche Daten wieder, die man direkt verarbeiten könnte.
Meistens enthält der Block nur „[link] = userdata:“, dies ist ein Verweis auf Daten die man nicht direkt verarbeiten kann.

Dann kommt wieder die Devices ID gefolgt von dem Vermerk „metatable“.
Dieser Block gibt Funktionen an, mit denen auf die Daten des Gerätes zugegriffen werden kann.

Bei der ID 46 gibt es keine besonderen Funktionen, da das Device 46 das NMSP (Navication Mode Select Panel) ist. Und dieses Panel hat nur ein paar Schalter.

Bei der ID 47 sieht es schon etwas anders aus.
Die ID 47 ist das ADI (Attitude Direction Indicator), hier gibt es einige Werte die man sich ausgeben lassen kann.
Alle Funktionen die mit „get“ anfangen sind interessant.

Das wäre hier „get_sideslip“, „get_bank“ und „ get_pitch“. Die Bezeichnungen geben schon an welche Daten hier zurück geliefert werden.
```lua
54: { 
    [link] = userdata: 0000000083377A68 
} 

54 (metatable): { 
    [__index] = { 
        [listen_command] = "function: 000000005DB929A0, C function" 
        [set_frequency] = "function: 000000005DBA2540, C function" 
        [is_on] = "function: 000000005DB69A10, C function" 
        [get_frequency] = "function: 000000005DB830F0, C function" 
        [performClickableAction] = "function: 000000005DB90500, C function" 
        [set_modulation] = "function: 000000005DB86B90, C function" 
        [set_channel] = "function: 000000005DB90640, C function" 
        [listen_event] = "function: 000000005DB910A0, C function" 
        [SetCommand] = "function: 000000005DB72CC0, C function" 
    } 
}
``` 

Die ID 54 ist bei der A-10C das UHF Radio, hier sind die beiden Funktion „ get_frequency“ und „is_on“ interessant.

Auf dieser Art lassen sich viele spezielle Funktionen ermitteln mit denen viele Daten über das Export Script zurückgegeben werden können.

Wie man diese Funktionen verwendet muss im Einzelfall ausprobiert werden, hilfreich ist es sich das Vorgehen dabei in den bereits existierten Export Scripten ab zuschauen.

Am besten verwendet man die Spezial Funktionen in der Funktion „ProcessHARDWAREConfigLowImportance“ des Export Scriptes.
Dann werden die Funktionen nicht so häufig aufgerufen und erzeugen dadurch auch nicht eine höhere Systemlast.

