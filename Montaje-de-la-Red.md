Para realizar el montaje de la red es importante configurar cada uno de los dispositivos de la siguiente manera:

### Internet
* Ethernet6 -> Cable
* Cable: Coaxial7

### Home Router
* Setup
  1. Static DNS 1: 192.168.2.1
  2. Save Settings
* Interface -> Wireless
  1. SSID: Fernando Perez
  2. Authentication -> WPA2-PSK
  3. PSK Pass Phrase: Perez123
* Interface -> Internet
  1. IP Configuration: DHCP

### Disneyplus Server
* IP Configuration 
  1. "Static"
  2. IPv4 Address: 192.168.2.1
  3. DNS Server: 192.168.2.1
  4. IPv6: "Static"
* HTTP -> On
* HTTPS -> On
* DHCP
  1. Service -> On
  2. Conectar por cable a internet
* DNS
  1. Name: disneyplus.com
  2. Address: 192.168.2.1
  3. "Add"


### PC Perez Family
* IP configuration -> DHCP
* IPv6 configuration -> Static
* Conectar al router con cable de cobre

### Laptop Fernando
* Physical
   1. Apagar laptop
   2. Retirar tarjeta NIC
   3. Instalar modulo WPC300N
* PC Wireless Connect
   1. Selecciona Fernando Perez
   2. Digitar contraseña Perez123
* IP configuration -> DHCP
* IPv6 configuration -> Automatic

### Smartphone
* Wireless0
  1. Port Status -> On
  2. SSID: Fernando Perez
  3. Autentication -> WPA2-PSK
  4. PSK Pass Phrase: Perez123

