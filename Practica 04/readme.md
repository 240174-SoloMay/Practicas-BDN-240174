# Práctica 04: Simulación del Proceso de Compras en BD de E-Commerce

## Ingeniería en Tecnologías de la Información e Innovación Digital

**Asignatura:** Base de Datos en la Nube  
**Docente:** M.T.I. Marco A. Ramírez Hernández  
**Estudiante:** Marianna Mayte Gutiérrez Gayosso  
**Matrícula:** 240174  
**Grupo:** 7 B  
**Periodo:** Septiembre - Diciembre 2026  

---

## Descripción de la práctica

Esta práctica consiste en la simulación del proceso de compras de un sistema de comercio electrónico (E-Commerce), utilizando una base de datos relacional en MySQL.

Se desarrollaron cinco casos de prueba que permiten representar diferentes escenarios de compra, considerando la gestión de carritos, productos, proveedores, órdenes, métodos de pago, transacciones, envíos, cancelaciones, devoluciones y reembolsos.

## Objetivo

Implementar y validar diferentes escenarios de compra en la base de datos `db_test_7b`, comprobando la integridad referencial, la consistencia de las operaciones y la trazabilidad de los registros.

## Tecnologías utilizadas

- MySQL 8.0.46.
- MySQL Workbench.
- SQL.
- Visual Studio Code.
- HTML, CSS y JavaScript.
- Git y GitHub.
- GitHub Pages.

---

## Actividades realizadas

- Simulación de cinco casos de compra.
- Gestión de productos y proveedores.
- Registro de carritos y órdenes de compra.
- Registro de métodos de pago y transacciones.
- Gestión de pagos aprobados y rechazados.
- Registro de envíos, cancelaciones y devoluciones.
- Aplicación de reembolsos parciales y totales.
- Validación de las relaciones entre tablas.
- Verificación de los registros de auditoría.
- Generación de respaldos de la base de datos.
- Actualización del diccionario de datos y del diagrama entidad-relación.

---

## Correcciones y actualización de la base de datos

Se realizaron correcciones para mejorar la consistencia de los datos y completar los registros necesarios para los escenarios simulados.

| Tabla | Registros anteriores | Registros actualizados |
|---|---:|---:|
| tb_products_users_providers | 367 | 7,500 |
| tb_user_addresses | 5 | 7 |
| tbd_address_components | 0 | 42 |
| tbd_users_wishlist_products | 0 | 5 |
| tb_payment_methods | 0 | 5 |
| tb_payment_transaction | 9 | 11 |
| tb_payments | 10 | 11 |
| tb_refunds | 1 | 2 |
| tb_logs | 53,427 | 60,620 |

---

## Documentación de la base de datos

### Diagrama Entidad-Relación Interactivo

Representación gráfica de la estructura de la base de datos, que permite consultar las tablas, columnas, claves primarias, claves foráneas, relaciones y cantidades de registros.

[Visualizar Diagrama ER Interactivo](https://240174-solomay.github.io/Practicas-BDN-240174/Practica%2004/docs/Diagrama_ER_Interactivo/index.html?v=20261207-2)

### Diccionario de Datos

Documentación de las tablas, atributos, tipos de datos, restricciones, claves y cantidades de registros incluidos en el respaldo SQL actualizado.

[Visualizar Diccionario de Datos](https://240174-solomay.github.io/Practicas-BDN-240174/Practica%2004/docs/Diccionario_Datos/index.html?v=20261207-2)

---

## Resultados finales

| Elemento | Cantidad |
|---|---:|
| Tablas | 25 |
| Columnas | 197 |
| Relaciones de clave foránea | 41 |
| Vistas | 34 |
| Triggers | 73 |
| Procedimientos almacenados | 3 |
| Usuarios | 7,529 |
| Productos | 15,024 |
| Relaciones de productos y proveedores | 7,500 |
| Órdenes de compra | 5 |
| Detalles de órdenes | 22 |
| Pagos | 11 |
| Transacciones | 11 |
| Reembolsos | 2 |
| Registros de auditoría | 60,620 |
| Total de registros | 118,555 |

---

## Respaldo de la base de datos

El respaldo definitivo fue generado el 7 de diciembre de 2026, después de realizar las correcciones y validaciones correspondientes.

**Base de datos:** `db_test_7b`

**Archivo:** `respaldo071226.sql`

Los respaldos que contienen información sensible deben mantenerse bajo acceso restringido.

---

## Estructura de la práctica

- `backups/` — Respaldos de la base de datos.
- `docs/` — Documentación de la práctica.
- `docs/Diagrama_ER_Interactivo/` — Diagrama entidad-relación.
- `docs/Diccionario_Datos/` — Diccionario de datos.
- `evidencias/` — Evidencias de las actividades realizadas.
- `scripts/` — Scripts SQL de la práctica.

---

## Conclusión

El desarrollo de esta práctica permitió comprender el funcionamiento de una base de datos aplicada al comercio electrónico, considerando diferentes escenarios del proceso de compra.

Mediante la ejecución de consultas SQL, la simulación de operaciones y la validación de los registros, se fortalecieron los conocimientos sobre integridad referencial, transacciones, administración de datos y trazabilidad.

Finalmente, se actualizó la documentación de la base de datos para mantener la correspondencia entre el respaldo SQL, el diccionario de datos y el diagrama entidad-relación interactivo.

---

## Estatus

🟢 **Práctica concluida.**

**Última actualización:** 7 de diciembre de 2026.