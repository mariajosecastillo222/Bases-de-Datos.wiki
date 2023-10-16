# CUADERNO PL/SLQ

***

## 1. CONSULTAS BÁSICAS 

### 1.1. Mostrar todos los clientes en la tabla "Cliente".

`SELECT * FROM ClientePLSQL;`

<img width="608" alt="image" src="https://github.com/mariajosecastillo222/Bases-de-Datos/assets/98104845/072d3679-2969-44cc-981b-95f9f6c781fd">

Muestra la tabla Cliente.  Contiene 4 columnas ID_cliente, nombre, dirección y teléfono.

### 1.2. Mostrar todos los autos en la tabla "Auto".
`SELECT * FROM AutoPLSQL;`

<img width="221" alt="image" src="https://github.com/mariajosecastillo222/Bases-de-Datos/assets/98104845/7f4a8785-a138-436e-9de7-97306950c5b2">

Muestra la tabla Auto. Contiene 4 columnas ID_auto, marca, modelo y año. 

### 1.3. Mostrar todos los alquileres en la tabla "Alquiler".
`SELECT * FROM AlquilerPLSQL;`

<img width="369" alt="image" src="https://github.com/mariajosecastillo222/Bases-de-Datos/assets/98104845/276a62bb-e5e2-4c75-ad39-a5b2b52a1ce2">

Muestra la tabla Alquiler. Contiene 6 columnas ID_alquiler, ID_cliente, ID_auto, fecha_inicio, fecha_fin y ID_reserva. 

### 1.4. Mostrar todas las sucursales en la tabla "Sucursal".
`SELECT * FROM SucursalPLSQL;`

<img width="470" alt="image" src="https://github.com/mariajosecastillo222/Bases-de-Datos/assets/98104845/c00e94eb-ab0e-4280-9c71-a69a8f081a8e">

Muestra la tabla Sucursal. Contiene 4 columnas ID_sucursal, nombre, ciudad y pais. 

### 1.5. Mostrar todas las reservas en la tabla "Reserva".
`SELECT * FROM ReservaPLSQL;`

<img width="277" alt="image" src="https://github.com/mariajosecastillo222/Bases-de-Datos/assets/98104845/f87f67e8-05b5-4f68-83eb-7ebbe54f863b">

Muestra la tabla Reserva. Contiene 4 columnas ID_reserva, ID_cliente, ID_sucursal y fecha reserva. 


***


## 2. FILTROS Y ORDENAMIENTO:

### 2.1. Mostrar los clientes que se llaman "Juan".
`SELECT * FROM ClientePLSQL WHERE NOMBRE LIKE 'Juan%';`

<img width="569" alt="image" src="https://github.com/mariajosecastillo222/Bases-de-Datos/assets/98104845/2d005a67-e235-4af3-a7d8-84effd5593f8">

De la tabla clientes todos los cuales se llaman Juan. 

### 2.2. Mostrar los autos de marca "Toyota".
`SELECT * FROM AutoPLSQL WHERE MARCA = 'Toyota%';`

<img width="229" alt="image" src="https://github.com/mariajosecastillo222/Bases-de-Datos/assets/98104845/d22f48b9-8d22-4735-bfe4-2f04894de965">

De la tabla Autos aquellos que sean de la marca 'Toyota'. Cómo se puede ver en la imagen, ningún auto es de esa marca. 

### 2.3. Mostrar los alquileres que ocurrieron después de una fecha específica.
`SELECT * FROM AlquilerPLSQL WHERE fecha_inicio > TO_DATE('2023-05-23', 'YYYY-MM-DD');`

<img width="376" alt="image" src="https://github.com/mariajosecastillo222/Bases-de-Datos/assets/98104845/cb02a865-a82d-4d94-851b-673e81a6782f">

Se seleccionan los alquileres a partir de cierta fecha. 

### 2.4. Mostrar las sucursales ubicadas en "Madrid".
SELECT * FROM SucursalPLSQL WHERE CIUDAD = 'Madrid'; 

<img width="227" alt="image" src="https://github.com/mariajosecastillo222/Bases-de-Datos/assets/98104845/6ee8b92b-495f-4ba2-a6d4-3a816d04a460">

