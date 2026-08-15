Una dirección IP es como la dirección de una casa: sin ella, la información no sabría a quién llegar. Dividimos la red en tres partes, cada una con su propio rango de direcciones.
 
---
 
## Las tres redes
 
### Casa de los Smith
- **Red:** `192.168.1.0`
- **Máscara:** `255.255.255.0`
- El router tiene la dirección `192.168.1.1`
- Los dispositivos de la familia reciben desde la `.2` en adelante, de forma automática
### Enlace entre los dos routers
- **Red:** `200.1.1.0`
- **Máscara:** `255.255.255.252`
- Router de la casa: `200.1.1.1`
- Router de Netflix: `200.1.1.2`
### Centro de datos
- **Red:** `10.0.0.0`
- **Máscara:** `255.255.255.0`
- Router de Netflix: `10.0.0.1`
- Servidor: `10.0.0.10`
---
 
## Por qué tomamos estas decisiones
 
### La máscara del enlace entre routers es distinta
 
Usamos `255.255.255.252`, que solo permite dos direcciones. Eso es exactamente lo que necesita un enlace donde solo hay dos equipos conectados.
 
Si hubiéramos usado una máscara normal, estaríamos reservando 254 direcciones para usar solo 2.
 
### El servidor tiene dirección fija y los demás no
 
Los dispositivos de la familia reciben su dirección automáticamente, porque se conectan y desconectan todo el tiempo.
 
El servidor, en cambio, siempre debe tener la misma dirección: si cambiara, nadie podría encontrarlo cuando escriba `netflix.com`.
 
---
 
## Cómo lo verificamos
 
Con el comando `show ip interface brief` revisamos que cada router tuviera sus direcciones bien puestas y sus puertos activos.
---
 
**Siguiente:** [[Servicios y protocolos]]