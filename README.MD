# Aseguramiento en Salud — Secretaría de Salud de Yopal

Repositorio técnico para el desarrollo de notebooks, scripts, automatizaciones,
flujos de procesamiento y herramientas de apoyo utilizadas durante la ejecución
del Contrato de Prestación de Servicios Profesionales No. 1656-2026 con el
Municipio de Yopal — Secretaría de Salud Municipal.

> Este repositorio contiene herramientas de trabajo y activos técnicos.
> No reemplaza los sistemas de información, expedientes, formatos, evidencias
> ni repositorios documentales oficiales de la Alcaldía de Yopal.

---

## 1. Contexto

**Entidad:** Municipio de Yopal — Secretaría de Salud Municipal  
**Proceso:** Aseguramiento en Salud  
**Contrato:** 1656-2026  
**Contratista:** Osmar Yesid Rincón Zorro  
**Modalidad:** Prestación de servicios profesionales  
**Periodo contractual:** 2026  

### Objeto contractual

> Desarrollar actividades de seguimiento y vigilancia a la operación del
> aseguramiento en salud, verificando la calidad y veracidad de las novedades
> reportadas, promocionando la afiliación de la población pobre no afiliada
> (PPNA) y el cumplimiento de los requisitos de afiliación al régimen
> subsidiado de salud, en el municipio de Yopal.

---

## 2. Propósito del repositorio

Este repositorio centraliza los desarrollos técnicos creados como apoyo a las
actividades del proceso de Aseguramiento en Salud.

Su objetivo es mejorar:

- la organización del trabajo técnico;
- la reproducibilidad de los análisis;
- la calidad y consistencia de los datos;
- la trazabilidad de transformaciones y validaciones;
- la reutilización de procesos frecuentes;
- la reducción de actividades manuales repetitivas;
- la documentación técnica de los procedimientos desarrollados.

Los desarrollos contenidos aquí son herramientas de apoyo y no sustituyen la
validación profesional, administrativa o institucional requerida para cada
proceso.

---

## 3. Alcance

El repositorio podrá contener desarrollos relacionados con:

### Afiliación y SISBÉN

- Identificación de población pobre no afiliada — PPNA.
- Identificación de afiliados al régimen subsidiado sin SISBÉN metodología IV.
- Cruces y validaciones de bases de datos.
- Depuración y clasificación de registros.
- Generación de poblaciones objeto de seguimiento.
- Apoyo a procesos de seguimiento de requisitos de afiliación.

### Seguimiento a EPS

Herramientas para análisis y seguimiento de información relacionada con:

- movilidad;
- portabilidad;
- contribución solidaria;
- SISBÉN metodología IV;
- cumplimiento de requisitos de afiliación;
- demás procesos de aseguramiento que sean asignados.

### SAT y afiliación de oficio

Desarrollos de apoyo para:

- Sistema de Afiliación Transaccional — SAT;
- seguimiento a procesos de afiliación de oficio;
- análisis de información proveniente de IPS;
- generación de consolidados o controles técnicos.

### Novedades, ADRES y listados censales

Herramientas destinadas a apoyar:

- revisión de novedades;
- validación de estructuras;
- controles de calidad;
- identificación de inconsistencias;
- seguimiento a glosas ADRES;
- procesamiento de listados censales;
- generación de archivos o reportes de apoyo.

### Análisis y automatización

También podrán incorporarse:

- notebooks exploratorios;
- scripts Python;
- consultas SQL;
- procesos ETL/ELT;
- validadores;
- automatizaciones;
- flujos `.pulm`;
- utilidades de procesamiento;
- herramientas de generación de reportes.

---

## 4. Estructura del repositorio

```text
.
├── README.md
├── .gitignore
├── requirements.txt
│
├── notebooks/
│   ├── exploracion/
│   ├── afiliacion/
│   ├── sisben/
│   ├── eps/
│   ├── adres/
│   └── censales/
│
├── src/
│   ├── ingestion/
│   ├── cleaning/
│   ├── validation/
│   ├── matching/
│   ├── reporting/
│   └── utils/
│
├── scripts/
│   ├── afiliacion/
│   ├── sisben/
│   ├── eps/
│   ├── adres/
│   └── censales/
│
├── sql/
│
├── flows/
│   └── pulm/
│
├── config/
│   └── examples/
│
├── tests/
│
├── docs/
│   ├── procesos/
│   ├── diccionarios/
│   ├── reglas_negocio/
│   └── decisiones_tecnicas/
│
└── outputs/
    └── .gitkeep