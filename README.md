# sql-select-fundamentals
# TechStore – Consultas Básicas SELECT

## 1. ¿Por qué es mala práctica usar SELECT * en producción?

Utilizar SELECT * significa seleccionar todas las columnas de una tabla, sin especificar cuáles necesitamos.

Aunque puede ser útil durante la etapa de exploración de una base de datos, no es recomendable utilizarlo en entornos de producción por las siguientes razones:

- **Rendimiento:** al recuperar todas las columnas, se obtiene información que posiblemente no sea necesaria. Esto puede aumentar el volumen de datos transferidos y afectar el rendimiento de las consultas, especialmente en tablas grandes.

- **Mantenibilidad:** si en el futuro se agregan nuevas columnas a la tabla, la consulta también comenzará a devolverlas automáticamente. Esto puede generar resultados inesperados y afectar otros procesos que dependan de esa consulta.

- **Seguridad:** seleccionar todas las columnas puede exponer información confidencial o innecesaria para el usuario que realiza la consulta.

**Ejemplo:**

En lugar de utilizar:
SELECT *
FROM sales;

Es preferible especificar únicamente las columnas necesarias:
SELECT customer_id, product_id, total_amount
FROM sales;

De esta manera, la consulta es más clara, eficiente y permite controlar mejor qué información se obtiene.

## 2. ¿Por qué son importantes los alias para un stakeholder no técnico?

Los alias permiten cambiar temporalmente el nombre de una columna en el resultado de una consulta SQL utilizando la palabra clave `AS`.

Son importantes porque facilitan la interpretación de los datos por parte de personas que no tienen conocimientos técnicos de SQL o que no están familiarizadas con los nombres originales de las columnas.

**Ejemplo:**

El equipo de finanzas necesita conocer el importe total de cada venta. Sin utilizar alias, la consulta sería:
SELECT total_amount
FROM sales;

El resultado mostraría una columna llamada `total_amount`, que puede no ser fácilmente comprensible para todos los usuarios.

En cambio, utilizando un alias:
SELECT total_amount AS importe_total
FROM sales;

El resultado mostrará la columna con el nombre `importe_total`, que resulta mucho más claro para el equipo de finanzas.

De esta manera, los alias permiten adaptar la presentación de la información al lenguaje del área que la utiliza, mejorando la comunicación, la comprensión y el análisis de los datos.

**Conclusión**
El uso adecuado de `SELECT` y los alias permite construir consultas SQL más eficientes, seguras y fáciles de interpretar. Es importante seleccionar únicamente los datos necesarios y presentar los resultados con nombres claros, especialmente cuando la información está destinada a usuarios de distintas áreas de una organización.
