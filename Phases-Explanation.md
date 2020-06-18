# Introduction

We split the powerGate Projects into multiple phases this ensures that:
+ We control the project 
+ We have different milestones 
+ Set specific expectations for the customer and us

## Explanation


### Before the project is ordered

Project Team joins with the sales team the customer meeting where he shows the workflow:
 + In order to make a better solution purpose and a more accurate estimation

### When the project "starts"


#### Initialize-Phase

1. Customer/Reseller gets notified about the Contacts
1. Github repository created _([automatic with a script](https://github.com/coolOrangeProjects/PowerShell.Extensions/blob/e3ca1472947dbb4a6937436a6aab67193c243b0c/Others/Automated%20Repository%20Creation/createGithubRepository.ps1#L3))_ which copies from the Labs: Code, Wiki, Issues and Projects
3. Azure pipeline and the release pipeline is created
4. Next steps: https://github.com/coolOrangeLabs/powerGateTemplate/issues/112

#### Optional: Other programmings-merge Phase

Depending on the answers for the issue below, we first make other customizations compatible in order to have a clean start:
+ https://github.com/coolOrangeLabs/powerGateTemplate/issues/113

#### Configuration-Phase

1.	Fragenkatalog showed to the customer in a meeting on the test environment
2.	The properties in the GUI and transfer are extended
1.	ERP Number is simple -> manual text or generated from ERP automatically
2.	Only properties from Material, BOMs and Documents -> NO Auftrags Bom, LieferantenService .. this is included in the business phase
3.	GUI:
1.	If customer wants LieferantenService then fill the combobox with a fix list
4.	Change "_PartNumber" everywhere with the new Vault File UDP for the ERP Number
5.	Adapt the powerGateConfigurationTemplate.xml
6.	Fix Lists are OK
7.	List values from ERP are part of business logic phase
3.	This phase includes NO validations NO powershel logic
4.	When finished, coolOrange makes a DEMO presentation and explains if the workflow makes sense.
5.	New API requirements must be communicated to the ERP Team
5.	Integration-Phase in Wiki
1.	Customer confirms the phase by this document
6.	Business Logic-Phase
1.	Meeting with the customer to show us the current workflow to create a ERP BOM
1.	We define the topics for the project based on the current workflow
2.	The customer confirms the topics what we are going to work on. If something else arrives this will change budget and schedule. Possible topics:
1.	Materials
1.	Number generation
2.	Validations
2.	Drawings in ERP
1.	ERP systems which supports this: SAP, ProAlpha and ??
3.	Boms
1.	Raw materials
2.	Auftrags-Project BOM
3.	AutoCAD
4.	PDF + DXF export
1.	Styling
5.	ERP writing to Vault
1.	We should try to avoid writing back to Vault -> Ensure customer understands ERP Information must not be maintained inside Vault
3.	Very first implementation is the number generator
1.	The preview of the next number should not be implemented, since more effort, not big benefit and potential errors (events)
4.	Validations are implemented (mandatory fields..)
7.	Go-Live-Phase

