### void registerWifiReceiver()  
Register the receiver of Wi-Fi status broadcast.    

-----
### void unregisterWifiReceiver()  
Unregister the receiver of Wi-Fi status broadcast.

-----
### String getConnectedWifiSSID()  
Get the name of Wi-Fi connection.          
**return:**  
Name of connected Wi-Fi, e.g. zi1024  

-----
### String getWifiMac()  
Get the MAC address of connected Wi-Fi.          
**return:**  
Wi-Fi MAC address, e.g. 0a:22:86:2A:22:E7  

-----
### String getWifiIpAddress()  
Get Wi-Fi IP address.        
**return:**  
Wi-Fi IP address, e.g. 192.168.0.100  

-----
### void connectWifi(String ssid,String password) (*)  
Connect to Wi-Fi.          
**parameter:**  
ssid: SSID of Wi-Fi to be connected;
password: password of Wi-Fi to be connected.  

-----
### void connectWifiWithStaticIP(String ssid,String password,String ip,String gateway,String dns)  
Set static IP.          
**parameter:**  
ssid: SSID of Wi-Fi to be connected;
password: password of Wi-Fi to be connected;
ip: customized static IP;
gateway: customized gateway;
dns: customized dns.  

-----