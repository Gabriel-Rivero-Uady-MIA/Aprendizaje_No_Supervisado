# Registro global de la Unidad 1

**Versión:** v1.1  
**Fecha:** 30 de noviembre de 2026 (America/Merida)  
**Control de incorporación y actualizaciones:** estudiante  
**Estado:** propuesta completa para revisión e incorporación por el estudiante. 7 secciones verificadas en su alcance de cierre, 1 comprendida con cierre práctico parcial y 24 pendientes.

## 1. Propósito, procedencia y acceso efectivo

Referencia persistente de los cinco chats y de su aplicación posterior en `06 — Miniproyecto 1`. Se conservan los 32 identificadores de sección y los 14 CT. Consultar fuentes o preparar actividades no constituye aprendizaje demostrado. Los estados de esta edición se sustentan en las evidencias de 01_KMeans.

Fuentes de acuerdos: últimos cinco intercambios recuperados de `00_Chat_Maestro` (conversación `6b061f51-b7c0-83e8-a596-de10536e99c8`), plan de secciones/CT aportado por el estudiante y su revisión posterior del Chat Maestro (v1.0). Para v1.1: cierres S02.01–S02.08, evaluaciones, resultados compartidos y retroalimentación metodológica final de 01_KMeans, además del procedimiento de cierre precisado por el Chat Maestro y transmitido por el estudiante.

### Acceso comprobado

| Recurso | Acceso y consulta efectiva | Límite concreto |
|---|---|---|
| Seis presentaciones PDF, sesiones 1–6 | Acceso al contenido confirmado en v1.0; extracción textual, revisión del índice de páginas y lectura de las diapositivas citadas en las fichas. P01–P06 en §8. P01 y P02 estudiadas en 01_KMeans. | No se realizó revisión visual exhaustiva de todas las figuras; una extracción textual no conserva todo su contenido gráfico. |
| Cinco transcripciones, sesiones 2–6 | Disponibles en el proyecto durante 01_KMeans. S2 consultada por revisión temática; S3 consultada hasta aproximadamente 15:10. | No se certifica lectura exhaustiva línea por línea de S2 ni contraste de los restantes intervalos de S3–S6. |
| Miniproyecto1-Agrupamiento.pdf | Acceso y lectura de sus cuatro páginas, incluidas estructura, requisitos y rúbrica. MP en §8. | Se verifica la versión fijada en §8, sin suponer cambios posteriores. |
| Instrucciones vigentes del proyecto de estudio | Disponibles en 01_KMeans; antes no accesibles en la tarea de v1.0. | Los próximos chats deben consultar las instrucciones vigentes y el registro incorporado. |
| Sitio del profesor | Acceso HTTP 200 a la portada confirmado en v1.0; repositorio fuente accesible por el conector GitHub. Comparación durante S02.07 sin cambios respecto al commit de §8. | No se afirma revisión exhaustiva del sitio. La consulta directa de la portada al iniciar 01_KMeans no produjo respuesta útil. |
| Repositorio personal, commit indicado | Árbol y contenido de las seis notebooks consultados en v1.0; seis PDF y consigna localizados. N1 y N2 revisados nuevamente durante S02.07. Registro v1.0 consultado al preparar v1.1. | Revisión estática por el tutor; las ejecuciones de N1 son del estudiante. No se certifica que sus cambios locales estén en GitHub. |

**Falta de acceso** a transcripciones e instrucciones en v1.0 no significa que no existan. **Falta de ejecución** de notebooks tampoco significa falta de acceso: su código sí se consultó. No se sustituyen fuentes oficiales por bibliografía externa; R1–R10 quedan exclusivamente como complemento.

El 80% de preparación citado en el Chat Maestro no es avance académico. Las convenciones operativas conservadas de la emisión anterior se identifican como tales y no se presentan como nuevos acuerdos históricos.

## 2. Tracker global

**Avance: 7/32 secciones verificadas (21.875%). CT verificadas: 9/14 en su alcance conceptual inicial (64.3%).** Una sección con cierre parcial y 24 pendientes; tres CT con evidencia parcial y dos pendientes. El porcentaje cuenta secciones sin ponderar dificultad o tiempo; no es calificación ni porcentaje de dominio.

| Chat | Estado | Verificadas |
|---|---|---:|
| 01_KMeans | Cerrado; práctica parcial | 7/8 |
| 02_Jerarquico | Pendiente | 0/5 |
| 03_GMM | Pendiente | 0/6 |
| 04_Densidad_Espectral | Pendiente | 0/6 |
| 05_Validacion | Pendiente | 0/7 |

El tracker de cada sección se integra en §3 para evitar estados duplicados.

**Convención de estados de esta edición:** Pendiente → En estudio → Comprendido → Verificado. `Requiere refuerzo` puede reabrir una sección. Comprendido exige evidencia conceptual identificable; Verificado exige cubrir el alcance de cierre acordado, incluida la práctica cuando corresponda. Si queda práctica pendiente, registrar dónde se comprobará y no declarar verificación integral. Cada CT requiere evidencia propia; no hereda automáticamente el estado de una sección. Un cierre parcial autorizado no es una reprobación. Los ejercicios complementarios omitidos no se convierten automáticamente en pendientes académicos.

## 3. Mapa académico y tracker de las 32 secciones

Orden aprobado: `01_KMeans → 02_Jerarquico → 03_GMM → 04_Densidad_Espectral → 05_Validacion → 06 — Miniproyecto 1`. Las dependencias conceptuales atraviesan varios chats. S02–S06 identifican sesiones y no coinciden con los prefijos de los chats.

### 01_KMeans — Fundamentos y K-means

Sesión 2 · 8 secciones · Sin dependencias de chats anteriores. Integra fundamentos de sesión 1. Fuentes principales: P01 y P02; implementaciones manuales N1–N2. La presentación P02, diapositivas 27–35, desarrolla además scikit-learn sobre Iris. Revisión de K-means en transcripción S3, 00:00–15:10: contrastada en 01_KMeans. Fundamentos, preparación y distancias sustentan inercia e inicialización; implementación e interpretación integran lo anterior.

| ID | Sección | Objetivo aprobado | Estado |
|---|---|---|---|
| S02.01 | Fundamentos del agrupamiento | Comprender qué aprende un algoritmo sin etiquetas. | Verificado |
| S02.02 | Exploración y escalamiento | Justificar las transformaciones de los datos. | Verificado conceptualmente |
| S02.03 | Distancias y similitud | Comprender cómo se determina la cercanía entre observaciones. | Verificado |
| S02.04 | Centroides e inercia | Entender qué optimiza K-means. | Verificado |
| S02.05 | Algoritmo de Lloyd e inicialización | Comprender convergencia, mínimos locales, semillas y reinicios. | Verificado conceptualmente |
| S02.06 | Selección de k y limitaciones | Interpretar el codo, la silueta y los supuestos geométricos. | Verificado |
| S02.07 | Implementación práctica | Entender la implementación manual y utilizar scikit-learn. | Comprendido — cierre parcial |
| S02.08 | Interpretación y cierre | Explicar los resultados y justificar las decisiones. | Verificado conceptualmente |

#### Evidencias de cierre — 01_KMeans (2026-11-30)

Localizador común: conversación `01_KMeans`, evaluaciones numeradas y actividades P01–P04.1. Los siguientes registros contienen los siete campos de cierre de §6. Evaluación formativa, no calificación oficial. Total teórico: 81/83 respuestas de selección múltiple en primer intento y 2/2 refuerzos; no incluye casos abiertos ni P01 práctica.

