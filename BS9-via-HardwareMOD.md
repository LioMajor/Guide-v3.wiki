**Für diesen Teil müsst Ihr bereits einen HardwareMOD installiert haben!**

1. Ladet euch das HardwareMOD Pack herunter: [v1.0](https://mega.nz/#!rMUmFIDJ!2XXfHaZCS-Z4GzbeSkwxDxLojR-4khCh_OsTGBMGKmo)
2. Entpackt das HardwareMOD Pack (winrar5 benötigt!)
3. Verbindet eure Konsole mit dem PC über den HardwareMOD               
   (Wenn der PC ein Laufwerk erkennt, abbrechen klicken! **NICHT FORMATIEREN!**)           
4. Startet `win32diskimager` und wählt das Laufwerk der Konsole aus
5. Sichert die `nand.bin` mit `read` in den `Backup` Ordner von dem HardwareMOD               
   Pack (ggf. muss der Pfad und Name von Hand eingegeben werden)               
6. Ist die Datei fertig erstellt auf euren PC, kopiert diese in den `Patch`           
   Ordner (Das Tool erstellt kein Backup, daher **nicht verschieben**!!!)        
7. Kopiert die passende `.firm` Datei zu eurer Firmware in den `Patch` Ordner
8. Benennt die Datei um in `current.firm`
9. Mit ausführen von `install-b9s.exe` (install-b9s.py MAC/Linux)         
   wird jetzt BS9 in den Nand injeziert.              
10. Wenn die Datei `NAND-patched.bin` erstellt wurde, gebt die in
    `win32diskimager` an und mit `write` wird diese geschrieben.
    (ggf. muss der Pfad und Name von Hand eingegeben werden)

Sichert euch den gesammten `HardwareMOD` Ordner damit Ihr die Daten nicht verliert!

Weiter geht es mit: [BS9 Installation Part 1 Punkt A](https://github.com/LioMajor/Guide-v3/wiki/BS9-Installation-Part-1) (Punkt B bis C kann übersprungen werden!)