### 31. 

`SELECT * FROM ClientePLSQL;`

<img width="609" alt="image" src="https://github.com/mariajosecastillo222/Bases-de-Datos/assets/98104845/9efe650f-b40b-45c5-90c9-3cdfe2fdb43f">

Muestra todos los registros de la tabla "ClientePLSQL".

### 32. 

`SELECT * FROM AutoPLSQL;`

<img width="222" alt="image" src="https://github.com/mariajosecastillo222/Bases-de-Datos/assets/98104845/eafc9290-8e94-481d-8eab-63de79378679">

Muestra todos los registros de la tabla "AutoPLSQL".

### 33. 

`SELECT * FROM AlquilerPLSQL;`

<img width="371" alt="image" src="https://github.com/mariajosecastillo222/Bases-de-Datos/assets/98104845/124867df-7022-4b4e-8f96-6eafc8ce8d9f">

Muestra todos los registros de la tabla "AlquilerPLSQL".

### 34. 

`SELECT c.nombre, a.marca, a.modelo FROM ClientePLSQL c JOIN AlquilerPLSQL a ON c.id_cliente = a.id_cliente;`

<img width="190" alt="image" src="https://github.com/mariajosecastillo222/Bases-de-Datos/assets/98104845/8cfbf72e-a99c-4578-b3b5-d6fc193d078b">

Esta consulta genera error ya que hay un problema con el identificador "MODELO" en la tabla. Al revisar tanto modelo como marca no existen en la tabla Alquiler, por ende para que el código funcione se debe cambiar la tabla de alquiler por AutoPLSQL de esta forma:

`SELECT c.nombre, au.marca, au.modelo FROM ClientePLSQL c 
JOIN AlquilerPLSQL a ON c.id_cliente = a.id_cliente 
JOIN AutoPLSQL au ON a.id_auto = au.id_auto; `

<img width="229" alt="image" src="https://github.com/mariajosecastillo222/Bases-de-Datos/assets/98104845/caec909e-0d98-40f1-92c5-9ce874660e39">

Muestra el nombre de cada cliente, junto a la marca y el modelo del auto que alquiló. 

### 35. 

`SELECT a.marca, a.modelo, a.ano FROM AutoPLSQL a JOIN AlquilerPLSQL al ON a.id_auto = al.id_auto;`

<img width="156" alt="image" src="https://github.com/mariajosecastillo222/Bases-de-Datos/assets/98104845/dc8fa9e9-6d81-4c4c-b482-605620b1a45b">

Muestra la marca, modelo y año de todos los autos. 

### 36. 

`SELECT * FROM AlquilerPLSQL WHERE id_cliente = 1;`

<img width="345" alt="image" src="https://github.com/mariajosecastillo222/Bases-de-Datos/assets/98104845/f9d6df97-c1d1-4d6a-a204-641535aced8e">

La consulta intenta seleccionar los alquileres relacionados con el cliente con id número 1, pero no hay ninguno con ese id.

### 37. 

`SELECT * FROM AlquilerPLSQL WHERE id_auto = 1;`

<img width="339" alt="image" src="https://github.com/mariajosecastillo222/Bases-de-Datos/assets/98104845/1fa72903-2b93-4b14-a272-cfb9672e702c">

La consulta intenta seleccionar los alquileres relacionados con el auto con id número 1, pero no hay ninguno con ese id.

### 38. 

`SELECT * FROM AlquilerPLSQL WHERE id_sucursal = 1;`

<img width="195" alt="image" src="https://github.com/mariajosecastillo222/Bases-de-Datos/assets/98104845/082a9e12-92d5-4b62-b11d-c6b85ef45c9d">

Esta consulta genera error ya que la tabla AlquilerPLSQL no tiene una columna llamada id_sucursal.

### 39. 

`SELECT * FROM AlquilerPLSQL WHERE fecha_inicio = '2023-09-27';`
 
<img width="273" alt="image" src="https://github.com/mariajosecastillo222/Bases-de-Datos/assets/98104845/faf78362-0656-44a5-bdfa-a3378c31d965">

Esta consulta genera error de sintaxis ya que el formato de fecha debe ser 'DD/MM/YYYY' y este es diferente al formato que se ingresó en fecha_inicio. Por lo que la corrección del código es la siguiente: 