| Sección | Estado | Modalidad | Evidencia real | Autonomía | CT relacionados | Pendientes |
|---|---|---|---|---|---|---|
| S02.01 | Verificado | Selección múltiple y caso abierto | 15/15; caso de vehículos: rechazó asignar calidad sin estudiar las mediciones y especificaciones. | Autónomo | CT-01 / S02.01 | Reutilizar en validación e interpretación. |
| S02.02 | Verificado conceptualmente | Selección múltiple y caso industrial | 22/22; 4/4 criterios: justificó escalamiento robusto, investigar extremos y comparar pipelines. | Autónomo | CT-02 / S02.02; CT-11 / S02.06 | Comparación experimental de escalamiento en MP. |
| S02.03 | Verificado | Selección múltiple y refuerzo | 23/24; refuerzo 18.1 correcto (relación coseno y euclidiana cuadrática en vectores unitarios); evaluaciones 15–20. | Predominantemente autónomo; refuerzo asistido | CT-03 / S02.03; CT-10 / S04.02 preliminar | Aplicar Mahalanobis en GMM. |
| S02.04 | Verificado | Selección múltiple y casos abiertos | 5/5; 8/8 criterios en casos 22 y 24: menor inercia no garantiza utilidad; prefirió optimización alternada a búsqueda exhaustiva por costo. | Autónomo | CT-04 / S02.04 | Conectar inercia y Ward en S03.02. |
| S02.05 | Verificado conceptualmente | Selección múltiple y casos | 6/6; 11/11 criterios en casos 27, 29 y complemento 29.1: convergencia no garantiza mínimo global; distinguió init, n_init y random_state; propuso variar semillas y comparar particiones. | Autónomo | CT-05 / S02.05; CT-08 / S02.06; CT-12 / S06.04 preliminar | Semillas fijas y reproducibilidad experimental en próximas aplicaciones. |
| S02.06 | Verificado | Selección múltiple, casos y refuerzo | 10/11, refuerzo 35.1 correcto (medoide como observación real); 9/9 criterios en casos 32–33: detectó grupo pequeño de silueta negativa y propuso comparar k=3 y k=4 sin usar variedad. | Predominantemente autónomo | CT-06, CT-07, CT-08, CT-11 / S02.06 | Aplicar métricas y selección de k con bibliotecas. |
| S02.07 | Comprendido — cierre parcial | Ejecución guiada e interpretación | P01 (2/2 conceptuales), P02, P03 y P04.1; resultados detallados debajo. | Implementación guiada; interpretación conceptual predominantemente autónoma | CT-01 / S02.01, CT-03 / S02.03, CT-04 / S02.04, CT-05 / S02.05, CT-08 / S02.06, CT-13 / S02.08 | Aplicación con scikit-learn, selección experimental de k, preprocesamiento y validación. |
| S02.08 | Verificado conceptualmente | Integración de evidencia previa, sin nueva evaluación por decisión del estudiante | Casos 22, 24, 27, 29, 32, 33 y P02–P04.1 sustentan interpretación y justificación de decisiones. | Autónomo según razonamientos previos, no evaluación independiente nueva | CT-13 / S02.08; CT-01 / S02.01; CT-04 / S02.04; CT-06–08 / S02.06 | Perfilado completo en S06.05, validación cuantitativa y externa en S06.03–S06.06. |

**Evidencia práctica S02.07 — N1 (miniKmeans.ipynb).** El estudiante ejecutó el código original y celdas complementarias propuestas por el tutor, compartiendo salidas y capturas:

- P01: 490 observaciones, dos características, seis grupos generadores; `C.shape=(4,6)`, `p.shape=(2,490)`, `c.shape=(490,)`. Entorno local uv y kernel funcionales. Comprendió que C contiene parámetros generadores y no centroides aprendidos.
- P02: distancia cuadrática entre (2,3) y (5,7) = 25; Random Partition produce centroides próximos a la media global (-246.18357598, 126.12593137). Consistencia de conteos de `c_init` y `cont_init` confirmada mediante `np.array_equal` tras una discrepancia entre capturas. Esta prueba no valida por sí sola coordenadas. El estudiante anticipó que Lloyd podría recuperar los grupos sin garantía.
- P03: inercia inicial 158394905.92264855; tras asignar 131655451.17566799; tras actualizar 42134204.29652016 (reducción aproximada 73.40%). Conteos [191,81,0,0,54,164]; grupos 2 y 3 vacíos, centroides en el origen. Distinguió estabilidad de centroides de calidad y propuso mejorar la inicialización.
- P04.1: nueva inicialización sobre el mismo dataset; cinco iteraciones, `Cestim.shape=(2,6)`, `evolC.shape=(12,6)`; cinco grupos efectivos, un vacío final. Centroides y gráfica compatibles con cuatro concentraciones recuperadas y dos fusionadas (generadores 1 y 4); no se calcularon asignaciones finales ni ARI. Último estado registrado igual a Cestim; columnas 0 y 1 de evolC iguales. Confirmación de la duplicación señalada por el profesor en S3; no se aplicó la corrección.

**Alcance de la práctica y decisión de cierre:** la finalidad demostrativa de N1 (comprender Lloyd sin biblioteca y observar sus límites) se considera cubierta. El estudiante detuvo la práctica tras P04.1 porque la descomposición manual, las comprobaciones reiteradas y los experimentos adicionales excedían la utilidad pedagógica buscada. P04.2 (corrección de evolC), P04.3 (repetición controlada manual) y P04.4 (comparación manual) quedan documentados como propuestas no realizadas y prescindibles, no como tareas obligatorias pendientes. La reproducibilidad y comparación de inicializaciones siguen siendo competencias aplicables con bibliotecas cuando aporten valor. N2 y el laboratorio Iris no fueron ejecutados; completar esos ejemplos íntegros es opcional, pero sus competencias relevantes de aplicación deben recuperarse en problemas nuevos. No se realizó prueba autónoma de implementación. No confundir comprensión del código con capacidad de desarrollar modelos de forma independiente.

**Pendientes académicos transferibles:** aplicar KMeans con scikit-learn en un caso nuevo, elegir parámetros y k con evidencia, comparar preprocesamiento, evaluar métricas, establecer semillas y verificar reproducibilidad, estabilidad por remuestreo, perfilado en unidades originales y estandarizadas, validación externa. Recuperar en las siguientes prácticas, S06 o MP según corresponda; no exigir regresar a N1 para cada competencia.

**Nota de precisión:** la inercia 248 de P02 diapositiva 14 es correcta; el tutor había sugerido erróneamente 247 y lo corrigió en el cierre S02.06. No altera la evaluación.

### 02_Jerarquico — Agrupamiento jerárquico

Sesión 3 · 5 secciones. Dependencias aprobadas: S02.02, S02.03, S02.04 y S02.06. Fuentes: P03 y N3. Ward e inercia se conectan explícitamente en P03, diapositivas 14 y 33. Enlaces y dendrogramas preparan implementación y comparación final. Reutilizar CT-02, CT-03, CT-04 y CT-06 ya verificados; concentrarse en los criterios de enlace, jerarquías y aplicación con SciPy, sin repetir fundamentos completos.

| ID | Sección | Objetivo aprobado | Estado |
|---|---|---|---|
| S03.01 | Jerarquías de agrupamiento | Comprender los enfoques aglomerativo y divisivo. | Pendiente |
| S03.02 | Criterios de enlace | Distinguir simple, completo, promedio y Ward. | Pendiente |
| S03.03 | Dendrogramas | Interpretar fusiones, alturas y selección de k. | Pendiente |
| S03.04 | Implementación práctica | Construir dendrogramas y comparar enlaces con SciPy. | Pendiente |
| S03.05 | Interpretación y cierre | Comparar con K-means y reconocer limitaciones. | Pendiente |

### 03_GMM — Mezclas gaussianas

Sesión 4 · 6 secciones. Dependencias aprobadas: S02.03, S02.04, S02.05 y S02.06. Fuentes: P04 y N4; Mahalanobis también en P01, diapositiva 24. Continuación en transcripción S5, 00:00–09:27: referencia reportada, pendiente de contraste. Gaussianas y covarianza preparan EM, selección e interpretación. Reutilizar CT-03, CT-05, CT-06, CT-08; ampliar CT-10, con evidencia preliminar de S02.03.

| ID | Sección | Objetivo aprobado | Estado |
|---|---|---|---|
| S04.01 | Distribuciones gaussianas | Comprender media, varianza y dispersión. | Pendiente |
| S04.02 | Covarianza y Mahalanobis | Relacionar correlación, orientación y geometría. | Pendiente |
| S04.03 | Modelo probabilístico y EM | Comprender responsabilidades, verosimilitud y asignaciones suaves. | Pendiente |
| S04.04 | Selección del modelo | Justificar tipos de covarianza y número de componentes mediante BIC y AIC. | Pendiente |
| S04.05 | Implementación práctica | Ajustar modelos GMM y analizar probabilidades. | Pendiente |
| S04.06 | Interpretación y cierre | Comparar GMM con K-means y explicar sus diferencias. | Pendiente |

