# DOC-02 Análisis regulatorio y SORA (borrador v0.1)

Dic 22, 2026 · @Xabier

Qué permiso necesitaría la operación del ConOps (DOC-01), qué nivel de riesgo le asigna SORA 2.5 y qué habría que demostrar. Es un análisis «como si» (DOC-01 §1): no es una solicitud ni sustituye el criterio de la autoridad. Normativa consultada el 22/12/2026; §11 dice qué se leyó en la fuente oficial y qué no.

## 1. Conclusiones

1. **La operación es de categoría específica.** La abierta prohíbe soltar material y volar fuera de la vista. Hace falta una autorización operacional basada en SORA 2.5.
2. **El ensayo de suelta más asequible es SAIL II:** a la vista, en zona controlada en tierra, en campo abierto y fuera de la CTR de Blagnac (§4, E1).
3. **Blagnac es mal sitio para ensayar la suelta.** El mismo ensayo sube a SAIL IV o más si se considera entorno de aeropuerto y no hay acuerdo con el control aéreo (E2). A menos de 2,5 km de una pista, además, el vuelo a la vista necesita un acuerdo específico.
4. **La ciudad sale entre SAIL III y SAIL V**, según la densidad y las mitigaciones que se acepten (E4). El centro de Toulouse está dentro de la CTR, y allí la DGAC exige una zona reservada (ZRT) para volar fuera de la vista.
5. **El ConOps choca con la norma francesa en la altura.** Fuera de la vista y con 2 kg o más, el límite general es de 50 m; el ConOps prevé un crucero a 60–100 m (§6).
6. **El DAL A no lo pide EASA.** Sus medios de cumplimiento admiten DAL C hasta SAIL IV y DAL B para SAIL V y VI (§8). Requiere un ADR.

## 2. Operación analizada

