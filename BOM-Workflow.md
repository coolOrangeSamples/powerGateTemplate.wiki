# Bill of material workflow

Here we will show you how to:
1. Verify all items included in the BOM
1. Fix all situations of the item
1. Create a new ERP BOM

### Requirments

For Vault files:
+ the Inventor **structured** BOM is transferred to the ERP with consideration of the 'phantom', 'reference', 'purchase' and 'Inseparable' parts

For Vault items:
+ the article BOM is used and transferred to the ERP with consideration of switched off/deactivated rows.
Questions

### powerGate BOM Dialog

This dialog is a standard of our coolOrange product powerGate and the [official documentation can be found here](https://www.coolorange.com/wiki/doku.php?id=powergate:bom_window)

## Verify all items included in the BOM

1. Click on an assembly in Vault
1. Click on the tab "ERP BOM"
1. The "ERP: Bill of Material" dialog will appear
1. Hit the "BOM Transfer.." Button
1. The [BOM Dialog](https://www.coolorange.com/wiki/doku.php?id=powergate:bom_window) will show the Inventor structured BOM
1. Click on the "Items" tab
1. Click on "Check" to verify if all items are in the correct state for using it in the ERP BOM
1. If items are on "Error" state, then hover with the mouse on the error icon and fix it manually

#### Example after pressing "Check".
![check_items](https://user-images.githubusercontent.com/36075173/51521881-33e9db80-1e28-11e9-9d16-913d630970cd.png)

### Fix all situations of the item

1. After verifying all items included in the BOM
1. Click on "Transfer" to fix states in "New" and "Different"
1. If not "Error" then the items are ready for transfer its BOM

---

original

## Parts list

### Check

`Different` is displayed if the following properties are different:

| Vault Property | {ERP} Property |
| - | - |
| Bom_Quantity | Quantity |


### Transfer

The mapping for automatically generated BOMs in {ERP} is as follows:

#### BOM header
| Vault Property | {ERP} Property | 
| - | - |
| _Number | Code |

#### Bom Rows
| Vault Property | {ERP} Property | 
| - | - |
| _Number | Code |
| _Number _(from parent)_ | ParentNumber|
| Bom_Position | LineNum |
| Bom_Quantity | Quantity |
| _Description | LineText |