### 04_Densidad_Espectral — Densidad y conectividad

Sesión 5 · 6 secciones. Dependencias aprobadas: S02.02, S02.03, S02.06, S03.02, S03.03 y S04.02. Fuentes: P05 y N5. OPTICS y espectral mantienen menor prioridad; el PDF del miniproyecto confirma que son opcionales. Geometría y parámetros preparan comparación e interpretación. Reutilizar CT-02, CT-03, CT-08 y ampliar CT-11 en su componente de ruido algorítmico.

| ID | Sección | Objetivo aprobado | Estado |
|---|---|---|---|
| S05.01 | Geometría y densidad | Comprender las limitaciones de los métodos anteriores. | Pendiente |
| S05.02 | DBSCAN | Distinguir puntos núcleo, frontera y ruido; justificar parámetros. | Pendiente |
| S05.03 | HDBSCAN | Comprender la detección de grupos con diferentes densidades. | Pendiente |
| S05.04 | OPTICS y espectral | Comprender sus propiedades y diferencias. | Pendiente |
| S05.05 | Implementación práctica | Comparar métodos en distintas geometrías y densidades. | Pendiente |
| S05.06 | Interpretación y cierre | Explicar el número de grupos, ruido y sensibilidad a parámetros. | Pendiente |

### 05_Validacion — Validación e interpretación

Sesión 6 · 7 secciones. Dependencias aprobadas: todos los chats anteriores. Fuentes: P06 y N6. Índices, estabilidad y perfilado confluyen en S06.06 y en la justificación de S06.07. P06, diapositivas 11 y 20, explicita límites de índices internos y estabilidad. Recuperar codo, silueta, geometría, reproducibilidad e interpretación; ampliar CT-12 y CT-13 y verificar CT-14.

| ID | Sección | Objetivo aprobado | Estado |
|---|---|---|---|
| S06.01 | Fundamentos de validación | Distinguir validación interna, externa y relativa. | Pendiente |
| S06.02 | Índices internos | Interpretar silueta, Davies-Bouldin y Calinski-Harabasz. | Pendiente |
| S06.03 | Índices externos | Comprender ARI, NMI y tablas de contingencia. | Pendiente |
| S06.04 | Estabilidad | Comprender y aplicar el remuestreo. | Pendiente |
| S06.05 | Perfilado de grupos | Identificar características que distinguen a los grupos. | Pendiente |
| S06.06 | Implementación práctica | Integrar métricas, estabilidad y comparación de modelos. | Pendiente |
| S06.07 | Interpretación y cierre | Justificar resultados contradictorios y reconocer limitaciones. | Pendiente |

## 4. Fichas de los 14 conocimientos transversales

Se conservan orígenes y ampliaciones aprobados. Las metas son planes, no logros; el estado y la evidencia real distinguen el alcance verificado. Las referencias P son materiales del profesor consultados y enlazados en §8; las R son complementarias. Se indican diapositivas o páginas físicas del PDF, contadas desde 1; las citadas coinciden con el número visible de diapositiva. La inspección académica no cambia el estado del estudiante. Las evidencias nuevas de esta edición proceden de 01_KMeans, cierre del 30 de noviembre de 2026.

### CT-01 — Aprendizaje sin etiquetas

- **Estado:** Verificado.
- **Origen previsto:** S02.01. **Ampliaciones previstas:** S06.01.
- **Meta:** Explicar qué estructura se busca sin etiquetas y por qué se evalúa su utilidad.
- **Material del profesor verificado:** P01, diapositiva 16 (flujo sin etiquetas), y P06, diapositiva 5 (formas de validar).
- **Referencias complementarias verificadas:** R1, R2.
- **Aplicación prevista al miniproyecto:** Fundamentación del problema y evaluación.
- **Evidencia futura pertinente:** Explicación propia que distinga agrupamiento y clasificación.
- **Evidencia real:** S02.01, 15/15 y caso de vehículos: no asignar calidad sin estudiar características; S02.07 P01, distingue etiquetas generadoras de entradas al modelo. **Autonomía:** conceptual autónoma, práctica guiada. **Conocimiento consolidado:** agrupamiento descubre estructuras sin etiquetas; utilidad y significado requieren interpretación.

### CT-02 — Exploración y escalamiento

- **Estado:** Verificado conceptualmente.
- **Origen previsto:** S02.02. **Ampliaciones previstas:** S05.02, S06.06.
- **Meta:** Justificar transformaciones y escala según datos y distancia.
- **Material del profesor verificado:** P01, diapositivas **18–19** (efecto de escala y transformaciones); P02, diapositivas 25 y 34 (escala, atípicos y contraste en Iris).
- **Referencias complementarias verificadas:** R1, R3.
- **Aplicación prevista al miniproyecto:** Exploración, preprocesamiento y transformaciones documentadas.
- **Evidencia futura pertinente:** Anticipar y comprobar el efecto de cambiar escalas.
- **Evidencia real:** S02.02, 22/22 y caso industrial 4/4; justificó RobustScaler ante extremos, investigar origen y comparar transformaciones. **Autonomía:** autónoma conceptual. **Conocimiento consolidado:** EDA, escalamiento por característica, normalización por observación, transformaciones, redundancia y efecto sobre distancias. Pendiente contraste experimental escalar/no escalar.

### CT-03 — Distancias y similitud

- **Estado:** Verificado.
- **Origen previsto:** S02.03. **Ampliaciones previstas:** S03.02, S04.02, S05.02.
- **Meta:** Relacionar cercanía, representación y algoritmo.
- **Material del profesor verificado:** P01, diapositivas 23–24 (Minkowski y Mahalanobis); P03, diapositiva 11 (distancias entre grupos).
- **Referencias complementarias verificadas:** R1, R4, R6.
- **Aplicación prevista al miniproyecto:** Justificación de métricas, enlaces y vecindades.
- **Evidencia futura pertinente:** Comparar distancias y defender una elección en un caso nuevo.
- **Evidencia real:** S02.03, 23/24 y refuerzo 18.1 correcto; P02 práctica distancia cuadrática = 25. **Autonomía:** predominantemente autónoma conceptual, refuerzo asistido, práctica guiada. **Conocimiento consolidado:** métricas, similitudes, efecto de escala y dimensionalidad; relación coseno y euclidiana cuadrática en vectores normalizados. Ampliar Mahalanobis en GMM.

### CT-04 — Centroides e inercia

- **Estado:** Verificado.
- **Origen previsto:** S02.04. **Ampliaciones previstas:** S03.02, S06.02.
- **Meta:** Explicar distancias cuadráticas al centroide y su relación con Ward.
- **Material del profesor verificado:** P02, diapositiva 7 (inercia); P03, diapositivas 14 y **33** (Ward y comparación con K-means).
- **Referencias complementarias verificadas:** R1, R4.
- **Aplicación prevista al miniproyecto:** K-means, codo y comparación con Ward.
- **Evidencia futura pertinente:** Interpretar cambios de inercia sin equipararlos automáticamente a mayor calidad.
- **Evidencia real:** S02.04, 5/5 y 8/8 criterios de casos 22 y 24; P03 práctica, reducción 73.40% en una iteración, sin recuperar todos los grupos. **Autonomía:** conceptual autónoma, práctica guiada. **Conocimiento consolidado:** media, suma de distancias cuadráticas, Huygens, optimización alternada, menor inercia no implica mayor utilidad. Ampliar Ward.

### CT-05 — Reproducibilidad

- **Estado:** Verificado conceptualmente.
- **Origen previsto:** S02.05. **Ampliaciones previstas:** S04.03, S06.04.
- **Meta:** Distinguir repetibilidad con configuración fija de robustez frente a cambios.
- **Material del profesor verificado:** P02, diapositivas 13 y 16–17 (mínimos locales, inicialización y reinicios); P04, diapositiva 15; P06, diapositivas 19–20. MP, §5, exige semillas fijas.
- **Referencias complementarias verificadas:** R2, R5, R8.
- **Aplicación prevista al miniproyecto:** Semillas, reinicios, versiones y remuestreo.
- **Evidencia futura pertinente:** Repetir un experimento y explicar variaciones.
- **Evidencia real:** S02.05, 6/6 y 11/11 criterios de casos y complemento; P01 práctica reconoce efecto de regenerar datos; P02–P04.1 observa inicializaciones distintas y grupos vacíos. **Autonomía:** conceptual autónoma, práctica guiada. **Conocimiento consolidado:** init, n_init, random_state, mínimos locales y diferencia entre repetibilidad y estabilidad. Pendiente prueba controlada con semillas en aplicación relevante; no exige P04.3 manual.

