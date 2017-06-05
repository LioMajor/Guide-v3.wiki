**Ich habe eine neue Speicherkarte und will die alte übernehmen:**    

Wer keinen emuNAND besitzt, kann seine Speicherkarte nach               
formatieren 1:1 kopieren. Siehe [Speicherkarte formatieren](https://github.com/LioMajor/Guide-v3/wiki/Speicherkarte-formatieren).

1. Verbindet eure alte Speicherkarte mit dem PC
2. Kopiert den gesammten Inhalt auf den PC
3. Startet das 3ds MultiNAND Tool
4. Stellt sicher das die richtige Speicherkarte ausgewählt ist
5. Wählt aus welchen NAND (Number) ihr sichern wollt (per Default 1)
6. Drückt auf `Extract NAND`
7. Legt Speicherort und Namen fest und drückt `Speichern`
8. Schliest das 3ds MultiNAND Tool
9. Verbindet die neue Speicherkarte mit dem PC
10. Startet das 3ds MultiNAND Tool
11. Stellt sicher das die richtige Speicherkarte ausgewählt ist
12. Wählt aus welchen NAND (Number) ihr injezieren wollt (per Default 1)
13. Drückt auf `Inject emuNAND`
14. Wählt den gesicherten emuNAND aus
15. Ist der NAND injeziert, kopiert die gesicherten Dateien zurück

Ist der 'emuNAND' wiederhergestellt, ist die neue Speicherkarte    
einsatzbereit. Das Backup kann gesichert oder gelöscht werden.
  
Die ***alte*** Speicherkarte hat noch den 'emuNAND',    
mit 'HP USB SD FORMAT TOOL' lässt sich dieser    
entfernen!   

**WICHTIG wenn man sys und emuNAND trennen will!**

Beim System formatieren des 3DS wird die ID die in den Ordnernamen steckt neu ausgewürfelt.    
Also das ->`Nintendo 3DS\ Ordner mit langer Zeichenkette \ Ordner mit langer Zeichenkette`<-    

Sind _sys_ und _emuNAND_ getrennt, hat man sogar 2 Unterordner mit verschiedenen ID's   
im _Nintendo 3DS_ Ordner.   

**Je nachdem ob _sys_ oder _emuNAND_ formatiert wird, verliert man dessen sämmtliche**    
**Installationen und Zugriff auf Spielstände!!!**

> Ist das formatieren notwendig, sollte man die Spielstände exportieren über ein Savegame    
> Tool wie z.B. JK Savegame Manager oder SaveDataFiler und auslagern auf den PC.

Die Spiele selber lassen sich neu installieren, aber die    
Saves wären sonst verloren ohne vernünftiges Backup!!!

Das Backup/wiederherstellen der SD Karte ist nur erfolgreich wenn         

A) System nicht formatiert wird oder           
B) der jeweilige NAND wieder eingesetzt wird.