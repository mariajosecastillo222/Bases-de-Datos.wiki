# **VISTAS**

### 68. `CREATE VIEW vista_clientes_alquilados_sucursal AS SELECT c.nombre, a.marca, a.modelo FROM ClientePLSQL c JOIN AlquilerPLSQL a ON c.id_cliente = a.id_cliente JOIN SucursalPLSQL s ON a.id_sucursal = s.id_sucursal WHERE s.nombre = 'Sucursal Central';`

<img width="299" alt="image" src="https://github.com/mariajosecastillo222/Bases-de-Datos/assets/98104845/0737fdd8-a2e6-4f06-91f0-52d2f0a951e2">

En este caso, al no tener una columna directa en la tabla `AlquilerPLSQL` que conecte con `SucursalPLSQL`, no es posible crear una vista directa que involucre estas tres tablas. La información sobre la sucursal no está disponible en la tabla `AlquilerPLSQL` ni en la tabla `AutoPLSQL`.

### 69. `CREATE VIEW vista_autos_alquilados_cliente_fecha AS SELECT a.marca, a.modelo FROM AutoPLSQL a JOIN AlquilerPLSQL al ON a.id_auto = al.id_auto WHERE al.id_cliente = 1 AND al.fecha_inicio = '2023-09-27'; `


<img width="269" alt="image" src="https://github.com/mariajosecastillo222/Bases-de-Datos/assets/98104845/177cf154-142f-4f0f-bbcc-64a476a8fb5e">

La vista proporciona información sobre la marca y el modelo de los autos alquilados por un cliente específico en una fecha específica.


### 70. `CREATE VIEW vista_alquileres_mas_7dias AS SELECT * FROM AlquilerPLSQL WHERE fecha_fin - fecha_inicio > 7; CREATE VIEW vista_clientes_mas_alquileres AS SELECT c.nombre, COUNT(*) AS numero_alquileres FROM ClientePLSQL c JOIN AlquilerPLSQL a ON c.id_cliente = a.id_cliente GROUP BY c.nombre ORDER BY numero_alquileres DESC;`

<img width="212" alt="image" src="https://github.com/mariajosecastillo222/Bases-de-Datos/assets/98104845/3b5a3120-ac93-4cc1-a81b-5aa3cf537e61">

Estas vistas proporcionan información sobre los alquileres que han durado más de 7 días y cuentan el número de alquileres para cada cliente, ordenando los resultados por el número de alquileres de forma descendente.

### 71. `CREATE VIEW vista_autos_mas_alquileres AS SELECT a.marca, a.modelo, COUNT(*) AS numero_alquileres FROM AutoPLSQL a JOIN AlquilerPLSQL al ON a.id_auto = al.id_auto GROUP BY a.marca, a.modelo ORDER BY numero_alquileres DESC; CREATE VIEW vista_sucursales_mas_alquileres AS SELECT s.nombre, COUNT(*) AS numero_alquileres FROM SucursalPLSQL s JOIN AlquilerPLSQL al ON s.id_sucursal = al.id_sucursal GROUP BY s.nombre ORDER BY numero_alquileres DESC;`

<img width="216" alt="image" src="https://github.com/mariajosecastillo222/Bases-de-Datos/assets/98104845/118fd6d9-a74a-492f-91f8-bd8ed65ed250">

Esta serie de vistas tiene dos partes: una parte que crea la vista vista_autos_mas_alquileres y otra parte que crea la vista vista_sucursales_mas_alquileres. Estas vistas proporcionan información sobre los autos y las sucursales con más alquileres, contando el número de alquileres para cada combinación de marca y modelo de auto, así como para cada sucursal. Los resultados están ordenados por el número de alquileres de forma descendente en ambas vistas.

### 72. `CREATE VIEW vista_meses_mas_alquileres AS SELECT EXTRACT(MONTH FROM fecha_inicio) AS mes, COUNT(*) AS numero_alquileres FROM AlquilerPLSQL GROUP BY EXTRACT(MONTH FROM fecha_inicio) ORDER BY numero_alquileres DESC; `


<img width="216" alt="image" src="https://github.com/mariajosecastillo222/Bases-de-Datos/assets/98104845/54111899-afd6-4ddd-96c9-0ee966897c90">


Esta vista proporciona información sobre la cantidad de alquileres realizados para cada mes, mostrando el mes y el número correspondiente de alquileres, ordenados por el número de alquileres de forma descendente.


###  73. `CREATE VIEW vista_dias_semana_mas_alquileres AS SELECT EXTRACT(DAYOFWEEK FROM fecha_inicio) AS dia_semana, COUNT(*) AS numero_alquileres FROM AlquilerPLSQL GROUP BY EXTRACT(DAYOFWEEK FROM fecha_inicio) ORDER BY numero_alquileres DESC;`

<img width="291" alt="image" src="https://github.com/mariajosecastillo222/Bases-de-Datos/assets/98104845/6f857072-b924-474b-a513-4e0e22f16eb7">


La función EXTRACT está siendo utilizada de manera incorrecta, se debe usar TO_CHAR para extraer el día de la semana, de esta forma:

`CREATE VIEW vista_dias_semana_mas_alquileres1 AS SELECT TO_CHAR(fecha_inicio, 'D') AS dia_semana, COUNT(*) AS numero_alquileres FROM AlquilerPLSQL GROUP BY TO_CHAR(fecha_inicio, 'D') ORDER BY numero_alquileres DESC;`

<img width="252" alt="image" src="https://github.com/mariajosecastillo222/Bases-de-Datos/assets/98104845/0583c214-d815-4d63-a32f-34a9bc20fe79">

Esta vista da una lista de días de la semana junto con la cantidad de alquileres realizados en cada uno, ordenados de mayor a menor número de alquileres.

### 74. `CREATE VIEW vista_alquileres_mas_caros AS SELECT * FROM AlquilerPLSQL ORDER BY precio DESC;`

<img width="483" alt="image" src="https://github.com/mariajosecastillo222/Bases-de-Datos/assets/98104845/950c204e-c934-4c96-8be4-79eabb9bd1df">

Esta vista no es posible hacerla debido a que la tabla AlquierlPLSQL no contiene la columna precio, ninguna de las tablas tiene esa columna.

### 75. `CREATE VIEW vista_alquileres_mas_baratos AS SELECT * FROM AlquilerPLSQL ORDER BY precio ASC;`

<img width="491" alt="image" src="https://github.com/mariajosecastillo222/Bases-de-Datos/assets/98104845/3fad444f-1272-4bb0-b99e-584ff5d4d2d2">

Esta vista no es posible hacerla debido a que la tabla AlquierlPLSQL no contiene la columna precio, ninguna de las tablas tiene esa columna.
