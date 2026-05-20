# Capítulo 1: Fiabilidad, Escalabilidad y Mantenibilidad

En este capítulo, Martin Kleppmann sienta las bases de lo que significa construir una aplicación "intensiva en datos". No se trata solo de cuántos datos tienes, sino de la complejidad de los mismos y de cómo cambian.

## 💡 El Concepto en 3 líneas
Un sistema de datos no es solo una base de datos; es un conjunto de herramientas (cachés, índices, colas) que deben trabajar juntas. El éxito se mide en tres pilares: que no falle (**Fiabilidad**), que crezca sin romperse (**Escalabilidad**) y que sea fácil de evolucionar (**Mantenibilidad**).

---

## 📊 Propuesta de Diagramas (Para tu Excalidraw)

1. **El Sistema "Caja Negra" vs. Realidad:**
   - Dibuja una aplicación que parece simple por fuera, pero que por dentro conecta una DB (Postgres), una Caché (Redis) y un Bus de mensajes (Kafka).
   - *Idea:* Usa flechas de colores para mostrar cómo fluyen los datos entre ellos.

2. **Carga vs. Rendimiento:**
   - Un gráfico donde el eje X es la "Carga" (ej. peticiones por segundo) y el eje Y es el "Tiempo de respuesta".
   - Muestra el punto de inflexión donde el sistema empieza a degradarse.

3. **Arquitectura de Microservicios y Mantenibilidad:**
   - Cómo la abstracción ayuda a que un cambio en un lado no rompa el otro.

---

## ⚡ La Clave Técnica: Profundizando en los 3 Pilares

### 1. Fiabilidad (Reliability)
"Continuar funcionando correctamente incluso cuando las cosas van mal".

*   **Fallas de Hardware:** Discos que mueren, RAM defectuosa, apagones. La solución clásica es la **redundancia** (RAID, generadores, clusters). Hoy en día, con la nube, nos movemos hacia sistemas que toleran la pérdida de máquinas enteras.
*   **Errores de Software:** Fallas sistemáticas (ej. un bug que hace que todas las instancias de una DB fallen al mismo tiempo). Son más difíciles de predecir que las de hardware.
    *   *Solución:* Monitoreo, aislamiento de procesos y pruebas exhaustivas.
*   **Errores Humanos:** Los humanos somos poco confiables (configuraciones erróneas).
    *   *Solución:* Abstraer interfaces para que sea difícil hacer lo incorrecto, entornos de *sandbox* para probar y procesos de recuperación rápidos.

### 2. Escalabilidad (Scalability)
"La capacidad de un sistema para manejar el crecimiento". No es una etiqueta de "sí/no", sino una pregunta: "¿Si el sistema crece de X forma, cómo lidiamos con ello?".

#### 💡 Caso de Estudio: Twitter (Fan-out)
El reto de Twitter no es el volumen total de tweets, sino el **fan-out**: entregar tweets a los seguidores.
1.  **Opción A (Relacional):** Unir tablas de seguidores y tweets en cada consulta. (Lento en lectura).
2.  **Opción B (Caché/Timeline):** Pre-calcular el feed de cada usuario y guardarlo en una caché. (Lento en escritura si el usuario tiene millones de seguidores, como Elon Musk).
*   **Conclusión:** Twitter usa un híbrido. La mayoría usa la Opción B, pero los usuarios con millones de seguidores se manejan con la Opción A.

#### 📊 Midiendo el Rendimiento
*   **Latencia vs Tiempo de Respuesta:** La latencia es el tiempo que una petición espera para ser atendida; el tiempo de respuesta es lo que el cliente ve (latencia + tiempo de proceso + red).
*   **Percentiles ($p50, p95, p99$):**
    *   $p50$ (Mediana): El tiempo típico.
    *   $p99$ (Tail Latency): El 1% de las peticiones más lentas. **Amazon descubrió que un aumento de 100ms en el $p99$ reducía las ventas un 1%**. Los usuarios con más datos (los clientes más valiosos) suelen ser los que caen en el $p99$.

### 3. Mantenibilidad (Maintainability)
El mayor costo de un software no es su creación, sino su mantenimiento.

*   **Operabilidad:** Que el sistema sea fácil de observar y reparar.
*   **Simplicidad (Abstracción):** Eliminar la complejidad accidental. Una buena abstracción oculta detalles de implementación complejos tras una interfaz limpia (ej. SQL oculta cómo se guardan los datos en disco).
*   **Evolucionabilidad:** La capacidad de hacer cambios fácilmente (también llamada extensibilidad o agilidad).

---

## 🎨 Ideas para tus diagramas (Nivel Pro)

1.  **Diagrama de Fan-out de Twitter:** Dibuja el flujo de un tweet desde una celebridad vs un usuario normal.
2.  **La Pirámide de Percentiles:** Un gráfico de distribución donde resaltes la "cola larga" ($p99$) y por qué es donde están los problemas.
3.  **Abstracción como Escudo:** Un diagrama donde una "Capa de Abstracción" protege al desarrollador de la complejidad de los fierros (discos, red, memoria).

---

## 🛠️ Próximos Pasos
- [ ] Dibujar el flujo de datos de una petición simple que toca DB y Caché.
- [ ] Investigar qué percentiles de latencia usa mi empresa favorita (ej. Amazon o Netflix).
