#Commands

#Query Language

>COMMAND := **[PRINT](#print-command)** | **[INSERT](#Insert-command)** | **[UPDATE](#Update-command)** | **[DELETE](#Delete-command)** | **[EXECUTE](#Execute-command)**

## Print Command

## Insert Command


### Definition

>INSERT := 'insert' 'type' **TYPE** 'set' **UPDATE_ATTRIBUTE**

### Example

Insert a new Invoice and set the Name and Crosstotal:

>*insert type* Sales_Invoice *set* Name = "001-00001", CrossTotal = 180.00


## Update Command
### Definition

>UPDATE := 'update' **OBJECT** 'set' **UPDATE_ATTRIBUTE**

#### Example
Update the Object with OID 124.879 and set the Attribute Code to 22.

>*update* 124.879 *set* Code=22

## Delete Command

## Execute Command