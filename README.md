<div align="center">

# Students • Classrooms • Courses Database Normalization

Database normalization project developed during the **Full Stack Java Bootcamp**.

<br>

![Status](https://img.shields.io/badge/Status-Completed-green?style=for-the-badge)
![Database](https://img.shields.io/badge/Database-Relational-blue?style=for-the-badge)
![Normalization](https://img.shields.io/badge/Normalization-3NF-success?style=for-the-badge)

<br><br>


[![Core Technologies](https://skillicons.dev/icons?i=git,github,vscode)](https://skillicons.dev)

<img src="https://upload.wikimedia.org/wikipedia/commons/3/30/Google_Sheets_logo_%282014-2020%29.svg" width="30" alt="Google Sheets">
<img src="https://raw.githubusercontent.com/jgraph/drawio/master/src/main/webapp/images/drawlogo.svg" width="40" alt="diagrams.net">
<img src="https://cdn.simpleicons.org/mermaid/FF3670" width="40" alt="Mermaid">

<br>

---

## Project Information

| Property | Value |
|-----------|-------|
| **Project** | Students • Classrooms • Courses Database Normalization |
| **Version** | 1.0.0 |
| **Status** | Completed ✓ |
| **Bootcamp** | Full Stack Java |
| **Repository Type** | Academic Project |
| **Database Model** | Relational Database |
| **Normalization Level** | Third Normal Form (3NF) |
| **Maintainer** | Ruddy P. Cruz Campoverde |

---

## Tech Stack

| Technology | Purpose |
|------------|---------|
| Database Normalization | Database design methodology |
| diagrams.net | Chen and Crow's Foot diagrams |
| Mermaid | Diagram documentation |
| Microsoft Excel / Google Sheets | Data normalization process |
| Markdown | Technical documentation |
| Git | Version control |
| GitHub | Source code hosting |
| Visual Studio Code | Development environment |

---
</div>


## Summary

- [Overview](#overview)
- [Objectives](#objectives)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Normalization Process](#normalization-process)
- [Entity Relationship Diagram (Chen)](#entity-relationship-diagram-chen)
- [Crow's Foot Diagram](#crows-foot-diagram)
- [Project Evidence](#project-evidence)
- [Learning Outcomes](#learning-outcomes)
- [Developer's Note](#developers-note)

---

## Overview

##### 🇬🇧 English

This project focuses on analysing and normalizing a denormalized database provided during the Full Stack Java Bootcamp.

The objective is to transform the original dataset into a relational database model that complies with the First, Second and Third Normal Forms (1NF, 2NF and 3NF), reducing redundancy and improving data integrity.

The project also includes the Entity Relationship Diagram (Chen) and the Crow's Foot Database Schema representing the final database structure.

##### 🇪🇸 Español

Este proyecto se centra en analizar y normalizar una base de datos no normalizada proporcionada durante el Bootcamp Full Stack Java.

El objetivo es transformar el conjunto de datos original en un modelo relacional que cumpla con la Primera, Segunda y Tercera Forma Normal (1FN, 2FN y 3FN), reduciendo la redundancia y mejorando la integridad de los datos.

El proyecto también incluye el Diagrama Entidad-Relación de Chen y el esquema de base de datos mediante Patas de Gallo que representan la estructura final de la base de datos.

---

## Objectives

| ID | Description | Status |
|----|-------------|:------:|
| OBJ-01 | Analyse the original dataset | ✓|
| OBJ-02 | Apply First Normal Form (1NF) | ✓ |
| OBJ-03 | Apply Second Normal Form (2NF) | ✓ |
| OBJ-04 | Apply Third Normal Form (3NF) | ✓ |
| OBJ-05 | Create Chen Entity Relationship Diagram | ✓ |
| OBJ-06 | Create Crow's Foot Database Schema | ✓ |
| OBJ-07 | Complete project documentation | ✓ |

---

## Project Structure
```
students-classrooms-courses-normalization
│
├── database
│   └── briefing.md
│
├── screenshots
│   ├── original-database.png
│   ├── first-normal-form.png
│   ├── second-normal-form.png
│   ├── chen-diagram.png
│   └── crows-foot-diagram.png
│
├── README.md
│
└── .gitignore`

```
---

## Original Dataset Analysis

##### 🇬🇧 English

Before starting the normalization process, the original dataset was analysed to identify its structure and detect potential design issues.

**Main observations:**

- Student information is mixed with classroom and course data.
- Programming courses are stored in multiple columns (`course1`, `course2`, `course3`).
- Classroom information is repeated for every student assigned to the same classroom.
- The dataset requires normalization to reduce redundancy and improve data organization.

---

##### 🇪🇸 Español

Antes de comenzar el proceso de normalización, se analizó el conjunto de datos original para identificar su estructura y detectar posibles problemas de diseño.

**Principales observaciones:**

- La información de los estudiantes está mezclada con la de las aulas y los cursos.
- Los cursos de programación se almacenan en varias columnas (`course1`, `course2` y `course3`).
- La información del aula se repite para cada estudiante asignado a la misma aula.
- El conjunto de datos necesita normalizarse para reducir la redundancia y mejorar la organización de la información.

---

## Original Dataset

![Original Dataset](./screenshots/original-database.png)

## Normalization Process

### First Normal Form (1NF)

##### 🇬🇧 English

The repeating groups were removed by converting the multiple course columns into a single `course` column. Each student now appears once for every enrolled course, ensuring that every field contains only atomic values.

##### 🇪🇸 Español

Se eliminaron los grupos repetitivos transformando las múltiples columnas de cursos en una única columna `course`. Ahora cada estudiante aparece una vez por cada curso en el que está matriculado, garantizando que todos los atributos contengan valores atómicos.

---

### First Normal Form Screenshot

![First Normal Form](./screenshots/first-normal-form.png)

---

### Changes applied

- Removed the repeating columns `course1`, `course2` and `course3`.
- Created a single `course` column.
- Each student now has one record per course.

---
### Second Normal Form (2NF)

##### 🇬🇧 English

The dataset was divided into independent entities to remove duplicated information and establish clear relationships between them.

Primary keys were assigned to uniquely identify each entity, while foreign keys were introduced to maintain referential integrity between related tables.

##### 🇪🇸 Español

El conjunto de datos se dividió en entidades independientes para eliminar la información duplicada y establecer relaciones claras entre ellas.

Se asignaron claves primarias para identificar de forma única cada entidad y se introdujeron claves foráneas para mantener la integridad referencial entre las tablas relacionadas.

---


### Changes applied

- Created the `students` table.
- Created the `classrooms` table.
- Created the `courses` table.
- Created the `student_courses` junction table.
- Assigned Primary Keys (PK) to every entity.
- Added Foreign Keys (FK) to define relationships.
- Eliminated duplicated information.

---

#### Second Normal Form Result

![Second Normal Form](./screenshots/second-normal-form.png)

---
### Key Relationships

| Table | Primary Key | Foreign Keys |
|--------|-------------|--------------|
| `students` | `student_id` | `classroom_id` |
| `classrooms` | `classroom_id` | — |
| `courses` | `course_id` | — |
| `student_courses` | `student_id`, `course_id` | `student_id`, `course_id` |


---

### Third Normal Form (3NF)

#### 🇬🇧 English

At this stage, no additional tables were required.

After reviewing the database, every non-key attribute depends only on its table's primary key. Since no transitive dependencies were found, the relational model already satisfies the Third Normal Form (3NF).

---

#### 🇪🇸 Español

En este punto no fue necesario que creara nuevas tablas.

Al revisar el modelo se comprobó que todos los atributos dependen únicamente de la clave primaria de su propia tabla. Como no existen dependencias transitivas, el modelo relacional ya cumple la Tercera Forma Normal (3FN).

---

>#### 🇬🇧 English
>### Why wasn't anything changed?
>
>Instead of continuing to split the database into more tables, the model was analysed to verify whether it was really necessary.
>
>In this case, every entity already stores only its own information, so creating additional tables would only make the database more complex without providing any real benefit.

---

>### ¿Por qué no se hicieron más cambios?
>En lugar de seguir dividiendo la base de datos, analicé si realmente era necesario hacerlo.
>
>En este caso, cada entidad ya almacena únicamente su propia información, por lo que crear más tablas solo habría complicado el modelo sin aportar ninguna mejora.


## Entity Relationship Diagram (Chen)

#### 🇬🇧 English

The Chen diagram represents the database from a conceptual point of view.
Instead of showing tables as they will exist in MySQL, it focuses on the entities, their attributes and how they are related to each other.

---

#### 🇪🇸 Español

El diagrama de Chen representa la base de datos desde un punto de vista conceptual.
En lugar de mostrar cómo serán las tablas en MySQL, se centra en las entidades, sus atributos y las relaciones que existen entre ellas.

---

##### 🇬🇧 English

#### Diagram Elements

- **Rectangles** represent the entities
- **Ovals** represent the attributes of each entity
- **Diamonds** represent the relationships between entities
- **Cardinalities (1, N)** indicate how many records can participate in a relationship
- **Underlined attributes** represent the Primary Key (PK)

In Chen diagrams, primary keys are simply underlined instead of being labelled as PK.

---
##### 🇪🇸 Español
#### Elementos del diagrama

- **Los rectángulos** representan las entidades
- **Los óvalos** representan los atributos de cada entidad
- **Los rombos** representan las relaciones entre las entidades
- **Las cardinalidades (1, N)** indican cuántos registros pueden participar en una relación
- **Los atributos subrayados** representan la Clave Primaria (PK)

_En los diagramas de Chen, las claves primarias se representan simplemente subrayando el atributo, en lugar de escribir "PK" delante de él._

---

### Chen Diagram

![Chen Diagram](./screenshots/chen-diagram.png)
---

## Crow's Foot Diagram

##### 🇬🇧 English

The Crow's Foot diagram represents the logical structure of the database and how it would be implemented in MySQL.
Unlike the Chen diagram, this model includes primary keys, foreign keys and the relationships between tables.

---

##### 🇪🇸 Español

El diagrama de Patas de Gallo representa la estructura lógica de la base de datos y cómo sería implementada en MySQL.
A diferencia del diagrama de Chen, este modelo incluye las claves primarias, las claves foráneas y las relaciones entre las tablas.

---

### Diagram Elements

- **PK** identifies the Primary Key of each table
- **FK** identifies the Foreign Keys used to create relationships
- **The crow's foot symbol** represents the "many" side of a relationship
- **The single line** represents the "one" side
- The junction table (`student_courses`) resolves the many-to-many relationship between students and courses

---

### Elementos del diagrama

- **PK** identifica la Clave Primaria de cada tabla
- **FK** identifica las Claves Foráneas que relacionan las tablas
- **La pata de gallo** representa el lado "muchos" de una relación
- **La línea simple** representa el lado "uno"
- La tabla intermedia (`student_courses`) resuelve la relación muchos a muchos entre estudiantes y cursos

---

### Crow's Foot Diagram

![Crow's Foot Diagram](./screenshots/crows-foot-diagram.png)

---

## Learning Outcomes

##### 🇬🇧 English

- Understand the database normalization process.
- Identify functional dependencies.
- Transform a denormalized dataset into a relational database.
- Design Entity Relationship diagrams.
- Create Crow's Foot database schemas.
- Improve database integrity through normalization.

##### 🇪🇸 Español

- Comprender el proceso de normalización de bases de datos.
- Identificar dependencias funcionales.
- Transformar un conjunto de datos no normalizado en una base de datos relacional.
- Diseñar diagramas Entidad-Relación.
- Crear esquemas de base de datos mediante Patas de Gallo.
- Mejorar la integridad de los datos mediante la normalización.

---
## Developer's Note

> ##### 🇬🇧 English
>
> This project started with a single table full of repeated information and ended with a much cleaner and easier-to-maintain relational model
>
> The best part was discovering that, despite the curious name, **Crow's Foot** has nothing to do with a chicken designing databases. It's simply a clever way of representing relationships between tables... it's hard not to imagine a chicken casually walking across the diagram

---

> ##### 🇪🇸 Español
>
> Este proyecto comenzó con una única tabla llena de información repetida y terminó convirtiéndose en un modelo relacional mucho más limpio y fácil de mantener
>
> Lo mejor de todo fue descubrir que, detrás del curioso nombre de **Patas de Gallo**, no se esconde una gallina diseñando bases de datos, sino una forma muy visual de representar las relaciones entre las tablas. Aun así... cuesta no imaginar un pollo paseándose por el diagrama 