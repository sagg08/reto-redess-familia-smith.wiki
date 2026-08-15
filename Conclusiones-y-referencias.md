---
 
## Conclusiones
 
**Sobre el diseño.** La topología en estrella funcionó bien para conectar dispositivos de distintos tipos —con cable y por WiFi— con un servicio que está en Internet, sin complicar demasiado la red.
 
**Sobre cómo probamos.** Ir de lo más cercano a lo más lejano nos ayudó mucho. Cuando algo fallaba, sabíamos en qué parte buscar en lugar de tener que revisar toda la red.
 
**Sobre lo que aprendimos de los datos.** El TTL nos enseñó que se puede verificar por dónde pasó la información, no solo si llegó o no llegó.
 
**Sobre lo que hay detrás.** Abrir una página web parece simple, pero involucra al menos cinco protocolos trabajando juntos en distintas capas. El modo simulación nos dejó ver todo eso, que normalmente uno nunca nota.
 
**Sobre el proceso.** Aprendimos más de los errores que de las partes que salieron bien a la primera. Entender por qué un comando no funcionaba nos hizo comprender la diferencia entre los tipos de puertos, algo que leyendo la teoría no se nos habría quedado igual.
 
---
 
## Declaración de uso de Inteligencia Artificial
 
### 1. Qué herramienta usamos
 
Usamos **Claude** (de Anthropic) durante el montaje en Cisco Packet Tracer.
 
### 2. Qué le preguntamos
 
Estas fueron las consultas principales que hicimos:
 
- "Necesito hacer un laboratorio de Cisco para mi materia de redes y comunicación de datos, esto es lo q llevo montado, pero necesito que me ayudes a resolver errores y aconcejarme la mejor manera de configurar la red domestica paso a paso entendiendo qué es lo que estamos haciendo."
- "No tengo experiencia, es mi primera vez, así que necesito que seas específico con las instrucciones y explicaciones de los conceptos no tan avanzadas."
- "Tengo estos routers disponibles" (con captura de los modelos)
- "Me salió esto en la pestaña de CLI" (con captura del error)
- "Me arrojó invalid marker" (varias veces, con capturas)
- "No me salen esos campos de texto de IP address"
- "Están en rojo los cables y ya llevan tiempo así"
- "Me generó eso de request failed" (con el celular)
- "El Cloud-PT solo tiene 1 puerto Ethernet"
- "No me sale la opción de Ethernet6"
- "Sigue saliendo 0/5" (cuando el ping entre routers fallaba)
- "Recomiéndanos cómo estructurar la Wiki sin que quede demasiado extensa y con los requerimientos que el profe dio explícitamente."
### 3. Cómo validamos las respuestas
 
**Lo que hicimos.** Cada indicación que recibimos la probamos directamente en Packet Tracer y revisamos si había funcionado usando los comandos `show ip interface brief` y `ping`. No dimos nada por cierto sin comprobarlo.
- Además del montaje, usamos la herramienta para organizar la documentación. Le pedimos que recopilara la información técnica del proyecto —direcciones, configuraciones, resultados de las pruebas— y que propusiera una estructura para la Wiki a partir de los requisitos del enunciado.
- Todos los datos técnicos que aparecen en esta documentación —direcciones IP, resultados de los pings, tiempos de respuesta, valores de TTL— provienen de nuestro propio montaje y fueron verificados directamente en Packet Tracer. La herramienta ayudó a organizarlos y redactarlos, pero no los generó.
 
**Respuestas que estaban mal.** Varias indicaciones de la IA resultaron incorrectas, y corregirlas fue parte importante de lo que aprendimos:
 
- Nos recomendó instalar un módulo llamado `PT-ROUTER-NM-1FE-TX` que no existía entre las opciones disponibles para nuestro router. Lo verificamos abriendo la lista de módulos del dispositivo.
- Nos recomendó instalar el módulo HWIC-4ESW para tener más puertos. Esa recomendación fue justamente la causa de los errores de "Invalid input" que nos costaron bastante tiempo, porque esos puertos no aceptan direcciones IP. Lo descubrimos al notar que el error siempre señalaba el mismo punto sin importar cómo escribiéramos el comando.
- Nos dijo que el Cloud-PT conecta automáticamente los puertos Ethernet entre sí. Comprobamos que eso es falso, porque el ping fallaba completamente. La prueba de quitar la nube y conectar los routers directamente —que se nos ocurrió a nosotros para aislar el problema— fue la que nos permitió confirmar que el problema estaba en la nube y no en nuestra configuración.
- Varias veces nos indicó configurar puertos que no eran los que tenían el cable conectado. Lo detectamos comparando sus instrucciones con lo que mostraba `show ip interface brief`.
**Para qué sí nos sirvió.** Fue útil para explicarnos conceptos que no conocíamos (qué es el TTL, por qué se pierde el primer paquete, qué significa una dirección `169.254`), para sugerirnos formas de buscar el problema, y para organizar el orden general del montaje.
 
**Nuestra conclusión.** La IA sirvió como apoyo para entender conceptos y para darnos ideas de qué probar, pero no como fuente confiable de instrucciones. Como una parte considerable de lo que nos decía estaba equivocado, tuvimos que verificar todo por nuestra cuenta. La prueba que resolvió el problema principal del proyecto la diseñamos nosotros, no salió de una respuesta de la IA.
 
---
 
## Referencias
 
[1] A. S. Tanenbaum y D. J. Wetherall, *Computer Networks*, 5.ª ed. Boston, MA, EE. UU.: Pearson, 2011.
 
[2] J. F. Kurose y K. W. Ross, *Computer Networking: A Top-Down Approach*, 8.ª ed. Hoboken, NJ, EE. UU.: Pearson, 2021.
 
[3] Internet Engineering Task Force, "RFC 2131: Dynamic Host Configuration Protocol", 1997. [En línea]. Disponible: https://www.rfc-editor.org/rfc/rfc2131
 
[4] Internet Engineering Task Force, "RFC 1035: Domain Names — Implementation and Specification", 1987. [En línea]. Disponible: https://www.rfc-editor.org/rfc/rfc1035
 
[5] Cisco Systems, "Cisco Packet Tracer", Cisco Networking Academy. [En línea]. Disponible: https://www.netacad.com/cisco-packet-tracer
 
---
 
**Volver al inicio:** [[Home]]