### CT-06 — Selección del número de grupos

- **Estado:** Verificado.
- **Origen previsto:** S02.06. **Ampliaciones previstas:** S03.03, S04.04, S06.02.
- **Meta:** Combinar criterios y reconocer que pueden discrepar.
- **Material del profesor verificado:** P02, diapositivas 19–20, **22 y 30** (codo, silueta y decisión); P04, diapositiva 22 (BIC/AIC y número de componentes).
- **Referencias complementarias verificadas:** R1, R5, R7.
- **Aplicación prevista al miniproyecto:** Codo, dendrogramas, silueta y BIC/AIC según modelo.
- **Evidencia futura pertinente:** Justificar una selección ante criterios discrepantes.
- **Evidencia real:** S02.06, evaluaciones 30 y 33; propone k=3 y k=4 en caso hipotético por evolución de inercia/silueta, interpretación de particiones y relevancia; rechaza uso de variedad de Seeds. **Autonomía:** autónoma conceptual. **Conocimiento consolidado:** seleccionar candidatos por múltiples criterios y objetivo, no por una métrica aislada. Aplicación experimental pendiente.

### CT-07 — Silueta

- **Estado:** Verificado conceptualmente.
- **Origen previsto:** S02.06. **Ampliaciones previstas:** S06.02.
- **Meta:** Interpretar cohesión y separación, incluida la variación entre grupos.
- **Material del profesor verificado:** P02, diapositiva 20 (definición); P06, diapositiva 11 (sesgos geométricos).
- **Referencias complementarias verificadas:** R7, R2.
- **Aplicación prevista al miniproyecto:** Selección y comparación con análisis geométrico.
- **Evidencia futura pertinente:** Interpretar valores y límites del promedio de silueta.
- **Evidencia real:** S02.06, evaluación 31 (3/3) y caso 32 (4/4); identifica grupo pequeño con media negativa oculto por promedio global favorable; propone investigar tamaños y geometría. **Autonomía:** autónoma conceptual. **Conocimiento consolidado:** silueta individual, grupo alternativo, media global y diagrama, calidad geométrica frente a utilidad. Implementación pendiente.

### CT-08 — Supuestos geométricos

- **Estado:** Verificado en alcance conceptual de K-means.
- **Origen previsto:** S02.06. **Ampliaciones previstas:** S04.02, S05.01.
- **Meta:** Reconocer geometrías que favorecen o dificultan cada familia.
- **Material del profesor verificado:** P02, diapositiva 24; P04, diapositivas 5–6; P05, diapositiva **4**; P06, diapositiva **11** (supuestos y sesgos).
- **Referencias complementarias verificadas:** R1, R5, R9.
- **Aplicación prevista al miniproyecto:** Selección de algoritmos y explicación de límites.
- **Evidencia futura pertinente:** Anticipar resultados en grupos alargados o no convexos.
- **Evidencia real:** S02.05 regiones de Voronoi; S02.06 evaluación 34 (3/3), distingue isotropía de igualdad de varianzas, influencia de tamaños y límites del escalamiento. P02–P04.1 práctica ilustra limitaciones de inicialización incluso en geometría favorable. **Autonomía:** conceptual autónoma, práctica guiada. **Conocimiento consolidado:** convexidad, anisotropía, dispersión, tamaños y límites de K-means. Comparar otras familias posteriormente.

### CT-09 — Jerarquías y enlace simple

- **Estado:** Pendiente.
- **Origen previsto:** S03.02. **Ampliaciones previstas:** S05.03.
- **Meta:** Interpretar fusiones y encadenamiento y su relación con jerarquías de densidad.
- **Material del profesor verificado:** P03, diapositivas 11 y 15 (enlace simple, árbol y encadenamiento); P05, diapositiva 16 (jerarquía de enlace simple en alcanzabilidad mutua).
- **Referencias complementarias verificadas:** R4, R9.
- **Aplicación prevista al miniproyecto:** Dendrogramas, enlaces y comprensión de HDBSCAN.
- **Evidencia futura pertinente:** Explicar el efecto de conexiones intermedias sobre una jerarquía.
- **Evidencia real:** ninguna. **Autonomía:** no evaluada. **Conocimiento consolidado por el estudiante:** aún no registrado.

### CT-10 — Covarianza y correlación

- **Estado:** En estudio; evidencia preliminar.
- **Origen previsto:** S04.02. **Ampliaciones previstas:** S05.01.
- **Meta:** Relacionar dependencia entre variables, orientación y dispersión.
- **Material del profesor verificado:** P01, diapositiva 24; P04, diapositivas 6 y 18 (covarianza, orientación y restricciones).
- **Referencias complementarias verificadas:** R5, R6.
- **Aplicación prevista al miniproyecto:** Covarianzas GMM y análisis geométrico.
- **Evidencia futura pertinente:** Interpretar covarianza y su efecto geométrico.
- **Evidencia real:** S02.03 bloque 3, evaluación 17 (4/4) sobre Mahalanobis y covarianza; el estudiante preguntó por diferencia entre covarianza y correlación y se aclaró su relación y dependencia de unidades. **Autonomía:** autónoma en la comprobación de distancia; alcance CT aún parcial. **Conocimiento consolidado:** fundamentos de Mahalanobis y dispersión; falta aplicación completa de covarianzas GMM en S04.02.

### CT-11 — Ruido y valores atípicos

- **Estado:** Verificado en alcance inicial de valores atípicos.
- **Origen previsto:** S02.06. **Ampliaciones previstas:** S05.02, S06.02.
- **Meta:** Distinguir observaciones atípicas de la etiqueta de ruido de un algoritmo.
- **Material del profesor verificado:** P02, diapositiva 25 (atípicos); P05, diapositiva 7 (núcleo, frontera y ruido); MP, §4.5, exige declarar el tratamiento del ruido.
- **Referencias complementarias verificadas:** R2, R3, R9.
- **Aplicación prevista al miniproyecto:** Sensibilidad, cobertura y política de ruido.
- **Evidencia futura pertinente:** Justificar qué observaciones se evalúan y cuáles se excluyen.
- **Evidencia real:** S02.02 caso industrial; S02.06 evaluación 35, reconoce que RobustScaler no cambia media ni distancias cuadráticas de K-means; refuerzo 35.1 correcto sobre medoides. **Autonomía:** predominantemente autónoma conceptual. **Conocimiento consolidado:** investigar origen de extremos, no eliminar automáticamente, distinguir preprocesamiento robusto de algoritmo robusto. El componente de etiqueta de ruido permanece pendiente hasta S05.02.

### CT-12 — Estabilidad

- **Estado:** En estudio; evidencia preliminar.
- **Origen previsto:** S06.04. **Ampliaciones previstas:** Miniproyecto.
- **Meta:** Valorar sensibilidad al remuestreo sin confundir estabilidad con validez sustantiva.
- **Material del profesor verificado:** P06, diapositivas 19 y **20** (remuestreo y límites); N6, celdas 8–9; MP, §4.5, exige al menos 30 repeticiones en al menos tres métodos.
- **Referencias complementarias verificadas:** R8, R10.
- **Aplicación prevista al miniproyecto:** Diseño y comparación de repeticiones.
- **Evidencia futura pertinente:** Definir remuestreo, observaciones comparables y medida de acuerdo.
- **Evidencia real:** S02.05 complemento 29.1, propone variar semillas y comparar particiones independientemente de sus identificadores. **Autonomía:** autónoma en ese razonamiento. **Conocimiento consolidado:** diferencia inicial entre estabilidad frente a inicializaciones y reproducibilidad; remuestreo, ARI y evaluación sistemática pendientes.

### CT-13 — Interpretación de grupos

