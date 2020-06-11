# Bill of material workflow

Here we will show you:
1. The requirements of a Vault BOM
1. What information is transferred
1. The powerGate BOM Dialog
1. The [[items workflow|BOM-Workflow-Items]]
1. The [[boms workflow|BOM-Workflow-Boms]]

### Requirments

The basics:
+ The `structured` BOM must be enabled with Inventor inside the assemblies
+ It is very important the Vault files have been **checked-in with Inventor** in this way its guaranteed that the CAD BOM is fully stored in Vault!
  + Autoloader, Drag&Drop or other migrations can cause troubles!!

### Explaination

For Vault **files**:
+ The Inventor **structured** BOM is transferred to the ERP with consideration of the 'phantom', 'reference', 'purchase' and 'Inseparable' parts
+ AutoCAD BOMs are very limtited:
  + Only without XRefs
  + The BOM Properties must be named the same as in Inventor

For Vault **items**:
+ The article BOM is used and transferred to the ERP with consideration of switched off/deactivated rows.
Questions

### powerGate BOM Dialog

This dialog is a standard of our coolOrange product powerGate and the [official documentation can be found here](https://www.coolorange.com/wiki/doku.php?id=powergate:bom_window)
