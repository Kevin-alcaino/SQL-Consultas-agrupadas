# 📊 Desafío 2 SQL - Consultas Agrupadas.

Este repositorio contiene el desarrollo del desafío práctico sobre **Consultas Agrupadas** en SQL utilizando **PostgreSQL**. El objetivo principal es aplicar funciones de agregado, agrupación de datos, filtros condicionales y subconsultas sobre un conjunto de registros de inscripciones.

## 🛠️ Tecnologías Utilizadas

- **Motor de Base de Datos:** PostgreSQL
- **Consola:** `psql` / pgAdmin
- **Control de Versiones:** Git & GitHub

---

## 🗄️ Estructura y Carga de Datos.

Para replicar el entorno y ejecutar las consultas, primero se crea la tabla `INSCRITOS` y se insertan los 16 registros correspondientes a 8 días de seguimiento diferenciados por canal (`Blog` y `Página`):

```sql
CREATE TABLE INSCRITOS(cantidad INT, fecha DATE, fuente VARCHAR);

INSERT INTO INSCRITOS(cantidad, fecha, fuente) VALUES ( 44, '2021-01-01', 'Blog' );
INSERT INTO INSCRITOS(cantidad, fecha, fuente) VALUES ( 56, '2021-01-01', 'Página' );
INSERT INTO INSCRITOS(cantidad, fecha, fuente) VALUES ( 39, '2021-01-02', 'Blog' );
INSERT INTO INSCRITOS(cantidad, fecha, fuente) VALUES ( 81, '2021-01-02', 'Página' );
INSERT INTO INSCRITOS(cantidad, fecha, fuente) VALUES ( 12, '2021-01-03', 'Blog' );
INSERT INTO INSCRITOS(cantidad, fecha, fuente) VALUES ( 91, '2021-01-03', 'Página' );
INSERT INTO INSCRITOS(cantidad, fecha, fuente) VALUES ( 48, '2021-01-04', 'Blog' );
INSERT INTO INSCRITOS(cantidad, fecha, fuente) VALUES ( 45, '2021-01-04', 'Página' );
INSERT INTO INSCRITOS(cantidad, fecha, fuente) VALUES ( 55, '2021-01-05', 'Blog' );
INSERT INTO INSCRITOS(cantidad, fecha, fuente) VALUES ( 33, '2021-01-05', 'Página' );
INSERT INTO INSCRITOS(cantidad, fecha, fuente) VALUES ( 18, '2021-01-06', 'Blog' );
INSERT INTO INSCRITOS(cantidad, fecha, fuente) VALUES ( 12, '2021-01-06', 'Página' );
INSERT INTO INSCRITOS(cantidad, fecha, fuente) VALUES ( 34, '2021-01-07', 'Blog' );
INSERT INTO INSCRITOS(cantidad, fecha, fuente) VALUES ( 24, '2021-01-07', 'Página' );
INSERT INTO INSCRITOS(cantidad, fecha, fuente) VALUES ( 83, '2021-01-08', 'Blog' );
INSERT INTO INSCRITOS(cantidad, fecha, fuente) VALUES ( 99, '2021-01-08', 'Página' );
```
## 🔍 Requerimientos y Soluciones SQL.

Tabla inscritos.

<img width="1920" height="1080" alt="Tabla" src="https://github.com/user-attachments/assets/d1891354-5a8f-447e-b7be-7f9e9210c7d2" />

---
1. ¿Cuántos registros hay?
Cuenta el total de filas almacenadas en la tabla con los datos de la tabla.

``` SQL
SELECT count(*) FROM INSCRITOS;
```


<img width="1284" height="1030" alt="Ejercicio 1" src="https://github.com/user-attachments/assets/c93c265a-cf7b-4ed0-877c-918bf37970c0" />

---
2. ¿Cuántos inscritos hay en total?
   
``` SQL
SELECT sum(cantidad) FROM inscritos;
```


<img width="1280" height="1055" alt="Ejercicio 2 " src="https://github.com/user-attachments/assets/80966ddf-c61d-4ad8-a4e9-e1c498f5ebf3" />

---
3. ¿Cuál o cuáles son los registros de mayor antigüedad?

``` SQL
SELECT * FROM inscritos WHERE fecha = (SELECT min(fecha) FROM inscritos);
```


<img width="1284" height="1061" alt="Ejercicio 3" src="https://github.com/user-attachments/assets/12286b45-5cda-41ea-99cc-724e3dc4ab3c" />

---
4. ¿Cuántos inscritos hay por día? (Indistintamente de la fuente de inscripción)
   
``` SQL
SELECT fecha, sum(cantidad) FROM inscritos GROUP BY fecha;
```


<img width="1297" height="1029" alt="Ejercicio 4" src="https://github.com/user-attachments/assets/841268a8-901a-4ef0-b52b-13466203cf7b" />

---
5. ¿Cuántos inscritos hay por fuente?

``` SQL 
SELECT fuente, sum(cantidad) FROM inscritos GROUP BY fuente;
```


<img width="1281" height="1028" alt="Ejercicio 5" src="https://github.com/user-attachments/assets/ccc66d81-069a-4811-8a8b-ac465b5b84b2" />

---
6. ¿Qué día se inscribió la mayor cantidad de personas? Y ¿Cuántas personas se inscribieron en ese día?

``` SQL
SELECT fecha, sum(cantidad) FROM inscritos GROUP BY fecha ORDER BY sum(cantidad) DESC LIMIT 1;
```


<img width="1278" height="1031" alt="Ejercicio 6 " src="https://github.com/user-attachments/assets/cfb9bf69-2074-451d-9bd3-f1c443357336" />

---
7. ¿Qué día se inscribieron la mayor cantidad de personas utilizando el blog? ¿Cuántas personas fueron?

``` SQL
SELECT fecha, cantidad FROM inscritos WHERE fuente = 'Blog' ORDER BY cantidad DESC LIMIT 1;
```


<img width="1258" height="1030" alt="Ejercicio 7" src="https://github.com/user-attachments/assets/742266a3-ca26-4253-a2e3-19580f133dc9" />

---
8. ¿Cuál es el promedio de personas inscritas por día?

``` SQL
SELECT fecha, sum(cantidad), avg(cantidad) FROM inscritos GROUP BY fecha;
```


<img width="1275" height="1026" alt="Ejercicio 8" src="https://github.com/user-attachments/assets/b7857e1c-2519-4277-9b75-ee0c466d879f" />

---
9. ¿Qué días se inscribieron más de 50 personas?

``` SQL 
SELECT fecha FROM inscritos GROUP BY fecha HAVING sum(cantidad) > 50;
```


<img width="1278" height="1030" alt="Ejercicio 9" src="https://github.com/user-attachments/assets/869a1d93-58e9-432a-8cbb-53686cb3fd70" />

---
10. ¿Cuál es el promedio por día de personas inscritas? Considerando sólo calcular desde el tercer día.

``` SQL
SELECT fecha, avg(cantidad) FROM inscritos WHERE fecha >= '2021-01-03' GROUP BY fecha;
```


<img width="1281" height="1040" alt="Ejercicio 10" src="https://github.com/user-attachments/assets/c08efd99-a531-4188-90b1-f0e702a89139" />


## 🙋‍♂️ Autor
© 2026. Kevin Alcaino. Todos los derechos reservados.



