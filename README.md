# Granja El Roble | Base de datos Oracle SQL

**Diseño, administración y gestión de bases de datos relacionales con Oracle SQL y PL/SQL.**

Granja El Roble es un proyecto de base de datos desarrollado para organizar la información relacionada con la administración de una granja. Incluye el registro de animales, corrales, encargados, alimentos y veterinarios.

Durante su desarrollo se implementaron tablas, relaciones, restricciones, consultas SQL, procedimientos almacenados, funciones y triggers. También se trabajó con la creación de usuarios y la asignación de privilegios mediante roles para controlar el acceso a la información.

## Contenido del proyecto

- **Modelado relacional:** creación de tablas, definición de atributos y establecimiento de relaciones entre entidades.
- **Integridad de datos:** implementación de claves primarias, claves foráneas y restricciones.
- **Gestión de registros:** inserción, actualización y eliminación de información.
- **Consultas SQL:** recuperación de datos mediante filtros y ordenamientos.
- **Análisis de información:** utilización de funciones de agregación y agrupación de resultados.
- **Administración de usuarios:** creación de cuentas y asignación de permisos.
- **Control de acceso:** distribución de privilegios mediante `GRANT` y administración de roles.
- **Programación PL/SQL:** desarrollo de procedimientos almacenados, funciones y triggers.

## Tecnologías y herramientas

| Tecnología | Aplicación |
|---|---|
| Oracle SQL | Creación, manipulación y consulta de datos. |
| Oracle PL/SQL | Desarrollo de procedimientos, funciones y triggers. |
| Oracle SQL Developer | Ejecución y comprobación de sentencias SQL. |
| SQL*Plus (CMD) | Conexión mediante terminal y pruebas de acceso con diferentes usuarios. |
| Visual Studio Code | Edición y organización del código SQL. |
| Git | Control de versiones. |
| GitHub | Almacenamiento y seguimiento del proyecto. |

## SQL aplicado

| Categoría | Comandos y operaciones |
|---|---|
| Definición de datos | `CREATE TABLE`, `ALTER TABLE`, `RENAME`, `DROP COLUMN` |
| Integridad de datos | `PRIMARY KEY`, `FOREIGN KEY`, `NOT NULL`, `CHECK`, `UNIQUE` |
| Manipulación de datos | `INSERT`, `UPDATE`, `DELETE` |
| Consultas | `SELECT`, `WHERE`, `ORDER BY` |
| Funciones de agregación | `COUNT`, `SUM`, `AVG`, `MAX`, `MIN` |
| Agrupación de datos | `GROUP BY`, `HAVING` |
| Administración de usuarios | `CREATE USER`, `ALTER USER` |
| Privilegios | `GRANT`, `REVOKE` |
| Gestión de roles | `CREATE ROLE`, `GRANT` |
| Programación PL/SQL | Procedimientos, funciones y triggers |

## Programación PL/SQL

Se desarrollaron diferentes objetos PL/SQL para realizar operaciones y establecer validaciones dentro de la base de datos.

- **Procedimiento BUSCAR_ANIMAL:** recibe el identificador de un animal y muestra su nombre, raza, especie y número de corral.
- **Función DISMINUIR_CAPACIDAD:** recibe el identificador de un corral, consulta su capacidad y devuelve el resultado de disminuir 10 unidades.
- **Trigger VALIDAR_RAZA:** comprueba que un animal tenga una raza al momento de insertar su registro.
- **Trigger VALIDAR_ESPECIALIDAD:** evita que la especialidad de un veterinario se actualice con un valor nulo.
- **Trigger ELIMINAR_VETERINARIO_Y_RELACIONES:** elimina los registros relacionados con un veterinario cuando se elimina su registro principal.

## Usuarios y roles

Para administrar el acceso a la base de datos se crearon cuatro usuarios en Oracle. Cada uno cuenta con una contraseña y un rol con permisos de acuerdo con las actividades que desempeña dentro de la granja.

La creación de usuarios, asignación de privilegios y pruebas de conexión se realizaron desde CMD mediante SQL*Plus.

### Usuarios creados

| Usuario | Contraseña | Rol asignado |
|---|---|---|
| `ENCARGADO_GRANJA` | `GRANJA123` | `ROL_GRANJA` |
| `VETERINARIO` | `Vet123` | `ROL_VETERINARIO` |
| `ENCARGADO_CORRALES` | `Corrales123` | `ROL_CORRALES` |
| `ENCARGADO_ALMACEN` | `Almacen123` | `ROL_ALMACEN` |

A todos los usuarios se les asignó el privilegio `CREATE SESSION` para permitir su conexión a Oracle.

### Permisos por rol

| Rol | Permisos asignados |
|---|---|
| `ROL_GRANJA` | Consulta, inserción, actualización y eliminación en las tablas principales y tablas de relaciones. |
| `ROL_VETERINARIO` | Consulta de animales y corrales; consulta, inserción y actualización de información veterinaria. |
| `ROL_CORRALES` | Consulta, inserción y actualización de animales y corrales; consulta de encargados. |
| `ROL_ALMACEN` | Consulta de animales y consulta, inserción, actualización y eliminación de registros de comida. |

### Conexión desde CMD

Las pruebas de acceso se realizaron mediante SQL*Plus utilizando la siguiente estructura:

```bash
sqlplus USUARIO@localhost:1521/FREEPDB1
```

Ejemplo de conexión con el usuario veterinario:

```bash
sqlplus VETERINARIO@localhost:1521/FREEPDB1
```

Al ejecutar el comando, Oracle solicita la contraseña correspondiente al usuario.

## Ejecución del proyecto

1. Clonar o descargar el repositorio.
2. Abrir el archivo `granja_el_roble.sql` en Oracle SQL Developer.
3. Configurar una conexión con la base de datos Oracle.
4. Ejecutar las instrucciones siguiendo el orden en que fueron desarrolladas.
5. Verificar la creación de las tablas, relaciones, restricciones y registros.
6. Comprobar el funcionamiento de los procedimientos, funciones y triggers.
7. Abrir CMD y utilizar SQL*Plus para realizar las conexiones con los diferentes usuarios y comprobar sus permisos.

## Descripción del proyecto

Granja El Roble representa un escenario de administración de una granja. La base de datos permite organizar la información de sus animales, corrales, encargados, alimentos y veterinarios.

Su desarrollo permitió trabajar con el diseño de bases de datos relacionales, operaciones SQL, programación PL/SQL y administración de usuarios y privilegios en Oracle.

## Autor

**Ing. Kevin Marcial Nicolás**

Ingeniería en Sistemas Computacionales · Tecnológico de Estudios Superiores de Jocotitlán (TESJo)

