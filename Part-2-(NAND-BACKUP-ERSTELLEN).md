**Zur Sicherheit mit ein Backup von dem NAND besteht,                
erstellen wir hier jetzt eine Sicherheitskopie ('NAND.BIN')!**              

Per Software geht dies bis Firmware 11.3, darüber              
hinaus wird ein HardwareMOD benötigt dazu!                

## Backup ohne bestehender CFW oder A9LH erstellen

1. Startet [HBL](https://github.com/LioMajor/Guide-v3/wiki/HBL-starten)
2. Führt als erstes `UDSPLOIT` aus
3. Wenn der erfolgreich durchgelaufen ist drückt die `START` Taste
4. Zurück im HBL `SAFEHAX` ausführen            
   (Es dauert einen Moment und der BootManager öffnet sich)            
5. Startet aus der Liste `GodMode9`
6. Geht auf `[S:] SYSNAND VIRTUAL` und drückt `A`
7. Scrollt runter auf `NAND.BIN` und drückt `A`
8. Wählt `Copy to 0:/gm9out` aus und wartet bis die Datei gesichert ist

## Backup mit bereits installierten A9LH

1. Schaltet die Konsole ein und der BootManager öffnet sich
2. Startet aus der Liste `GodMode9`
3. Geht auf `[S:] SYSNAND VIRTUAL` und drückt `A`
4. Scrollt runter auf `NAND.BIN` und drückt `A`
5. Wählt `Copy to 0:/gm9out` aus und wartet bis die Datei gesichert ist

Weiter geht es mit Part 3: [Boot9Strap installieren](https://github.com/LioMajor/Guide-v3/wiki/Part-3-(Boot9Strap%20installieren))