| Dato | Valor | Origen |
| --- | --- | --- |
| Aeronave | Cuadricóptero Holybro X500 V2, sin marcado de clase | DOC-08 |
| Dimensión característica | ≈0,75 m con hélices (0,50 m entre ejes de motor + hélice de 10"); **columna de 1 m** | Estimación; medir en el montaje |
| Masa al despegue | ≈3,0 kg estimada, <4 kg de límite | DOC-08 §4, AR-002 |
| Velocidad máxima | 12 m/s de crucero. SORA usa la máxima que se pueda ordenar: hay que limitarla a ≤25 m/s por configuración | DOC-01 §3; R-1 en §9 |
| Altura | Crucero a 60–100 m AGL, máximo 120 m; suelta a 15–25 m | DOC-01 §3 |
| Alcance | 5 km (sistema), ≥1,5 km (prototipo) | AR-003, ADR-009 |
| Vuelo | Fuera de la vista (BVLOS), de día, un piloto por dron | DOC-01 §3 |
| Carga | Paquete de ≤1 kg con paracaídas, sin mercancías peligrosas | DOC-01 |
| Contención | Geofence de PX4 y FTS independiente, sin paracaídas de aeronave | ADR-002, D7 |

Una plataforma mayor (opción C de DOC-08 §4) que pase de 1 m iría a la columna de 3 m y sumaría un punto de riesgo en tierra en casi todos los casos.

La misión habla de farmacia: **las muestras biológicas o medicamentos clasificados como mercancía peligrosa quedan fuera** de este análisis. SORA los excluye, y si suponen un riesgo alto para terceros llevan a la categoría certificada.

## 3. Categoría y vía de autorización

| Vía | ¿Sirve? | Motivo |
| --- | --- | --- |
| Categoría abierta | Solo para vuelos **sin suelta** | Art. 4 del Reglamento (UE) 2019/947: a la vista, ≤120 m, sin soltar material. Un dron de construcción propia de <25 kg vuela en A3, lejos de personas y zonas habitadas |
| Escenarios estándar (STS-01, STS-02) | No | Exigen dron con marcado C5 o C6 |
| PDRA-S01 (a la vista, zona controlada) | No para nuestro paquete | La versión de noviembre de 2026 admite sueltas, pero agrícolas, hortícolas o forestales |
| PDRA-G01 / G02 (fuera de la vista) | Por estudiar | G01: espacio no controlado y con vigilancia del tráfico. G02: espacio reservado o atípico. No se ha comprobado si admiten la suelta |
| **Autorización con SORA 2.5** | **Sí** | Vía general. En Francia se pide a la DSAC; en España, a AESA |
| Club de aeromodelismo (art. 16) | Quizá, con carga de ≤500 g | Régimen nacional francés, ver §6.3 |

**Calendario.** Según las fuentes consultadas, SORA 2.0 deja de ser medio aceptable el 1 de enero de 2027 (ED Decision 2026/010/R, de noviembre de 2026). Las autorizaciones vigentes duran hasta que caduquen. Este análisis usa solo SORA 2.5.

## 4. Determinación del SAIL

SORA cruza el riesgo en tierra (GRC) con el riesgo en el aire (ARC). Del cruce sale el SAIL, de I a VI, que fija cuánto hay que demostrar.

### 4.1 Riesgo en tierra

GRC inicial para la columna de 1 m y ≤25 m/s (SORA 2.5, tabla 2). Cuenta la densidad **más alta** de la zona de operación y su margen, no la media.

| Zona sobrevolada | GRC inicial |
| --- | --- |
| Zona controlada en tierra (solo personas implicadas) | 1 |
| <5 hab/km² | 2 |
| <50 hab/km² | 3 |
| <500 hab/km² | 4 |
| <5.000 hab/km² | 5 |
| <50.000 hab/km² | 6 |
| >50.000 hab/km² o concentraciones | 7 |

Toulouse tiene 514.819 habitantes (INSEE, 2023) en unos 118 km²: unos 4.350 hab/km² de media. Como manda el máximo y no la media, una ruta por el centro cae casi con seguridad en la fila de <50.000, es decir, GRC 6. Falta medirlo con la malla de población (PA-REG-03).

**Mitigaciones**

| Mitigación | Efecto posible | Aplicación aquí |
| --- | --- | --- |
| M1(A) Personas a cubierto | −1 (baja), −2 (media) | Candidata en ciudad, con robustez baja. Hay que justificar que la gente está en edificios y que el dron no los atraviesa |
| M1(B) Restricciones operacionales | −1 (media), −2 (alta) | Exige datos que prueben menos gente expuesta (horario, ruta). Sin datos no se cuenta |
| M1(C) Observación del suelo | −1 (baja) | No: el dron no lleva cámara (D4). Solo con observadores en tierra |
| M2 Menor daño en el impacto | −1 (media), −2 (alta) | No: sin paracaídas de aeronave (D7). El FTS corta los motores, no reduce el impacto |

El paracaídas **del paquete** no cuenta como M2, porque no frena al dron.

### 4.2 Riesgo en el aire

| Entorno por debajo de 500 ft | ARC inicial |
| --- | --- |
| Entorno de aeropuerto en clase B, C o D | ARC-d |
| Entorno de aeropuerto en clase E, F o G | ARC-c |
| Espacio controlado, fuera del entorno de aeropuerto | ARC-c |
| No controlado, sobre zona urbana | ARC-c |
| No controlado, sobre zona rural | ARC-b |
| Atípico o segregado (p. ej. una ZRT) | ARC-a |

Reducciones que interesan al proyecto:

- **Vuelo a la vista:** baja un nivel, pero nunca hasta ARC-a. Partiendo de ARC-d puede exigirse además un acuerdo con el control aéreo; si se exige y no se consigue, no hay rebaja y E2 se queda en SAIL VI.
- **Acuerdo con el control aéreo:** ARC-a si garantiza que no entrará tráfico tripulado en el volumen, ARC-b si solo presta servicio (guía de EASA, no vinculante). Una autorización del control aéreo no basta por sí sola.
- **Ciudad en espacio no controlado:** se puede argumentar ARC-b si el tráfico es comparable al rural (guía de la DGAC).

### 4.3 Escenarios

Tabla de cruce (SORA 2.5, tabla 7):

| GRC final | ARC-a | ARC-b | ARC-c | ARC-d |
| --- | --- | --- | --- | --- |
| ≤2 | I | II | IV | VI |
| 3 | II | II | IV | VI |
| 4 | III | III | IV | VI |
| 5 | IV | IV | IV | VI |
| 6 | V | V | V | VI |
| 7 | VI | VI | VI | VI |

| Escenario | GRC | ARC | **SAIL** |
| --- | --- | --- | --- |
| **E1.** Ensayo de suelta a la vista, zona controlada, campo, fuera de CTR | 1 | b (la vista no permite bajar a ARC-a) | **II** |
| **E2.** Lo mismo en Blagnac, entorno de aeropuerto, sin acuerdo | 1 | d → c por volar a la vista, si se acepta la rebaja | **IV** (VI sin rebaja) |
| **E2 bis.** Blagnac con acuerdo del control aéreo | 1 | b con servicio, a con garantía de segregación | **II o I** |
| **E3.** Fuera de la vista, campo, <50 hab/km² | 3 | b | **II** |
| **E3 bis.** Fuera de la vista, <500 hab/km² | 4 | b | **III** |
| **E4.** Reparto urbano, <5.000 hab/km² | 5; 4 con M1(A) baja | a (ZRT) o b | **IV; III con M1(A)** |
| **E4 bis.** Reparto por el centro, <50.000 hab/km² | 6; 5 con M1(A) baja | a (ZRT) o b | **V; IV con M1(A)** |

En ciudad, si no se consigue bajar de ARC-c, el mínimo es SAIL IV aunque se acepte M1(A).

**Escenario de referencia: E1** para el primer ensayo real de suelta, en campo fuera de la CTR de Blagnac (decidido por Xabier el 22/12/2026). Para el estudio en simulación se propone E4 bis.

## 5. Contención

La contención protege la zona adyacente, la que el dron alcanzaría en 3 minutos a velocidad máxima. A 25 m/s son 4,5 km, así que se aplica el mínimo de 5 km.

Para la columna de 1 m, suponiendo que en la zona adyacente la gente está a cubierto:

| SAIL | Adyacente <50.000 hab/km² y sin concentraciones de más de 40.000 personas a 1 km | Concentraciones de 40.000 a 400.000 | Sin límite de densidad o más de 400.000 |
| --- | --- | --- | --- |
| I y II | Baja | Media | Alta |
| III | Baja | Baja | Media |
| IV a VI | Baja | Baja | Baja |

A los escenarios E1 a E4 bis les basta en principio la contención **baja**, que en Francia se declara. El criterio, según la guía de la DGAC, es que ningún fallo simple probable saque al dron del volumen, o menos de 10⁻³ por hora de vuelo. Para la media es 10⁻⁴.

**Lo que ya encaja:** la geofence de PX4 (SR-FMS-001) y el FTS con GNSS y alimentación propios (SR-FTS-004) van más allá de lo que pide el nivel bajo. **Lo que falta:** demostrarlo por análisis y ensayo. La guía pide también al menos 3 s entre la salida de la geografía de vuelo y la activación del FTS, algo que hay que usar al dimensionar el volumen de contingencia (TBD-5).

**Margen en tierra.** Como primera aproximación se toma 1:1, tantos metros de margen como altura de vuelo: 120 m a la altura máxima.

### 5.1 El paquete también cuenta

En los textos de SORA consultados no se ha encontrado un método específico para la carga que se suelta. Se propone tratar el paquete como un segundo objeto que cae y meter toda su dispersión en la zona controlada. Deriva = altura / velocidad de descenso × viento:

| Suelta | Descenso | Viento de 8 m/s | Ráfaga de 11 m/s |
| --- | --- | --- | --- |
| 15 m | 5 m/s | 24 m | 33 m |
| 25 m | 5 m/s | 40 m | 55 m |
| 25 m | 4 m/s | 50 m | 69 m |

La zona de suelta de ejemplo (`tls_dz_01` en `ops/toulouse.geojson`) tiene **10 m de radio** y admite sueltas hasta 30 m, más que los 25 m del ConOps. Ese radio describe dónde se abre el gancho, no dónde cae el paquete. La zona sin personas tiene que ser bastante mayor (R-3).

Con 1 kg a 5 m/s el impacto es de 12,5 J, lejos de los 80 J que DOC-04 usa como referencia. TBD-6 puede fijarse con margen por debajo de los 12,6 m/s que dan 80 J.

## 6. Francia: Toulouse y Blagnac

### 6.1 Espacio aéreo

- **CTR de Blagnac:** clase D, desde la superficie hasta 2.000 ft AMSL (AIP, 26/11/2026). Con sus vértices publicados se ha comprobado que el hub provisional (43,6045 N, 1,4440 E) está **dentro**, a 1,1 km del borde y a unos 5,3 km del umbral más próximo (32R).
- **El volumen de ejemplo de `ops/toulouse.geojson` contiene el umbral 32R.** El fichero ya avisa de que las zonas son ilustrativas, pero no debe usarse ni como borrador de una solicitud.
- **Fuera de la vista en espacio controlado:** la guía SORA de la DGAC (26/02/2026) dice que «doit se faire en ZRT», es decir, en una zona reservada temporal.
- **Alturas a la vista cerca de una pista con instrumentos o de más de 1.200 m**, salvo acuerdo: nada a menos de 2,5 km; 30 m entre 2,5 y 5 km; 60 m entre 5 y 8 km; 100 m entre 8 y 10 km. En cualquier otro punto de la CTR hace falta acuerdo del control aéreo a partir de 50 m.

La suelta a 15–25 m cabe en esos límites. El crucero a 60–100 m, no.

### 6.2 Límite de altura fuera de la vista

El decreto (arrêté) del 3 de diciembre de 2020, art. 8, limita el vuelo fuera de la vista a **50 m** si el dron pesa 2 kg o más, y a 120 m si pesa menos. El límite no se aplica en espacio segregado. Con unos 3 kg, el ConOps solo es viable con ZRT o bajando el crucero a menos de 50 m. Se ha leído en el texto inicial de 2020; falta contrastar la redacción vigente (PA-REG-01).

### 6.3 Trámites

| Trámite | Detalle |
| --- | --- |
| Registro | Operador y dron (≥800 g) en AlphaTango |
| Identificación electrónica | Obligatoria en categoría específica desde 2024 |
| Solicitud | A la DSAC con el análisis SORA. Plazo recomendado: 3 meses la primera vez (SAIL I y II), sin garantía |
| Zona poblada | Declaración a la prefectura con 10 días hábiles desde el 01/01/2026 (antes eran 5) |
| Vuelo fuera de la vista | Notificación previa |
| Seguro | La responsabilidad por daños en tierra es objetiva; hay que comprobar que la póliza cubre la actividad |
| Fuera de Francia | Trámite transfronterizo adicional, con al menos 3 meses |

**Alternativa del club de aeromodelismo.** La guía de la DSAC (2023) admite soltar carga en terrenos publicados en la información aeronáutica, con un **máximo de 500 g por suelta**, a la vista. El vuelo automático se permite si el piloto puede recuperar el mando en todo momento. Podría servir para probar el mecanismo con media carga sin pasar por SORA. Hay dos dudas: el régimen es solo para ocio y competición y excluye los vuelos de prueba de aeronaves que no son aeromodelos, y cada club pone sus condiciones. Hay que preguntarlo antes de contar con ello (PA-REG-02).

## 7. España: Donostia

Solo se usa como segunda ciudad en simulación. Lo que cambia, según el Real Decreto 517/2024:

- **Aviso al Ministerio del Interior:** al menos **5 días naturales** antes de volar en entorno urbano o sobre concentraciones de personas (art. 40.3.a). Una comunicación cubre los 5 días siguientes.
- **Espacio controlado:** prohibido, salvo a la vista por debajo de 60 m y fuera de zonas de aeródromo, o con un estudio coordinado con el control aéreo.
- **Aeródromos de uso público:** hasta 45 m de altura, la zona restringida mide 6 km a lo largo y 5 km a cada lado del eje. Dentro hay que coordinarse con el gestor, que dispone de un mes; el silencio equivale a una negativa.

No se ha analizado la situación concreta de Donostia respecto al aeropuerto de Hondarribia.

## 8. Qué exige cada SAIL

### 8.1 Diseño y DAL

| SAIL | Cómo se demuestra el diseño | DAL en los medios de cumplimiento de EASA |
| --- | --- | --- |
| I y II | Declaración del operador | No se pide (OSO#05 no exigido) |
| III | Declaración o marcado de clase | No contrastado |
| IV | Informe de verificación de diseño (DVR) de EASA, a 250 € la hora | DAL C, aceptable como medio de cumplimiento |
| V y VI | Certificado de tipo (Parte 21) | Catastrófico B, peligroso C, mayor D |

En los niveles IV a VI ningún fallo simple puede ser catastrófico. **El cuadricóptero no lo cumple (FC-13 y FC-14, DOC-04 §5)**, y ese es el obstáculo principal para la ciudad, por delante del nivel DAL.

**Propuesta para un ADR (sin decidir):** pasar F1, F6 y F9 de DAL A a **DAL B**, y revisar igual el resto (peligroso C, mayor D). Es la tabla de EASA para SAIL V y VI, así que cubre también el peor escenario urbano. No elimina el requisito de fallo simple.

**Aportación a PA-02 (DOC-04):** las dos versiones del MOC Light-UAS.2510-01 aclaran la duda de aplicabilidad: SAIL IV (01/02/2024) y SAIL V y VI (11/02/2025). Ambas definen «catastrófico» como el fallo del que se esperan una o más muertes, y «peligroso» como la pérdida del dron cuando razonablemente no se esperan. Por tanto, la misma caída puede tener distinta severidad en zona controlada y en ciudad. DOC-04 usa hoy una sola severidad para todo.

### 8.2 Objetivos de seguridad (OSO) para E1, SAIL II

Robustez exigida: N = no exigida, B = baja, M = media, A = alta. Se incluye IV para ver el salto hasta la ciudad.

| OSO | Tema | II | IV | Qué tiene el proyecto | Estado para E1 |
| --- | --- | --- | --- | --- | --- |
| 01 | Operador competente | B | A | Planes de DOC-09 | Parcial: falta DOC-12 |
| 02 | Fabricante competente | N | M | — | No exigido |
| 03 | Mantenimiento | B | M | — | **Falta** (DOC-12) |
| 04 | Diseño según norma de aeronavegabilidad | N | M | — | No exigido |
| 05 | Seguridad y fiabilidad del sistema | N | M | FHA (DOC-04) | No exigido |
| 06 | Enlace de mando y control | B | M | ADR-003, SR-COM-001 a 005 | Parcial: falta medirlo; TBD-2 abierto |
| 07 | Comprobación de la configuración | B | M | Configuración en DOC-09 §5, SR-FMS-009 | Parcial: falta lista de prevuelo |
| 08 | Procedimientos operacionales | **M** | A | Flujo y contingencias en DOC-01 | **Falta** (DOC-12); es el más exigente |
| 09 | Formación de la tripulación | B | M | — | **Falta** |
| 13 | Servicios externos | B | A | LTE y GNSS identificados | **Falta** evaluarlos |
| 16 | Coordinación de la tripulación | B | M | Roles en DOC-01 §2 | Parcial: falta el procedimiento |
| 17 | Aptitud de la tripulación | B | M | — | **Falta** (DOC-12) |
| 18 | Protección de la envolvente de vuelo | N | M | Límites de PX4 | No exigido |
| 19 | Recuperación ante error humano | N | M | — | No exigido |
| 20 | Interfaz hombre-máquina | B | M | QGroundControl | **Falta** evaluarla |
| 23 | Condiciones ambientales | B | M | AR-004, AS-003, SR-MSN-007 | Parcial: falta el procedimiento |
| 24 | Diseño para condiciones adversas | N | A | — | No exigido |

**Lectura:** para E1 casi todo lo que falta es operativo, no de diseño. **DOC-12 (manual de operaciones) es el documento que desbloquea la solicitud.**

La tabla sigue el anexo de EASA. El texto de JARUS da un nivel menos en OSO#04 (baja en IV, media en V).

### 8.3 Seguridad de la información (PA-SEC-04)

En la parte leída del anexo de EASA, la ciberseguridad solo aparece como un daño adicional que la autoridad puede considerar (art. 12 del reglamento), sin objetivos propios. Es coherente con lo anotado en DOC-15. Los requisitos SR-SEC se mantienen por la FHA, no por SORA.

### 8.4 U-space (fase 2)

El Reglamento (UE) 2021/664 solo obliga dentro de un espacio U-space designado. La presentación del proyecto recoge que EASA contaba uno solo en diciembre de 2026. No afecta a la fase 1.

## 9. Cambios propuestos en otros documentos

**Solo está decidido R-7; el resto no está aplicado.** Cada punto pendiente necesita su petición de cambio (DOC-09 §5).

| ID | Propuesta | Afecta a |
| --- | --- | --- |
| R-1 | Requisito nuevo: velocidad máxima ordenable ≤25 m/s, fijada por parámetro bajo control de configuración | DOC-03, SR-FMS |
| R-2 | Crucero <50 m AGL en Francia sin ZRT, o declarar que el perfil de 60–100 m supone una ZRT. Hacer que la altura máxima dependa de la operación | DOC-01 §3, AR-005, SR-FMS-002, `ops/` |
| R-3 | Separar en la configuración la zona donde se abre el gancho y la zona sin personas, que incluye la deriva | DOC-06, AS-001, AR-008 |
| R-4 | Ampliar AS-006: en Toulouse la CTR cubre también el centro, no solo el entorno del aeropuerto | DOC-03 |
| R-5 | ADR para revisar los DAL (§8.1) | DOC-03 §1, DOC-05 §6 |
| R-6 | Severidad dependiente del escenario (§8.1) | DOC-04 |
| R-7 | Terreno de ensayo de la suelta fuera de la CTR de Blagnac. **Decidido el 22/12/2026**; falta elegir el terreno | DOC-09 §7 |

## 10. Camino hasta el primer ensayo de suelta

1. Buscar un terreno fuera de la CTR (R-7) y medir allí distancias, densidad y espacio aéreo en Géoportail.
2. Volar sin soltar en categoría abierta A3, a la vista.
3. Escribir DOC-12 con los OSO de §8.2.
4. Fijar TBD-5, TBD-6 y el tamaño de la zona controlada (§5).
5. Ensayar la contención y el FTS en banco y en vuelo.
6. Pedir la autorización a la DSAC para E1, con al menos 3 meses de antelación.
7. Después, E3 fuera de la vista. La ciudad (E4) se queda en simulación.

## 11. Puntos abiertos y fuentes

- **PA-REG-01.** Leer en Légifrance la redacción vigente de los artículos 4 a 8 y del anexo I del decreto del 3 de diciembre de 2020. No se pudo abrir; las distancias y el límite de 50 m salen de la copia de una prefectura (texto inicial de 2020), y el decreto se modificó en diciembre de 2025.
- **PA-REG-02.** Elegir el terreno fuera de la CTR y anotar sus coordenadas. Si es de un club, preguntar por la altura, los multirrotores, el vuelo automático y la suelta de ≤500 g.
- **PA-REG-03.** Densidad máxima real de las rutas con la malla de población del INSEE (cierra también PA-03 de DOC-04).
- **PA-REG-04.** Preguntar a la DSAC cómo quiere que se trate la suelta en el análisis (§5.1) y si las PDRA G01 y G02 la admiten.
- **PA-REG-05.** Leer el texto oficial de la ED Decision 2026/010/R; la fecha de fin de SORA 2.0 y los cambios de las PDRA salen de una fuente secundaria.
- **PA-REG-06.** Criterios completos de M1(A) (anexo B de SORA) para confirmar el −1 en ciudad.
- **PA-REG-07.** ARC inicial: la figura de SORA no se pudo leer; la tabla de §4.2 sale de un artículo académico sobre SORA que usa 400 ft como umbral, no 500.
- **Propuesta en trámite:** la NPA 2026-103 permitiría soltar material en A3 sin autorización. No se ha encontrado el dictamen publicado a 22/12/2026. Si se aprueba, E1 dejaría de necesitar SORA.

| Fuente | Uso | Lectura |
| --- | --- | --- |
| [Anexo a la ED Decision 2025/018/R, SORA 2.5 (EASA)](https://www.easa.europa.eu/sites/default/files/dfu/annex_to_ed_decision_2025-018-r_1_2.pdf) | GRC, mitigaciones, OSO, contención | Oficial, parcial |
| [SORA 2.5, documento principal (JARUS)](http://jarus-rpas.org/wp-content/uploads/2024/06/SORA-v2.5-Main-Body-Release-JAR_doc_25.pdf) | Tabla SAIL, contención | Original, parcial |
| [Guía de EASA para abierta y específica, ed. 3](https://www.easa.europa.eu/en/downloads/139435/en) | Riesgo en el aire, acuerdos con el control aéreo | Oficial, no vinculante |
| [On SORA for High-Risk UAV Operations (arXiv 2303.02053)](https://arxiv.org/pdf/2303.02053) | ARC inicial por entorno | Secundaria |
| [MOC Light-UAS.2510-01, SAIL IV](https://www.easa.europa.eu/en/downloads/139355/en) y [SAIL V y VI](https://www.easa.europa.eu/sites/default/files/dfu/final_moc_light-uas_2510-01_sail_v_and_vi.pdf) | DAL, fallo simple, severidades | Oficial |
| [Informe de verificación de diseño (EASA)](https://www.easa.europa.eu/en/domains/drones-air-mobility/operating-drone/specific-category-civil-drones/design-verification-report) | DVR y tarifa | Oficial |
| [Nuevas PDRA y fin de SORA 2.0](https://eudroneport.com/blog/new-pdras-end-sora-2-0/) | ED Decision 2026/010/R | Secundaria |
| [NPA 2026-103 (EASA)](https://www.easa.europa.eu/en/downloads/144177/en) | Suelta en A3 | Oficial, propuesta |
| [Guide SORA, ed. 3 (DGAC, 26/02/2026)](https://www.ecologie.gouv.fr/sites/default/files/documents/Guide_SORA.pdf) | ZRT, contención, plazos | Oficial |
| [Categoría específica (DGAC)](https://www.ecologie.gouv.fr/politiques-publiques/exploitation-drones-categorie-specifique) | Trámites | Oficial |
| [AlphaTango, boletín 23 (DSAC)](https://salledelecture-ext.aviation-civile.gouv.fr/externe/DSAC/alphatango/AlphaTango_Bulletin_23/AlphaTango_Bulletin_23.html) | Aviso a la prefectura | Oficial |
| [Arrêté «Espace» de 2020 (copia de prefectura)](https://www.finistere.gouv.fr/contenu/telechargement/59433/455306/file/20201203_Arr%C3%AAt%C3%A9%20Espace.pdf) | Alturas y distancias | Texto inicial, sin consolidar |
| [Artículo 6](https://www.preventionbtp.fr/droit-de-la-prevention/article-6-de-l-arrete-du-3-decembre-2020-relatif-a-l-utilisation-de-l-espace-aerien-par-les-aeronefs-sans-equipage-a-bord_UoWgLrkaR3WyKUn2d3ujDL) y [artículo 8](https://content.preventionbtp.fr/pdf/droit_de_la_prevention/article-8-de-l-arrete-du-3-decembre-2020-relatif-a-l-utilisation-de-l-espace-aerien-par-les-aeronefs-sans-equipage-a-bord.pdf) (OPPBTP) | Días hábiles; 50 m con 2 kg o más | Secundaria |
| [AIP Francia, AD 2 LFBO (26/11/2026)](https://www.sia.aviation-civile.gouv.fr/media/dvd/eAIP_26_NOV_2026/FRANCE/AIRAC-2026-11-26/html/eAIP/FR-AD-2.LFBO-fr-FR.html) | CTR y umbrales | Oficial |
| [Guía de asociaciones de aeromodelismo (DSAC, 2023)](https://ecologique-solidaire.gouv.fr/sites/default/files/Guide_Associations_aeromodelisme.pdf) | Suelta en clubes | Oficial |
| [Población 2023 (Toulouse Métropole, datos del INSEE)](https://metropole.toulouse.fr/sites/toulouse-fr/files/2026-01/2026_bilan_chiffres_de_population.pdf) | Densidad media | Oficial |
| [Real Decreto 517/2024 (BOE)](https://www.boe.es/buscar/pdf/2024/BOE-A-2024-11377-consolidado.pdf) y [guía de zonas geográficas (AESA)](https://www.seguridadaerea.gob.es/sites/default/files/UAS-OPS-DT01_Ed.02_Zonas.geograficas.UAS.del.RDUAS.pdf) | España | Oficial |

Las fuentes se leyeron con una herramienta que extrae y resume el texto, a veces desde copias de semanas anteriores. Antes de usar una cifra en una solicitud real hay que cotejarla con el original.