`SELECT * FROM AlquilerPLSQL WHERE fecha_inicio = '27/09/2023';`

<img width="369" alt="image" src="https://github.com/mariajosecastillo222/Bases-de-Datos/assets/98104845/767f4b97-d7ac-474e-a837-73b4a57879df">

Muestra los alquileres que inician en esa fecha. 

### 40. 

`SELECT COUNT(*) FROM AlquilerPLSQL;`

<img width="66" alt="image" src="https://github.com/mariajosecastillo222/Bases-de-Datos/assets/98104845/93415416-7386-4b77-bd94-5d2f36f63ba2">

Muestra el número de filas que tiene la tabla AlquilerPLSQL.

### 41. 

`SELECT c.nombre FROM ClientePLSQL c JOIN AlquilerPLSQL a ON c.id_cliente = a.id_cliente JOIN SucursalPLSQL s ON a.id_sucursal = s.id_sucursal WHERE s.nombre = 'Sucursal Central';`

<img width="208" alt="image" src="https://github.com/mariajosecastillo222/Bases-de-Datos/assets/98104845/8f42f2e5-c6dd-4950-b123-baeffb1b43e1">

Esta consulta genera un error ya que al unir 'AlquilerPLSQL' y 'SucursalPLSQL' no hay una llave foránea que las una. Esto se puede modificar mediante el siguiente código: 

`SELECT distinct c.nombre FROM ClientePLSQL c JOIN AlquilerPLSQL a ON c.id_cliente = a.id_cliente 
JOIN ReservaPLSQL r on a.id_reserva = r.id_reserva and a.id_cliente = r.id_cliente
JOIN SucursalPLSQL s ON r.id_sucursal = s.id_sucursal WHERE s.nombre = 'Sucursal Central';`


<img width="63" alt="image" src="https://github.com/mariajosecastillo222/Bases-de-Datos/assets/98104845/d07e3858-7ed5-44ed-add3-274ed2f11408">

No se ve ninguna fila debido a que no han hecho alquileres en la Sucursal Central. 

### 42. 

`SELECT a.marca, a.modelo FROM AutoPLSQL a`

<img width="133" alt="image" src="https://github.com/mariajosecastillo222/Bases-de-Datos/assets/98104845/6f3cb65f-65f7-4c14-9d2b-9edd9db8cc28">

La consulta muestra únicamente las columnas marca y modelo de la tabla AutoPLSQL. 

### 43. 

`
JOIN AlquilerPLSQL al ON a.id_auto = al.id_auto WHER al.id_cliente = 1 AND al.fecha_inicio = '2023-09-27';
`

<img width="205" alt="image" src="https://github.com/mariajosecastillo222/Bases-de-Datos/assets/98104845/9f2f7cf5-bcdd-4c93-8a85-96c1a9623f7a">

Se intenta seleccionar la marca y el modelo de autos alquilados por el cliente con ID 1 y cuya fecha de inicio sea el 27/09/2023. Sin embargo, la consulta presenta un error debido a un problema de sintaxis. La palabra clave `WHER` debería ser `WHERE`. Además, la cláusula JOIN debe formar parte de una consulta completa que incluya una selección de columnas (mediante SELECT) u otra operación. La consulta corregida podría verse así:

`
SELECT a.marca, a.modelo
FROM ClientePLSQL c
JOIN AlquilerPLSQL al ON c.id_cliente = al.id_cliente
JOIN AutoPLSQL a ON a.id_auto = al.id_auto
WHERE al.id_cliente = 1 AND al.fecha_inicio = '2023-09-27';
`

Esta consulta selecciona la marca y el modelo de autos alquilados por el cliente con ID 1 y con fecha de inicio el 27/09/2023. La corrección incluye la palabra clave `SELECT` para especificar las columnas que se desean en el resultado.

<img width="118" alt="image" src="https://github.com/mariajosecastillo222/Bases-de-Datos/assets/98104845/9d29006e-cb96-474e-90d3-c319c59061ae">

La consulta no muestra ningún resultado debido a que no hubo un auto alquilado en esa fecha por ese cliente. 

### 44. 

`SELECT * FROM AlquilerPLSQL WHERE fecha_fin - fecha_inicio > 7;`

