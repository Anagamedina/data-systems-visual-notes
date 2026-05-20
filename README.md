# 🗄️ Data Systems Visual Notes: Destilando DDIA

Este repositorio es mi bitácora de aprendizaje y análisis profundo del libro **"Designing Data-Intensive Applications" de Martin Kleppmann**. Mi objetivo no es solo memorizar conceptos, sino entender la infraestructura, los *trade-offs* de los sistemas distribuidos y ser capaz de modelarlos visualmente.

Aquí encontrarás mis propios mapas mentales, diagramas de arquitectura y resúmenes técnicos, eliminando el humo y yendo directo a cómo funcionan las bases de datos y los flujos de datos por debajo.

---

## 🗺️ Hoja de Ruta de Aprendizaje

### 🧱 Parte 1: Fundamentos de los Sistemas de Datos
*En esta primera etapa, me enfoco en entender qué hay bajo el capó de una base de datos individual. Mi objetivo es dominar cómo se guardan los bits en el disco y cómo elegimos el modelo de datos adecuado para que nuestra aplicación no solo funcione, sino que sea robusta y fácil de evolucionar.*

* [ ] **Capítulo 1:** Fiabilidad, Escalabilidad y Mantenibilidad 
* [ ] **Capítulo 2:** Modelos de Datos y Lenguajes de Consulta (Relacional vs. NoSQL)
* [ ] **Capítulo 3:** Almacenamiento y Recuperación (¿Cómo escribe un motor de base de datos?)
* [ ] **Capítulo 4:** Codificación y Evolución del Esquema

### 🌍 Parte 2: Datos Distribuidos (El verdadero reto)
*Aquí es donde las cosas se ponen interesantes (y difíciles). Exploro qué pasa cuando mis datos ya no caben en una sola máquina. Me adentro en el caos de la red, los relojes que se desincronizan y cómo lograr que múltiples nodos se pongan de acuerdo sin perder la consistencia. Es el corazón de la ingeniería de datos moderna.*

* [ ] **Capítulo 5:** Replicación (Líder único, multi-líder, sin líder)
* [ ] **Capítulo 6:** Particionado / Sharding
* [ ] **Capítulo 7:** Transacciones (ACID, niveles de aislamiento)
* [ ] **Capítulo 8:** El problema de los Sistemas Distribuidos
* [ ] **Capítulo 9:** Consistencia y Consenso

### 🌊 Parte 3: Datos Derivados y Pipelines
*Finalmente, analizo cómo integrar todo. Ya no veo los datos como algo estático, sino como un flujo constante. Aprendo a construir pipelines que transforman datos en tiempo real y por lotes, conectando diferentes sistemas para crear aplicaciones inteligentes y preparadas para el futuro.*

* [ ] **Capítulo 10:** Procesamiento por lotes (Batch / MapReduce)
* [ ] **Capítulo 11:** Procesamiento en Streams (Tiempo real / Kafka)
* [ ] **Capítulo 12:** El Futuro de los Sistemas de Datos

---

## 🛠️ Herramientas utilizadas para los Diagramas
* **Excalidraw / Mermaid.js:** Para el diseño de arquitecturas limpias.
* **YouTube:** Mi plataforma aliada para contrastar la teoría del libro con implementaciones reales en producción.
