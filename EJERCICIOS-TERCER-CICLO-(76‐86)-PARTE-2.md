# **TRIGGERS**

### 76. Trigger 1

`CREATE TRIGGER trg_insert_auto
BEFORE INSERT ON AutoPLSQL
FOR EACH ROW
BEGIN
  -- Actualizar el número de autos disponibles
  UPDATE AutoPLSQL
    SET numero_disponibles = numero_disponibles + 1
  WHERE id_auto = NEW.id_auto;
END;`


<img width="380" alt="image" src="https://github.com/mariajosecastillo222/Bases-de-Datos/assets/98104845/844e9469-3a84-4773-bb05-156cab0afc60">

Este trigger se dispara antes de realizar una inserción en la tabla AutoPLSQL. Su propósito es incrementar el valor de la columna numero_disponibles en la misma tabla cuando se inserta un nuevo registro.

### 77. Trigger 2

`CREATE TRIGGER trg_delete_auto
BEFORE DELETE ON AutoPLSQL
FOR EACH ROW
BEGIN
  -- Actualizar el número de autos disponibles
  UPDATE AutoPLSQL
    SET numero_disponibles = numero_disponibles - 1
  WHERE id_auto = OLD.id_auto;
END;
`

<img width="385" alt="image" src="https://github.com/mariajosecastillo222/Bases-de-Datos/assets/98104845/8a8b4704-0731-4507-a955-fe8656307aca">


Similar al Trigger 1, este se ejecuta antes de eliminar un registro de la tabla AutoPLSQL. Su función es decrementar el valor de numero_disponibles en la tabla cuando se elimina un registro.


### 78. Trigger 3

`CREATE TRIGGER trg_update_auto
BEFORE UPDATE ON AutoPLSQL
FOR EACH ROW
BEGIN
  -- Actualizar el número de autos disponibles
  IF NEW.numero_disponibles != OLD.numero_disponibles THEN
    UPDATE AutoPLSQL
      SET numero_disponibles = NEW.numero_disponibles
      WHERE id_auto = NEW.id_auto;
  END IF;
END;
`

<img width="423" alt="image" src="https://github.com/mariajosecastillo222/Bases-de-Datos/assets/98104845/088d307a-7d21-4108-af84-11d4960de94a">


Este trigger se ejecuta antes de realizar una actualización en la tabla AutoPLSQL. Su lógica verifica si la columna numero_disponibles ha cambiado y, en caso afirmativo, actualiza el valor en la misma tabla.

### 79. Trigger 4

`CREATE TRIGGER trg_insert_cliente
BEFORE INSERT ON ClientePLSQL
FOR EACH ROW
BEGIN
  -- Actualizar el número de clientes
  UPDATE ClientePLSQL
    SET numero_clientes = numero_clientes + 1;
END;
`
<img width="382" alt="image" src="https://github.com/mariajosecastillo222/Bases-de-Datos/assets/98104845/adb780ac-7776-4dc4-8622-1dbf8bce3a08">


Antes de insertar un nuevo cliente en la tabla ClientePLSQL, este trigger incrementa el valor de la columna numero_clientes en la misma tabla.


### 80. Trigger 5

`CREATE TRIGGER trg_delete_cliente
BEFORE DELETE ON ClientePLSQL
FOR EACH ROW
BEGIN
  -- Actualizar el número de clientes
  UPDATE ClientePLSQL
    SET numero_clientes = numero_clientes - 1;
END;
`

<img width="379" alt="image" src="https://github.com/mariajosecastillo222/Bases-de-Datos/assets/98104845/bf1e4d46-f618-44c1-8a56-b63c7dddc939">

Antes de eliminar un cliente de la tabla ClientePLSQL, este trigger decrementa el valor de la columna numero_clientes en la misma tabla.

### 81. Trigger 6. 

`CREATE TRIGGER trg_update_cliente
BEFORE UPDATE ON ClientePLSQL
FOR EACH ROW
BEGIN
  -- Actualizar el número de clientes
  IF NEW.numero_alquileres != OLD.numero_alquileres THEN
    UPDATE ClientePLSQL
      SET numero_alquileres = NEW.numero_alquileres
      WHERE id_cliente = NEW.id_cliente;
  END IF;
END;
`
<img width="416" alt="image" src="https://github.com/mariajosecastillo222/Bases-de-Datos/assets/98104845/791521aa-5a3a-4234-9ece-3be4ee8180eb">

