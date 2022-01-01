### **Adding a new command.**<br>
```
!add !(command name) (text)
    e.g. !add !test This is a test
```
### **Change a saved command**<br>
```
!edit !(command name) (text)
    e.g. !edit !test This is a new text
 ```
### **Removal of a saved command.**<br>
```
!del !(command name)
    e.g. !del !test
```
### **Internal commands**
> These commands can only be triggered by moderators or the streamer
```
!madd !(command name) (text)
    e.g. !madd !test This is a test
```
```
!medit !(command name) (text)
    e.g. !medit!test This is a new text
```
```
!mdel !(command name)
    e.g. !mdel !test
```
## **Counter commands**

### **Create a new counter**
```
!addcounter <name> [increase] [start value]
    e.g. !addcounter tree 1 0
```
**Then a normal command can be created with Counter**<br>
```
!add !test ... ... {counter: tree}... ...
    e.g. !add !test this is the {counter: tree}test
```
### **Change a Counter**
```
!editcounter <name> inc (number)
    e.g. !editcounter inc tree 1
```
> Changes who the counter increases by
```
!editcounter <name> val (number)
    e.g. !editcounter val tree 1
```
> Changes the counter number to the entered value
### **Delete a counter**
```
!delcounter <name>
    e.g. !delcounter tree
```
## **Transfer function**
```
!transfer (name of command)
    e.g. !transfer !test
```
>**To move a command from the Public Custom Command (all users) <br> to the internal area (moderators only) and the other way around**