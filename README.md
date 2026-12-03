# ENERGIA360

## Inteligencia energética del hogar para enfrentar el fenómeno de El Niño

**ENERGIA360** es una solución de analítica e inteligencia energética que transforma datos horarios de medidores inteligentes, facturación e historial de pagos en perfiles de consumo, indicadores explicables y acciones personalizadas para los hogares y para EPM.

La solución permite:

- Identificar cómo y cuándo consume energía cada hogar.
- Reconocer señales compatibles con consumo permanente, actividad nocturna, cargas reactivas y autogeneración.
- Segmentar hogares mediante aprendizaje no supervisado.
- Estimar la salud de pago mediante un modelo supervisado.
- Calcular un Índice de Comportamiento Energético, ICE, de 0 a 100.
- Recomendar hasta tres productos del portafolio por hogar.
- Estimar el ahorro energético y económico potencial ante escenarios asociados al fenómeno de El Niño.

> Proyecto desarrollado para el Reto EPM 2026: Inteligencia energética del hogar.

---

## Integrantes

- **[Nombre completo del integrante 1]**
- **[Nombre completo del integrante 2]**

---

## Descripción del problema

Durante el fenómeno de El Niño disminuye la disponibilidad hídrica y aumenta la presión sobre el sistema eléctrico. En este contexto, EPM necesita identificar:

- Qué hogares concentran su consumo en horas críticas.
- Dónde existen oportunidades de eficiencia energética.
- Cuáles clientes presentan mayor riesgo financiero.
- Qué productos pueden responder mejor a cada necesidad.
- Cuánto consumo podría reducirse mediante intervenciones personalizadas.

ENERGIA360 aborda estas preguntas utilizando información procedente de medidores inteligentes, facturación e historial de pagos, sin requerir sensores adicionales dentro de los hogares.

---

## Objetivos

### Objetivo general

Diseñar una solución de inteligencia energética que caracterice el comportamiento de cada hogar, estime su salud de pago, calcule un ICE explicable, recomiende productos personalizados y cuantifique oportunidades de ahorro energético frente al fenómeno de El Niño.

### Objetivos específicos

1. Identificar perfiles de consumo mediante un modelo no supervisado.
2. Construir variables compatibles con señales NILM.
3. Estimar la probabilidad exploratoria de mora mediante un modelo supervisado.
4. Diseñar un ICE de 0 a 100 con subíndices interpretables.
5. Recomendar hasta tres productos del portafolio por hogar.
6. Cuantificar un escenario de ahorro energético y económico.
7. Consolidar los resultados en fichas por cliente y un dashboard ejecutivo.

---

## Datos analizados

El proyecto trabaja con:

- **22 hogares anonimizados**.
- **249.450 lecturas horarias**.
- **345 facturas**.
- **32 registros de mora**.

### Fuentes de datos

```text
consumos.csv
facturas.csv
dias_mora.csv
fecha_pago.csv
cuentas.csv
```

### Granularidad de las fuentes

- `consumos.csv`: una observación horaria por hogar.
- `facturas.csv`: una factura por hogar y periodo.
- `dias_mora.csv`: una observación por factura en mora.
- `fecha_pago.csv`: relación entre factura y hogar.
- `cuentas.csv`: relación entre cuenta, categoría y hogar.

---

## Privacidad y uso de los datos

Los identificadores utilizados en este proyecto, como `H01`, `C08` y `F0007`, representan códigos anonimizados.

Antes de reutilizar o redistribuir las bases originales, se deben revisar las condiciones del Reto EPM 2026 y cualquier restricción aplicable a la publicación de los datos.

Si las condiciones del reto no autorizan la publicación de las bases completas, se recomienda conservar únicamente muestras anonimizadas en el repositorio:

```text
data/
├── sample/
│   ├── consumos_sample.csv
│   ├── facturas_sample.csv
│   ├── dias_mora_sample.csv
│   ├── fecha_pago_sample.csv
│   └── README.md
│
└── raw/
    └── .gitkeep
```

En ese caso, la carpeta `data/raw/` debe añadirse al archivo `.gitignore`.

---

## Arquitectura analítica

El flujo general de ENERGIA360 es:

```text
Datos originales
        ↓
Auditoría y limpieza
        ↓
Ingeniería de variables
        ↓
Tabla maestra por hogar
        ↓
Segmentación energética
        ↓
Salud de pago
        ↓
Índice de Comportamiento Energético
        ↓
Portafolio recomendado
        ↓
Estrategia ante El Niño
        ↓
Dashboard y ficha por cliente
```

Cada etapa produce artefactos intermedios que permiten conservar la trazabilidad y reproducibilidad del proyecto.

---

# Metodología

## 1. Auditoría y preparación de los datos

Antes del modelado se realizó una auditoría de calidad sobre todas las fuentes.

### 1.1 Duplicación sistemática de conceptos de facturación

Durante la inspección de la columna `concepts` se identificaron bloques repetidos dentro de una misma factura.

Para verificar si las repeticiones representaban cargos diferentes o duplicaciones, se compararon:

```text
payment_value
suma_original
suma_unica
```

Los resultados mostraron que:

```text
Suma de conceptos originales ≈ 3 × valor oficial de la factura
```

Mientras que:

```text
Suma de conceptos únicos ≈ valor oficial de la factura
```

Ejemplo observado:

```text
payment_value = 25.018,32 COP
suma_original = 75.054,96 COP
suma_unica = 25.018,32 COP
```

Por esta razón se aplicó una deduplicación utilizando la combinación:

```text
concept
quantity
unit_value
total
asic_code
```

Esta corrección evitó sobreestimar:

- Energía activa facturada.
- Subsidios.
- Energía reactiva.
- Intereses de mora.
- Variables financieras derivadas.
- Indicadores utilizados posteriormente en el ICE.

### 1.2 Normalización temporal

Se detectaron formatos mixtos en la columna de fecha de las lecturas horarias.

Las fechas fueron normalizadas y se generaron las siguientes variables:

- Fecha.
- Hora.
- Año.
- Mes.
- Día del mes.
- Día de la semana.
- Fin de semana.
- Franja horaria.

Las franjas se definieron como:

```text
Madrugada: 00:00–05:59
Mañana:    06:00–11:59
Tarde:     12:00–17:59
Noche:     18:00–23:59
```

### 1.3 Variables constantes

Durante la auditoría se identificaron variables sin variabilidad o con valores constantes.

Estas variables no fueron utilizadas como entradas principales de los modelos debido a su falta de capacidad discriminativa.

### 1.4 Auditoría de cuentas

La variable `account_category` presentó la categoría `Natural` para todos los hogares.

Al no aportar variabilidad, fue excluida de los modelos analíticos.

---

## 2. Ingeniería de variables

Se construyeron indicadores por hogar para representar magnitud, horario, eficiencia, facturación y salud financiera.

### 2.1 Variables energéticas

```text
consumo_total
consumo_promedio
consumo_std
consumo_max
consumo_punta
carga_base
ratio_base
reactiva_total
ratio_reactiva
inyeccion_total
ratio_inyeccion
ratio_punta
```

### 2.2 Distribución horaria

```text
consumo_madrugada
consumo_mañana
consumo_tarde
consumo_noche

pct_madrugada
pct_mañana
pct_tarde
pct_noche
```

### 2.3 Variables financieras

```text
factura_promedio
factura_max
kwh_promedio_mes
tarifa_promedio
subsidio_promedio
dependencia_subsidio
reactiva_promedio
intereses_promedio
ratio_reactiva_factura
costo_kwh_real
```

### 2.4 Variables de mora

```text
num_moras
promedio_dias_mora
max_dias_mora
```

### 2.5 Variable de autogeneración

```text
es_autogenerador
```

Esta variable toma el valor `1` cuando el hogar presenta inyección de energía a la red y `0` en caso contrario.

---

## 3. Señales compatibles con NILM

ENERGIA360 incorpora una interpretación inspirada en el monitoreo no intrusivo de cargas, NILM.

Las señales se utilizan como indicios y no como identificación definitiva de electrodomésticos.

### Señales consideradas

```text
Carga base elevada
→ Compatible con consumos permanentes.
```

```text
Energía reactiva elevada
→ Compatible con motores u otros equipos reactivos.
```

```text
Concentración nocturna
→ Compatible con iluminación, entretenimiento u otros hábitos nocturnos.
```

```text
Inyección positiva
→ Señal de autogeneración.
```

