# lab2-data-engineering

**Ingesta, transformación y carga con Azure Data Lake Storage Gen2 + Azure Data Factory + Azure SQL Database**  
Laboratorio para portfolio técnico — documentado paso a paso con capturas.

---

## Resumen / objetivo
En este lab se crea un pipeline que toma un fichero CSV (zona **RAW**) alojado en **Data Lake Gen2**, lo orquesta con **Azure Data Factory (ADF)** y lo carga en una tabla de **Azure SQL Database**. El objetivo es demostrar capacidad para diseñar y ejecutar una solución ETL/ELT en Azure: creación de recursos, configuración de Linked Services, datasets, pipeline con **Copy Activity**, ejecución y validación de datos.

**Duración estimada:** 2–4 horas.

---

## Arquitectura (breve)
- **Azure Storage Account (Gen2)** — contenedor `raw` con `employee_salaries.csv`.  
- **Azure Data Factory (V2)** — orquestador del pipeline.  
- **Azure SQL Database** — base destino con tabla `EmployeesClean`.  
- **Linked Services** — conexiones ADF ↔ Data Lake y ADF ↔ SQL.  
- **Pipeline** `pl_raw_to_sql` con **Copy Activity** que copia CSV → tabla SQL.

---

## Contenido del repositorio / archivos relevantes
- `employee_salaries.csv` — dataset de ejemplo subido a Data Lake.  
- `README.md` — este documento.  
- Capturas: `/Captura1_XXX.png` … `/Captura14_XXX.png`

---

## Pasos realizados (detallado)

### Paso 1 — Crear Resource Group
- Nombre: `rg-lab2-dataengineering`  
- Región: **West Europe**

**Captura 1**: Resource Group creado.  
`![Captura 1](/Captura1_Resource_Group_creado.png)`

---

### Paso 2 — Crear Storage Account (Data Lake Gen2)
- Resource → **Storage Account**  
- Nombre ejemplo: `lab2datalakermj`  
- **Hierarchical namespace = Enabled** (habilita Gen2)  
- Crear contenedor: `raw` (Private)

**Captura 2**: Hierarchical namespace = Enabled.  
`![Captura 2](/Captura2_Creando_Storage_Account_DataLake_Gen2.png)`

**Captura 3**: Contenedor `raw` creado.  
`![Captura 3](/Captura3_Container_RAW_creado.png)`

---

### Paso 3 — Subir dataset RAW
Fichero: **employee_salaries.csv**

Ejemplo de contenido:
```csv
id,name,department,salary
1,Ana,IT,42000
2,Carlos,Finance,38000
3,Lucia,HR,39000
4,Pedro,IT,45000
