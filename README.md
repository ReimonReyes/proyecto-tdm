# Beneficios de la habilitación de Text & Data Mining (TDM)
**Dashboard sectorial – Escenarios 2026 (MVP)**

---

## 1. Pregunta de investigación

### 1.1 Pregunta guía
¿Cómo cambiarían indicadores económicos clave por sector económico (CIIU) bajo un escenario de habilitación de Text & Data Mining (TDM), en comparación con un escenario contrafactual sin cambios, y cómo varían esos impactos según el potencial de adopción de IA (bajo, medio, alto)?

### 1.2 Foco del MVP
El análisis se concentra en el año **2026** como escenario contrafactual simulado, comparando:

- Escenario **Sin TDM** (continuidad de tendencia)
- Escenario **Con TDM** (shock de nivel adicional)

El objetivo no es predecir resultados futurosros, sino **explorar órdenes de magnitud y heterogeneidad sectorial** bajo supuestos explícitos.

---

## 2. Objetivo del dashboard (MVP)

Entregar un panel sectorial que permita:

- Comparar **escenarios 2026 Con vs Sin TDM**
- Visualizar **impactos absolutos y relativos** por sector
- Analizar resultados según **potencial de adopción de IA**
- Identificar **sectores con mayor concentración de impacto**

El dashboard está diseñado para **lectura guiada**, complementado por este README metodológico.

---

## 3. Fuentes de datos utilizadas

### 3.1 Encuesta Longitudinal de Empresas (ELE)
- Ventas reportadas
- Indicadores de transformación digital (utilizados en otros paneles)
- Uso de **factores de expansión**

### 3.2 Servicio de Impuestos Internos (SII)
- Trabajadores (empleo administrativo)
- Series consistentes y comparables en el tiempo

### 3.3 Decisión metodológica clave (MVP)
En el panel de Beneficios se utiliza:
- **Ventas: ELE (expandido)**
- **Trabajadores: SII (administrativo)**

Esta combinación implica una **mezcla de universos/cobertura**, aceptada explícitamente como **proxy operacional** para el MVP [Inferencia].

---

## 4. Indicadores incluidos (Panel Beneficios – MVP)

### 4.1 Indicadores base
- **Ventas (ELE)**
- **Trabajadores (SII)**
- **Productividad aparente (proxy)**

### 4.2 Definición de productividad
**Productividad aparente (proxy)**  
\[
\text{Productividad} = \frac{\text{Ventas (ELE)}}{\text{Trabajadores (SII)}}
\]

Esta medida no corresponde a productividad total de los factores.  
Se utiliza como **proxy operacional** para análisis comparativo entre escenarios [Inferencia].

---

## 5. Tratamiento de datos y consistencia

- Identificador sectorial estandarizado: **CIIU_FINAL**
- Eje temporal común: **DimAnio[Año]**
- Ventas ELE expandidas mediante factores muestrales
- Trabajadores SII utilizados como total administrativo

No se comparan niveles entre fuentes distintas; la combinación ELE/SII se limita a la construcción de la proxy de productividad.

---

## 6. Escenarios 2026 (Con vs Sin TDM)

### 6.1 Escenario Sin TDM
- Continuidad de tendencia observada
- Proyección mecánica al año 2026

### 6.2 Escenario Con TDM
- Aplicación de un **shock de nivel** en 2026
- Shock definido mediante **multiplicadores exógenos** por:
  - Indicador
  - Grupo de potencial de adopción de IA (bajo / medio / alto)

Los multiplicadores se basan en literatura especializada sobre digitalización, automatización y uso intensivo de datos [No verificado].

---

## 7. Salidas analíticas del panel

Para cada indicador y sector:

- Nivel **2026 Sin TDM**
- Nivel **2026 Con TDM**
- **Δ 2026** = Con − Sin (impacto absoluto)
- **%Δ 2026** = impacto relativo
- **Share sectorial** sobre el total del indicador (baseline Sin TDM)

Las visualizaciones incluyen:
- KPI de impacto absoluto y relativo
- Ranking sectorial por impacto
- Filtros por sector y potencial de adopción de IA

---

## 8. Insight analítico buscado

El dashboard permite explorar:

- **Concentración sectorial del impacto**
- **Heterogeneidad por potencial de adopción de IA**
- **Diferencias entre impactos absolutos y relativos**
- **Sectores con aumento de productividad vía desacople ventas–empleo**

En algunos sectores, el impacto sobre trabajadores puede ser **negativo**, reflejando efectos de automatización de corto plazo [Inferencia].

---

## 9. Órdenes de magnitud e impactos clave (referenciales)

> Los siguientes resultados deben interpretarse como **órdenes de magnitud**, dependientes de supuestos del MVP.

- El impacto agregado en ventas 2026 se concentra principalmente en sectores de **potencial medio y alto de adopción de IA**.
- Un número reducido de sectores explica la mayor parte del **impacto absoluto**, mientras que sectores más pequeños presentan **impactos relativos mayores**.
- El empleo muestra efectos heterogéneos:
  - caídas en sectores intensivos en automatización,
  - estabilidad o crecimiento en sectores de expansión digital.
- La productividad aparente aumenta en la mayoría de los sectores de alto potencial, reflejando un desacople parcial entre ventas y empleo.
- La magnitud de los impactos es sensible a los multiplicadores TDM utilizados y a la cobertura efectiva de cada indicador.

---

## 10. Limitaciones del MVP

- El año 2026 corresponde a un **escenario contrafactual simulado**, no a una predicción.
- Los multiplicadores TDM no provienen de estimación causal para Chile [No verificado].
- La productividad es una **proxy híbrida (ELE/SII)**.
- La cobertura sectorial es desigual, especialmente en indicadores digitales.
- Los resultados no deben interpretarse como efectos netos de bienestar o empleo de largo plazo.

---

## 11. Uso recomendado

Este dashboard está diseñado como **herramienta exploratoria para análisis económico y diseño de políticas públicas**, permitiendo evaluar sensibilidad sectorial ante escenarios de habilitación de TDM.

---

### Estado del proyecto
**MVP cerrado – Panel Beneficios (Ventas, Trabajadores, Productividad)**  
Extensiones futuras: ENI, indicadores de I+D, TIC, exportaciones.
