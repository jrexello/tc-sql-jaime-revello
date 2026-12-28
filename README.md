# SQL Murder Mystery y base de datos de un e-commerce

- **Parte I:** resolución del caso SQL Murder Mystery.
- **Parte II:** base de datos de Tech Store, una tienda ficticia de electrónica.

## Estructura

```
├── parte_1_sql_murder_mystery/
│   ├── data/sql-murder-mystery.db
│   └── investigacion.ipynb
├── parte_2_modelo_bigquery/
│   ├── docs/
│   │   ├── er_diagram.png
│   │   ├── er_diagram.sql
│   │   └── normalizacion.md
│   ├── notebooks/
│   │   ├── 01_setup_bigquery.ipynb
│   │   ├── 02_generate_data.ipynb
│   │   └── 03_queries_verification.ipynb
├── .env.example
├── .gitignore
├── pyproject.toml
├── requirements.txt
└── uv.lock
```

## Instalación

Requiere Python 3.13.

```bash
git clone https://github.com/jrexello/tc-sql-jaime-revello.git
cd tc-sql-jaime-revello
```

Con uv:

```bash
uv sync
```

Con pip:

```bash
python -m venv venv
source venv/bin/activate        # Mac/Linux
venv\Scripts\activate           # Windows
pip install -r requirements.txt
```

## Configurar BigQuery

Solo hace falta para la Parte II.

1. Crear un proyecto en Google Cloud y activar la API de BigQuery.
2. Crear un Service Account con el rol `BigQuery Admin` y descargar su clave JSON.
3. Guardar la clave en `credentials/service-account.json`.
4. Copiar `.env.example` como `.env` y rellenar los valores:

```bash
cp .env.example .env
```

`.env` y `credentials/` están en `.gitignore` y no se suben al repositorio.

## Ejecución

Abrir los notebooks con el entorno virtual como kernel.

- **Parte I:** `investigacion.ipynb`. No necesita credenciales.
- **Parte II**, en este orden:
  1. `01_setup_bigquery.ipynb`: crea el dataset y las 7 tablas.
  2. `02_generate_data.ipynb`: genera los datos con Faker, los valida y los carga.
  3. `03_queries_verification.ipynb`: ejecuta 6 queries analíticas.

## Modelo de datos

![Diagrama ER](parte_2_modelo_bigquery/docs/er_diagram.png)

La justificación de 1NF, 2NF y 3NF está en [normalizacion.md](parte_2_modelo_bigquery/docs/normalizacion.md).