Cómo se puede ver en la imagen no hay ninguna sucursal ubicada en la ciudad de Madrid. 

### 2.5. Mostrar las reservas realizadas por un cliente específico.
SELECT sa.* FROM ClientePLSQL s INNER JOIN ReservaPLSQL sa ON s.id_cliente = sa.id_cliente WHERE s.id_cliente = '33';

<img width="280" alt="image" src="https://github.com/mariajosecastillo222/Bases-de-Datos/assets/98104845/e9ba9e08-cca9-4af3-91e3-babde866175b">

Muestra todas aquellas reservas realizadas por un cliente en especifico, cuyo id es 33.
 

***

## 3. JOIN Y RELACIONES:

### 3.1. Mostrar los alquileres con los nombres de los clientes y las marcas de los autos. 
`SELECT c.nombre, a.marca FROM ClientePLSQL c INNER JOIN AlquilerPLSQL al ON c.id_cliente = al.id_cliente INNER JOIN AutoPLSQL a ON al.id_auto = a.id_auto;`

<img width="165" alt="image" src="https://github.com/mariajosecastillo222/Bases-de-Datos/assets/98104845/005ffdac-1c66-48f9-80a4-d72e18416915">

Se ven los alquileres con los nombres de los clientes y las marcas de los autos. Esto por medio de las llaves foráneas id_cliente e id_auto y un INNER JOIN. 

### 3.2. Mostrar los clientes que han realizado reservas en una sucursal específica.
`SELECT c.nombre, c.id_cliente FROM ClientePLSQL c INNER JOIN ReservaPLSQL r ON c.id_cliente = r.id_cliente WHERE r.id_sucursal = '239';`

<img width="153" alt="image" src="https://github.com/mariajosecastillo222/Bases-de-Datos/assets/98104845/ebcbb2f6-ba46-46a0-bc06-6c311422f120">

Se ven los clientes (su nombre y id) que reservaron específicamente en una sucursal cuyo id es 239 en este caso. Esto por medio de un INNER JOIN del id_cliente.

### 3.3. Mostrar los autos que han sido alquilados junto con los nombres de los clientes.
`SELECT c.nombre, a.marca, a.modelo FROM ClientePLSQL c INNER JOIN AlquilerPLSQL al ON c.id_cliente = al.id_cliente INNER JOIN AutoPLSQL a ON al.id_auto = a.id_auto;`

<img width="224" alt="image" src="https://github.com/mariajosecastillo222/Bases-de-Datos/assets/98104845/943240e6-6bb3-4e83-bc2a-cb6f7c3fa6ab">

Muestra los autos que han sido alquilados y el nombre del cliente que lo alquiló. Esto por medio de llaves foráneas como lo son el id_cliente e id_auto, con las que se hizo un INNER JOIN. 

### 3.4. Mostrar los detalles de las reservas con los nombres de los clientes y las ciudades de las sucursales.
`SELECT c.nombre, s.ciudad, r.* FROM ClientePLSQL c INNER JOIN ReservaPLSQL r ON c.id_cliente = r.id_cliente INNER JOIN SucursalPLSQL s ON r.id_sucursal = s.id_sucursal;`

<img width="495" alt="image" src="https://github.com/mariajosecastillo222/Bases-de-Datos/assets/98104845/956f315f-3aa0-4790-a886-959cdd096755">

Muestra los detalles de las reservas lo cual incluye los nombres de los clientes y la ciudad de la sucursal donde se realizó. Se hace por medio de un INNER JOIN que usa el id_cliente e id_sucursal. 

### 3.5. Mostrar los clientes que no han realizado ninguna reserva.
`SELECT c.* FROM ClientePLSQL c LEFT JOIN ReservaPLSQL r ON c.id_cliente = r.id_cliente WHERE r.id_reserva IS NULL OR r.id_reserva = '';`

<img width="489" alt="image" src="https://github.com/mariajosecastillo222/Bases-de-Datos/assets/98104845/527cfaff-1317-45f8-93eb-6dbdd09f74cb">

Muestra aquellos clientes que no han hecho ninguna reserva. En este caso es Mary Chapman. 


***

## 4. AGREGACIÓN Y AGRUPAMIENTO:

### 4.1. Contar cuántos autos hay de cada marca en la tabla "Auto".

