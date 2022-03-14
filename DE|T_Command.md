## **Command hinzufügen | editieren | entfernen**

### **Hinzufügen eines neuen Commands.**<br>
```
!add !(Befehlsname) (Text)  
    z.B !add !test Das ist ein Test
```
### **Ändern eines eingespeicherten Commands**<br>
```
!edit !(Befehlsname) (Text)  
    z.B !edit !test Das ist ein neuer Text 
```     
### **Entfernen eines eingespeicherten Commands.**<br>
```
!del !(Befehlsname)
    z.B !del !test
```
### **Interne Befehle**
> Diese Befehle können nur von Moderatoren oder dem Streamer getriggert werden
```
!madd !(Befehlsname) (Text)  
    z.B !madd !test Das ist ein Test
```
```
!medit !(Befehlsname) (Text)  
    z.B !medit !test Das ist ein neuer Text 
```     
```
!mdel !(Befehlsname)
    z.B !mdel !test
```
## **Counter Befehle**

### **Erstellen eines neuen Counters**
```
!addcounter <name> [erhöhung] [startwert]
    z.B !addcounter baum 1 0
```
**Dann kann ein normaler Befehl mit Counter erstellt weden**<br>
```
!add !test ... ... {counter:baum}... ...
    z.B !add !test das ist der {counter:baum}Test
```
### **Ändern eines Counters**
```
!editcounter <name> inc (zahl)
    z.B !editcounter inc baum 1 
```
> Ändert den wert um den sich der Counter erhöht
```
!editcounter <name> val (zahl)
    z.B !editcounter val baum 1 
```
> Ändert die Counterzahl auf den eingegebenen Wert
### **Löschen eines Counters**
```
!delcounter <name>
    z.B !delcounter baum
```
## **Transfer Funktion**

```
!transfer (name vom command)
    z.B !transfer !test
```
> **Um einen Command vom Public Custom Command (alle Nutzer) <br> in den internen  Bereich (nur Moderatoren) zu verschieben 
und anders rum**