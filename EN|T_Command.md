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
```
!cadd !(command name) (text)
    e.g. !cadd !test This is a test
```
```
!cedit !(command name) (text)
    e.g. !cedit!test This is a new text
```
```
!cdel !(command name)
    e.g. !cdel !test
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
## **Rename function**
> transfers the watchtime from the old to the new name
```
!rename (oldname)
    e.g. !rename blizzor96
```
>**To move a command from the Public Custom Command (all users) <br> to the internal area (moderators only) and the other way around**