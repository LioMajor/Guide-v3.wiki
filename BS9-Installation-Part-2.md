### D - Daten sichern

Kopiert den `boot9strap` Ordner und die `NAND.BIN / SHA`                 
von der Speicherkarte an einen sicheren Ort damit Ihr die            
Daten **NIEMALS** verliert!             

-------------------------------------------------

### E - Aufräumen

Folgendes kann von der Speicherkarte entfernt werden             
wenn die wichtigen Dateien bereits gesichert wurden:       

* 3ds Ordner
* boot9strap Ordner
* arm9loaderhax.bin
* boot.3dsx
* inst.cfg
* alle .dat / .bin / .m4a / Dateien          
  (ausser **Launcher.dat** wenn Gateway benutzt wird)

-------------------------------------------------

### F - emuNAND erstellen (z.B. für Gateway Nutzer):            

**Wer keinen emuNAND einsetzen will, kann diesen Punkt überspringen!**

_emuNAND Partition erstellen / NAND injezieren:_

  1. Verbindet eure Speicherkarte mit dem PC
  2. Sichert alle Dateien auf der Speicherkarte auf den PC
  3. Startet die `3ds-multinand.exe` im `Tools` Ordner
  4. Stellt sicher das die richtige Speicherkarte ausgewählt ist
  5. Nand Number auf `1` stellen (per default)
  6. Drückt `Start Format` und wählt euer NAND Backup aus
  7. Bestätigt mit `JA` zum injezieren des ersten NAND's      
     (Sollte eine Fehlermeldung angezeigt werden > Wiederholen drücken)
  8. Kopiert die gesicherten Dateien zurück auf die Speicherkarte

_emuNAND Partition existiert bereits:_

  1. Verbindet eure Speicherkarte mit dem PC
  2. Sichert alle Dateien auf der Speicherkarte auf den PC
  3. Startet die `3ds-multinand.exe` im `Tools` Ordner
  4. Stellt sicher das die richtige Speicherkarte ausgewählt ist
  5. Nand Number auf `1` stellen (Auswahl welche NAND Position aka multiNAND)
  6. Drückt `Inject emuNAND`
  7. Wählt ein NAND Backup aus (NAND.BIN / emuNAND.BIN) und drückt `ÖFFNEN`           
     (Das Backup wird jetzt in eine nicht sichtbare Partition injeziert)
  8. Kopiert die gesicherten Dateien zurück auf die Speicherkarte

-------------------------------------------------

### G - Luma3DS confen / Firmware updaten

**NIEMALS WENN GATEWAY ODER EZFLASH GESTARTET              
WURDE ÜBER DAS INTERNET DEN SYSNAND UPDATEN!**

Aktuell ist Gateway nur bis FW 11.2 kompatibel!

Je nach dem ob ein emu oder sysNAND vewendet wird, muss                   
das Update in dem jeweiligen NAND gemacht werden zum               
aktualisieren der Konsole!              

Verwendung mit emu/redNAND:            

  1. Schaltet die Konsole ein    
  2. Luma3DS startet beim ersten mal in sein Config Menu    
     (Alternativ beim einschalten `SELECT` halten)
  3. Macht bei folgenden Punkten Haken rein:    
     `(X) Autoboot emuNAND`            
     `(X) Show NAND or user string in System Settings`           
     Optional (nicht zwingend):            
     `New 3DS CPU Clock+L2(X)` (Nur bei einem new3DS!)    
     `Splash Before(X)`    
  4. Drückt die `START` Taste zum speichern und starten     
  5. Nach dem der emu/red NAND gestartet hat, updated diesen    
     durch die Systemeinstellungen auf die neueste Version    

