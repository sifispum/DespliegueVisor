# DespliegueVisor

<div align="center">

# SIG Pumpunya - Accesibilidad Vial Post-Sísmica

**Sistema de Información Geográfica para la evaluación de accesibilidad vial post-sísmica en el Anexo de Pumpunya, Chupaca - 2026**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-18.6-336791?logo=postgresql&logoColor=white)
![PostGIS](https://img.shields.io/badge/PostGIS-3.6-2E7D32)
![pgRouting](https://img.shields.io/badge/pgRouting-4.0.1-1565C0)
![FastAPI](https://img.shields.io/badge/FastAPI-0.143.3-009688?logo=fastapi&logoColor=white)
![Leaflet](https://img.shields.io/badge/Leaflet-1.9.4-199900?logo=leaflet&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![Estado](https://img.shields.io/badge/estado-en%20l%C3%ADnea-brightgreen)

[**Visor en vivo**](https://desplieguevisorsig.pages.dev/) ·
[**Documentación de la API**](https://desplieguevisor.onrender.com/docs) ·
[**Script de base de datos**](db/sig_pumpunya_cloud.sql)

</div>

---

## Tabla de contenidos

1. [Descripción](#descripción)
2. [Contexto del problema](#contexto-del-problema)
3. [Objetivos e hipótesis](#objetivos-e-hipótesis)
4. [Resultados principales](#resultados-principales)
5. [Arquitectura del sistema](#arquitectura-del-sistema)
6. [Metodología de desarrollo](#metodología-de-desarrollo)
7. [Modelo de dispersión de escombros](#modelo-de-dispersión-de-escombros)
8. [Modelo de datos](#modelo-de-datos)
9. [Escenarios y sesiones](#escenarios-y-sesiones)
10. [Funciones SQL del esquema `sig`](#funciones-sql-del-esquema-sig)
11. [API REST](#api-rest)
12. [Visor web](#visor-web)
13. [Estructura del repositorio](#estructura-del-repositorio)
14. [Instalación y ejecución local](#instalación-y-ejecución-local)
15. [Despliegue en Internet](#despliegue-en-internet)
16. [Limitaciones](#limitaciones)
17. [Trabajo futuro](#trabajo-futuro)
18. [Referencias principales](#referencias-principales)

---

## Descripción

Este repositorio contiene el **código fuente del despliegue en Internet** del SIG desarrollado para evaluar cómo el colapso de viviendas de adobe bloquea las vías del Anexo de Pumpunya y qué viviendas pierden el acceso vehicular a los puntos de auxilio tras el **sismo M5.4 del 18 de julio de 2026**.

El sistema integra:

- **Base de datos espacial** en PostgreSQL con PostGIS y pgRouting.
- **Modelo geométrico de dispersión de escombros** que calcula el ancho libre efectivo de cada tramo.
- **Rutas de menor costo** (algoritmo de Dijkstra) para medir distancia y aislamiento de viviendas.
- **Simulador de escenarios** con sesiones independientes por usuario, historial y deshacer.
- **Estimación de ubicación óptima** de nuevos puestos de auxilio.
- **Visor web en pantalla dividida** con Leaflet para comparar escenarios lado a lado.

> **Tipo de investigación:** aplicada-**Diseño:** no experimental, transversal-**Muestra:** censal (46 predios, 61 tramos, 7 puntos de interés).

---

## Contexto del problema

| Dato                   | Valor                                                                            |
| ---------------------- | -------------------------------------------------------------------------------- |
| Evento                 | Sismo M5.4 del 18/07/2026, 21:24 h (IGP)                                         |
| Epicentro              | 14 km al SSO de Chupaca, profundidad 9.5 km                                      |
| Intensidad máxima      | VI (Mercalli Modificada)                                                         |
| Balance INDECI (20/07) | 5 fallecidos-32 heridos-398 damnificados-52 viviendas destruidas                 |
| Ubicación del anexo    | Distrito de Chongos Bajo, provincia de Chupaca, Junín (3 232 - 3 350 m s. n. m.) |
| Material predominante  | Adobe y quincha                                                                  |

Los reportes oficiales consignaron **conteos agregados**, sin indicar qué tramos de vía ni qué viviendas quedaron comprometidos. En los videos de dron analizados, **7 de 54 tramos** de carretera y callejón aparecen bloqueados por escombros. Este SIG aporta la estructura geoespacial que faltaba para priorizar el despeje de vías y la atención a viviendas aisladas.

---

## Objetivos e hipótesis

**Objetivo general:** determinar en qué medida el desarrollo de un SIG influye en la precisión de la evaluación de accesibilidad vial post-sísmica en el Anexo de Pumpunya.

| Hipótesis | Indicador                                                      | Umbral      |
| --------- | -------------------------------------------------------------- | ----------- |
| **H1**    | κ de Cohen en la clasificación de tramos                       | > 0.80      |
| **H2**    | Diferencia media relativa de distancias (SIG vs. post-sísmico) | ± 10 %      |
| **H3**    | κ de Cohen en la clasificación de viviendas                    | > 0.60      |
| **H4**    | Error absoluto medio del SIG frente a línea recta              | SIG < recta |

---

## Resultados principales

| Indicador                                      | Resultado                                                                              |
| ---------------------------------------------- | -------------------------------------------------------------------------------------- |
| Geometrías válidas (`ST_IsValid`)              | **100 %** (46 predios, 61 tramos, 7 puntos, 57 nodos)                                  |
| Red vial                                       | 57 nodos-61 tramos-**un solo componente conexo**                                       |
| Bloqueos observados reproducidos por el modelo | **6 de 7**                                                                             |
| Concordancia simple en tramos                  | **88.9 %** (48 de 54)                                                                  |
| κ de Cohen en tramos (H1)                      | **0.604**-IC 95 % [0.265 - 0.854]                                                      |
| κ de Cohen en viviendas (H3)                   | **0.307**-IC 95 % [0.000 - 0.788]                                                      |
| Sensibilidad / VPP / VPN (tramos)              | 85.7 % / 54.5 % / **97.7 %**                                                           |
| Matriz de confusión de tramos                  | TP = 6-FP = 5-FN = 1-TN = 42                                                           |
| H2 y H4                                        | **No contrastables** (solo la vivienda 19 conservó ruta vehicular en ambos escenarios) |

**Decisión:** ninguna hipótesis específica fue respaldada con la evidencia disponible (H1 y H3 no alcanzan el umbral; H2 y H4 no son contrastables).

**Interpretación operativa:** el modelo tiene un **sesgo conservador** (5 falsos positivos frente a 1 falso negativo). Un tramo declarado _libre_ es altamente confiable (VPN 97.7 %); un tramo marcado como _bloqueado_ debe tomarse como **candidato a verificación y despeje prioritario** (VPP 54.5 %).

### Casos de simulación de referencia

| Prueba                                      | Resultado                                                                                      |
| ------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| Escenario previo                            | 0 tramos bloqueados-0 de 44 viviendas sin acceso                                               |
| Escenario observado                         | 7 tramos bloqueados-39 de 44 viviendas sin acceso                                              |
| Escenario del modelo                        | 11 tramos no libres (7 parciales + 4 totales)-43 viviendas sin acceso                          |
| Colapso simulado de los predios 20, 21 y 22 | Se bloquean los tramos 41 y 42-42 de 44 viviendas sin acceso                                   |
| Nodo óptimo de auxilio                      | **Nodo 40** → reduce de 42 a **4** las viviendas sin acceso (junto a los 3 puestos existentes) |

### Rendimiento medido

| Operación                      | Local  | Internet |
| ------------------------------ | ------ | -------- |
| Validación del modelo          | 0.20 s | -        |
| Cálculo de distancias          | 0.20 s | -        |
| Cambio de estado de un predio  | 0.09 s | 0.64 s   |
| Carga inicial de capas GeoJSON | -      | 0.50 s   |
| Ubicación óptima (pgRouting)   | 0.73 s | 1.06 s   |

---

## Arquitectura del sistema

### Despliegue en Internet (este repositorio)

```mermaid
flowchart LR
    U(["Usuario<br/>navegador"])

    subgraph CF["Cloudflare Pages"]
        WEB["Visor estático<br/>index.html-app.js<br/>config.js-styles.css<br/>Leaflet 1.9.4"]
    end

    subgraph RD["Render - plan gratuito"]
        API["FastAPI + Uvicorn<br/>pool de conexiones<br/>sesiones con expiración"]
    end

    subgraph AV["Aiven for PostgreSQL 18.6"]
        DB[("PostGIS 3.6<br/>pgRouting 4.0.1<br/>esquema sig")]
    end

    UR["UptimeRobot<br/>keep-alive cada 10 min"]
    GM["Google Maps<br/>mapa base satelital"]

    U -->|HTTPS| WEB
    WEB -->|"GET / POST / DELETE<br/>JSON y GeoJSON"| API
    API -->|"SSL-rol api_sig"| DB
    WEB -.->|teselas| GM
    UR -.->|"GET /api/salud"| API
```

### Entorno local (investigación)

En el entorno local se publicaban las capas con **GeoServer (WMS)** y vistas SQL parametrizadas. En Internet se reemplazó por un _endpoint_ GeoJSON en FastAPI porque la JVM de GeoServer supera la memoria del plan gratuito.

```mermaid
flowchart LR
    Q["QGIS 3.44<br/>digitalización"] -->|"importación<br/>EPSG:32718"| ST[("PostgreSQL<br/>esquema staging")]
    ST --> SIG[("Esquema sig<br/>10 tablas-14 funciones")]
    SIG --> GS["GeoServer 3.0.1<br/>:8080-WMS + SLD"]
    SIG --> FA["FastAPI :8000<br/>simulador REST"]
    GS --> LF["Leaflet<br/>pantalla dividida"]
    FA --> LF
```

### Herramientas utilizadas

| Componente           | Herramienta                                                    | Función                                   |
| -------------------- | -------------------------------------------------------------- | ----------------------------------------- |
| Digitalización       | QGIS 3.44.14                                                   | Capas ráster y vectoriales                |
| Base de datos        | PostgreSQL 18 + PostGIS 3.6                                    | Geometrías, estados y cálculos espaciales |
| Análisis de redes    | pgRouting 4.0.1                                                | Rutas de menor costo (`pgr_dijkstraCost`) |
| API                  | FastAPI 0.143.3-psycopg2 2.9.13-Pydantic 2.13.5-Uvicorn 0.54.0 | Servicio REST del simulador               |
| Visualización        | Leaflet 1.9.4                                                  | Visor web de doble mapa                   |
| Análisis estadístico | Python 3.12-NumPy-pandas-SciPy-Matplotlib                      | κ, McNemar, bootstrap, sensibilidad       |
| BD en la nube        | Aiven for PostgreSQL                                           | Alojamiento del esquema `sig`             |
| Servicio             | Render                                                         | Alojamiento de la API                     |
| Visor                | Cloudflare Pages                                               | Alojamiento estático                      |
| Monitoreo            | UptimeRobot                                                    | Disponibilidad continua                   |
| Datos de contexto    | ShakeMap USGS-videos de dron                                   | Intensidad sísmica y estado observado     |

---

## Metodología de desarrollo

Se empleó la **Metodología de Desarrollo Web GIS en Forma de Y (YWDM)** de Ananda et al. (2016): las fases 1 a 4 se ejecutan en paralelo en una línea GIS y una línea Web, y la fase 5 las integra.

```mermaid
flowchart TB
    F1["<b>Fase 1</b>-Planificación y definición del problema"]
    F1 --> A1 & B1

    subgraph GIS["Línea GIS"]
        direction TB
        A1["<b>Fase 2</b>-Análisis<br/>requisitos GIS"] --> A2["<b>Fase 3</b>-Diseño<br/>geodatabase y modelo de bloqueo"]
        A2 --> A3["<b>Fase 4</b>-Adquisición de datos<br/>QGIS → PostGIS → funciones SQL"]
    end

    subgraph WEB["Línea Web"]
        direction TB
        B1["<b>Fase 2</b>-Análisis<br/>requisitos Web"] --> B2["<b>Fase 3</b>-Diseño<br/>API y visor"]
        B2 --> B3["<b>Fase 4</b>-Construcción<br/>prototipo del visor"]
    end

    A3 --> F5
    B3 --> F5
    F5["<b>Fase 5</b>-Integración y despliegue<br/>GeoServer-FastAPI-Leaflet-Nube"]
```

> Se adaptó a las condiciones del estudio: no se realizaron pruebas de aceptación con usuarios ni capacitación (se sustituyeron por pruebas funcionales y evaluación de concordancia), y el mantenimiento queda fuera del alcance por el corte transversal.

---

## Modelo de dispersión de escombros

Un muro de adobe que colapsa proyecta un **prisma triangular de escombros** hacia la calzada. El modelo es una versión geométrica simplificada, propia del estudio e inspirada en Anelli et al. (2020).

### Fórmulas

```text
Wd          = H-f / tan(α)                      ancho del escombro en planta
invasión    = max(0, Wd − max(0, d − Ws/2))       parte que invade la calzada
W_efectivo  = max(0, Ws − (invasión_izq + invasión_der))
```

| Símbolo | Significado                           | Valor                            |
| ------- | ------------------------------------- | -------------------------------- |
| `H`     | Altura del muro del predio            | Por predio (2.8 - 3.2 m)         |
| `f`     | Factor de colapso                     | 1.0 total-0.5 parcial            |
| `α`     | Ángulo de reposo del adobe            | 37°                              |
| `Ws`    | Ancho nominal de la vía               | 6.48 m carretera-5.38 m callejón |
| `d`     | Distancia del predio al eje de la vía | Calculada con PostGIS            |

Se toma la **mayor invasión por cada lado** de la vía y solo se evalúan predios con colapso total o parcial a **menos de 10 m** de un tramo de carretera o callejón.

### Clasificación del tramo

```mermaid
flowchart TD
    S(["Tramo de vía"]) --> T{"¿Es sendero<br/>o no recibe escombros?"}
    T -- Sí --> L["<b>libre</b>"]
    T -- No --> W["Calcular W_efectivo"]
    W --> C1{"W_efectivo ≥ 3.0 m"}
    C1 -- Sí --> L
    C1 -- No --> C2{"W_efectivo ≥ 0.9 m"}
    C2 -- Sí --> P["<b>bloqueada_parcial</b><br/>pasa una persona,<br/>no un vehículo"]
    C2 -- No --> TT["<b>bloqueada_total</b>"]
```

### Rutas

| Red           | Tramos usados                                      | Propósito                                       |
| ------------- | -------------------------------------------------- | ----------------------------------------------- |
| **Vehicular** | Solo carreteras y callejones en estado `libre`     | Acceso de vehículos de emergencia               |
| **Peatonal**  | Toda la red (incluye senderos y tramos bloqueados) | Se asume que las personas superan los escombros |

La distancia de cada vivienda al puesto más cercano suma: _enlace vivienda-tramo_ + _recorrido mínimo en la red_ + _enlace puesto-nodo_. Si el tramo de frente está bloqueado, la vivienda queda **sin acceso vehicular**.

### Parámetros del modelo (`sig.parametros`)

| Clave               | Valor | Descripción                                              |
| ------------------- | ----- | -------------------------------------------------------- |
| `alpha_grados`      | 37    | Ángulo de reposo del adobe                               |
| `factor_parcial`    | 0.5   | Fracción de altura que cae a la calle en colapso parcial |
| `umbral_vehiculo_m` | 3.0   | Ancho libre mínimo para un vehículo                      |
| `umbral_total_m`    | 0.9   | Ancho libre mínimo para una persona                      |
| `max_busca_m`       | 10    | Distancia máxima de búsqueda de predios colapsados       |
| `radio_auxilio_m`   | 1000  | Radio máximo a un puesto de auxilio                      |
| `mmi_pumpunya`      | 5.59  | Intensidad Mercalli (ShakeMap USGS, solo contexto)       |

> Los parámetros se fijaron **antes** del análisis y no se recalibraron con los resultados.

---

## Modelo de datos

Principio de diseño: **cada geometría se almacena una sola vez**; los estados se registran en tablas aparte por **escenario** y **sesión**. El sistema de referencia es **EPSG:32718** (WGS 84 / UTM 18S).

```mermaid
erDiagram
    NODOS ||--o{ VIAS : "source / target"
    NODOS ||--o{ AUXILIO : "nodo_id"
    PREDIOS ||--o{ PREDIO_ESTADO : "predio_id"
    VIAS ||--o{ VIA_ESTADO : "seg_id"
    VIAS ||--o{ BLOQUEOS : "seg_id"
    PREDIOS ||--o{ BLOQUEOS : "predio_id"
    PREDIOS ||--o{ SIM_HISTORIAL : "predio_id"

    PREDIOS {
        int id PK
        text uso "vivienda, iglesia, escuela, otro"
        text barrio
        text estado_post
        float altura_muro_m
        int via_frente
        multipolygon geom
    }
    VIAS {
        int seg_id PK
        int via_id
        text tipo_via "carretera, callejon, sendero"
        float ancho_m
        text estado_obs
        int source FK
        int target FK
        linestring geom
    }
    NODOS {
        int id PK
        point geom
    }
    PUNTOS {
        int id PK
        text nombre
        text tipo
        bool es_auxilio
        point geom
    }
    PARAMETROS {
        text clave PK
        float valor
        text descripcion
    }
    PREDIO_ESTADO {
        text escenario PK
        text sesion_id PK
        int predio_id PK
        text estado_post
    }
    VIA_ESTADO {
        text escenario PK
        text sesion_id PK
        int seg_id PK
        text estado_post
        float w_efectivo_m
        bool acceso_vehiculo
        bool acceso_peatonal
        int id_viv_bloqueo
    }
    BLOQUEOS {
        text escenario PK
        text sesion_id PK
        int seg_id PK
        int predio_id PK
        int lado
        float wd_m
        float invasion_m
    }
    AUXILIO {
        int id PK
        text escenario
        text sesion_id
        point geom
        int nodo_id FK
        float nodo_dist
    }
    SIM_HISTORIAL {
        bigint id PK
        text sesion_id
        int predio_id
        text estado_anterior
        text estado_nuevo
        timestamptz creado
    }
```

| Grupo                              | Tablas                                               |
| ---------------------------------- | ---------------------------------------------------- |
| **Geometrías (una sola vez)**      | `predios`, `vias`, `nodos`, `puntos`, `parametros`   |
| **Estados por escenario y sesión** | `predio_estado`, `via_estado`, `bloqueos`, `auxilio` |
| **Historial del simulador**        | `sim_historial`                                      |

---

## Escenarios y sesiones

El visor compara cuatro escenarios. Los fijos usan sesiones reservadas; cada usuario del simulador trabaja con una sesión propia.

| Escenario en el visor      | `escenario` en BD | `sesion_id`  | Descripción                                                                    |
| -------------------------- | ----------------- | ------------ | ------------------------------------------------------------------------------ |
| **Previo al sismo**        | `antes`           | `base`       | Todos los predios sin daño, todas las vías libres                              |
| **Post-sísmico observado** | `despues`         | `base`       | Estado tomado de videos de dron (referencia)                                   |
| **Modelo (validación)**    | `simulacion`      | `validacion` | Se replican los predios colapsados observados y el modelo calcula los bloqueos |
| **Simulación**             | `simulacion`      | `s<hash>`    | Sesión del usuario; parte del escenario previo                                 |

> Las sesiones `base`, `validacion` y `prueba` están **protegidas** contra modificaciones del usuario. Al arrancar, la API ejecuta `sig.validar()` para dejar disponible la capa del modelo.

```mermaid
sequenceDiagram
    autonumber
    actor U as Usuario
    participant V as Visor Leaflet
    participant A as API FastAPI
    participant D as PostGIS + pgRouting

    U->>V: Abre el visor
    V->>A: POST /api/sesion
    A->>D: sig.sim_iniciar(sesión)
    D-->>A: copia del escenario previo
    A-->>V: id de sesión + resumen

    U->>V: Clic sobre un predio (Colapso total)
    V->>A: GET /api/sesion/{s}/predio_en
    A-->>V: predio más cercano en 3 m
    V->>A: POST /api/sesion/{s}/predio
    A->>D: sig.sim_set_predio(...)
    D->>D: sig.calcular_vias(...)
    D-->>A: sig.resumen(...)
    A-->>V: tramos bloqueados y viviendas sin acceso
    V->>A: GET /api/capas/vias-predios-auxilio
    A-->>V: GeoJSON en EPSG:4326
    V-->>U: Mapa actualizado

    U->>V: Ubicación óptima
    V->>A: GET /api/sesion/{s}/optimo
    A->>D: sig.ubicacion_optima(sesión)
    D-->>V: 5 mejores nodos candidatos
```

---

## Funciones SQL del esquema `sig`

El esquema contiene **14 funciones** SQL y PL/pgSQL:

| Función               | Propósito                                                                      |
| --------------------- | ------------------------------------------------------------------------------ |
| `param`               | Devuelve el valor numérico de un parámetro de `sig.parametros`                 |
| `lado_de`             | Indica en qué lado de una línea está un punto (`1` o `-1`)                     |
| `calcular_vias`       | Aplica el modelo de dispersión de escombros y clasifica cada tramo             |
| `dist_red`            | Ruta de menor costo de cada vivienda a un puesto (modo vehicular o peatonal)   |
| `distancias`          | Por vivienda: distancia vehicular, peatonal, en línea recta y estado de acceso |
| `resumen`             | Conteos totales y distancias medias de un escenario y sesión                   |
| `ubicacion_optima`    | Evalúa cada nodo como puesto candidato y devuelve los 5 mejores                |
| `sim_iniciar`         | Crea una sesión de simulación si no existe                                     |
| `sim_reset`           | Reinicia la sesión desde el escenario previo                                   |
| `sim_set_predio`      | Cambia el estado de un predio, registra el historial y recalcula las vías      |
| `sim_deshacer`        | Revierte el último cambio del historial y recalcula                            |
| `sim_agregar_auxilio` | Agrega un puesto de auxilio en la sesión                                       |
| `sim_quitar_auxilio`  | Elimina un puesto agregado en la sesión                                        |
| `validar`             | Replica el estado observado, ejecuta el modelo y devuelve TP / FP / FN / TN    |

---

## API REST

**URL base:** `https://desplieguevisor.onrender.com`-Documentación interactiva (OpenAPI): [`/docs`](https://desplieguevisor.onrender.com/docs)

| Método   | Endpoint                                | Descripción                                                 |
| -------- | --------------------------------------- | ----------------------------------------------------------- |
| `GET`    | `/`                                     | Información del servicio                                    |
| `GET`    | `/api/salud`                            | Verificación de salud (usada por UptimeRobot)               |
| `GET`    | `/api/resumen/{nombre}`                 | Resumen de un escenario fijo: `antes`, `despues` o `modelo` |
| `POST`   | `/api/sesion`                           | Crea una sesión de simulación independiente                 |
| `GET`    | `/api/sesion/{s}/resumen`               | Resumen de la sesión activa                                 |
| `GET`    | `/api/sesion/{s}/predio_en?lon=&lat=`   | Predio ubicado en unas coordenadas (radio 3 m)              |
| `POST`   | `/api/sesion/{s}/predio`                | Cambia el estado de un predio                               |
| `POST`   | `/api/sesion/{s}/deshacer`              | Deshace el último cambio                                    |
| `POST`   | `/api/sesion/{s}/reiniciar`             | Restablece la simulación al escenario previo                |
| `GET`    | `/api/sesion/{s}/optimo`                | 5 mejores nodos para un nuevo puesto de auxilio             |
| `POST`   | `/api/sesion/{s}/auxilio`               | Agrega un puesto de auxilio (`lon`, `lat`)                  |
| `DELETE` | `/api/sesion/{s}/auxilio/{id}`          | Quita un puesto agregado                                    |
| `GET`    | `/api/capas/vias?escenario=&sesion=`    | Capa de vías en GeoJSON (EPSG:4326)                         |
| `GET`    | `/api/capas/predios?escenario=&sesion=` | Capa de predios en GeoJSON                                  |
| `GET`    | `/api/capas/auxilio?escenario=&sesion=` | Capa de puestos de auxilio en GeoJSON                       |

**Estados válidos de un predio:** `sin_dano`-`afectada_leve`-`colapso_parcial`-`colapso_total`

### Ejemplo

```bash
# 1. Crear una sesión
curl -X POST https://desplieguevisor.onrender.com/api/sesion

# 2. Colapsar el predio 20 en la sesión devuelta
curl -X POST https://desplieguevisor.onrender.com/api/sesion/<SESION>/predio \
     -H "Content-Type: application/json" \
     -d '{"predio_id": 20, "estado": "colapso_total"}'

# 3. Ver los mejores nodos para un nuevo puesto
curl https://desplieguevisor.onrender.com/api/sesion/<SESION>/optimo
```

> El plan gratuito de Render suspende el servicio por inactividad. La primera petición puede tardar unos segundos; el monitor de UptimeRobot mitiga este efecto.

### Adaptaciones para operar en Internet

1. Entrega de capas en **GeoJSON** reproyectadas a EPSG:4326 (reemplaza al WMS de GeoServer).
2. Conexión **cifrada con SSL** y manejo de conexiones cerradas por inactividad.
3. **Expiración de sesiones** tras 30 minutos sin uso, con límite de 60 sesiones activas.
4. Límite de **dos cálculos simultáneos** de ubicación óptima.
5. Rol de base de datos restringido `api_sig`: escritura solo sobre las tablas de estado por sesión, sin privilegios sobre predios, vías, nodos, puntos y parámetros.

---

## Visor web

Aplicación estática (sin paso de compilación) con dos mapas sincronizados sobre imagen satelital de Google.

| Función               | Descripción                                                                             |
| --------------------- | --------------------------------------------------------------------------------------- |
| **Pantalla dividida** | Dos mapas sincronizados con selector de escenario independiente por panel               |
| **Tabla resumen**     | Tramos bloqueados y viviendas sin acceso de los cuatro escenarios                       |
| **Modos de clic**     | Solo ver-Colapso total-Colapso parcial-Afectada leve-Sin daño-Colocar puesto de auxilio |
| **Controles**         | Deshacer-Reiniciar-Ubicación óptima-Quitar último puesto                                |
| **Etiquetas**         | Cada predio muestra su identificador                                                    |

### Leyenda

| Color             | Elemento                  |
| ----------------- | ------------------------- |
| Verde             | Vía libre                 |
| Naranja           | Vía bloqueada parcial     |
| Rojo              | Vía bloqueada total       |
| Amarillo          | Predio afectado leve      |
| Naranja           | Predio en colapso parcial |
| Rojo              | Predio en colapso total   |
| Blanco (contorno) | Predio sin daño           |
| Estrella azul     | Puesto de auxilio         |

---

## Estructura del repositorio

```text
DespliegueVisor/
├── api/
│   ├── main.py                    # Servicio FastAPI (simulador + capas GeoJSON)
│   └── requirements.txt           # Dependencias de Python
├── db/
│   └── sig_pumpunya_cloud.sql     # Esquema sig: tablas, funciones y datos (pg_dump)
├── web/
│   ├── index.html                 # Estructura del visor
│   ├── app.js                     # Lógica: mapas, simulador y llamadas a la API
│   ├── config.js                  # URL de la API, centro y zoom del mapa
│   └── styles.css                 # Tema oscuro y estilos del panel
└── README.md
```

---

## Instalación y ejecución local

### Requisitos

- PostgreSQL 14+ con las extensiones **PostGIS** y **pgRouting** (la investigación usó PostgreSQL 18.6, PostGIS 3.6 y pgRouting 4.0.1)
- Python 3.12
- Cualquier servidor de archivos estáticos (por ejemplo, el módulo `http.server` de Python)

### 1. Clonar el repositorio

```bash
git clone https://github.com/sifispum/DespliegueVisor.git
cd DespliegueVisor
```

### 2. Crear y cargar la base de datos

```bash
createdb -U postgres sig_pumpunya_db
psql -U postgres -d sig_pumpunya_db -c "CREATE EXTENSION postgis;"
psql -U postgres -d sig_pumpunya_db -c "CREATE EXTENSION pgrouting;"
psql -U postgres -d sig_pumpunya_db -f db/sig_pumpunya_cloud.sql
```

Verificación rápida (debe devolver `6 | 5 | 1 | 42`):

```sql
SELECT * FROM sig.validar();
```

### 3. Ejecutar la API

```bash
cd api
python -m venv .venv
source .venv/bin/activate          # En Windows: .venv\Scripts\activate
pip install -r requirements.txt

# Opción A: variables sueltas (valores por defecto entre paréntesis)
export PGHOST=localhost            # (localhost)
export PGPORT=5432                 # (5432)
export PGDATABASE=sig_pumpunya_db  # (sig_pumpunya_db)
export PGUSER=postgres             # (postgres)
export PGPASSWORD=tu_contraseña

# Opción B: cadena de conexión completa (tiene prioridad)
# export DATABASE_URL="postgresql://usuario:clave@host:puerto/sig_pumpunya_db?sslmode=require"

uvicorn main:app --reload --port 8000
```

Abre <http://localhost:8000/docs> para ver la documentación interactiva.

### 4. Servir el visor

Edita `web/config.js` para apuntar a tu API local:

```js
const CONFIG = {
  API: 'http://localhost:8000',
  CENTRO: [-12.1583, -75.265],
  ZOOM: 18,
};
```

Y sirve la carpeta `web`:

```bash
python -m http.server 5500 --directory web
```

Abre <http://localhost:5500>.

### Variables de entorno de la API

| Variable                                                 | Descripción                                                                                |
| -------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| `DATABASE_URL`                                           | Cadena de conexión completa (acepta el prefijo `postgres://`); si existe, ignora las demás |
| `PGHOST`, `PGPORT`, `PGDATABASE`, `PGUSER`, `PGPASSWORD` | Conexión por parámetros separados                                                          |

> **Nunca** subas credenciales al repositorio. Usa variables de entorno en Render y en tu entorno local.

---

## Despliegue en Internet

```mermaid
flowchart LR
    GH["GitHub<br/>rama main"] -->|"auto-deploy<br/>carpeta api/"| R["Render<br/>servicio web"]
    GH -->|"auto-deploy<br/>carpeta web/"| C["Cloudflare Pages<br/>sitio estático"]
    D["Aiven<br/>PostgreSQL + PostGIS"] --- R
    R --- C
    M["UptimeRobot"] -.->|"/api/salud<br/>cada 10 min"| R
```

| Servicio                 | Configuración                                                                                                                                                   |
| ------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Aiven for PostgreSQL** | Habilitar `postgis` y `pgrouting`; cargar `db/sig_pumpunya_cloud.sql`; crear el rol restringido `api_sig`                                                       |
| **Render**               | Servicio web desde la carpeta `api/`-_Build:_ `pip install -r requirements.txt`-_Start:_ `uvicorn main:app --host 0.0.0.0 --port $PORT`-Variable `DATABASE_URL` |
| **Cloudflare Pages**     | Directorio de salida `web/`-sin comando de compilación-despliegue automático por cambios en `main`                                                              |
| **UptimeRobot**          | Monitor HTTP cada 10 min sobre `/api/salud` para evitar la suspensión del plan gratuito                                                                         |

Al cambiar de dominio, actualiza `API` en `web/config.js`.

---

## Limitaciones

- **Ajuste interno, no validación externa:** la digitalización y el estado observado se contrastaron con los videos conociendo previamente las discrepancias del modelo.
- **Una sola fuente y un solo observador:** videos de dron, sin levantamiento de campo; el estado observado se registró solo como libre / bloqueado.
- **Ancho de vía uniforme por tipo:** en 10 de los 22 predios colapsados la distancia al eje es menor que la mitad del ancho asignado, lo que explica gran parte de los falsos positivos.
- **Falso negativo del tramo 13:** ningún predio digitalizado alcanza ese tramo; no se modelan derrumbes de ladera ni licuación del suelo.
- **H3 no es independiente de H1:** la clasificación de viviendas se deriva del estado de los tramos y hereda sus errores.
- **Prevalencia desbalanceada (88.6 % de viviendas sin acceso):** produce la _paradoja del kappa_; por eso se reportan también PABAK (0.818) y AC1 de Gwet (0.896).
- **Dependencia de un solo tramo:** la conectividad vehicular de casi todo el centro poblado depende del tramo 41.
- **Alcance espacial:** 44 viviendas, una iglesia y una escuela del sector central; no representa la totalidad del anexo.
- **Sensibilidad alta:** en 135 combinaciones de parámetros, κ de tramos osciló entre 0.133 y 0.707 y κ de viviendas entre 0.024 y 0.876.
- **Disponibilidad:** el despliegue usa planes gratuitos sin garantía de servicio.

> Esta herramienta es **un apoyo a la decisión**, no sustituye la inspección técnica en campo.

---

## Trabajo futuro

- Levantamiento de campo con medición real del ancho de cada tramo y de la altura de cada muro.
- Registro del estado observado en tres clases (libre, parcial, total) con ancho libre medido.
- Ampliación a la totalidad de viviendas del anexo y a otros centros poblados del valle del Mantaro.
- Calibración con datos distintos a los de validación y uso de más fuentes.
- Incorporación de derrumbes de ladera, licuación del suelo y enfoques probabilísticos de bloqueo.
- Migración a infraestructura con disponibilidad garantizada, capacitación y pruebas de aceptación con usuarios (COER Junín, Municipalidad de Chongos Bajo, Defensa Civil, Ministerio de Salud).


---

## Referencias principales

- Ananda, F., Kuria, D. N. y Ngigi, M. M. (2016). Towards a new methodology for Web GIS development. _International Journal of Software Engineering & Applications, 7_(4), 47-66.
- Anelli, A., Mori, F. y Vona, M. (2020). Fragility curves of the urban road network based on the debris distributions of interfering buildings. _Applied Sciences, 10_(4), 1289.
- Singh, G. A. P., Bhattacharya, S. P. y Gupta, S. (2020). The accessibility of urban neighborhoods when buildings collapse due to an earthquake. _Transportation Research Part D, 86_, 102439.
- Ertuğay, K., Argyroudis, S. y Düzgün, H. Ş. (2016). Accessibility modeling in earthquake case considering road closure probabilities. _International Journal of Disaster Risk Reduction, 17_, 49-66.
- Geurs, K. T. y van Wee, B. (2004). Accessibility evaluation of land-use and transport strategies. _Journal of Transport Geography, 12_(2), 127-140.
- Tavera, H., Nina, V. y Mamani, C. (2026). _El sismo de Chupaca del 18 de julio 2026 (M5.4)_ (Informe Técnico N.° 018-2026/IGP). Instituto Geofísico del Perú.
- Cohen, J. (1960). A coefficient of agreement for nominal scales. _Educational and Psychological Measurement, 20_(1), 37-46.
- Dijkstra, E. W. (1959). A note on two problems in connexion with graphs. _Numerische Mathematik, 1_(1), 269-271.