```text
Consumo elevado en punta
→ Oportunidad de desplazamiento de carga.
```

Estas señales mejoran la interpretación de los perfiles y permiten justificar las recomendaciones del portafolio.

---

## 4. Segmentación energética

Se utilizó el algoritmo K-Means sobre variables energéticas, horarias y financieras previamente estandarizadas.

La estandarización fue necesaria para evitar que las variables con mayor escala numérica dominaran las distancias utilizadas por el algoritmo.

### Selección del número de grupos

Se evaluaron diferentes valores de `k` mediante el método del codo.

Se probaron valores entre:

```text
k = 2
```

y:

```text
k = 7
```

La reducción de la inercia fue considerable hasta `k = 4` y disminuyó a partir de ese punto. Por ello, se seleccionaron cuatro segmentos como equilibrio entre cohesión e interpretabilidad.

### Segmentos identificados

#### Equilibrado

Hogares con una distribución relativamente estable del consumo y menor intensidad de señales atípicas.

#### Carga Permanente

Hogares con una carga base elevada y mayor participación del consumo durante la madrugada.

#### Punta Nocturno

Hogares con mayor concentración del consumo durante la tarde, la noche y las horas críticas.

#### Autogenerador Crítico

Perfil especializado con inyección de energía a la red y señales energéticas y financieras diferenciadas.

### Distribución observada

```text
Equilibrado:              9 hogares
Carga Permanente:         3 hogares
Punta Nocturno:           9 hogares
Autogenerador Crítico:    1 hogar
```

---

## 5. Índice de Comportamiento Energético

El ICE resume el comportamiento de cada hogar en una escala de 0 a 100.

```text
100 = comportamiento más favorable
0   = comportamiento menos favorable
```

### 5.1 Subíndice energético

Peso:

```text
50 %
```

Variables utilizadas:

```text
ratio_base
ratio_reactiva
ratio_punta
```

Este subíndice evalúa:

- Intensidad de la carga permanente.
- Participación de energía reactiva.
- Dependencia del consumo en horas punta.

### 5.2 Subíndice de comportamiento temporal

Peso:

```text
30 %
```

Variables utilizadas:

```text
pct_noche
pct_madrugada
```

Este componente evalúa la concentración del consumo en periodos asociados a hábitos nocturnos o cargas permanentes.

### 5.3 Subíndice financiero

Peso:

```text
20 %
```

Variables utilizadas:

```text
num_moras
promedio_dias_mora
```

Este componente resume la frecuencia y severidad típica de los eventos de mora.

### 5.4 Fórmula general

```text
ICE =
0,50 × subíndice energético
+ 0,30 × subíndice de comportamiento
+ 0,20 × subíndice financiero
```

Las variables fueron normalizadas en una escala común de 0 a 100.

Los indicadores donde un valor elevado representa peor desempeño fueron invertidos antes de combinarse.

### 5.5 Categorías del ICE

```text
Excelente: ICE ≥ 80
Bueno:     65 ≤ ICE < 80
Riesgo:    50 ≤ ICE < 65
Crítico:   ICE < 50
```

### 5.6 Resultados

```text
ICE promedio: 73,59

Bueno:       14 hogares
Excelente:    5 hogares
Crítico:      2 hogares
Riesgo:       1 hogar
```

El 86 % de los hogares presenta un ICE Bueno o Excelente.

---

## 6. Salud de pago

Se construyó una variable objetivo binaria:

```text
1 = hogar con al menos un registro de mora
0 = hogar sin mora registrada
```

La muestra contiene:

```text
12 hogares con antecedentes de mora
10 hogares sin antecedentes de mora
```

### Modelo utilizado

Se entrenó un modelo:

```text
Random Forest Classifier
```

utilizando variables energéticas, horarias y financieras.

Para evitar fuga de información no se utilizaron como predictores las variables que describen directamente la mora histórica.

### Variables con mayor importancia exploratoria

Entre las señales con mayor importancia se encontraron:

- Ratio de consumo en punta.
- Consumo mensual facturado.
- Concentración nocturna.
- Factura promedio.
- Dependencia del subsidio.

### Limitación del modelo

El conjunto contiene únicamente 22 hogares.

Por esta razón, la probabilidad generada se presenta como un indicador exploratorio de priorización y no como una predicción definitiva preparada para producción.

