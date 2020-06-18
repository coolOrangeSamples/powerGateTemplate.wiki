# Introduction

We split the powerGate Projects into multiple phases this ensures that:
+ We control the project 
+ We have different milestones 
+ Set specific expectations for the customer and us

## Explanation

Each phase is defined as a Github Project:
+ Every one includes an "Overview" issue which shows the current progress _([Example](https://github.com/coolOrangeLabs/powerGateTemplate/issues/112))_

#### Before the project is ordered

coolOrange _Project Team_ joins with the _Sales Team_ the customer meeting where he shows the current workflow:
 + In order to make a better solution purpose and a more accurate estimation


### Initialize-Phase

When the project is ordered then we start here.

1. Customer/Reseller gets notified about the Contacts
1. Github repository created _([automatic with a script](https://github.com/coolOrangeProjects/PowerShell.Extensions/blob/e3ca1472947dbb4a6937436a6aab67193c243b0c/Others/Automated%20Repository%20Creation/createGithubRepository.ps1#L3))_ which copies from the Labs: Code, Wiki, Issues and Projects
3. Azure pipeline and the release pipeline is created
4. Next steps: https://github.com/coolOrangeLabs/powerGateTemplate/issues/112

### Optional: Other programmings-merge Phase

Depending on the answers for the issue below, we first make other customizations compatible in order to have a clean start:
+ https://github.com/coolOrangeLabs/powerGateTemplate/issues/113

### Configuration-Phase

+ Current overview: https://github.com/coolOrangeLabs/powerGateTemplate/issues/124
+ Github project: https://github.com/coolOrangeLabs/powerGateTemplate/projects/2

#### What is included?

+ The ERP properties in the graphical user interface are changed:
  + Inventor and Vault "View ERP Item"
  + Inventor and Vault "Create/Update ERP Item"
  + Inventor and Vault "Link ERP Item":
    + Columns in the search results
    + Vault/Inventor Properties used for write back from ERP
+ List values in the graphical user interface:
  + Fix lists are OK
  + List values from ERP are part of business logic phase
+ ERP Item creation: The ERP Number is simple, manual text or generated from ERP automatically
+ Entities: Items, standard Bill of materials and Documents
  + If VendorService required, then we can integrate a fix list during the configuration phase

#### What is **not** included?

+ Customer number generation
+ ERP integration, the client will talk to a fake ERP
+ No custom ERP entities like order-BOM, project-BOM, vendor-service and the like
+ No validations
+ NO new PowerShell logic

#### Finished

+ coolOrange makes a DEMO presentation
+ New API requirements (new ERP fields) are communicated to the ERP Team


### Integration-Phase 

+ Current overview: https://github.com/coolOrangeLabs/powerGateTemplate/issues/142
+ Github project: https://github.com/coolOrangeLabs/powerGateTemplate/projects/3

#### What is included?

+ ERP Integration

#### Finished

+ Customer confirms the phase by [this document](https://teams.microsoft.com/l/file/1CD3DBD9-AF2C-4DC9-8835-0A3CEF4FC2B5?tenantId=2f975c6c-1264-471f-a313-47c70f0f58e4&fileType=docx&objectUrl=https%3A%2F%2Fcoolorange.sharepoint.com%2Fsites%2FProjects49%2FDocumenti%20condivisi%2FGeneral%2FAbnahmeprotokoll%20f%C3%BCr%20powerGate%20Konfigurationsphase.docx&baseUrl=https%3A%2F%2Fcoolorange.sharepoint.com%2Fsites%2FProjects49&serviceName=teams&threadId=19:e919cb3a2e944dfda4b9fc42ab295475@thread.skype&groupId=a149b8fc-571d-4fc4-bfb7-c2ba33d1e5b6)


### Business Logic

+ Current overview: https://github.com/coolOrangeLabs/powerGateTemplate/issues/143
+ Github project: https://github.com/coolOrangeLabs/powerGateTemplate/projects/4

#### What is included?

Go-Live relevant custom workflows what were defined in issue: https://github.com/coolOrangeLabs/powerGateTemplate/issues/111
+ TEMPLATE example: Number generation
+ TEMPLATE example: Validations
+ TEMPLATE example: ERP writing to Vault


#### What is not included?

+ After-Go-Live requirments
+ TEMPLATE example: The preview of the next number, since more effort and not big benefit and high risk of errors (events)

#### Finished

+ coolOrange makes a DEMO presentation

### Go-Live

### After Go-Live