`SELECT marca, COUNT(*) as cantidad FROM AutoPLSQL GROUP BY marca;`

<img width="129" alt="image" src="https://github.com/mariajosecastillo222/Bases-de-Datos/assets/98104845/1417d8b6-acd5-4054-9734-515ffa5223d6">

Muestra la cantidad de autos agrupándolos por marca. 

### 4.2. Calcular la duración promedio de los alquileres.

`SELECT ROUND(AVG(fecha_fin-fecha_inicio),2) AS tiempo_promedio FROM AlquilerPLSQL; `

<img width="99" alt="image" src="https://github.com/mariajosecastillo222/Bases-de-Datos/assets/98104845/2307922b-7ac0-4b49-add3-c133a4e3251f">

Cómo se puede ver la duración promedio de los alquileres es de 16. 

### 4.3. Mostrar el número total de reservas realizadas en cada sucursal.
`SELECT r.id_sucursal, COUNT(*) as total_reservas FROM ReservaPLSQL r GROUP BY r.id_sucursal;`

<img width="169" alt="image" src="https://github.com/mariajosecastillo222/Bases-de-Datos/assets/98104845/e545e89f-2d53-4033-9fe8-26d9015aaf79">

Muestra el número total de reservas en cada sucursal. 

### 4.4. Encontrar el cliente que ha realizado la mayor cantidad de alquileres.

`SELECT c.id_cliente, nombre, COUNT(al.id_alquiler) AS cantidad_alquileres
FROM ClientePLSQL c
INNER JOIN AlquilerPLSQL al ON al.id_cliente = c.id_cliente
GROUP BY c.id_cliente, nombre
HAVING COUNT(al.id_alquiler) = (
    SELECT MAX(cantidad_alquileres)
    FROM (
        SELECT COUNT(id_alquiler) AS cantidad_alquileres
        FROM ClientePLSQL
        INNER JOIN AlquilerPLSQL ON AlquilerPLSQL.id_cliente = ClientePLSQL.id_cliente
        GROUP BY ClientePLSQL.id_cliente
    ) subquery
);`

<img width="261" alt="image" src="https://github.com/mariajosecastillo222/Bases-de-Datos/assets/98104845/e9245758-cda5-4486-a640-26c748638463">

Muestra el cliente que ha hecho la mayor cantidad de alquileres. 

### 4.5. Calcular el promedio de años de los autos en la tabla "Auto".

`SELECT ROUND(AVG(ano)) AS promedio_anos FROM AutoPLSQL;`

<img width="100" alt="image" src="https://github.com/mariajosecastillo222/Bases-de-Datos/assets/98104845/24c24056-cf1b-4974-998a-49d7d270a072">

Muestra el promedio de los años de los autos. 


***

## 5. SUBCONSULTAS: 

### 5.1. Mostrar los clientes que han realizado al menos una reserva.

`SELECT c.id_cliente, c.nombre
FROM ClientePLSQL c
WHERE EXISTS (
    SELECT 1
    FROM ReservaPLSQL r
    WHERE c.id_cliente = r.id_cliente
);`

<img width="603" alt="image" src="https://github.com/mariajosecastillo222/Bases-de-Datos/assets/98104845/68053afa-9859-4f2e-a0c9-3ce7a036a158">

Muestra todos los clientes con al menos una reserva.

### 5.2. Mostrar los autos que no han sido alquilados aún.

`SELECT a.id_auto, a.marca, a.modelo FROM AutoPLSQL a LEFT JOIN AlquilerPLSQL al ON a.id_auto = al.id_auto WHERE al.id_auto IS NULL;`

<img width="191" alt="image" src="https://github.com/mariajosecastillo222/Bases-de-Datos/assets/98104845/745a8d60-8530-455e-ac73-346e89a75d2d">

Muestra todos los autos que aún no son alquilados.

### 5.3. Encontrar los clientes que han alquilado el mismo auto más de una vez.

`SELECT c.id_cliente, c.nombre, al.id_auto
FROM ClientePLSQL c
INNER JOIN AlquilerPLSQL al ON c.id_cliente = al.id_cliente AND al.id_auto = 4;`