Para una implementación real se requiere:

- Una muestra mayor.
- Validación temporal.
- Evaluación fuera de muestra.
- Calibración de probabilidades.
- Monitoreo periódico del modelo.

---

## 7. Portafolio recomendado

El motor genera hasta tres recomendaciones por hogar mediante reglas interpretables.

### Reglas generales

```text
Carga base o energía reactiva elevada
→ EFICIENCIA
→ EPM_A_TU_PUERTA
```

```text
Riesgo de mora elevado
→ PREPAGO
```

```text
Consumo y factura elevados
→ SOLAR
```

```text
Consumo elevado y alta participación en punta
→ SOLAR_BATERIAS
```

```text
Consumo medio-alto sin autogeneración
→ SOLAR_COMUNITARIA
```

Cada recomendación puede trazarse hasta las señales que la originaron.

### Ejemplos

```text
H15
→ EFICIENCIA
→ SOLAR_BATERIAS
→ EPM_A_TU_PUERTA
```

```text
H02
→ PREPAGO
→ EFICIENCIA
→ SOLAR_COMUNITARIA
```

---

## 8. Estrategia ante el fenómeno de El Niño

Se construyó un escenario de reducción de consumo en horas punta según el segmento energético.

### Escenarios utilizados

```text
Equilibrado:             5 %
Carga Permanente:       10 %
Punta Nocturno:         15 %
Autogenerador Crítico:  20 %
```

Estos porcentajes representan escenarios analíticos de intervención y no reducciones observadas.

### Ahorro energético

```text
Ahorro energético =
consumo en punta × porcentaje de reducción
```

### Ahorro económico

```text
Ahorro económico =
ahorro energético × tarifa promedio del hogar
```

### Resultado del escenario

```text
Ahorro energético potencial: 1.514,32 kWh
Beneficio económico estimado: $1.152.961 COP
```

Estas cifras corresponden al escenario simulado y no representan un ahorro garantizado.

### Hogares con mayor potencial

Entre los hogares con mayor oportunidad de reducción se identificaron:

```text
H13
H18
H15
H10
H11
```

---

## 9. Resultados principales

- Cuatro perfiles energéticos interpretables.
- ICE individual para los 22 hogares.
- ICE promedio de 73,59.
- Dos hogares en categoría crítica.
- Probabilidad exploratoria de mora por hogar.
- Hasta tres productos recomendados por cliente.
- 1.514,32 kWh de ahorro energético potencial.
- $1.152.961 COP de beneficio económico estimado.
- Priorización de hogares según ICE y riesgo de mora.

---

## Estructura del repositorio

```text
energia360-epm/
├── README.md
├── LICENSE
├── requirements.txt
├── .gitignore
│
├── data/
│   ├── raw/
│   ├── processed/
│   └── sample/
│
├── notebooks/
│   ├── 01_etl_facturas.ipynb
│   ├── 02_auditoria_facturacion.ipynb
│   ├── 03_features_consumo.ipynb
│   ├── 04_features_facturas.ipynb
│   ├── 05_mora_features.ipynb
│   ├── 06_master_final.ipynb
│   ├── 07_segmentacion_previa.ipynb
│   ├── 09_clustering.ipynb
│   ├── 10_ICE.ipynb
│   ├── 11_salud_pago.ipynb
│   ├── 12_portafolio.ipynb
│   ├── 13_estrategia_nino.ipynb
│   ├── 14_consolidacion_resultados.ipynb
│   └── 15_dashboard_pitch.ipynb
│
├── outputs/
│   ├── master_final_entrega.csv
│   ├── tabla_hogares_final.csv
│   ├── RESULTADO_FINAL_HACKATHON.csv
│   └── figures/
│
└── docs/
    ├── diccionario_datos.md
    ├── metodologia.md
    └── pitch/
```

> Ajusta los nombres de las carpetas y notebooks para que coincidan exactamente con los archivos del repositorio.

---

## Instalación

### 1. Clonar el repositorio

```bash
git clone URL_DEL_REPOSITORIO
cd energia360-epm
```

### 2. Crear un entorno virtual

```bash
python -m venv .venv
```

### 3. Activar el entorno en Windows

```bash
.venv\Scripts\activate
```

### 4. Activar el entorno en Linux o macOS

