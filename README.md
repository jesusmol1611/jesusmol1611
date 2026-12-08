# Jesús Abraham Molina Pérez

Ingeniero en Informática enfocado en análisis de datos, Business Intelligence, modelado de bases de datos y automatización de procesos.

Desarrollo sistemas orientados a resolver problemas operativos reales: diseño de bases de datos relacionales en 3FN, pipelines ETL en Python, aplicaciones de escritorio y web, y reportes ejecutivos automatizados.

**Ubicación:** Los Teques / Caracas, Venezuela (disponibilidad remota LATAM/global o híbrida/presencial)  
**Contacto:** `jesusamolina7@gmail.com` · [LinkedIn](https://www.linkedin.com/in/jesus-molina-a905b932b/)  
**Idiomas:** Español (nativo) · Inglés B1 (lectura técnica fluida e intermedia)

---

## Stack técnico

- **Bases de datos y SQL:** PostgreSQL, MySQL, SQLite, SQL avanzado (DQL, DML, DDL, Joins, Window Functions, optimización de consultas), modelado relacional (3FN, triggers) y modelado dimensional (esquema estrella).
- **Datos, ETL y BI:** Python (`Pandas`, `NumPy`, `pypdf`, `watchdog`, `openpyxl`), Power BI (`DAX`, `Power Query / M`, `Query Folding`), Excel avanzado (`VBA`, macros, `UserForms`, fórmulas matriciales).
- **Desarrollo y herramientas:** `TypeScript`, `React`, `Node.js` (`Express`, `Prisma ORM`, `Zod`, `Multer`, `ExcelJS`, `archiver`, `adm-zip`), `Tailwind CSS`, `Recharts`, `FastAPI`, `PHP` (`Laravel`), `Python` (`Tkinter`, generación de PDF), `Git / GitHub`, administración de servidores y redes.

---

## Proyectos destacados

### Career Tracker & Radar Laboral (`Python · FastAPI · SQLite · OpenPyXL`)
Aplicación web local para el seguimiento estructurado de postulaciones laborales:
- Base de datos SQLite normalizada en 3FN con vistas SQL analíticas listas para conectar a Power BI.
- Radar automático sobre APIs abiertas (*GetOnBrd*, *Remotive*, *Jobicy*, *RemoteOK*) con filtros por nivel, ubicación y cálculo local de afinidad contra el perfil técnico.
- Evaluación estructurada de entrevistas y exportación multi-hoja a Excel (`.xlsx`).

### Sistema de Control Ganadero Offline (`React · TypeScript · Node.js · Express · Prisma · SQLite`)
Sistema web monolito offline para Windows y red Wi-Fi local (LAN) orientado a la gestión operativa de fincas bovinas *(proyecto comercial privado)*:
- Módulos de inventario bovino (8 categorías), reproducción, producción de leche y peso, control sanitario con cálculo en vivo de días de retiro y rotación de potreros (`UA/ha`).
- Gráficas con `Recharts`, validación de esquemas con `Zod`, carga local con `Multer`, exportación `.xlsx`/`.csv` con `ExcelJS`, reportes imprimibles en PDF (`@media print`) y respaldos comprimidos en `.zip` (`archiver` / `adm-zip`).

### Automatización de Clasificación Contable de Comprobantes (`Python · pypdf · watchdog · openpyxl · SQLite`)
Sistema local en Python que monitorea en segundo plano comprobantes bancarios en PDF, extrae campos estructurados y los clasifica contablemente en 6 pasos:
- Deduplicación mediante hash **SHA-256**, buffer transaccional en SQLite y sincronización hacia reportes mensuales en Excel (`.xlsx`).

### Sistemas Clínicos Web (`PHP · Laravel · PostgreSQL / MySQL`)
- **Hospital Dr. Victorino Santaella (UTIP):** automatización de flujos operativos e impresión documental en `PHP / Laravel` y `MySQL`, acompañada de manuales técnicos y funcionales.
- **Centro Clínico Popular El Rincón:** sistema web de registro automatizado de citas médicas y generación de récipes en PDF sobre `PHP / Laravel` y `PostgreSQL` con políticas continuas de respaldo.
