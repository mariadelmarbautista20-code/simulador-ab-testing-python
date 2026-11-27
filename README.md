# Simulador de Decisión para A/B Testing en Python 🐍

Simulador en Python para analizar datos de sesiones de un experimento A/B entre dos variantes de un botón de pago (**Grupo A** frente a **Grupo B**). Filtra el ruido técnico (`tiempo_seg == 0`), calcula métricas clave de comportamiento y conversión, y aplica una regla de negocio automática para decidir qué versión lanzar.

---

## Contexto y regla de negocio

En este experimento se comparan dos alternativas para el botón de pago:

- **Grupo A:** Botón de pago estándar.
- **Grupo B:** Botón de pago simplificado.

> **Regla de decisión:** Solo se recomienda lanzar el **Grupo B** si su **tasa de conversión** mejora en **al menos un 10 % relativo** respecto a la del **Grupo A**.

---

## Estructura del código

El cuaderno está organizado en pasos y funciones reutilizables:

1. **Limpieza de datos (`limpiar_sesiones_validas`)**: excluye las sesiones con `tiempo_seg == 0` para evitar distorsionar el análisis por rebotes o sesiones sin tiempo registrado.
2. **Cálculo de métricas (`calcular_metricas`)**: calcula `tasa_conversion`, `promedio_clics` y `tiempo_medio` sobre las sesiones válidas de cada grupo.
3. **Regla de decisión (`decidir_lanzamiento`)**: calcula la mejora relativa `(tasa_b - tasa_a) / tasa_a` y emite la recomendación automática según el umbral del 10 %.

---

## Resultados del experimento

Tras filtrar las sesiones con `tiempo_seg == 0` (quedando **7 sesiones válidas** por grupo):

| Métrica | Grupo A (Estándar) | Grupo B (Simplificado) |
| :--- | :---: | :---: |
| **Sesiones válidas** | 7 | 7 |
| **Tasa de conversión** | `3/7` (~`42.86 %`) | `5/7` (~`71.43 %`) |
| **Decisión final** | — | **Recomendado** (supera el +10 % relativo) |

---

## Proceso, pruebas y ajustes realizados

Durante el desarrollo y la ejecución en Jupyter se realizaron estos pasos:

- Implementación y prueba de las funciones de limpieza, cálculo de métricas y regla de decisión.
- Verificación del flujo completo ejecutando las celdas en orden y resolviendo errores de orden de ejecución (`NameError`) junto con ajustes en el código hasta obtener el resultado esperado.
- Subida del cuaderno a GitHub y creación de este `README.md` para documentar el proyecto.

---

## Cómo ejecutarlo

1. Abre el archivo `.ipynb` en **Jupyter Notebook** o **JupyterLab**.
2. Ejecuta todas las celdas en orden de arriba hacia abajo.
3. Revisa las métricas impresas y la recomendación final del simulador.