- **Estado:** Comprendido parcialmente.
- **Origen previsto:** S02.08. **Ampliaciones previstas:** S06.05.
- **Meta:** Describir perfiles observados sin atribuir causalidad por agrupar.
- **Material del profesor verificado:** P02, diapositiva 32 (centros en unidades originales); P06, diapositiva 22 (perfilado y cautelas).
- **Referencias complementarias verificadas:** R1, R2.
- **Aplicación prevista al miniproyecto:** Perfiles, visualizaciones y explicación final.
- **Evidencia futura pertinente:** Describir diferencias relevantes y sus límites con datos.
- **Evidencia real:** S02.01 caso de vehículos, S02.06 casos 32–33, P02–P04.1 práctica y cierre S02.08 por evidencia previa; distingue asignaciones, utilidad, convergencia y recuperación de estructuras. **Autonomía:** razonamiento predominantemente autónomo, práctica guiada. **Conocimiento consolidado:** interpretación geométrica y relevancia no automática; perfilado completo con características en unidades originales y estandarizadas pendiente.

### CT-14 — Validación externa

- **Estado:** Pendiente.
- **Origen previsto:** S06.03. **Ampliaciones previstas:** Miniproyecto.
- **Meta:** Comparar grupos con etiquetas apropiadas y discutir qué representan.
- **Material del profesor verificado:** P06, diapositivas 5 y 14–16 (ARI, NMI y referencia); MP, §§2 y 4.6, reserva variedad para evaluación externa.
- **Referencias complementarias verificadas:** R2, R10.
- **Aplicación prevista al miniproyecto:** ARI, NMI y contingencia contra la variedad de Seeds, reservada para validación externa.
- **Evidencia futura pertinente:** Interpretar acuerdo sin asumir equivalencia entre clases y grupos.
- **Evidencia real:** ninguna evaluación específica; comparación espacial demostrativa en N1 no acredita validación externa cuantitativa. **Autonomía:** no evaluada en este CT. **Conocimiento consolidado por el estudiante:** aún no registrado.

**Reutilización:** citar CT y sección de origen conjuntamente: `CT-02 / S02.02`. Las ampliaciones conservarán origen y añadirán sección, fecha, alcance y evidencia. Una ampliación prevista no es retención demostrada. Pueden registrarse otras reutilizaciones sin cambiar la asignación inicial aprobada.

## 5. Evaluación adaptativa acordada

Evaluar comprensión conceptual, razonamiento, implementación e interpretación; pueden avanzar a ritmos diferentes. Es evaluación formativa adaptable, no instrumento pedagógico formalmente validado ni calificación oficial.

1. Revisar preguntas, respuestas y decisiones ya expresadas por el estudiante. Si hay evidencia suficiente, confirmar directamente citándola, sin repetir una evaluación redundante.
2. Usar selección múltiple para comprobaciones sencillas; abiertas y casos nuevos para razonamiento, conceptos fundamentales y decisiones justificadas.
3. Añadir práctica cuando aporte evidencia relevante, preferentemente durante implementación o cierre del chat.
4. Reforzar dificultades concretas y volver a comprobarlas, conservando intentos y ayuda recibida.
5. Registrar evidencia, dimensiones cubiertas, autonomía y pendientes. Recuperar conocimientos anteriores al aplicarlos posteriormente.

**No hay cuota obligatoria de 3–5 preguntas por sección.** Esa propuesta quedó sustituida por la evaluación adaptativa. Orientación flexible para K-means: selección múltiple en S02.01 y S02.03; casos en S02.02 y S02.06; abiertas en S02.04 y S02.05; práctica en S02.07; integración en S02.08. Ajustar según lo ya demostrado.

### Selección múltiple interactiva y registro

Presentar pregunta y opciones identificadas sin revelar inicialmente la solución. El estudiante responde en la conversación mediante letra, texto u opción interactiva disponible. Registrar pregunta, opciones, respuesta elegida, intento, resultado y retroalimentación. Si se usa una interfaz interactiva, conservar la respuesta también en el chat: un clic sin registro recuperable no basta. Este Markdown es estático y no implementa botones ni captura respuestas.

Dar retroalimentación después de responder. Conservar el intento inicial aunque se corrija después. Un acierto aislado no demuestra por sí solo razonamiento o implementación; pedir justificación cuando sea necesaria. **Comprobar respuestas no autoriza avanzar:** separar retroalimentación y siguiente bloque, permitiendo dudas y esperando indicación explícita del estudiante. Evitar cálculos manuales repetitivos y preguntas redundantes; evaluar competencias de IA, no velocidad aritmética. Identificar inequívocamente observaciones, pares, diferencias y distancias. No generalizar una observación puntual a toda la metodología sin autorización; conservar rigor técnico y aclarar expresiones concretas.

### Voz y autonomía

Permitir respuestas orales en el mismo chat cuando el modo de voz esté disponible. Conservar síntesis escrita de pregunta, razonamiento, resultado y ayuda. Sin transcripción, identificarla como síntesis y confirmar puntos dudosos antes de declararlos evidencia.

| Nivel | Condiciones acordadas |
|---|---|
| Guiado | Puede solicitar explicaciones, sugerencias y código. |
| Asistido | Puede consultar documentación y solicitar pistas, sin recibir la solución completa. |
| Autónomo | Resuelve sin solicitar ayuda a la IA para la solución; puede consultar documentación. |

Durante el estudio se pregunta libremente; en evaluación se reduce asistencia gradualmente. Registrar ayuda observada y autoinforme de herramientas externas. El chat no puede verificar otras herramientas; ausencia de preguntas no certifica autonomía.

Realizar pruebas de implementación adicionales al notebook oficial cuando aporten evidencia relevante, preferentemente al cierre de cada chat: cinco posibles cierres integradores, con dificultad adaptable. Preferir casos o datasets nuevos que requieran decisiones e interpretación. Distinguir práctica guiada de evaluación independiente. En v1.1 existe práctica guiada sobre N1, sin prueba autónoma de desarrollo.

### Alcance de la práctica y oportunidad de mejora identificada en 01_KMeans

El estudiante explicó que la implementación manual de K-means tenía finalidad demostrativa: entender el concepto sin biblioteca, no profundizar en el cálculo manual. El tutor prolongó esa fase con desgloses de NumPy, comprobaciones repetidas y experimentos adicionales, desplazando la aplicación con scikit-learn y una implementación nueva. El costo de lectura y tiempo fue desproporcionado respecto a su aporte. No se presenta esta interpretación del propósito como una instrucción textual del profesor; es la observación del estudiante, coherente con la revisión demostrativa de S3.

Para futuras prácticas, distinguir tres objetivos antes de planificar: **comprensión** (leer y explicar el código, observar resultados), **aplicación** (usar bibliotecas, seleccionar parámetros, evaluar e interpretar en un problema nuevo) y **desarrollo interno** (implementar desde cero el algoritmo cuando tenga justificación académica). Una implementación nueva de un problema no significa reescribir internamente el algoritmo. Priorizar la aplicación propia cuando la comprensión ya esté demostrada; no convertir cada operación o celda en una evaluación separada. Mantener ejemplos oficiales como base, sin exigir repetirlos íntegramente si la competencia se acredita por otra vía. Reducir texto, visualizaciones y checklists que no aporten evidencia nueva. No convertir ejercicios opcionales omitidos en deuda académica. Esta mejora responde a la observación específica sobre la práctica de K-means; no implica eliminar implementaciones manuales futuras ni reducir automáticamente el rigor de toda la teoría. El estudiante conserva control del ritmo, código y ejecución.

## 6. Formato y protocolo del tracker local

Mostrar completo al inicio del chat, al cerrar cada sección y cuando se solicite; no después de cada explicación. Incluir las secciones de ese chat e inicializar desde la versión global vigente. Los corchetes siguientes son campos de plantilla, no resultados.

```markdown
## [Nombre del chat] — Tracker local
Registro global consultado: [versión y fecha]

| ID | Sección | Estado |
|---|---|---|
| [ID aprobado] | [nombre aprobado] | Pendiente |

### Cierre de sección
- Sección: [ID y nombre]
- Estado: [estado actual]
- Modalidad de evaluación: [directa / selección múltiple / voz / caso / implementación]
- Evidencia de aprendizaje: [respuesta/resultado real y referencia a la conversación]
- Nivel de autonomía: [guiado / asistido / autónomo / no evaluada]
- Conocimientos transversales relacionados: [CT y sección de origen]
- Pendientes: [refuerzo o comprobación práctica por realizar]
```

