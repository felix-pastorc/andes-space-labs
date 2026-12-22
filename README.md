# andes-space-labs (AURA-7)

[![CI](https://github.com/felix-pastorc/andes-space-labs/actions/workflows/ci.yml/badge.svg)](https://github.com/felix-pastorc/andes-space-labs/actions/workflows/ci.yml)

**AURA-7** es un tablero interactivo de soporte preventivo **no diagnóstico** para el monitoreo de salud, radiación, cognición y ritmos circadianos durante misiones espaciales de 180 días. Desarrollado por **Andes Space Labs** para el **NASA Space Apps Challenge 2026** (*Create Health Monitoring Software for Astronauts on Space Missions*).

Demo en vivo: https://andes-space-labs.vercel.app

> **Aviso de alcance clínico:** Todas las alertas, correlaciones y recomendaciones se basan en umbrales y registros verificados de **NASA HRP** y **CSA**. No constituyen un diagnóstico médico ni reemplazan la evaluación de los *Flight Surgeons*.

---

## Características principales

- **Autonomía local ante latencia terrestre:** Funciona 100 % en el navegador sin backend ni conexión a Houston MCC (`0.2` → `18.6 min` de retraso en un sentido a lo largo de los 180 días).
- **Trazabilidad científica:** 52 registros verificados en `src/data/unified_nasa_csa_kb.json` (**35 NASA HRP** y **17 CSA**).
- **Copiloto autónomo sin encuestas manuales (Sprout-Bot v2.3):** Infiere estados psicológicos, cognitivos y autonómicos directamente a partir de la telemetría y las pruebas en vivo.
- **Separación estricta de fuentes:** Etiqueta cada medición como `[Audited Historical Telemetry]` (dataset inmutable de 180 días) o `[Live Demo Measurement]` (sobrescrituras temporales desde el Módulo 5).
- **Iluminación circadiana adaptable:** Tres espectros visuales (`day`, `sunset`, `night`) para contrarrestar los 16 amaneceres orbitales diarios.

---

## Módulos de la aplicación (7 vistas)

La interfaz se organiza en siete módulos en `src/components/modules/`, acompañados de cabecera con reloj/latencia (`TopEarthHeader`), navegación lateral responsiva (`SidebarNav`), simulador temporal de 180 días (`BottomMissionSimulator`), modal de paquete CCSDS asíncrono a Houston (`EarthSyncPacketModal`) y el copiloto `SproutBot` (`SproutBotHero`, `SproutBotFloatingWidget`, `SproutBotAvatarSvg`):

1. **Dashboard (`1_DashboardOverview.jsx`):** `SproutBotHero`, puntaje de preparación (`Readiness Score` 0–100 %) con delta respecto al día anterior, conteo semafórico (`Optimal`, `Warning`, `Critical`) y alertas activas trazables con enlaces directos.
2. **Health & Trends (`2_HealthTrendsModule.jsx`):** gráficos SVG interactivos de los 6 biomarcadores en 4 ventanas temporales (`1d`, `7d`, `30d`, `180d`) con líneas de umbral clínico y diferenciación entre historial y futuro proyectado.
3. **Radiation & EVARM (`3_RadiationEvarmModule.jsx`):** escáner anatómico interactivo basado en dosimetría CSA **EVARM** (piel 6x, cristalino 13x, médula ósea 25x) y **Radi-N2**, con 4 entornos de misión (`Transit Spacecraft`, `LEO / ISS Station`, `Suit / Rover (EVA)`, `Lunar / Martian Base`).
4. **Wellness & Veggie (`4_WellnessVeggieModule.jsx`):** invernadero interactivo **Veggie**, sintetizador nutricional anti-fatiga (*Omega-3 EPA/DHA*, *Flavonoides*, *Licopeno*) y anillos tipo smartwatch para ejercicio **ARED** y sueño.
5. **Cognition / Diagnostic Suite (`5_DiagnosticSuiteModule.jsx`):** cuatro estaciones interactivas con temporizadores y presets que sincronizan mediciones en vivo con `liveDemoOverrides`:
   - **ST-01** Neurocognitiva (PVT, 10 s, `ms`)
   - **ST-02** Oftalmología SANS / rejilla de Amsler (10 s, `%`)
   - **ST-03** Vestibular / seguimiento mano-ojo (10 s, `% ToT`)
   - **ST-04** Dinamómetro isométrico de agarre ISS (5 s, `KgF`)
   - *(El archivo `5_CognitionPvtModule.jsx` re-exporta este módulo como alias).*
6. **Mission, Earth & Log (`6_MissionAlertLogModule.jsx`):** acceso al envío simulado de paquete CCSDS a Houston, calendario de horarios circadianos e historial de alertas filtrable por estado (`Active Today`, `Monitoring`, `Resolved`), severidad y búsqueda de texto.
7. **Cabin Ecosystem (`7_MultiDeviceEcosystem.jsx`):** ecosistema de inteligencia ambiental (AmI) en 4 cuadrantes: perfil y calendario emocional simulado (*Cmdr. Elena Ríos*), smartwatch con alertas hápticas, HUD del casco EVA con paisajes AR (Andes, Bosque Valdiviano, Costa del Pacífico) y cabina inteligente.

---

## Motores y lógica de datos

- **`src/services/evaluationEngine.js`:** evalúa cada día frente a `clinical_thresholds`, calcula `readinessScore` (12–100), construye `activeAlerts` correlacionadas con citas HRP/CSA y define la postura y narrativa de Sprout-Bot.
- **`src/services/psychologicalInferenceEngine.js`:** motor de inferencia psicológica y HRI (v2.3) con 6 niveles de prioridad:
  1. `solar_shield` (`CSA-RAD-006`) — evento SPE, radiación acumulada ≥ 250 mSv o neutrones ≥ 1.5 mSv/d.
  2. `cognitive_fatigue` (`HRP-RISK-014`) — sueño < 6.0 h + PVT > 345 ms + CO₂ > 3.5 mmHg (o PVT crítico en vivo).
  3. `anxiety_overload` (`HRP-RISK-012`) — racha de pulso en reposo > 88 bpm o test vestibular crítico.
  4. `medical_assistant` (`HRP-RISK-009`) — ARED omitido, densidad ósea < 97.5 % o anomalías en pruebas en vivo.
  5. `isolation_disconnect` (`HRP-RISK-012`) — día > 60, latencia terrestre > 6.0 min y sin anomalías críticas.
  6. `optimal_motivated` (`HRP-RISK-012`) — todos los biomarcadores en rango óptimo y ARED completado.
- **`src/services/historyService.js`:** calcula deltas vs. ayer, promedios móviles de 7 y 30 días, series `1d`/`7d`/`30d`/`180d` y la bitácora acumulada con estados `Active Today`, `Monitoring` y `Resolved`.
- **`src/utils/circadianThemes.js`:** gestiona los 3 modos circadianos (`day`: 06:00–17:30 · 6500 K, `sunset`: 17:30–20:00 · 2700 K, `night`: 20:00–06:00 · 1800 K).

---

## Datos y umbrales clínicos

### Dataset de telemetría (`src/data/astronaut_telemetry_180d.json`)
- **Perfil:** `Deep Space Transit / Lunar-Mars Analog (180 Days)` (180 registros).
- **Eventos destacados:** ventana de tormenta solar (**SPE**) en los **días 110–114** y **31 días** con sesión ARED omitida.

### Umbrales (`src/data/unified_nasa_csa_kb.json`)

| Métrica | Unidad | Óptimo | Advertencia | Crítico |
| --- | --- | --- | --- | --- |
| `bone_density_index` | `%` | ≥ 97 (y ARED OK) | < 97 o ARED omitido | < 93 |
| `resting_heart_rate` | `bpm` | ≤ 78 | > 78 | > 88 |
| `cumulative_radiation_msv` | `mSv` | ≤ 120 | > 120 | ≥ 250 o evento SPE |
| `cabin_co2_mmhg` | `mmHg` | ≤ 2.5 | > 2.5 | > 3.5 |
| `sleep_hours` | `h` | ≥ 7.0 | < 7.0 | < 6.0 |
| `pvt_reaction_ms` | `ms` | ≤ 285 | > 285 | > 345 |

---

## Escenarios rápidos de demostración

El simulador inferior permite recorrer los días 1–180 (manualmente o con reproducción automática cada `1200 ms`) e incluye 4 accesos directos:

- **Día 25 (Nominal):** biomarcadores en rango óptimo y ARED completado (`optimal_motivated`).
- **Día 98 (ARED omitido):** activa `medical_assistant` y alertas de riesgo óseo/muscular.
- **Día 112 (SPE):** activa protocolo ALARA, alertas de neutrones Radi-N2 y escudo protector (`alert_protector`).
- **Día 145 (CO₂, sueño y fatiga):** combina deterioro de sueño, CO₂ y PVT (`cognitive_fatigue`).

---

## Stack técnico

- **React 18** (`^18.3.1`) y JavaScript (ES Modules)
- **Vite 5** (`^5.4.11`)
- **Tailwind CSS 3** (`^3.4.17`), PostCSS y Autoprefixer
- **Lucide React** (`^0.468.0`)
- Tipografías **Inter** y **JetBrains Mono** (Google Fonts)

---

## Arquitectura

El flujo de datos se ejecuta íntegramente en el navegador desde las fuentes estáticas y sobrescrituras en vivo hasta los servicios de evaluación y la interfaz React:

```mermaid
flowchart LR
    T["astronaut_telemetry_180d.json"] --> S
    K["unified_nasa_csa_kb.json"] --> S
    L["liveDemoOverrides (Módulo 5)"] --> S

    subgraph S["Lógica y utilidades"]
        EV["src/services/evaluationEngine.js"]
        HS["src/services/historyService.js"]
        PI["src/services/psychologicalInferenceEngine.js"]
        CT["src/utils/circadianThemes.js"]
    end

    S --> APP["src/App.jsx"]
    APP --> G["Globales (TopEarthHeader, SidebarNav, BottomMissionSimulator, EarthSyncPacketModal)"]
    APP --> C["Sprout-Bot (src/components/copilot/)"]
    APP --> M["7 Módulos (src/components/modules/)"]
```

---

## Estructura del proyecto

```text
src/
├── App.jsx             # Orquestador global de estado, servicios y vistas
├── main.jsx            # Punto de entrada React
├── index.css           # Estilos base, transiciones circadianas y animaciones AmI
├── components/
│   ├── copilot/        # Avatar SVG, tarjeta Hero y widget flotante de Sprout-Bot
│   ├── global/         # Cabecera, menú lateral, simulador 180d y modal CCSDS
│   └── modules/        # Los 7 módulos funcionales del panel AURA-7
├── data/               # Telemetría 180d y KB NASA HRP/CSA (52 registros)
├── services/           # Evaluación clínica, inferencia psicológica e historial
└── utils/              # Temas circadianos Day / Sunset / Night
```

---

## Desarrollo local

Requisitos: **Node.js**.

```bash
npm install
npm run dev
```

Compilación de producción y vista previa:

```bash
npm run build
npm run preview
```

---

## Transparencia de datos y limitaciones

- **Datos simulados de perfil:** en el Módulo 7 (`7_MultiDeviceEcosystem.jsx`), `CREW_PROFILE` (*Cmdr. Elena Ríos*) y `EMOTIONAL_CALENDAR` son datos de demostración simulados en cliente, independientes del JSON auditado.
- **SPA preventiva no diagnóstica sin backend:** aplicación 100 % frontend sin persistencia en servidor; el estado (`selectedDay`, `circadianMode`, `liveDemoOverrides`) se gestiona en memoria en el cliente y la transmisión CCSDS a Houston MCC es una simulación visual sin peticiones de red.

---

## Licencia

Distribuido bajo la licencia MIT. Consulta [LICENSE](LICENSE) para más detalles.