<img width="369" alt="image" src="https://github.com/mariajosecastillo222/Bases-de-Datos/assets/98104845/dca77a0e-c15f-4cf0-a479-75513e1a3eab">

La consulta muestra aquellos alquileres cuya resta de la fecha final y la fecha de inicio sea mayor que 7. 

### 45. 

`SELECT c.nombre, COUNT(*) AS numero_alquileres FROM ClientePLSQL c JOIN AlquilerPLSQL a ON c.id_cliente = a.id_cliente GROUP BY c.nombre ORDER BY numero_alquileres DESC LIMIT 1;`

<img width="207" alt="image" src="https://github.com/mariajosecastillo222/Bases-de-Datos/assets/98104845/2ddb5be1-cb9e-44a1-ac36-287fa02c81b7">

Esta consulta genera error ya que 'LIMIT 1' no es compatible con el sistema operativo de Oracle. Por lo que su código se puede cambiar por: 

`SELECT nombre, numero_alquileres FROM (SELECT c.nombre, COUNT(*) AS numero_alquileres 
FROM ClientePLSQL c JOIN AlquilerPLSQL a ON c.id_cliente = a.id_cliente GROUP BY c.nombre 
ORDER BY numero_alquileres DESC) WHERE rownum <= 1;` 

<img width="174" alt="image" src="https://github.com/mariajosecastillo222/Bases-de-Datos/assets/98104845/ada1f66c-4925-408b-9e80-3d7748d1aca1">

Muestra el nombre del cliente y el mayor número de alquileres.

### 46. 

`SELECT a.marca, a.modelo, COUNT(*) AS numero_alquileres FROM AutoPLSQL a JOIN AlquilerPLSQL al ON a.id_auto = al.id_auto GROUP BY a.marca, a.modelo ORDER BY numero_alquileres DESC LIMIT 1;`

<img width="205" alt="image" src="https://github.com/mariajosecastillo222/Bases-de-Datos/assets/98104845/f1853248-6140-4467-ae89-c5a63501549f">

Esta consulta genera error ya que 'LIMIT 1' no es compatible con el sistema operativo de Oracle. Por lo que su código se puede cambiar por: 

`SELECT marca, modelo, numero_alquileres 
FROM (SELECT a.marca, a.modelo, COUNT(*) AS numero_alquileres FROM AutoPLSQL a 
JOIN AlquilerPLSQL al ON a.id_auto = al.id_auto GROUP BY a.marca, a.modelo 
ORDER BY numero_alquileres DESC) WHERE rownum <= 1;`

<img width="202" alt="image" src="https://github.com/mariajosecastillo222/Bases-de-Datos/assets/98104845/e05e0c67-a800-4dbf-a30f-bbe4c35dca75">


Muestra la marca, modelo y el número de veces que fue alquilado el auto. Se muestra aquel que fue más veces alquilado. 

### 47. 

`SELECT s.nombre, COUNT(*) AS numero_alquileres FROM SucursalPLSQL s JOIN AlquilerPLSQL al ON s.id_sucursal = al.id_sucursal GROUP BY s.nombre ORDER BY numero_alquileres DESC LIMIT 1;`

<img width="208" alt="image" src="https://github.com/mariajosecastillo222/Bases-de-Datos/assets/98104845/0b3c66ce-4d56-4bad-b089-262961cc5195">

Esta consulta genera error ya que 'LIMIT 1' no es compatible con el sistema operativo de Oracle. Por lo que cómo se vio anteriormente se puede cambiar por `WHERE rownum <= 1;`, a pesar de hacer este cambio retorna otro error debido a que AlquierPLSQL no tiene la columna id_sucursal, por lo que el código final queda de esta forma...

`SELECT nombre, numero_alquileres
FROM (
    SELECT s.nombre, COUNT(*) AS numero_alquileres
    FROM SucursalPLSQL s
    JOIN ReservaPLSQL r ON s.id_sucursal = r.id_sucursal
    JOIN AlquilerPLSQL al ON r.id_reserva = al.id_reserva
    GROUP BY s.nombre
    ORDER BY numero_alquileres DESC
)
WHERE ROWNUM <= 1;`

<img width="171" alt="image" src="https://github.com/mariajosecastillo222/Bases-de-Datos/assets/98104845/f7fbe1a9-6771-416c-ae9c-9e2ca7500351">

