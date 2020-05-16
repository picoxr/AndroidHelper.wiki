### void registerWifiReceiver()  
Register the receiver for Wi-Fi status broadcast.
**parameter:**  
null  
**return:**  
null 

### void unregisterWifiReceiver()  
Log out the receiver for Wi-Fi status broadcast.
**parameter:**  
null  
**return:**  
null 

### String getConnectedWifiSSID()  
View the name of Wi-Fi connection.          
**parameter:**  
null  
**return:**  
Name of connected Wi-Fi, e.g. zi1024  

### String getWifiMac()  
Get MAC address of connected Wi-Fi.          
**parameter:**  
null  
**return:**  
Wi-Fi MAC address, e.g. 0a:22:86:2A:22:E7  

### String getWifiIpAddress()  
Get Wi-Fi IP address.      
**parameter:**  
null  
**return:**  
Wi-Fi IP address, e.g. 192.168.0.100  

### void connectWifi(String ssid,String password)🔴  
Connect to Wi-Fi.          
**parameter:**  
ssid: SSID of Wi-Fi to be connected;
password: password of Wi-Fi to be connected.  
**return:**  
null   

### void connectWifiWithStaticIP(String ssid,String password,String ip,String gateway,String dns)  
Set static IP.          
**parameter:**  
ssid: SSID of Wi-Fi to be connected;
password: password of Wi-Fi to be connected;
ip: customized static IP;
gateway: customized gateway;
dns: customized dns.
**return:**  
null  