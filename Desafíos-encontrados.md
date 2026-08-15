Estos fueron los problemas que enfrentamos durante el montaje y cómo los resolvimos.
 
---
 
## 1. Los puertos del router no aceptaban dirección IP
 
**Qué pasaba.** Cada vez que intentábamos ponerle la dirección IP al router, salía el error `% Invalid input detected`. Al principio pensamos que estábamos escribiendo mal el comando, y lo intentamos muchas veces de formas distintas.
 
**Cómo lo descubrimos.** Nos dimos cuenta de que el error siempre señalaba el mismo punto, sin importar cómo escribiéramos el comando. Además, en la pestaña de configuración gráfica no aparecían las casillas para poner la dirección. Eso nos hizo pensar que el problema no era el comando sino el puerto.
 
**Cuál era la causa.** Le habíamos instalado al router una tarjeta llamada HWIC-4ESW. Esa tarjeta agrega puertos que funcionan como los de un switch, y esos puertos no aceptan dirección IP porque trabajan de otra manera.
 
**Cómo lo resolvimos.** Quitamos la tarjeta y usamos los puertos que el router ya trae de fábrica, que sí aceptan direcciones.
 
**Qué aprendimos.** No todos los puertos de un router sirven para lo mismo. Los de switch y los de router funcionan distinto aunque se vean iguales.
 
---
 
## 2. La nube no dejaba pasar la información
 
**Qué pasaba.** Conectamos los dos routers a la nube, todos los cables estaban en verde, las direcciones bien puestas, pero el ping fallaba completamente.
 
**Cómo lo descubrimos.** Se nos ocurrió hacer una prueba: quitar la nube y conectar los dos routers directamente con un cable. El ping funcionó de inmediato. Eso nos confirmó que los routers estaban bien y que el problema era la nube.
 
**Cuál era la causa.** El Cloud-PT no pasa la información automáticamente de un puerto a otro. Hay que decirle explícitamente cuáles puertos se comunican entre sí. Y esa configuración solo permite unir tecnologías distintas, no dos puertos de cable normal.
 
**Cómo lo resolvimos.** Pusimos un cable módem entre el router de la casa y la nube, conectado con cable coaxial. Así ya teníamos dos tecnologías distintas y pudimos configurar la conexión interna de la nube.
 
**Qué aprendimos.** La solución terminó siendo más parecida a la realidad. En una casa nadie conecta el router directo al cable del proveedor: siempre hay un módem en el medio.
---
 
## 3. El celular y el portátil no recibían dirección IP
 
**Qué pasaba.** Los dispositivos se conectaban al WiFi correctamente, pero decía "DHCP request failed" y se autoasignaban una dirección rara: `169.254.115.198`.
 
**Cómo lo descubrimos.** Averiguamos que las direcciones que empiezan por `169.254` son las que un equipo se pone a sí mismo cuando no encuentra quién le dé una. Eso nos indicó que el problema no era el WiFi, sino que en ese lado de la red no había nadie repartiendo direcciones.
 
**Cuál era la causa.** Habíamos conectado el punto de acceso a un puerto del router distinto al de la casa, en una parte de la red donde no estaba funcionando el DHCP.
 
**Cómo lo resolvimos.** Conectamos el punto de acceso al switch, para que quedara en la misma red que los computadores.
 
---
 
## 4. El enlace se caía y se levantaba solo
 
**Qué pasaba.** El router mostraba mensajes constantes de que el enlace cambiaba entre activo e inactivo.
 
**Cuál era la causa.** Los dos puertos conectados tenían velocidades diferentes y no lograban ponerse de acuerdo.
 
**Cómo lo resolvimos.** Le fijamos manualmente la velocidad al puerto en lugar de dejarla en automático.
---
 
**Siguiente:** [[Conclusiones y referencias]]