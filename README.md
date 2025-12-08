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
![Captura 1](/Captura1_Resource_Group_creado.png)

---

### Paso 2 — Crear Storage Account (Data Lake Gen2)
- Resource → **Storage Account**  
- Nombre ejemplo: `lab2datalakermj`  
- **Hierarchical namespace = Enabled** (habilita Gen2)  
- Crear contenedor: `raw` (Private)

**Captura 2**: Hierarchical namespace = Enabled.  
![Captura 2](/Captura2_Creando_Storage_Account_DataLake_Gen2.png)

**Captura 3**: Contenedor `raw` creado.  
![Captura 3](/Captura3_Container_RAW_creado.png)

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
````
Captura 4: fichero subido al contenedor raw.
![Captura 4](/Captura4_Employee_salaries_subido_a_RAW.png)

⸻

###  Paso 4 — Crear Azure SQL Database

- Crear SQL Server: lab2-sqlserver-<siglas>
- Authentication: SQL Authentication (usuario `sqladmin`)
- Crear SQL Database: `lab2sqldb`
-	Configurar Networking: permitir IP del cliente y/o activar Allow Azure services (necesario para ADF).
-	Crear tabla destino (Query Editor):

````sqlserver
CREATE TABLE EmployeesClean (
    id INT,
    name VARCHAR(50),
    department VARCHAR(50),
    salary INT
);
````

Captura 5: Azure SQL Database creada.
![Captura 5](/Captura5_SQL_Database_creada.png)

Captura 6: Tabla EmployeesClean creada (Query Editor).
![Captura 6](/Captura6_Tabla_SQL_Server_creada.png)

⸻

###  Paso 5 — Crear Azure Data Factory (V2)
- Nombre: `lab2datafactoryrmj`
- Version: V2

Captura 7: Data Factory overview (ADF Studio).
![Captura 7](Captura7_Azure_Data_Factory_creada.png)

⸻

### Paso 6 — Crear Linked Services (ADF Studio → Manage → Linked Services)

6.1 Linked Service → Azure Data Lake Storage Gen2
	•	Name: LS_datalake
	•	Auth: Account Key (o Managed Identity)
	•	Seleccionar la Storage Account creada.

Captura 8: Linked Service LS_datalake configurado y test.
![Captura 8](/Captura8_Linked_Service_DataLake_Gen2.png)

6.2 Linked Service → Azure SQL Database
	•	Name: `LS_sql`
	•	Server: `lab2-sqlserver-<siglas>.database.windows.net`
	•	Database: `lab2sqldb`
	•	Auth: SQL Authentication (sqladmin)
	•	Test connection → Succeeded

Captura 9: Linked Service LS_sql configurado y test OK.
![Captura 9](/Captura9_Linked_Service_Azure_SQL_Database.png)

Nota: si el test falla, revisa el firewall del SQL Server (Allow Azure services o añadir IP del Integration Runtime).

⸻

###  Paso 7 — Crear Pipeline
- ADF Studio → Author → Pipelines → New pipeline
- Nombre: pl_raw_to_sql

Captura 10: Pipeline pl_raw_to_sql creado en el canvas.
![Captura 10](/Captura10_Pipeline_creado.png)

⸻

### Paso 8 — Datasets y Copy Activity

1. Dataset fuente (Data Lake Gen2 - CSV)
	•	Tipo: Azure Data Lake Storage Gen2 (DelimitedText)
	•	Linked service: LS_datalake
	•	Ruta: /raw/employee_salaries.csv
	•	Schema: id, name, department, salary

Captura 11 (Source): configuración del dataset fuente.
![Captura 11](/Captura11_Soruce_config.png)

2.	Dataset destino (Azure SQL Table)
	•	Tipo: Azure SQL Database
	•	Linked service: LS_sql
	•	Tabla: EmployeesClean

Captura 12 (Sink): configuración del dataset destino.
![Captura 12](/Captura12_Sink_config.png)

3.	Copy Activity
	•	Arrastra Copy Data dentro del pipeline.
	•	Source → dataset CSV.
	•	Sink → dataset SQL.
	•	Mapping: auto-mapping o mapeo manual si lo prefieres.

⸻

### Paso 9 — Ejecutar y Debug
- Pulsar Debug en el pipeline.
- Esperar que la ejecución termine en Succeeded.

Captura 13: Resultado de ejecución en verde (Succeeded).
![Captura 13](/Captura13_Pipeline_in_green.png)

⸻

### Paso 10 — Validar datos en SQL
En SQL DB → Query editor (o SSMS) ejecutar:
  
````sqlserver
SELECT * FROM EmployeesClean;
````

Verificar filas y valores: id, name, department, salary.

Captura 14: Resultado de la consulta — datos cargados en EmployeesClean.
![Captura 14](/Captura14_Datos_cargados.png)

⸻

Resultado final
	•	Fichero RAW en Data Lake → tabla EmployeesClean en Azure SQL Database.
	•	Pipeline pl_raw_to_sql automatiza ingesta y carga con ADF.
	•	Validado con consultas SQL.

⸻

Código / snippets útiles

SQL — crear tabla

````sqlserver
CREATE TABLE EmployeesClean (
    id INT,
    name VARCHAR(50),
    department VARCHAR(50),
    salary INT
);
````

CSV de ejemplo (employee_salaries.csv)

````csv
id,name,department,salary
1,Ana,IT,42000
2,Carlos,Finance,38000
3,Lucia,HR,39000
4,Pedro,IT,45000
````