La consulta da el nombre y número de alquileres de la sucursal con la mayor cantidad de alquileres.

### 48. 

`SELECT EXTRACT(MONTH FROM fecha_inicio) AS mes, COUNT(*) AS numero_alquileres FROM AlquilerPLSQL GROUP BY EXTRACT(MONTH FROM fecha_inicio) ORDER BY numero_alquileres DESC LIMIT 1;`

<img width="207" alt="image" src="https://github.com/mariajosecastillo222/Bases-de-Datos/assets/98104845/9e0d820e-2dd6-422f-aa0b-07a9c891a650">

Esta consulta genera error ya que 'LIMIT 1' no es compatible con el sistema operativo de Oracle. Por lo que cómo se vio anteriormente se puede cambiar por `WHERE rownum <= 1;`. Por ende, el código queda de esta forma...

`SELECT mes, numero_alquileres FROM (SELECT EXTRACT(MONTH FROM fecha_inicio) AS mes, 
COUNT(*) AS numero_alquileres FROM AlquilerPLSQL GROUP BY EXTRACT(MONTH FROM fecha_inicio) 
ORDER BY numero_alquileres DESC) WHERE rownum <= 1;`

<img width="143" alt="image" src="https://github.com/mariajosecastillo222/Bases-de-Datos/assets/98104845/5887bbaf-9815-45e8-8203-ac6af64522d4">

La consulta muestra el mes y el número de alquileres realizados con mayor cantidad. 

### 49. 

`SELECT EXTRACT(DAYOFWEEK FROM fecha_inicio) AS dia_semana, COUNT(*) AS numero_alquileres FROM AlquilerPLSQL GROUP BY EXTRACT(DAYOFWEEK FROM fecha_inicio) ORDER BY numero_alquileres DESC LIMIT 1;`

<img width="160" alt="image" src="https://github.com/mariajosecastillo222/Bases-de-Datos/assets/98104845/b528c451-12a4-468e-99bb-be6d8614c4a9">

Esta consulta genera error ya que 'LIMIT 1' no es compatible con el sistema operativo de Oracle. Por lo que cómo se vio anteriormente se puede cambiar. Además 'DAYOFWEEK' no existe en Oracle, esto se cambió por TO_CHAR(fecha_inicio, 'Day'). Por ende, el código queda de esta forma...

`SELECT TO_CHAR(fecha_inicio, 'Day') AS dia_semana, COUNT(*) AS numero_alquileres
FROM AlquilerPLSQL
GROUP BY TO_CHAR(fecha_inicio, 'Day')
ORDER BY numero_alquileres DESC
FETCH FIRST 1 ROW ONLY;
`

<img width="175" alt="image" src="https://github.com/mariajosecastillo222/Bases-de-Datos/assets/98104845/b735562c-2bfc-42ad-a02c-0c9fc1d1b4dc">

La consulta muestra día de la semana y el número de alquileres realizados.

### 50. 

`SELECT * FROM AlquilerPLSQL ORDER BY precio DESC LIMIT 1;`

<img width="206" alt="image" src="https://github.com/mariajosecastillo222/Bases-de-Datos/assets/98104845/3e158694-015b-4425-ae04-92ee5b510416">

Esta consulta genera error ya que 'LIMIT 1' no es compatible con el sistema operativo de Oracle. Por lo que cómo se vio anteriormente se puede cambiar por `WHERE rownum <= 1;`. Por ende, el código queda así...

`SELECT * FROM (SELECT * FROM AlquilerPLSQL ORDER BY precio DESC) WHERE rownum <= 1;`

<img width="172" alt="image" src="https://github.com/mariajosecastillo222/Bases-de-Datos/assets/98104845/b28220b5-f257-4e85-9cd9-4cd120194d16">

Aún así, la consulta genera un error debido a que no existe una columna 'PRECIO' en la tabla AlquierPLSQL.

### 51. 

`SELECT * FROM AlquilerPLSQL ORDER BY precio ASC LIMIT 1;`

<img width="209" alt="image" src="https://github.com/mariajosecastillo222/Bases-de-Datos/assets/98104845/ffe637c1-ce32-4fd1-a79d-014f0b03b8f6">

