
## Bom Header

powerGate mask | Vault UDP| Inventor iProperty | Plugin field | API field | Notes|
-- | -- | -- | -- | -- | --
Number | Part Number | Part Number| Number | Number| 
Description | Description| Description | Description |Description| 
State| State| State| State|State| 
UnitOfMeasure| UnitOfMeasure| UnitOfMeasure| UnitOfMeasure|UnitOfMeasure| 
ModifiedDate| ModifiedDate| ModifiedDate| ModifiedDate|ModifiedDate|  This is a Date Field, Format DD/MM/YYYY


## Bom Row

powerGate mask | Vault UDP| Inventor iProperty | Plugin field | API field | Notes|
-- | -- | -- | -- | -- | --
Not displayed | Part Number of the parent| Part Number of the parent| ParentNumber| ParentNumber| 
Number | Part Number | Part Number| ChildNumber| ChildNumber| 
Position | - | Position _(directly from the CAD BOM)_ | Position |Position |  This is a integer
Type | Type | Type | Type |Type| 
UnitOfMeasure| UnitOfMeasure| UnitOfMeasure| UnitOfMeasure|UnitOfMeasure| 
Description | Description| Description | Description |Description| 
ModifiedDate| ModifiedDate| ModifiedDate| ModifiedDate|ModifiedDate|  This is a Date Field, Format DD/MM/YYYY

## Raw materials

powerGate mask | Vault UDP| Inventor iProperty | Plugin field | API field | Notes|
-- | -- | -- | -- | -- | --
/ | Raw Material | Raw Material| | | Inventor: Used when click "Insert raw material.." </br > Vault: Used in BomDialog
/ | Raw Quantity| Raw Quantity| | | Inventor: Used when click "Insert raw material.." </br > Vault: Used in BomDialog