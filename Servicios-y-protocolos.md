Un protocolo es un conjunto de reglas que permite que dos equipos se entiendan. Estos son los que configuramos y usamos.
 
---
 
## DHCP
 
**Dónde está:** en el router de la casa.
 
**Qué hace:** le da automáticamente una dirección IP a cada dispositivo que se conecta, junto con los demás datos que necesita para funcionar.
 
**Por qué lo necesitamos:** sin DHCP habría que configurar a mano cada computador, cada celular y cada visita que llegue a la casa. Con él, todo pasa solo [3].
 
Lo configuramos así:
 
```
ip dhcp pool LAN
 network 192.168.1.0 255.255.255.0
 default-router 192.168.1.1
 dns-server 10.0.0.10
```
---
 
## DNS
 
**Dónde está:** en el servidor de Netflix.
 
**Qué hace:** traduce el nombre `netflix.com` a la dirección `10.0.0.10`.
 
**Por qué lo necesitamos:** las personas recuerdan nombres, no números. El DNS es como el directorio telefónico de Internet [4].
---
 
## HTTP
 
**Dónde está:** en el servidor de Netflix.
 
**Qué hace:** entrega la página web al navegador cuando se la piden.
 
---
 
## Enrutamiento estático
 
**El problema:** cada router solo conoce las redes que tiene conectadas directamente. El router de la casa no sabía que existía la red del servidor, y el de Netflix no sabía que existía la de la casa.
 
**La solución:** le dijimos a cada uno por dónde mandar la información.
 
| Router | Le dijimos |
|---|---|
| De la casa | "Para llegar a la red `10.0.0.0`, envía a `200.1.1.2`" |
| De Netflix | "Para llegar a la red `192.168.1.0`, envía a `200.1.1.1`" |
 
**Por qué usamos rutas fijas y no automáticas:** existen protocolos que hacen que los routers aprendan solos los caminos, pero nuestra red es pequeña y solo tiene un camino posible. Usar uno de esos protocolos sería complicar sin necesidad [1].
 
---
 
## WiFi
 
Configuramos el punto de acceso con el nombre de red (SSID) **`casasmith`**, sin contraseña para simplificar las pruebas.
 
El portátil necesitó que le instaláramos una tarjeta inalámbrica; el celular ya la trae de fábrica.
 
---
 
## Otros protocolos que aparecen
 
**TCP** — establece la conexión antes de enviar los datos y se asegura de que lleguen completos y en orden.
 
**IP** — se encarga de que la información llegue de una red a otra.
 
**ICMP** — es el que usa el comando `ping` para comprobar si hay conexión.
 
**ARP** — cuando un equipo sabe la dirección IP del otro pero no su dirección física, ARP la averigua.
 
**Ethernet y 802.11** — las reglas de cómo viaja la información por cable y por WiFi.
 
---
 
**Siguiente:** [[Modelo OSI y TCP-IP]]