Estos son los **siete campos obligatorios de cierre**. Añadir intentos, ayudas, dimensiones o detalles técnicos solo cuando la complejidad de la evaluación lo justifique. La respuesta de selección múltiple debe quedar registrada en la conversación; no basta indicar que se hizo un cuestionario.

| Evento | Tracker local | Registro global |
|---|---|---|
| Inicio de sección | Actualizar sección activa. | Consultar antecedentes y pendientes. |
| Cierre de sección | Registrar evidencia y estado. | Preparar cambios si corresponde. |
| Ampliación de CT | Registrar aporte y origen. | Proponer ampliación con evidencia. |
| Cierre del chat | Consolidar cierres y pendientes. | Entregar documento Markdown completo integrado y handoff breve para decisión del estudiante. |
| Inicio del siguiente chat | Inicializar desde versión vigente. | Consultar versión incorporada por el estudiante. |

Consolidar preferentemente al finalizar cada chat, salvo transferencia anticipada necesaria. No reemplazar el registro 32 veces ni asumir que una propuesta ya se incorporó. Si falta versión vigente, explicitar incertidumbre. Conservar evidencia contradictoria y proponer una comprobación específica. Conforme al procedimiento precisado por el Chat Maestro al cierre de 01_KMeans: consultar el archivo vigente del repositorio, integrar cambios en sus apartados correspondientes, preservar contenidos no afectados, entregar el archivo completo y un handoff breve de resultados, pendientes, cambios y mejoras. No agregar un apéndice independiente de actualización ni modificar directamente el repositorio sin autorización. El estudiante revisa, aprueba e incorpora. Puede autorizar cierre parcial o integración de evidencia previa sin nuevas evaluaciones; registrar alcance y diferenciar actividades omitidas de competencias pendientes.

## 7. Requisitos oficiales del miniproyecto y precauciones académicas

Fuente: **MP, PDF oficial de cuatro páginas**, consultado completo; enlaces en §8. Este apartado registra requisitos y correspondencias académicas. **No desarrolla todavía la metodología de implementación.** Todo requisito y entregable permanece **Pendiente**.

### Alcance y reglas generales (MP, §§1–3, p. 1–2)

Comparar algoritmos sobre **Seeds (UCI)**: 210 granos, siete variables geométricas y una columna de variedad (Kama, Rosa y Canadian; 70 cada una). El PDF declara ausencia de faltantes. La variedad se reserva **exclusivamente para validación externa, al final**: no puede usarse para preprocesar, elegir parámetros ni ajustar modelos.

Obligatorios: K-means; jerárquico aglomerativo con **al menos tres enlaces, incluidos Ward y simple**, y **al menos un dendrograma**; GMM con **al menos dos tipos de covarianza**; **DBSCAN y HDBSCAN**. OPTICS y espectral son opcionales. Apoyos: S02.04–S02.08, S03.01–S03.05, S04.01–S04.06 y S05.01–S05.06; CT-03–CT-11.

### Estructura del notebook en el orden oficial (MP, §4, pp. 2–3)

| Apartado oficial | Requisito verificable | Secciones de estudio | CT |
|---|---|---|---|
| 4.1 Introducción | Problema, descripción breve de datos y objetivo. | S02.01; S06.01 | CT-01 |
| 4.2 Exploración y preprocesamiento | Descriptivos, distribuciones, correlaciones y dispersión por pares; comentar variables correlacionadas o derivadas, como compacidad. Justificar escalamiento y comparar escalar/no escalar en **al menos un método**. | S02.02–S02.03; S04.02 | CT-02, CT-03, CT-10, CT-11 |
| 4.3 Número de grupos sin usar etiquetas | **Al menos tres criterios** de esta lista: codo, silueta, Davies-Bouldin, Calinski-Harabasz, dendrograma o BIC de GMM. Discutir coincidencias/discrepancias y justificar k. | S02.06; S03.03; S04.04; S06.02 | CT-04, CT-06, CT-07, CT-08 |
| 4.4 Aplicación de los métodos | Para cada método: parámetros justificados, número/tamaños de grupos, cantidad de ruido si procede y visualización de grupos. El PDF ejemplifica k-distancia para ε, min_cluster_size y covarianza por BIC. | S02.07; S03.04; S04.05; S05.05 | CT-03–CT-11 |
| 4.5 Validación interna y estabilidad | Tabla de **silueta, Davies-Bouldin y Calinski-Harabasz para todos los métodos**, indicando tratamiento del ruido. Estabilidad por remuestreo con **al menos 30 repeticiones en al menos tres métodos**, reportando **media y dispersión del ARI entre submuestras**. | S06.02; S06.04; S06.06 | CT-05, CT-07, CT-08, CT-11, CT-12 |
| 4.6 Validación externa | **ARI y NMI de cada método** contra variedad; **tabla de contingencia del mejor agrupamiento**; contraste de resultados internos y externos. | S06.03; S06.06–S06.07 | CT-14 |
| 4.7 Interpretación de los grupos | Perfil recomendado: tamaños, medias por grupo en **unidades originales y estandarizadas**, variables distintivas y descripción en términos de la forma de los granos. | S02.08; S06.05 | CT-02, CT-13 |
| 4.8 Conclusiones | Recomendación sustentada; explicar cada método mediante supuestos de forma, densidad, tamaño y ruido; limitaciones y trabajo con más tiempo/datos. | Cierres de los cinco chats; S06.07 | CT-08, CT-11, CT-12, CT-13, CT-14 |

La validación externa ya dispone de referencia en este dataset; no es opcional por falta de etiquetas. Su conocimiento no autoriza usarla para decidir k o parámetros.

### Requisitos técnicos y entrega (MP, §§5–6, pp. 3)

- Python 3 con NumPy, pandas, Matplotlib o seaborn, SciPy y **scikit-learn 1.3 o posterior**, por sklearn.cluster.HDBSCAN. Google Colab está permitido.
- **Semillas fijas en todos los procesos aleatorios.** No se establece aquí un valor de semilla no acordado.
- Notebook ejecutable completo mediante **Reiniciar y ejecutar todo**, sin errores y con **salidas visibles**.
- Figuras con título, ejes rotulados y leyenda cuando corresponda; código propio, comentado y con cita de fuentes de código reutilizado.
- Producto individual: **MP1_Apellido_Nombre.ipynb**, combinando código, resultados y Markdown explicativo. Entrega: **sesión 6**; el PDF no aporta fecha de calendario. Peso: **30% de la calificación del curso**.

Apoyo técnico: S02.05, secciones de implementación de los cinco chats y CT-05. La exigencia de entorno, semillas y ejecución procede ahora de MP y no de una convención inventada. Registrar además versiones concretas y procedencia de datos sigue siendo una recomendación de trazabilidad.

### Rúbrica oficial (MP, §7, p. 4)

| Criterio | Expectativa resumida | Puntos |
|---|---|---:|
| Exploración y preprocesamiento | Exploración clara y escalamiento justificado con evidencia. | 10 |
| Número de grupos | Tres criterios o más, aplicación e interpretación correctas y decisión argumentada. | 15 |
| Aplicación de los métodos | Cinco métodos, parámetros justificados y resultados visualizados. | 20 |
| Validación interna y estabilidad | Tabla completa, ruido tratado correctamente y remuestreo. | 15 |
| Validación externa | ARI, NMI, contingencia y contraste con validación interna. | 10 |
| Interpretación de los grupos | Perfiles correctos y descripción en términos del problema. | 10 |
| Conclusiones | Recomendación, supuestos y limitaciones sustentados. | 10 |
| Calidad del notebook | Reproducibilidad, orden, explicación y figuras legibles. | 10 |
| **Total** | | **100** |

### Particularidades verificadas de notebooks y materiales

Las seis notebooks N1–N6 se leyeron en el commit personal indicado en §8. **Revisión estática por el tutor**; las salidas guardadas no certifican reproducción actual ni autonomía del estudiante. Las celdas se numeran desde 1 en el JSON del notebook; se incluye ID cuando existe.