<img width="187" alt="image" src="https://github.com/mariajosecastillo222/Bases-de-Datos/assets/98104845/5960cb07-1c0a-43f7-ac64-f92b6a06c06a">

Muestra aquellos clientes que alquilaron el mismo auto más de una vez. 

### 5.4. Mostrar los clientes que han realizado alquileres en la misma ciudad en la que viven.

`SELECT C.nombre AS nombre_cliente
FROM ClientePLSQL C
JOIN AlquilerPLSQL A ON C.id_cliente = A.id_cliente
JOIN ReservaPLSQL R ON A.id_reserva = R.id_reserva
JOIN SucursalPLSQL S ON R.id_sucursal = S.id_sucursal
WHERE C.direccion = S.ciudad;`

<img width="67" alt="image" src="https://github.com/mariajosecastillo222/Bases-de-Datos/assets/98104845/985c1879-c199-4007-adef-ac9a4fc73aab">

Muestra los clientes que han realizado alquileres en la misma ciudad en la que viven, cómo se puede ver no hay ningún cliente.  

### 5.5. Encontrar los autos que han sido alquilados en la misma sucursal donde se realizó una reserva.

`SELECT DISTINCT au.id_auto, au.marca, au.ano, su.id_sucursal
FROM AutoPLSQL au
INNER JOIN AlquilerPLSQL al ON au.id_auto = al.id_auto
INNER JOIN ReservaPLSQL r ON al.id_reserva = r.id_reserva AND al.id_cliente = r.id_cliente
INNER JOIN SucursalPLSQL su ON r.id_sucursal = su.id_sucursal
WHERE su.id_sucursal = 623;`

<img width="202" alt="image" src="https://github.com/mariajosecastillo222/Bases-de-Datos/assets/98104845/fdc853a9-35ec-49bd-977a-adfb984f20c7">

Muestra los autos que fueron alquilados en la misma sucursal sonde se realizó una reserva, en este caso el id de la sucursal es 623. 


***


## 6. ACTUALIZACIONES Y ELIMINACIONES:

### 6.1. Actualizar la dirección de un cliente específico.
`UPDATE ClientePLSQL SET direccion = '9408 Alvarado Ramp, Grossbury, Kentucky 37569' WHERE id_cliente = '629';`

<img width="117" alt="image" src="https://github.com/mariajosecastillo222/Bases-de-Datos/assets/98104845/f95a3a79-2b99-4422-903f-9096abf3e859">

Se actualizó la dirección de un cliente en especifico, se hace la selección por medio del id del cliente y de un UPDATE.

### 6.2. Eliminar un auto de la tabla "Auto".
`DELETE FROM AutoPLSQL WHERE id_auto = '849';`

<img width="89" alt="image" src="https://github.com/mariajosecastillo222/Bases-de-Datos/assets/98104845/6d74ed0c-bfd4-4aab-826f-b80d318ce1a5">

Se eliminó uno de los autos de la tabla auto, usando su id y DELETE.  

### 6.3. Marcar una reserva como completada actualizando la fecha de fin.

`UPDATE ReservaPLSQL
SET fecha_reserva = SYSDATE
WHERE id_reserva = 863;`

<img width="116" alt="image" src="https://github.com/mariajosecastillo222/Bases-de-Datos/assets/98104845/8e44f5a7-f934-41d0-b089-fd6718cf1e3c">

Actualiza la fecha de finalización de la reserva cuyo id es 863, con la fecha y hora actuales. En este caso se actualizaron 3 filas. 

### 6.4. Eliminar todas las reservas realizadas por un cliente específico.
`DELETE FROM ReservaPLSQL WHERE id_cliente = '79';`

<img width="101" alt="image" src="https://github.com/mariajosecastillo222/Bases-de-Datos/assets/98104845/acc112c4-259c-455b-977d-559ed74bad7b">

Se eliminó de las reservas un cliente especifico, por medio del id número 79. 

### 6.5. Actualizar el año de un auto en la tabla "Auto".

`UPDATE AutoPLSQL SET ano = '2024' WHERE id_auto = '5';`

<img width="115" alt="image" src="https://github.com/mariajosecastillo222/Bases-de-Datos/assets/98104845/fff9d9ba-2b7c-463a-a738-d1229ccb8fcb">

Actualiza el año del auto, cuyo id es 5. 