Antes de actualizar un cliente en la tabla ClientePLSQL, este trigger verifica si la columna numero_alquileres ha cambiado y, en caso afirmativo, actualiza el valor en la misma tabla.

# **PROCEDIMIENTOS**

### 82. Procedimiento 1

`CREATE PROCEDURE proc_calcular_precio_alquiler
(
  IN id_alquiler INT,
  IN id_auto INT,
  IN fecha_inicio DATE,
  IN fecha_fin DATE
)
AS
BEGIN
  -- Calcular el precio del alquiler
  DECLARE
    precio_base NUMERIC(10, 2);
    dias_alquiler INT;
  BEGIN
    precio_base := (SELECT precio FROM AutoPLSQL WHERE id_auto = id_auto);
    dias_alquiler := (fecha_fin - fecha_inicio) + 1;
    SET NEW.precio = precio_base * dias_alquiler;
  END;
END;
`

<img width="515" alt="image" src="https://github.com/mariajosecastillo222/Bases-de-Datos/assets/98104845/c5840579-0d79-4606-af0f-6c8995ffc1bd">

Este procedimiento calcula el precio de un alquiler basándose en el precio base del auto y la duración del alquiler en días. Toma como entrada el id_alquiler, id_auto, fecha_inicio, y fecha_fin; y las utiliza para para calcular el precio y luego actualiza la columna precio de la tabla AlquilerPLSQL con el valor calculado.

### 83. Procedimiento 2

`CREATE PROCEDURE proc_listar_alquileres_cliente
(
  IN id_cliente INT
)
AS
BEGIN
  -- Listar los alquileres del cliente
  SELECT *
  FROM AlquilerPLSQL
  WHERE id_cliente = id_cliente;
END;
`

<img width="502" alt="image" src="https://github.com/mariajosecastillo222/Bases-de-Datos/assets/98104845/fd36c69e-f6d1-4ad1-8e45-9c3927982445">

Este procedimiento lista todos los alquileres asociados a un cliente específico, toma el id_cliente como entrada y realiza una consulta en la tabla AlquilerPLSQL para obtener todos los registros asociados a ese cliente.


### 84. Procedimiento 3

`CREATE PROCEDURE proc_listar_autos_sucursal
(
  IN id_sucursal INT
)
AS
BEGIN
  -- Listar los autos de la sucursal
  SELECT *
  FROM AutoPLSQL
  WHERE id_sucursal = id_sucursal;
END;
`

<img width="504" alt="image" src="https://github.com/mariajosecastillo222/Bases-de-Datos/assets/98104845/71e2a626-12de-4040-82a0-ea53ad57133d">


Este procedimiento lista todos los autos asociados a una sucursal específica, toma el id_sucursal como entrada y realiza una consulta en la tabla AutoPLSQL para obtener todos los registros asociados a esa sucursal.

### 85. Procedimiento 4

`CREATE PROCEDURE proc_agregar_auto
(
  IN marca VARCHAR(255),
  IN modelo VARCHAR(255),
  IN ano INT,
  IN numero_disponibles INT
)
AS
BEGIN
  -- Insertar un nuevo auto
  INSERT INTO AutoPLSQL (marca, modelo, ano, numero_disponibles)
  VALUES (marca, modelo, ano, numero_disponibles);
END;
`

<img width="514" alt="image" src="https://github.com/mariajosecastillo222/Bases-de-Datos/assets/98104845/33ac4603-d889-4e84-ad9e-13c56cc4f540">


Este procedimiento agrega un nuevo auto a la tabla AutoPLSQL, toma como entrada la marca, modelo, ano, y numero_disponibles del nuevo auto y realiza una operación de inserción en la tabla.

### 86. Procedimiento 5

`CREATE PROCEDURE proc_eliminar_auto
(
  IN id_auto INT
)
AS
BEGIN
  -- Eliminar un auto
  DELETE FROM AutoPLSQL
  WHERE id_auto = id_auto;
END;
`

<img width="508" alt="image" src="https://github.com/mariajosecastillo222/Bases-de-Datos/assets/98104845/607175bd-38cc-491b-9a51-5321dfb4b7ad">


Este procedimiento elimina un auto de la tabla AutoPLSQL basándose en el id_auto proporcionado como entrada, realiza una operación de eliminación en la tabla.