Verwendung mit sysNAND: (Es wird kein emuNAND genutzt)             

  1. Macht wie bei emu/redNAND Punkt 1-2          
  2. Macht bei folgenden Punkt einen Haken rein:  
     `(X) Show NAND or user string in System Settings`  
     Optional (nicht zwingend):            
     `New 3DS CPU Clock+L2(X)` (Nur bei einem new3DS!)    
     `Splash Before(X)`          
  3. Drückt die `START` Taste zum speichern und starten     
  4. Nach dem die Konsole gestartet hat, updated diese    
     durch die Systemeinstellungen auf die neueste Version              

Ein gezieltes Update auf eine bestimmte Version kann mit                 
sysUPDATER + CIA Dateien oder einem [CTR Transfer](https://github.com/LioMajor/Guide-v3/wiki/CTR-Transfer) gemacht             
werden.               

-------------------------------------------------

### H - FBI in die Health & Safety installieren:

  1. Startet die Konsole mit gedrückter `B` Taste           
  2. Geht auf `SDCARD` und wechselt in den `CIA` Ordner            
  3. Drückt `A` auf die `FBI.CIA` und wählt            
     `CIA image options > Mount image to drive`            
  4. Bei der `.app` `A` drücken und            
     `NCCH Image Options > Inject to H&S` auswählen             
     Wird eine Auswahl angezeigt ob in sys oder emuNAND            
     installiert werden soll, wählt aus in welchen NAND FBI          
     jetzt injeziert werden soll!           
  5. Entsperrt `(LVL1)` (`A` drücken und Code eingeben)           

Ist das abgeschlossen, wurden die Sicherheitsinformationen (Dreieck) mit FBI getauscht.

Eine neue Firmware kann FBI wieder entfernen wenn das Update die                        
Sicherheitsinformationen aktualisiert. GGF. erneut installieren!               

-------------------------------------------------

### I - Die Konsole bootbar machen ohne Speicherkarte           

1. Haltet `B` beim einschalten gedrückt um `GodMode9` zu öffnen                 
2. Wählt die `SDCARD` aus (`A` zum wechseln und `B` für zurück)               
3. Stellt den Cursor auf luma's `boot.firm` und drückt `Y`               
4. Geht mit `B` ganz zurück und wählt dann `SYSNAND CTRNAND` aus             
5. Drückt erneut `Y` und wählt dann `Copy path(s)` aus              
6. Bestätigt das unlocken mit `A` und gebt die verlangte Tastenfolge ein            
   Liegt bereits eine boot.firm im NAND, muss die alte überschrieben werden!         
7. Haltet den `R` Trigger fest und drückt `START` (Konsole schaltet sich ab)            
8. Entfernt die Speicherkarte und schaltet die Konsole mit gedrückter `SELECT`                 
   wieder Taste ein (Luma's Konfigurationsmenü öffnet sich)                                 
9. Legt **optional** (nicht zwingend) folgende Konfiguration fest:             
    `(X) Enable game patching`          
    `(X) Show NAND or user string in System Settings`              
    `New 3DS CPU Clock+L2(X) (Nur bei einem new3DS!)`                  
10. Speichert mit `START` die Einstellungen (Konsole bootet)                

Die Speicherkarte kann jetzt wieder eingelegt werden,              
und ab jetzt kann mit oder ohne die Konsole booten!             

**Die Installation ist somit abgeschlossen!**

-------------------------------------------------

### Vordefinierte Tastenbelegung (halten beim einschalten):
```
Einschalten = Luma3DS
Select      = Luma3DS Config
Start       = Luma3DS Chainloader
DPAD DOWN   = Gateway
DPAD UP     = CTR BootManager
DPAD LEFT   = emuNAND9
B           = GodMode9
X           = Decrypt9
Y           = Hourglass9

Menu           = Gateway booten, sowie das Logo erscheint > L + SELECT halten
Update forcen  = Gateway booten, sowie das Logo erscheint > R + SELECT halten

START + SELECT + X = Erstellen von boot9.bin / boot11.bin / otp.bin in /boot9strap

Rosalina Menü = L + DPAD DOWN + SELECT gleichzeitig drücken (jederzeit möglich)
````
