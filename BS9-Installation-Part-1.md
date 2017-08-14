### Was gemacht werden muss:

  * A - Vorbereiten
  * B - NAND Backup erstellen
  * C - BS9 installieren
  * D - Daten sichern
  * E - Aufräumen
  * F - emuNAND erstellen (optional)
  * G - Luma3DS confen / Firmware updaten
  * H - FBI installieren
  * I - Die Konsole bootbar machen ohne Speicherkarte

-------------------------------------------------

Schliesst das Netzteil an eure Konsole an damit diese dauerhaft mit   
Strom versorgt ist!    
   
Exploits sind nie unfehlbar, es kann dazu kommen das Hombrew   
nicht richtig startet und Ihr es erneut probieren müsst.    

### A - Die Vorbereitung:    
   
1. Entpackt das BS9 Pack (RAR5!) nach 'C:\' (Siehe: [Voraussetzung](https://github.com/liomajor/Guide-v3/wiki/Voraussetzung))    
   Es wird empfohlen:    
   - Den Inhalt der Speicherkarte zu sichern (inkl. emuNAND falls vorhanden)             
   - Die Speicherkarte zu formatieren mit dem [HP FORMATIERUNGS TOOL](http://www.pcwelt.de/downloads/HP-USB-Disk-Storage-Format-Tool-561721.html)                
2. Kopiert den Inhalt von `FUER-DIE-SPEICHERKARTE` in das Hauptverzeichnis der Speicherkarte.     
3. Legt die Speicherkarte in eure Konsole ein   

**Zur Sicherheit damit ein Backup von dem NAND besteht,                
erstellen wir hier jetzt eine Sicherheitskopie ('NAND.BIN')!**              

_Für diejenigen die **A9LH** bereits einsetzen:_

Sollte nach dem einschalten der BootManager nicht angezeigt werden (Konsole startet nicht),           
liegt das daran das die Startdatei `arm9loaderhax.bin` an einer anderen Stelle oder Name auf         
der Speicherkarte erwartet wird. Das kann zum Beispiel sein:         
* SPEICHERKARTE:\arm9loaderhax_si.bin       
* SPEICHERKARTE:\a9lh\BootManager\bootctr9.bin

Kopiert und/oder benennt in einem solchen Fall die `arm9loaderhax.bin` um damit eure Konsole         
starten kann. Wenn alles richtig gemacht wurde, öffnet sich der BootManager mit 2 Tools.

-------------------------------------------------

### B - NAND BACKUP (Flashkarte / MSET Exploit)

_Für Firmware 4.X oder 6.X_

1. Kopiert `Tools\Decrypt9WIP\Decrypt9WIP.nds`            
   auf die Speicherkarte von eurer NDS Flashkarte             
2. Startet die NDS Datei über die NDS Flashkarte         
3. Installiert je nach FW 4.X oder 6.X den passenden            
   MSET Exploit zu der vorhandenen Firmware           
4. Ruft den MSET Exploit nach Neustart der Konsole auf             
   (`System Einstellungen > Allgemeine Einstellungen >`              
   `Nutzereinstellungen > Nintendo DS Nutzereinstellungen`)
   (Decrypt9 startet jetzt!)
5. Geht auf `SysNAND Options > SysNAND BACKUP / Restore... > NAND Backup`
6. Drückt `A` zum starten von dem Backup
7. Wartet bis das Backup fertig ist

### B - NAND BACKUP (Browser)

_Für Firmware 4.0-XX bis 8.1-XX_

1. Überschreibt die `Launcher.DAT` auf der Speicherkarte           
   mit der von `TOOLS\Decrypt9WIP\Launcher.dat`         
2. Öffnet eine der folgenden URL's um Decrypt9 zu starten
   * `https://dukesrg.github.io/?Decrypt9WIP.dat`
   * `http://dukesrg.dynu.net/3ds/rop?GW17567.dat&Launcher.dat`
   * `http://go.gateway-3ds.com/`
   * `http://www.reboot.ms/3ds/load.html?Launcher.dat`               
   **Probiert falls notwendig alle URL's aus!**
   (Decrypt9 startet jetzt!)
3. Geht auf `SysNAND Options > SysNAND BACKUP / Restore... > NAND Backup`
4. Drückt `A` zum starten von dem Backup
5. Ist das Backup fertig, kopiert falls Ihr Gateway nutzen möchtet         
   mit BS9 die Launcher.DAT wieder auf die Speicherkarte von:       
   `FUER-DIE-SPEICHERKARTE\Launcher.DAT` (Datei überschreiben)            

### B - NAND BACKUP (HBL)

_Für Firmware 9.0-XX bis 11.3-XX_

1. Startet [HBL](https://github.com/LioMajor/Guide-v3/wiki/HBL-starten)
2. Führt als erstes `UDSPLOIT` aus
3. Wenn der erfolgreich durchgelaufen ist drückt die `START` Taste
4. Zurück im HBL `SAFEHAX` ausführen            
   (Es dauert einen Moment und der BootManager öffnet sich)          
   Sollte `[!] pm init failed!` angezeigt werden, kann bis                
   FW 11.2 anstelle `UDSPLOIT` `SAFEFAST` verwendet werden                       
5. Startet aus der Liste `GodMode9`
6. Geht auf `[S:] SYSNAND VIRTUAL` und drückt `A`
7. Scrollt runter auf `NAND.BIN` und drückt `A`
8. Wählt `Copy to 0:/gm9out` aus und wartet bis die Datei gesichert ist

### B - NAND BACKUP mit A9LH

1. Schaltet die Konsole ein und der BootManager öffnet sich                 
2. Startet aus der Liste `GodMode9`
3. Geht auf `[S:] SYSNAND VIRTUAL` und drückt `A`
4. Scrollt runter auf `NAND.BIN` und drückt `A`
5. Wählt `Copy to 0:/gm9out` aus und wartet bis die Datei gesichert ist

-------------------------------------------------

### C - Boot9Strap installieren (Flashkarte / MSET Exploit)

_Für Firmware 4.X oder 6.X_

1. Kopiert `Tools\SafeB9SInstaller\SafeB9SInstaller.nds`            
   auf die Speicherkarte von eurer NDS Flashkarte             
2. Startet die NDS Datei über die NDS Flashkarte         
3. Installiert je nach FW 4.X oder 6.X den passenden            
   MSET Exploit zu der vorhandenen Firmware           
4. Ruft den MSET Exploit nach Neustart der Konsole auf             
   (`System Einstellungen > Allgemeine Einstellungen >`              
   `Nutzereinstellungen > Nintendo DS Nutzereinstellungen`)
   (Safe B9S Installer startet jetzt!)
5. Nachdem der `Safe BS9 Installer` alle Checks erfolgreich abgeschlossen             
   hat, muss der abgebildete Tastencode eingegeben werden zur Installation.  

### C - Boot9Strap installieren (Browser)

_Für Firmware 4.0-XX bis 8.1-XX_

1. Überschreibt die `Launcher.DAT` auf der Speicherkarte           
   mit der von `TOOLS\SafeB9SInstaller\Launcher.dat`         
2. Öffnet eine der folgenden URL's um Safe BS9 Installer zu starten
   * `https://dukesrg.github.io/?SafeB9SInstaller.dat`
   * `http://dukesrg.dynu.net/3ds/rop?GW17567.dat&Launcher.dat`
   * `http://go.gateway-3ds.com/`
   * `http://www.reboot.ms/3ds/load.html?Launcher.dat`               
   **Probiert falls notwendig alle URL's aus!**
   (Safe B9S Installer startet jetzt!)
3. Nachdem der `Safe BS9 Installer` alle Checks erfolgreich abgeschlossen             
   hat, muss der abgebildete Tastencode eingegeben werden zur Installation.          
4. Ist die Installation fertig, kopiert falls Ihr Gateway nutzen möchtet         
   mit BS9 die Launcher.DAT wieder auf die Speicherkarte von:       
   `FUER-DIE-SPEICHERKARTE\Launcher.DAT` (Datei überschreiben)   

### C - Boot9Strap installieren (HBL)

_Für Firmware 9.0-XX bis 11.3-XX_

1. Startet [HBL](https://github.com/LioMajor/Guide-v3/wiki/HBL-starten)
2. Führt als erstes `UDSPLOIT` aus
3. Wenn der erfolgreich durchgelaufen ist drückt die `START` Taste
4. Zurück im HBL `SAFEHAX` ausführen            
   (Es dauert einen Moment und der BootManager öffnet sich)            
   Sollte `[!] pm init failed!` angezeigt werden, kann bis                
   FW 11.2 anstelle `UDSPLOIT` `SAFEFAST` verwendet werden                       
5. Startet aus der Liste `Safe BS9 Installer`
6. Nachdem der `Safe BS9 Installer` alle Checks erfolgreich abgeschlossen             
   hat, muss der abgebildete Tastencode eingegeben werden zur Installation.               

### C - Boot9Strap installieren mit A9LH

1. Schaltet die Konsole ein und der BootManager öffnet sich           
   Sollte die Konsole den sysNAND starten, kann es daran liegen               
   das die **_arm9loaderhax.bin_** wo anders auf der Speicherkarte             
   erwartet wird, z.B. als **_\a9lh\bootmanager\bootctr9.bin_**            
2. Startet aus der Liste `Safe BS9 Installer`
3. Nachdem der `Safe BS9 Installer` alle Checks erfolgreich abgeschlossen             
   hat, muss der abgebildete Tastencode eingegeben werden zur Installation.     

BS9 wurde installiert und ist einsatzbereit nach Neustart der Konsole!

Sollte die Installation fehlschlagen und die Konsole nicht mehr booten,             
wird ein HardwareMOD oder NTRBOOTHAX (NDS Flashkarte) benötigt             
um das zu beheben!        

Weiter geht es mit: [BS9 Installation - Part 2](https://github.com/LioMajor/Guide-v3/wiki/BS9-Installation-Part-2)