1. **Densidad:** N5, celda 11, ID `440f2cbc`, calcula `k = len(set(y) - {-1})` y lo pasa a K-means y espectral. Aunque su introducción dice reservar etiquetas para evaluar, esta celda sí las usa para fijar k. Es una demostración sintética y **no debe trasladarse al miniproyecto**, que lo prohíbe. Relación: CT-06 y CT-14.
2. **Estabilidad:** N6, celdas 8–9, función `estabilidad`, ID `686180f2`, aplica remuestreo **solo a K-means**, con B=50 por defecto. Su resumen tabular presenta media y mínimo; el entregable exige **media y dispersión**, en **al menos tres métodos** y 30 repeticiones o más. Copiar el laboratorio no cubre por sí solo el requisito. Relación: CT-05 y CT-12.
3. **Sesión 2:** N1, celda 4, implementa manualmente `Kmeans`; N2, celda 7, contiene umbralización iterativa de imagen. Además, P02 desarrolla un laboratorio con **scikit-learn sobre Iris**, diapositivas 27–35. El estudio de S02.07 contempla ambas fuentes; no asumir que las dos notebooks reproducen todo lo desarrollado en las diapositivas. N1 fue comprendido y ejecutado por el estudiante en 01_KMeans; N2 e Iris no ejecutados. La revisión de S3 confirma que el historial evolC se almacena antes del recálculo, duplicando la posición inicial. El estudiante verificó la duplicación, pero no aplicó la corrección. La aplicación de KMeans con biblioteca sigue pendiente; no es obligatorio completar todos los experimentos manuales propuestos por el tutor.

Distinguir código, Markdown, salida guardada y salida recién ejecutada; estado del kernel y orden de ejecución pueden ocultar dependencias. Leer una solución o ejecutar celdas dadas es práctica guiada. La evidencia futura debe identificar resultado real y ayuda recibida; añadir archivo/celda cuando sea necesario. No se modifica material original. No se prescribe aquí cómo implementar el miniproyecto.

## 8. Fuentes oficiales, conexiones y bibliografía complementaria

Consulta de fuentes oficiales de base: **27 de noviembre de 2026**. Las localizaciones académicas anteriores fueron contrastadas con el texto de los PDF. No se infiere aprendizaje del estudiante a partir de esa consulta. En 01_KMeans se consultaron P01, P02, N1, N2 y transcripciones S2/S3 con los alcances de §1. Última comparación del repositorio fuente durante S02.07: sin cambios respecto al commit de referencia. El 30 de noviembre se volvió a consultar el registro global vigente, SHA `9d973aa31b72cb303c57d93f4efc2c271439bf10` (v1.0).

### Materiales principales del profesor