Esta consulta genera error ya que 'LIMIT 1' no es compatible con el sistema operativo de Oracle. Por ende, el código queda así...

`SELECT * FROM AlquilerPLSQL ORDER BY precio ASC FETCH FIRST 1 ROW ONLY;`

Aún así, la consulta genera un error debido a que no existe una columna 'PRECIO' en la tabla AlquierPLSQL.

### 52. 

`SELECT * FROM ClientePLSQL WHERE nombre LIKE '%Juan%'; SELECT a.marca, a.modelo, a.ano FROM AutoPLSQL a WHERE precio < 10000;`



### 53. 

`SELECT * FROM AlquilerPLSQL WHERE fecha_inicio BETWEEN '2023-09-01' AND '2023-09-30';`



### 54. 

`SELECT c.nombre, a.marca, a.modelo FROM ClientePLSQL c JOIN AlquilerPLSQL a ON c.id_cliente = a.id_cliente WHERE c.direccion LIKE '%Bogotá%';`


### 55. 

`SELECT a.marca, a.modelo, a.ano FROM AutoPLSQL a JOIN AlquilerPLSQL al ON a.id_auto = al.id_auto WHERE al.id_reserva = 1;`



### 56. 

`SELECT * FROM AlquilerPLSQL WHERE id_cliente IN (1, 2, 3); SELECT * FROM AlquilerPLSQL WHERE id_auto IN (1, 2, 3);`


### 57. 

`SELECT * FROM AlquilerPLSQL WHERE id_sucursal IN (1, 2, 3);`  



### 58. 

`SELECT * FROM AlquilerPLSQL WHERE fecha_inicio BETWEEN '2023-09-01' AND '2023-09-30' AND id_cliente IN (1, 2, 3);`


### 59. 

`SELECT * FROM AlquilerPLSQL WHERE fecha_inicio BETWEEN '2023-09-01' AND '2023-09-30' AND id_auto IN (1, 2, 3);`


### 60. 

`SELECT * FROM AlquilerPLSQL WHERE fecha_inicio BETWEEN '2023-09-01' AND '2023-09-30' AND id_sucursal IN (1, 2, 3); SELECT c.nombre, COUNT(*) AS numero_alquileres FROM ClientePLSQL c JOIN AlquilerPLSQL a ON c.id_cliente = a.id_cliente GROUP BY c.nombre ORDER BY numero_alquileres DESC LIMIT 1;`


### 61. 

`SELECT a.marca, a.modelo, COUNT(*) AS numero_alquileres FROM AutoPLSQL a JOIN AlquilerPLSQL al ON a.id_auto = al.id_auto GROUP BY a.marca, a.modelo ORDER BY numero_alquileres DESC LIMIT 1;`


### 62. 

`SELECT s.nombre, COUNT(*) AS numero_alquileres FROM SucursalPLSQL s JOIN AlquilerPLSQL al ON s.id_sucursal = al.id_sucursal GROUP BY s.nombre ORDER BY numero_alquileres DESC LIMIT 1;`

### 63. 

`SELECT EXTRACT(MONTH FROM fecha_inicio) AS mes, COUNT(*) AS numero_alquileres FROM AlquilerPLSQL GROUP BY EXTRACT(MONTH FROM fecha_inicio) ORDER BY numero_alquileres DESC LIMIT 1; ``


### 64. 

`SELECT EXTRACT(DAYOFWEEK FROM fecha_inicio) AS dia_semana, COUNT(*) AS numero_alquileres FROM AlquilerPLSQL GROUP BY EXTRACT(DAYOFWEEK FROM fecha_inicio) ORDER BY numero_alquileres DESC LIMIT 1; `


### 65. 

`SELECT * FROM AlquilerPLSQL ORDER BY precio DESC LIMIT 1;`


### 66. 

`SELECT * FROM AlquilerPLSQL ORDER BY precio ASC LIMIT 1; ``

### 67. 

`SELECT * FROM ClientePLSQL WHERE nombre LIKE '%Juan%' AND fecha_inicio BETWEEN '2023-09-01' AND '2023-09-30'; SELECT a.marca, a.modelo, a.ano FROM AutoPLSQL a WHERE precio < 10000 AND fecha_inicio BETWEEN '2023-09-01' AND '2023-09-30';`
 

