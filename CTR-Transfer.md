Solltet Ihr kein Backup vom NAND haben um auf die vorherige Firmware Version               
zurück zu kehren, lässt sich ein CTR Transfer machen um wieder booten zu können.              

Sollte Ihr aus anderen Grund ein CTR Transfer machen wollen, werden zwar               
noch alle Dateien aus dem Nintendo3DS Ordner vorhanden sein, aber ohne die              
notwendigen Tickets wird der Inhalt nicht erkannt.            

Um die zu re-aktivieren benötigt man ticket.db, nnidsave.bin, friendsave.bin              
und seedsave.bin. Vor den Downgrade die Dateien exportieren um die nach den                  
CTR Transfer wieder zu importieren wenn mindestens 1x gebootet wurde vorher!             

### Der CTR Transfer mit Decrypt9

**EUR**

CTR 9.2 für den old3DS gibt es hier: [9.2](https://mega.nz/#!vAV2GBrB!yjSAb6KTPc0oArpI6lkMUCsNRAWjh8eDMaV6Yv2IV9I)                 
CTR 9.2 für den new3DS gibt es hier: [9.2](https://mega.nz/#!bMsmjYKB!BYzoeR9GB0AWa4thqa3r8YaVtUVJokNgTzju1uqQD6I)                 
CTR 11.2 für den new3DS gibt es hier: [11.2](https://mega.nz/#!6cUBTB7J!phzGwMquC-SOohUzbX8vll_GLTktNEGSc8t9gBZNf54)          
CTR 11.4 für den new3DS gibt es hier: [11.4](https://mega.nz/#!jZEwGLJJ!-pXNZD0ziLQ81-qljXfhltVbFmozw1D8dp_AdvxEHhA)           

1. Kopiert die passende CTR Transfer Dateien entpackt in den `Files9` Ordner auf             
   der Speicherkarte. `Firmware Version` `Region` `_ctrtransfer_` `Konsoltentyp`                 
   z.B. `9.2.0-20E_ctrtransfer_n3ds.bin` und `9.2.0-20E_ctrtransfer_n3ds.bin.sha`             
   E = Europe | n3ds = new3DS | o3ds = 2DS / old3DS                
2. Startet `Decrypt9`                 
3. Geht ja nachdem in welchen NAND installiert werden soll auf `SysNAND Options`            
   oder `EmuNAND Options` und dann `CTRNAND Transfer > Auto CTRNAND Transfer`                 
4. Stellt sicher das die richtige Datei angezeigt wird, und bestätigt mit `A`               
   eure Auswahl zum starten (Cursor hoch/runter zum Auswahl der Dateien).                   
5. Erstellt wenn er fragt ein Backup mit `A`               
   (Name kann mit den Cursor Tasten angepasst werden)                 
   **Falls notwendig, lässt sich das angelegte Backup wiederherstellen**         
6. Wartet bis der ctrtransfer eingespielt wurde                 
(Das kann einiges an Zeit dauern - SHA Prüfung und diverse Fixes!)                  

Wenn er fertig ist, wurde der CTR Transfer abgeschlossen.