### Error: Connection to ".../coolOrange/ErpService" could not be established!!!
![image](https://user-images.githubusercontent.com/67685033/95969599-3a479480-0e0f-11eb-921a-d8951454040d.png)
The shown error is thrown if the client cannot connect to the powerGate Server.

**Possible reasons:** 
* The most obvious reason is, that the powerGateServe service is not running on your server machine. Refer to this article to find out, how to start/stop the service.
* the URI to the powerGateServer service is not correct. The URI is displayed in the error message. You can change the URI in the file: "C:\ProgramData\coolOrange\powerGate\Modules\Communication.psm1"