[Portada del curso](https://cursosfmat.github.io/Aprendizaje_No_Supervisado/) y [repositorio fuente](https://github.com/CursosFMAT/Aprendizaje_No_Supervisado). Para reproducir esta verificación se fijan las siguientes copias al commit `5b97e97f2376f708fae66aa1ee75e409c6a3a086`. Los siete PDF tienen el mismo SHA de blob que las copias del repositorio personal en el commit indicado abajo.

- **P01:** [Sesion1-Introduccion.pdf](https://github.com/CursosFMAT/Aprendizaje_No_Supervisado/blob/5b97e97f2376f708fae66aa1ee75e409c6a3a086/Sesion_1/Sesion1-Introduccion.pdf).
- **P02:** [Sesion2-KMedias.pdf](https://github.com/CursosFMAT/Aprendizaje_No_Supervisado/blob/5b97e97f2376f708fae66aa1ee75e409c6a3a086/Sesion_2/Sesion2-KMedias.pdf).
- **P03:** [Sesion3-Jerarquico.pdf](https://github.com/CursosFMAT/Aprendizaje_No_Supervisado/blob/5b97e97f2376f708fae66aa1ee75e409c6a3a086/Sesion_3/Sesion3-Jerarquico.pdf).
- **P04:** [Sesion4-GMM.pdf](https://github.com/CursosFMAT/Aprendizaje_No_Supervisado/blob/5b97e97f2376f708fae66aa1ee75e409c6a3a086/Sesion_4/Sesion4-GMM.pdf).
- **P05:** [Sesion5-Densidad_Espectral.pdf](https://github.com/CursosFMAT/Aprendizaje_No_Supervisado/blob/5b97e97f2376f708fae66aa1ee75e409c6a3a086/Sesion_5/Sesion5-Densidad_Espectral.pdf).
- **P06:** [Sesion6-Validacion.pdf](https://github.com/CursosFMAT/Aprendizaje_No_Supervisado/blob/5b97e97f2376f708fae66aa1ee75e409c6a3a086/Sesion_6/Sesion6-Validacion.pdf).
- **MP:** [Miniproyecto1-Agrupamiento.pdf](https://github.com/CursosFMAT/Aprendizaje_No_Supervisado/blob/5b97e97f2376f708fae66aa1ee75e409c6a3a086/Miniproyecto_1/Miniproyecto1-Agrupamiento.pdf), cuatro páginas, consultadas completas.

### Notebooks del repositorio personal

Commit consultado en v1.0: `c265bc2811d9a630fe1d9d6d5f3af1fc1cca25ed`. Las celdas fuente y Markdown fueron leídas; no se ejecutaron por el tutor ni se validaron todas las salidas o figuras guardadas. En S02.07 se confirmaron N1 y N2 sin cambios respecto a ese commit (SHA de blob N1 `d0e47ee364b891cec4b14e0ba99883ddca962856`, N2 `36b6eb1466260b4db3d12a23bb439b9431f1138a`). Resultados prácticos de N1: §3, ejecuciones del estudiante, sin verificar incorporación de sus cambios locales al repositorio.

- **N1:** [miniKmeans.ipynb](https://github.com/Gabriel-Rivero-Uady-MIA/Aprendizaje_No_Supervisado/blob/c265bc2811d9a630fe1d9d6d5f3af1fc1cca25ed/Unidad%201/2_K-medias/miniKmeans.ipynb).
- **N2:** [ejemploUmbralizaciónDeImagen.ipynb](https://github.com/Gabriel-Rivero-Uady-MIA/Aprendizaje_No_Supervisado/blob/c265bc2811d9a630fe1d9d6d5f3af1fc1cca25ed/Unidad%201/2_K-medias/ejemploUmbralizaci%C3%B3nDeImagen.ipynb).
- **N3:** [laboratorio_jerarquico.ipynb](https://github.com/Gabriel-Rivero-Uady-MIA/Aprendizaje_No_Supervisado/blob/c265bc2811d9a630fe1d9d6d5f3af1fc1cca25ed/Unidad%201/3_Agrupamiento_Jerarquico/laboratorio_jerarquico.ipynb).
- **N4:** [laboratorio_gmm.ipynb](https://github.com/Gabriel-Rivero-Uady-MIA/Aprendizaje_No_Supervisado/blob/c265bc2811d9a630fe1d9d6d5f3af1fc1cca25ed/Unidad%201/4_GMM/laboratorio_gmm.ipynb).
- **N5:** [laboratorio_densidad_espectral.ipynb](https://github.com/Gabriel-Rivero-Uady-MIA/Aprendizaje_No_Supervisado/blob/c265bc2811d9a630fe1d9d6d5f3af1fc1cca25ed/Unidad%201/5_Agrupamiento_Por_Densidad/laboratorio_densidad_espectral.ipynb).
- **N6:** [laboratorio_validacion.ipynb](https://github.com/Gabriel-Rivero-Uady-MIA/Aprendizaje_No_Supervisado/blob/c265bc2811d9a630fe1d9d6d5f3af1fc1cca25ed/Unidad%201/6_Validacion_Interpretacion_de_Agrupamientos/laboratorio_validacion.ipynb).

### Conexiones de transcripciones reportadas por el Chat Maestro

En v1.0 no se accedió a las cinco transcripciones S2–S6. En 01_KMeans estuvieron disponibles; se consultó S2 temáticamente (incluido enfoque profesionalizante al inicio) y S3 hasta aproximadamente 15:10. Se conservan las referencias reportadas para continuidad, con estado de contraste separado de los PDF. No se presentan como citas textuales ni contenido comprobado los intervalos aún no revisados.

| Transcripción e intervalo reportado | Conexión prevista | Secciones/CT | Contraste disponible |
|---|---|---|---|
| S3, 00:00–15:10 | Revisión de K-means. | S02.07; CT-04, CT-05 | Contrastado en transcripción: revisión de N1, historial evolC (08:44–09:57), ejecuciones distintas y grupos vacíos. |
| S3, 01:12:32–01:13:10 | Ward e inercia. | S03.02; CT-04 | P03, diapositivas 14 y 33, confirma la conexión conceptual; intervalo oral pendiente. |
| S4, 01:45–02:43 | Relación GMM/K-means. | S04.03, S04.06; CT-08 | P04, diapositivas 5 y 16, desarrolla esa relación. |
| S5, 00:00–09:27 | Continuación de Mahalanobis. | S04.02; CT-03, CT-10 | P01, diapositiva 24, y P04, diapositiva 6, sustentan el concepto. |
| S5, 30:19–31:30 | Limitaciones geométricas. | S05.01; CT-08 | P05, diapositiva 4, presenta formas no convexas. |
| S5, 01:06:26–01:06:53 | HDBSCAN y enlace simple. | S05.03; CT-09 | P05, diapositiva 16, confirma la conexión conceptual. |
| S6, 48:26–50:31 | Sesgos de métricas internas. | S06.02; CT-07, CT-08 | P06, diapositiva 11, los desarrolla. |

Pendiente de contraste: resto de S3 y conexiones S4–S6, en los chats correspondientes. Consultar las instrucciones vigentes en cada chat. La verificación por PDF de un concepto no verifica el momento exacto de una grabación.

### Bibliografía externa: solo material complementario

Referencias conservadas de la emisión anterior, verificadas entonces el 27 de noviembre de 2026. Identificación y disponibilidad de página/registro no equivalen a lectura exhaustiva. Los enlaces stable cambian; cotejar con la versión instalada. Ninguna referencia externa sustituye P01–P06 o MP.

- **R1 — Libro académico.** James, G., Witten, D., Hastie, T., Tibshirani, R. y Taylor, J. (2023). *An Introduction to Statistical Learning: with Applications in Python*. Capítulo de aprendizaje no supervisado. [Recursos oficiales](https://www.statlearning.com/resources-python).
- **R2 — Documentación primaria.** Equipo de scikit-learn. *Clustering*, familias de métodos y evaluación. [Guía oficial](https://scikit-learn.org/stable/modules/clustering.html).
- **R3 — Documentación primaria.** Equipo de scikit-learn. *Preprocessing data*. [Guía oficial](https://scikit-learn.org/stable/modules/preprocessing.html).
- **R4 — Documentación primaria.** Comunidad SciPy. *scipy.cluster.hierarchy.linkage*. [Referencia oficial](https://docs.scipy.org/doc/scipy/reference/generated/scipy.cluster.hierarchy.linkage.html).
- **R5 — Documentación primaria.** Equipo de scikit-learn. *Gaussian mixture models*. [Guía oficial](https://scikit-learn.org/stable/modules/mixture.html).
- **R6 — Documentación primaria.** Comunidad SciPy. *scipy.spatial.distance.mahalanobis*. [Referencia oficial](https://docs.scipy.org/doc/scipy/reference/generated/scipy.spatial.distance.mahalanobis.html).
- **R7 — Artículo académico.** Rousseeuw, P. J. (1987). *Silhouettes: A graphical aid to the interpretation and validation of cluster analysis*. Journal of Computational and Applied Mathematics, 20, 53–65. DOI: 10.1016/0377-0427(87)90125-7. [Registro y acceso en KU Leuven](https://wis.kuleuven.be/statdatascience/robust/papers/publications-1987/rousseeuw-silhouettes-jcam-sciencedirectopenarchiv.pdf/view). El DOI del editor no pudo abrirse directamente; se verificó el registro académico del autor.
- **R8 — Revisión académica.** von Luxburg, U. (2010, versión depositada). *Clustering Stability: An Overview*. [Registro primario arXiv:1007.1075](https://arxiv.org/abs/1007.1075). Se cita la versión depositada para distinguir depósito y volumen editorial.
- **R9 — Artículo académico e implementación.** McInnes, L., Healy, J. y Astels, S. (2017). *hdbscan: Hierarchical density based clustering*. Journal of Open Source Software, 2(11), 205. [Artículo original](https://joss.theoj.org/papers/10.21105/joss.00205). Complemento: [HDBSCAN en scikit-learn](https://scikit-learn.org/stable/modules/generated/sklearn.cluster.HDBSCAN.html).
- **R10 — Documentación primaria.** Equipo de scikit-learn. *adjusted_rand_score*, acuerdo entre particiones ajustado por azar. [Referencia oficial](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.adjusted_rand_score.html).

## 9. Versionado y control del estudiante

El estudiante decide qué versión incorpora y comparte. Ningún chat debe asumir acceso automático al repositorio, sincronización entre conversaciones ni persistencia de cambios solo propuestos en mensajes.

Protocolo: consultar versión vigente → estudiar y registrar evidencia local → preparar propuesta consolidada con versión base → decisión del estudiante → incorporación por el estudiante o acción expresamente autorizada → compartir versión vigente con el siguiente chat.

**Convención de esta edición:** v1.0 como línea base; v1.1, v1.2, etc., para consolidaciones compatibles; v2.0 para reorganización sustantiva aprobada; v1.0.1 para correcciones menores. Mantener identificadores; nuevos CT reciben ID nuevo. No renumerar las 32 secciones; conservar historial de reemplazos.

Cada actualización identificará fecha, versión base/nueva, autor de propuesta, decisión del estudiante, secciones/CT afectados, cambios de estado, evidencia/localizadores, ampliaciones, referencias y pendientes. Reconciliar propuestas sobre bases distintas sin sobrescribir evidencia silenciosamente.

### Historial

| Versión | Fecha | Cambio | Evidencia de aprendizaje incorporada |
|---|---|---|---|
| v1.0 | 2026-11-27 | Revisión previa a incorporación: fuentes oficiales, referencias CT, requisitos y rúbrica de MP, cautelas de notebooks y cierre local de siete campos. Se mantienen identificadores, objetivos, dependencias y evaluación. | Ninguna; todo el aprendizaje permanece Pendiente. |
| v1.1 | 2026-11-30 | Consolidación integrada de 01_KMeans propuesta por el tutor académico a solicitud del estudiante. Base v1.0, SHA 9d973aa31b72cb303c57d93f4efc2c271439bf10. Actualización de tracker, fichas CT, evidencia, acceso, continuidad y metodología; sin cambiar IDs ni objetivos. Incorporación pendiente de revisión del estudiante. | 7 secciones verificadas, S02.07 cierre parcial autorizado tras P04.1, 9 CT verificados en alcance inicial, 3 parciales y 2 pendientes; evidencias en §§3–4. |

### Continuidad

- Estudiante: revisar v1.1, decidir incorporación y compartir versión vigente; no se ha modificado GitHub.
- Preparación: consultar instrucciones iniciales de 02_Jerarquico, confirmar versiones de P03, N3 y Transcript_Sesion_3.txt. Usar los antecedentes de §§3–4 para no repetir conceptos verificados.
- Fuentes: contrastar intervalos pendientes de S3–S6 según la sesión; materiales y referencias de v1.0 conservados con los alcances de §1.
- Aprendizaje: iniciar S03.01. Priorizar jerarquías, enlaces, Ward, dendrogramas y aplicación con bibliotecas; recuperar competencias pendientes de K-means en prácticas relevantes, no completar automáticamente los experimentos manuales omitidos.
- Entorno: en S02.07 se utilizó un `.venv` independiente en `Unidad 1/2_K-medias` administrado con uv. El estudiante planteó considerar un entorno global de Unidad 1 a partir de la siguiente sesión; aún no decidido.

La emisión de v1.1 no acredita actividades distintas de las evidencias consignadas ni avance de ejecución del miniproyecto.

### Decisiones operativas adicionales y alcance de esta revisión

Se mantienen las definiciones operativas de estados, el esquema de versionado y los identificadores documentales P01–P06, MP y N1–N6, enlaces fijados a commits y celdas contadas desde 1, establecidos en v1.0. Estos identificadores de fuentes no sustituyen ni renumeran Sxx.xx o CT-xx. No se añade metodología de implementación del miniproyecto. La copia completa actualizada se entrega separada del repositorio, con nombre original y versión v1.1, conforme a la solicitud del estudiante. La base se consultó por el conector GitHub; por falta de acceso directo a sus bytes desde el entorno de archivos, la copia se reconstruyó a partir del texto recuperado. Se preservaron apartados, objetivos, fichas, requisitos y referencias; no se certifica identidad textual byte a byte de las partes no modificadas. Revisar el diff antes de incorporar.