```bash
source .venv/bin/activate
```

### 5. Instalar dependencias

```bash
pip install -r requirements.txt
```

### 6. Iniciar Jupyter Lab

```bash
jupyter lab
```

---

## Reproducción del análisis

1. Coloca los archivos autorizados en `data/raw/`.
2. Ejecuta los notebooks en el orden indicado.
3. Verifica los resultados de la auditoría de facturación.
4. Construye las variables energéticas y financieras.
5. Genera la tabla maestra por hogar.
6. Ejecuta la segmentación energética.
7. Calcula el ICE y sus subíndices.
8. Ejecuta el modelo exploratorio de salud de pago.
9. Genera las recomendaciones de portafolio.
10. Calcula el escenario de ahorro ante El Niño.
11. Revisa los resultados consolidados en el dashboard.

---

## Dependencias principales

```text
pandas
numpy
matplotlib
seaborn
scikit-learn
jupyterlab
```

Un archivo `requirements.txt` mínimo puede contener:

```text
pandas
numpy
matplotlib
seaborn
scikit-learn
jupyterlab
```

Para generar las versiones exactas del entorno actual:

```bash
pip freeze > requirements.txt
```

---

## Archivos de salida

### Dataset maestro

```text
master_final_entrega.csv
```

Contiene las variables energéticas, financieras, de mora, ICE, segmento, productos recomendados y ahorro estimado.

### Tabla ejecutiva por hogar

```text
tabla_hogares_final.csv
```

Contiene:

```text
id_service
segmento_energetico
ICE
categoria_ice
probabilidad_mora
producto_1
producto_2
producto_3
ahorro_kwh
ahorro_cop
```

### Resultado final

```text
RESULTADO_FINAL_HACKATHON.csv
```

Versión consolidada utilizada como base del dashboard y de las fichas por cliente.

---

## Limitaciones

- La muestra contiene 22 hogares.
- Las señales NILM representan indicios y no identificación definitiva de aparatos.
- El modelo de mora requiere una muestra mayor y validación temporal antes de utilizarse en producción.
- Los porcentajes de ahorro ante El Niño representan escenarios analíticos.
- El ahorro económico depende de la tarifa promedio observada.
- La generalización a otros clientes debe validarse con datos adicionales.
- El perfil Autogenerador Crítico contiene un único hogar dentro de la muestra.
- Las recomendaciones son reglas interpretables y requieren validación comercial y operativa.

---

## Escalabilidad y aplicabilidad

La solución utiliza datos AMI, facturación e historial de pagos.

La arquitectura puede ampliarse a una población mayor mediante:

- Automatización del pipeline ETL.
- Ejecución programada de ingeniería de variables.
- Reentrenamiento periódico de los modelos.
- Validación temporal del riesgo de mora.
- Monitoreo de deriva de datos y modelos.
- Integración con sistemas comerciales de EPM.
- Integración con canales de atención al cliente.
- Despliegue de un dashboard para áreas operativas y comerciales.
- Seguimiento de recomendaciones aceptadas y ahorros observados.

La solución no requiere medición individual por electrodoméstico para generar las señales utilizadas en esta versión.

---

## Entregables

- Notebook técnico con ETL, variables, modelos y scoring.
- Tabla del ICE y sus subíndices por hogar.
- Segmento energético por hogar.
- Indicador exploratorio de probabilidad de mora.
- Ficha por cliente.
- Portafolio recomendado.
- Escenario de ahorro ante El Niño.
- Dashboard final.
- Pitch audiovisual.

---

## Licencia y datos

El código puede publicarse bajo la licencia seleccionada por el equipo.

Los datos deben utilizarse conforme a las condiciones del Reto EPM 2026.

La presencia de los archivos en este repositorio no implica autorización para redistribuirlos fuera del contexto permitido.

Si las condiciones del reto no autorizan la redistribución, se deben retirar las bases completas y conservar únicamente:

- Datos de muestra anonimizados.
- Diccionario de datos.
- Código de procesamiento.
- Instrucciones de reproducción.

---

## Autores

- **[Nombre completo del integrante 1]**
- **[Nombre completo del integrante 2]**

---

## Agradecimientos

Proyecto desarrollado en el marco del **Reto EPM 2026: Inteligencia energética del hogar**.
