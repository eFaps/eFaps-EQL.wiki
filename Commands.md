#Commands

#Query Language

>COMMAND := **[PRINT](#print-command)** | **[INSERT](#insert-command)** | **[UPDATE](#update-command)** | **[DELETE](#delete-command)** | **[EXECUTE](#execute-command)**

## Print Command

## Insert Command


#### Definition

>INSERT := 'insert' 'type' **[TYPE](#type)** 'set' **UPDATE_ATTRIBUTE**

#### Example

Insert a new Invoice and set the Name and Crosstotal:

>*insert type* Sales_Invoice *set* Name = "001-00001", CrossTotal = 180.00


## Update Command
#### Definition

>UPDATE := 'update' **OBJECT** 'set' **UPDATE_ATTRIBUTE**

#### Example
Update the Object with OID 124.879 and set the Attribute Code to 22.

>*update* 124.879 *set* Code=22

Update the Object with OID 124.879 and set values for the Attributes Code, Name and Level.
>*update* 124.879 *set* Code=\"asdsd\", Name=\"asdaddds\",Level=\"welt\"

## Delete Command

## Execute Command

## Parts

### TYPE
Name of a type from eFaps like 'Sales_Invoice', 'Admin_User_Person' etc.
>TYPE := ('A'..'Z') ('a'..'z' | 'A'..'Z' | '_')*


