# andes-space-labs (AURA-7)

AURA-7 es una aplicación web de soporte clínico no diagnóstico para el monitoreo de salud, radiación y ritmo circadiano de tripulantes durante misiones espaciales de 180 días. Desarrollada por Andes Space Labs para el NASA Space Apps Challenge 2026.

## Módulos de la aplicación

La interfaz se organiza en siete módulos principales definidos en `src/components/modules/`, acompañados de un simulador temporal de misión de 180 días (`BottomMissionSimulator`), sincronización de paquetes con Tierra (`EarthSyncPacketModal`) y el copiloto `SproutBot`:

1. **Resumen y Sprout-Bot (`1_DashboardOverview.jsx`):** vista consolidada del día de misión seleccionado, estado general de biomarcadores y recomendaciones trazables.
2. **Salud y Tendencias (`2_HealthTrendsModule.jsx`):** seguimiento de 6 biomarcadores a lo largo de 180 días (`bone_density_index`, `resting_heart_rate`, `cumulative_radiation_msv`, `cabin_co2_mmhg`, `sleep_hours`, `pvt_reaction_ms`) con deltas diarios y promedios móviles de 7 y 30 días.
3. **Radiación y EVARM (`3_RadiationEvarmModule.jsx`):** monitoreo de radiación acumulada (mSv) y seguimiento tipo EVARM / Radi-N2.
4. **Bienestar y Veggie (`4_WellnessVeggieModule.jsx`):** nutrición, protocolo de ejercicio ARED y seguimiento de sueño.
5. **Suite Diagnóstica (`5_DiagnosticSuiteModule.jsx`):** cuatro estaciones interactivas de evaluación en vivo: Neuro-Cognitiva (PVT de 10 s), Oftalmológica SANS (rejilla de Amsler), Vestibular/Sensorimotora y Dinamómetro Isométrico.
6. **Bitácora de Alertas (`6_MissionAlertLogModule.jsx`):** historial consolidado de alertas y eventos clínicos acumulados hasta el día de misión activo.
7. **Ecosistema de Cabina (`7_MultiDeviceEcosystem.jsx`):** vista coordinada de dispositivos de cabina (reloj, visor EVA e iluminación LED).

## Motores y lógica de datos

- **`src/services/evaluationEngine.js`:** evalúa los registros diarios de telemetría (`src/data/astronaut_telemetry_180d.json`) contra umbrales clínicos y vincula cada recomendación a registros de NASA HRP y CSA (`src/data/unified_nasa_csa_kb.json`).
- **`src/services/psychologicalInferenceEngine.js`:** infiere estados psicológicos, cognitivos y autonómicos de forma algorítmica a partir de tendencias de telemetría y pruebas de la suite diagnóstica, sin encuestas manuales de estado de ánimo.
- **`src/services/historyService.js`:** calcula series temporales, deltas diarios, promedios de 7/30 días y la bitácora acumulada de alertas.
- **`src/utils/circadianThemes.js`:** adapta la interfaz en tres modos circadianos (`day`, `sunset`, `night`) según horario o selección manual.

## Stack técnico

- React 18 y JavaScript (ES Modules)
- Vite 5
- Tailwind CSS 3 y PostCSS
- Lucide React

## Estructura del proyecto

```text
src/
├── components/
│   ├── copilot/    # Componentes visuales y widget flotante de Sprout-Bot
│   ├── global/     # Encabezado, navegación lateral, simulador de 180 días y modal de sincronización
│   └── modules/    # Los 7 módulos funcionales del panel AURA-7
├── data/           # Dataset de telemetría de 180 días y base de conocimiento NASA HRP / CSA
├── services/       # Motor de evaluación clínica, inferencia psicológica e historial
└── utils/          # Temas y parámetros de iluminación circadiana
```

## Desarrollo local

Requisitos: Node.js 18 o superior.

```bash
npm install
npm run dev
```

Compilación de producción y vista previa:

```bash
npm run build
npm run preview
```
