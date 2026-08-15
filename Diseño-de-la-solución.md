## La topología que armamos
 
Nuestra red tiene tres partes:
**La casa de los Smith.** Tres computadores conectados por cable a un switch, y un punto de acceso que da WiFi al portátil y al celular. Todo se conecta a un router.
 
**Internet.** Lo representamos con el objeto Cloud-PT de Packet Tracer. Entre el router de la casa y la nube pusimos un cable módem, igual que en una casa real.
 
**El centro de datos de Netflix.** Un router de entrada y un servidor donde está la página web.

---
 
## Por qué elegimos topología en estrella
 
Una topología es la forma en que se organizan los dispositivos de una red. Elegimos la **estrella**, donde todos los equipos se conectan a un punto central (el switch), porque:
 
- Si un computador falla, los demás siguen funcionando. En cambio, en las topologías de bus y anillo todos comparten un mismo cable, así que un daño ahí deja a todos sin conexión [1].
- Es fácil agregar dispositivos nuevos sin tocar los que ya están.
- Es la forma en que están armadas las redes de las casas hoy en día.
No usamos topología en malla —donde todos se conectan con todos— porque para una casa con cinco dispositivos sería demasiado cable y demasiado costo sin ningún beneficio real.
 
---
 
## Tipos de red que usamos
 
### LAN (red de área local)
Es la parte cableada de la casa: los tres computadores y el switch. Cubre solo la vivienda.
 
### WLAN (red de área local inalámbrica)
Es lo mismo pero por WiFi: el punto de acceso, el portátil y el celular.
 
### WAN (red de área amplia)
Es el enlace largo que conecta la casa con el centro de datos de Netflix, pasando por Internet.
 
> **Decisión importante:** la LAN y la WLAN están en la misma red, porque conectamos el punto de acceso al switch. Así los dispositivos con cable y los de WiFi pueden verse entre sí y comparten el mismo servicio que reparte las direcciones IP.
 
---
 
## Los dispositivos y qué hace cada uno
 
**Switch (Cisco 2960)**
Conecta los computadores con cable. Cuando le llega información, sabe a cuál computador entregársela.
 
**Punto de acceso**
Convierte la señal del cable en señal WiFi para el portátil y el celular.
 
**Router de la casa (Cisco 1941)**
Es el más importante de la casa. Hace tres cosas: reparte las direcciones IP, sirve de puerta de salida hacia Internet, y decide por dónde mandar la información.
 
**Cable módem**
Convierte la señal del router al tipo de señal que usa el proveedor de Internet.
 
**Nube (Cloud-PT)**
Representa Internet. No simulamos todos los equipos reales del mundo, solo el hecho de que hay un camino entre la casa y Netflix.
 
**Router de Netflix (Cisco 1941)**
Recibe la información que viene de Internet y la entrega al servidor.
 
**Servidor**
Guarda la página web de Netflix y también traduce el nombre `netflix.com` a una dirección numérica.
 
**Computadores, portátil y celular**
Los dispositivos que usa la familia.
 
---
 
## Arquitectura
 
La red funciona bajo el modelo **cliente-servidor**: los dispositivos de la familia son los clientes, que piden información, y el servidor de Netflix es quien la entrega. Esta forma de organizar los servicios es la base de todas las páginas web [2].
 
---
 
**Siguiente:** [[Direccionamiento IP]]