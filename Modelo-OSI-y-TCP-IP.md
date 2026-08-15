# Modelo OSI y TCP/IP
 
El modelo OSI divide la comunicación en siete capas, cada una con una tarea. El modelo TCP/IP hace lo mismo pero agrupado en cuatro. Sirven para entender qué pasa en cada etapa cuando dos equipos se comunican.
 
---
 
## Las capas y qué pasa en nuestra red
 
| Capa OSI | Capa TCP/IP | Qué pasa en nuestro proyecto |
|---|---|---|
| 7 — Aplicación | Aplicación | El navegador pide la página con HTTP; antes, DNS traduce el nombre |
| 6 — Presentación | Aplicación | Se le da formato al contenido |
| 5 — Sesión | Aplicación | Se controla la conversación entre los dos equipos |
| 4 — Transporte | Transporte | TCP abre la conexión y se asegura de que nada se pierda |
| 3 — Red | Internet | IP pone las direcciones y los routers deciden el camino |
| 2 — Enlace | Acceso a red | Se arman las tramas con las direcciones físicas; ARP las averigua |
| 1 — Física | Acceso a red | La información viaja como señales por el cable o por el aire |
 
---
 
## Qué pasa cuando alguien escribe netflix.com
 
Con el modo simulación de Packet Tracer pudimos ver el orden real de lo que ocurre:
 
**1.** El dispositivo pide su dirección IP al router (DHCP).
 
**2.** Antes de enviar nada, usa ARP para averiguar la dirección física del router.
 
**3.** El navegador no sabe qué dirección corresponde a `netflix.com`, entonces le pregunta al servidor DNS, que le responde `10.0.0.10`.
 
**4.** El computador ve que esa dirección no está en su red, así que le entrega la información al router. El router consulta su tabla y la manda hacia el otro lado.
 
**5.** TCP establece la conexión con el servidor mediante tres mensajes de ida y vuelta.
 
**6.** Finalmente viaja la petición HTTP y el servidor responde con la página.
 
---
**Siguiente:** [[Pruebas y resultados]]
