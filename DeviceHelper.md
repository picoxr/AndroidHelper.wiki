### String getPUIVersion()
Get PUI version of device.     
**parameter:**       
null    
**return:**       
PUI version, e.g. 3.4.0.

### String getDeviceType()
Get type of device.     
**parameter:**  
null    
**return:**  
Device type, e.g. Pico G2.

### String getSN()
Get serial number of device.     
**parameter:**    
null    
**return:**  
Serial number, e.g. PA7940MGD4120145B.

### void silentInstall(String apkpath, String packagename)
Install the application without user interaction.
**parameter:**    
apkpath: the path of the APK you want to install;    
packagename: the package name of your current application, not the package name of the application being installed.        
**return:**  
null

### void silentUninstall(String packagename)
Uninstall the application without user interaction.
**parameter:**  
packagename: package name of the application you want to uninstall.
**return:**  
null

### void killApp(String packagename)
Kill the application.
**parameter:**  
packagename: package name of the application you want to kill.
**return:**  
null

### void launch(String filePath)
Call WebVR browser to open the file 
**parameter:**  
filePath: the config file path.
**return:**  
null

### void goToApp(String packagename)
Start an application.    
**parameter:**  
packagename: package name of the application you want to open.
**return:**  
null

### void startVRShell(Int way, String args)
Launch Android 2D application.
2D applications that are launched using this interface have higher resolution than 2D applications that are normally launched, and can also use VR input methods.
**parameter:**  
way=0, laungh with ComponentName, args is an array of length 2 consisting of PackageName and ClassName;
way=1, launch with PackageName, args is an array of length 1 consisting of PackageName;
way=2, launch with Action, args is an array of length 1 consisting of Action.  
**return:**  
null


### String getAppsString()  
Get a name list of installed applications.       
**parameter:**  
null   
**return:**  
Name list of installed applications. 

### void registerHomeReceiver()  
Register the receiver for Home event broadcast.
**parameter:**  
null  
**return:**  
null  

### void unregisterHomeReceiver()  
Log out the receiver for Home event broadcast.
**parameter:**  
null  
**return:**  
null  

### void openRecenterApp()  
Adjust startup calibration application.     
**parameter:**  
null  
**return:**  
null  

### void installApp(String apkPath)  
Install the application. 
Unlike silentInstall interface, installApp will call up Android installation interface. 
Click "Install" button to complete the installation.
**parameter:**  
apkpath: the path of the APK you want to install.  
**return:**  
null  