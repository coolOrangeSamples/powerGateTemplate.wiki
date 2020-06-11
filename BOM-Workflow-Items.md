# Bill of material workflow: Items


Here we will show you how to:
1. Verify all items included in the BOM
1. Fix all situations of the item

**First, read the [[basics|BOM-Workflow]]!**

## Verify all items included in the BOM

1. Click on an assembly in Vault
1. Click on the tab "ERP BOM"
1. The "ERP: Bill of Material" dialog will appear
1. Hit the "BOM Transfer.." Button
1. The [BOM Dialog](https://www.coolorange.com/wiki/doku.php?id=powergate:bom_window) will show the Inventor structured BOM
1. Click on the "Items" tab
1. Click on "Check" to verify if all items are in the correct state for using it in the ERP BOM
1. If items are on "Error" state, then hover with the mouse on the error icon and fix it manually

For the [[items mapping, see here.|ERP-Item-Mapping]]

`Different` is displayed if the following properties are different:
+ Description

`Error` is displayed if the following properties are not set:
+ ToDo1 from Template (needs to replaced in the project)
+ ToDo2 from Template (needs to replaced in the project)

#### Example after pressing "Check".
![check_items](https://user-images.githubusercontent.com/36075173/51521881-33e9db80-1e28-11e9-9d16-913d630970cd.png)

### Fix all situations of the item

1. After verifying all items of the BOM _(above steps)_
1. Click on "Transfer" to the fix states in "New" and "Different" automatically
1. If not "Error" then the items are ready for transfer its BOM

Items with the state:
+ `New` are transferred with the [[items mapping, see here.|ERP-Item-Mapping]]
+ `New` are transferred with the [[items mapping, see here.|ERP-Item-Mapping]]

