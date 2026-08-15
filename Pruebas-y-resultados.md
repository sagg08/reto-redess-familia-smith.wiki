Probamos la red por partes: primero lo más cercano y después lo más lejano. Así, si algo fallaba, sabíamos exactamente en qué tramo estaba el problema.
 
---
 
## Prueba 1 — Dentro de la casa
 
**Comando:** `ping 192.168.1.1` desde un computador
 
**Resultado:** los 4 paquetes respondieron sin pérdidas.
 
**Qué comprueba:** que el cableado, el switch y el router funcionan.
---
 
## Prueba 2 — Entre los dos routers
 
**Comando:** `ping 200.1.1.2` desde el router de la casa
 
**Resultado:** 80% de éxito, con un tiempo de respuesta de 11 a 15 milisegundos.
 
**Qué comprueba:** que el enlace por el módem y la nube funciona.
 
> **Dato interesante:** cuando probamos conectando los routers directamente, sin la nube, el tiempo de respuesta era de 0 milisegundos. Al poner el módem y la nube subió a 11-15. Eso muestra que la nube sí está agregando el retraso que tendría un enlace real de Internet.
---
 
## Prueba 3 — De la casa al servidor
 
**Comando:** `ping 10.0.0.10` desde un computador
 
**Resultado:**
 
```
Reply from 10.0.0.10: bytes=32 time=18ms TTL=126
Reply from 10.0.0.10: bytes=32 time=19ms TTL=126
```
 
**Qué comprueba:** que hay comunicación completa desde la casa hasta el servidor.
### Sobre el TTL
 
El TTL es un contador que trae cada paquete. Empieza en 128 y **cada router por el que pasa le resta uno**. Su función original es evitar que un paquete se quede dando vueltas para siempre si hay un error en la red [1].
 
Nuestro resultado muestra **TTL de 126**, lo que significa que el paquete pasó por **exactamente dos routers**: el de la casa y el de Netflix. Justo el camino que diseñamos.
 
Nos pareció importante porque no solo comprobamos que hubiera conexión, sino que verificamos el camino que realmente recorrió la información.
 
### Sobre los paquetes que se pierden
 
Los primeros paquetes aparecen como perdidos. **No es un error de la red.**
 
Antes de enviar el primero, cada equipo tiene que averiguar la dirección física del siguiente con ARP, y eso se demora lo suficiente como para que el paquete se venza. Del tercero en adelante ya funciona normal.
 
---
 
## Prueba 4 — Por nombre
 
**Comando:** `ping netflix.com`
 
**Qué comprueba:** que el DNS está funcionando, porque el nombre se tradujo correctamente a la dirección del servidor.

---
 
## Prueba 5 — El navegador
 
Abrimos el navegador del computador, escribimos `netflix.com` y la página cargó.
 
**Qué comprueba:** todo el proceso completo, desde la traducción del nombre hasta la entrega de la página.
---
 
**Siguiente:** [[Desafíos encontrados]]