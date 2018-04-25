This page is to help understand what the database tables are that we are using as well as the purpose of the individual columns.
## tblTransTemp Column Description
```
Tech: The name of the tech performing the move
Date: The date of the move
Tag: Pellissippi Asset tag "F number"
Model: The model number
From: The previous room
Previous: The previous owner's name
DeptFrom: The previous department
To: The number of the new room
New: The name of the new owner
NewOwnerPnum: The new owners Pellissippi "P number"
DeptTo: The new department
Notes: Notes
Instance: This number is used to identify which batch this belonged to.
InstanceID: This is a combo of the $Tag + $To + $Date
Submit: YES or NO bool which is set by the user via an Access Form
Hold: YES or NO bool which is set by the user via an Access Form
```

## Create the NEW tblUsers table
