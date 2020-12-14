# Bill of material workflow

Here we will show you:
1. The requirements of a Vault BOM
1. What information is transferred
1. The powerGate BOM Dialog
1. The [[items workflow|BOM-Workflow-Items]]
1. The [[boms workflow|BOM-Workflow-Boms]]
1. Troubleshooting common problems

### Requirements

Die Grundlagen:
+ Die `strukturierte` Stückliste muss mit Inventor in den Baugruppen aktiviert werden
+ Es ist sehr wichtig (!), dass die Vault-Dateien **mit Inventor eingecheckt wurden**. Auf diese Weise wird garantiert, dass die CAD-Stückliste vollständig in Vault gespeichert ist!
   + Autoloader, Drag & Drop oder andere Migrationen können Probleme verursachen !!


### Troubleshooting
![error](https://user-images.githubusercontent.com/66059728/85734869-a20d8e80-b6fd-11ea-8ecf-15ebad74b8cd.png)

Wenn im Stücklistendialog nur die Kopfzeile mit einer Fehlermeldung wie "Datei in Inventor auschecken und erneut einchecken" angezeigt wird:
1. Öffnen Sie die Datei in Inventor und gehen Sie nach links. 
1. Klicken Sie mit der rechten Maustaste auf den iam und wählen Sie Auschecken. 
   1. Stellen Sie sicher, dass alle Unterteile ausgechecked werden, und checken Sie sie **alle** erneut ein.

![inventor](https://user-images.githubusercontent.com/66059728/85734525-67a3f180-b6fd-11ea-8a96-f1a4a60905fb.png)

