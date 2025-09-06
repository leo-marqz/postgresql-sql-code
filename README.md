
# **SQL con PostgreSQL**
## _Mejorando y perfeccionando mis habilidades en SQL (Motor: PostgreSQL)_

---

## **Primeros Pasos: Creación de la Base de Datos y Estructura Inicial**

> **1. Creación de la base de datos**  
> _Se define la base de datos principal del sistema. Se recomienda siempre usar nombres descriptivos y definir propietario y codificación._

```sql
CREATE DATABASE "Clinica"
    WITH
    OWNER = postgres
    ENCODING = 'UTF8'
    LOCALE_PROVIDER = 'libc'
    CONNECTION LIMIT = -1
    IS_TEMPLATE = False;
```

> **2. Creación de un nuevo esquema**  
> _Un esquema permite organizar y aislar objetos dentro de la base de datos. Útil para proyectos grandes._

```sql
CREATE SCHEMA clinica;
```

> **3. Eliminación del esquema público**  
> _Por seguridad y orden, es recomendable eliminar el esquema público si no será utilizado._

```sql
DROP SCHEMA public;
```

---

## **Definición de Dominios (Validaciones Reutilizables)**

> _Los **dominios** permiten definir tipos de datos personalizados con validaciones integradas, facilitando la estandarización de formatos._

```sql
-- Formato: P-1001
CREATE DOMAIN clinica.ID_PACIENTE AS CHAR(6) NOT NULL
    CHECK (VALUE ~ '^P{1}[-]{1}\d{4}$');

-- Formato: ME-2005
CREATE DOMAIN clinica.ID_MEESPECIALISTA AS CHAR(7) NOT NULL
    CHECK (VALUE ~ '^[ME]{2}[-]{1}\d{4}$');

-- Formato: CM-5045
CREATE DOMAIN clinica.ID_CITA AS CHAR(7) NOT NULL
    CHECK ( VALUE ~ '^[CM]{2}[-]{1}\d{4}$');
```

---

## **Creación de Tablas Principales**

> _Cada tabla corresponde a una entidad fundamental del dominio de una clínica. Se utilizan claves primarias, foráneas y restricciones para garantizar integridad de datos._

```sql
-- Paciente: Datos personales del paciente
CREATE TABLE clinica.Paciente (
    id clinica.ID_PACIENTE,
    nombre VARCHAR(20) NOT NULL,
    apellido VARCHAR(20) NOT NULL,
    sexo CHAR(1) NOT NULL,
    fechaNacimiento DATE NOT NULL,
    ciudad VARCHAR(20) NOT NULL,
    estado VARCHAR(20) NOT NULL,
    telefono CHAR(10) NOT NULL,
    PRIMARY KEY(id)
);

-- Especialista: Personal médico
CREATE TABLE clinica.Especialista (
    id clinica.ID_MEESPECIALISTA,
    nombre VARCHAR(20) NOT NULL,
    apellido VARCHAR(20) NOT NULL,
    sexo CHAR(1) NOT NULL,
    fechaNacimiento DATE NOT NULL,
    especialidad VARCHAR(30) NOT NULL,
    PRIMARY KEY (id)
);

-- Cita: Programación de consultas
CREATE TABLE clinica.Cita (
    id clinica.ID_CITA,
    idPaciente clinica.ID_PACIENTE,
    fecha DATE NOT NULL,
    hora TIME NOT NULL,
    PRIMARY KEY (id),
    FOREIGN KEY (idPaciente) REFERENCES clinica.Paciente (id)
        ON UPDATE CASCADE ON DELETE CASCADE
);

-- Agendar_Cita: Asignación de especialistas a citas
CREATE TABLE clinica.Agendar_Cita (
    idCita clinica.ID_CITA,
    idEspecialista clinica.ID_MEESPECIALISTA,
    consultorio VARCHAR(20) NOT NULL,
    fechaCita DATE NOT NULL,
    horaCita TIME NOT NULL,
    turno VARCHAR(20) NOT NULL,
    estado VARCHAR(10) NOT NULL,
    oberservaciones VARCHAR(100) NOT NULL,
    PRIMARY KEY (idCita, idEspecialista),
    FOREIGN KEY (idCita) REFERENCES clinica.Cita(id),
    FOREIGN KEY (idEspecialista) REFERENCES clinica.Especialista(id)
        ON UPDATE CASCADE ON DELETE CASCADE
);

-- Expediente: Información médica resumida por paciente
CREATE TABLE clinica.Expediente (
    idPaciente clinica.ID_PACIENTE,
    tipoSangre VARCHAR(20) NOT NULL,
    tipoAlergias VARCHAR(20) NOT NULL,
    padecimientosCro VARCHAR(50) NOT NULL,
    fechaCreacion TIMESTAMP NOT NULL,
    PRIMARY KEY (idPaciente),
    FOREIGN KEY (idPaciente) REFERENCES clinica.Paciente (id)
        ON UPDATE CASCADE ON DELETE CASCADE
);

-- Expediente_Diagnostico: Historial de diagnósticos por paciente y especialista
CREATE TABLE clinica.Expediente_Diagnostico (
    folio SERIAL NOT NULL,
    idEspecialista clinica.ID_MEESPECIALISTA,
    idPaciente clinica.ID_PACIENTE,
    edad CHAR(3) NOT NULL,
    peso CHAR(3) NOT NULL,
    altura CHAR(4) NOT NULL,
    IMC CHAR(5) NOT NULL,
    nivelPeso CHAR(10) NOT NULL,
    presionArterial CHAR(8) NOT NULL,
    diagnostico VARCHAR(150) NOT NULL,
    recetario VARCHAR(150) NOT NULL,
    fechaCreacion TIMESTAMP NOT NULL,
    PRIMARY KEY (folio),
    FOREIGN KEY (idEspecialista) REFERENCES clinica.Especialista(id)
        ON UPDATE CASCADE ON DELETE CASCADE,
    FOREIGN KEY (idPaciente) REFERENCES clinica.Paciente (id)
        ON UPDATE CASCADE ON DELETE CASCADE
);
```

---

## **Operaciones Básicas sobre Tablas**

> _Operaciones fundamentales de mantenimiento sobre las tablas: agregar, eliminar, modificar columnas y tablas._

```sql
-- Agregar columna
ALTER TABLE clinica.Paciente ADD COLUMN ejemplo VARCHAR(20);

-- Eliminar columna
ALTER TABLE clinica.Paciente DROP COLUMN ejemplo;

-- Cambiar tipo de dato de una columna
ALTER TABLE clinica.Paciente ALTER COLUMN ejemplo TYPE CHAR(50);

-- Renombrar una columna
ALTER TABLE clinica.Paciente RENAME COLUMN ejemplo TO ejemplo2;

-- Renombrar una tabla
ALTER TABLE clinica.Paciente_Tabla_Nueva RENAME TO Paciente;

-- Eliminar una tabla (solo si no hay dependencias)
DROP TABLE clinica.Paciente;

-- Eliminar una tabla en cascada (borra dependencias)
DROP TABLE clinica.Paciente CASCADE;
```

---

## **Consulta Básica**

> _Consulta para visualizar los registros almacenados en la tabla `Paciente`._

```sql
SELECT * FROM clinica.Paciente;
```

---


