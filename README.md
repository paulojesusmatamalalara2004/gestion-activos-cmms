# Gestión de Activos CMMS — ACT010-B (USM)

Repositorio del proyecto de Gestión de Activos (Cohorte 2025), caso **Agua Industrial**.

## Estado del trabajo
- **Paso 1 — Excel (25 pts):** `Entrega_1_gestion_activos_completo_v2.xlsx` (24 hojas, recalculado con `Ctrl + S`).
- **Paso 2 — Plataforma digital (25 pts):** Repositorio en GitHub con respaldos y datos del caso. *GitHub Pages (si aplica):* publicar desde `main` / `/docs` (pendiente de build estático si aún no está cargada la carpeta `docs/`).
- **Paso 3 — Cierre audiovisual (50 pts):** Presentación (8–10 láminas en editable + PDF), video (10–12 min), síntesis, registro de IA y tabla de aportes.

## Inventario de CSV (fuente oficial del aula)
| Archivo | Filas (sin encabezado) | Columnas | Uso |
| :--- | :---: | :---: | :--- |
| `00_Descarga_CMMS.csv` | 1.504 | 25 | Historial, calidad, cohorte, horas y costos |
| `01_Maestro_activos.csv` | 6 | 13 | Función, estándar, contexto y severidades piloto |
| `02_Parte_operacion.csv` | 72 | 5 | Exposición mensual e indisponibilidad en ventana |
| `03_Fallas_confirmadas.csv` | 84 | 6 | Eventos confirmados por ocurrencia |
| `04_Cartera_OT.csv` | 10 | 15 | Cartera de OT, preparación, ventanas y plazos |
| `05_Capacidad_semanal.csv` | 15 | 6 | Capacidad neta y turnos por especialidad (209 HH/sem.) |
| `06_Tratamientos.csv` | 6 | 8 | Supuestos de reducción, margen y costo anual |
| `07_Lote_prueba.csv` | 4 | 25 | Prueba de actualización (duplicado, elegible, preventiva, pendiente) |

> **Nota de conciliación:** Los conteos de esta tabla corresponden a los CSV oficiales cargados. Si existen copias anteriores con sufijo `_desde_Excel.csv`, conviene retirarlas para evitar duplicados, y dejar anotada cualquier diferencia de filas frente a la guía o al libro Excel.

## Resumen de referencia (Excel)
- Base original: 1.587 registros / 563 avisos únicos.
- Exclusiones cronológicas: 106 OT (`Fecha_fin < Fecha_inicio`).
- Base tratada: 1.481 registros / 563 avisos únicos.
- Cohorte 2025 (correctivos no planificados cerrados): 327 avisos, 2.580,5 h de detención y $511.950.484 CLP.
- Pendientes al corte: 55 avisos.
- Bombas centrífugas (malos actores): 134 avisos (41,0%), 947,4 h y $192.154.376 CLP.
