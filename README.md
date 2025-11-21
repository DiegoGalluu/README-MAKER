# Proyecto Tienda - Gestión CRUD con Java, Maven y MySQL

Este proyecto implementa un sistema básico de gestión para una tienda utilizando **Java 21**, **Maven**, **JDBC** y **MySQL**.  
Incluye un menú por consola desde el cual se pueden gestionar productos, clientes y ventas, así como funciones avanzadas como transacciones con savepoints, procedimientos almacenados y funciones SQL.

---

##  Características principales

- CRUD completo de **Productos** y **Clientes**
- Registro de ventas con **transacciones y savepoint**
- Uso de **procedimientos almacenados** y **funciones SQL**
- Menú de consola claro y sencillo
- Procesamiento de datos con **ResultSet** y **ResultSetMetaData**
- Proyecto Maven con dependencias correctamente declaradas

---

## Estructura del proyecto



src/main/java/com/diego/tienda/
│
├── ConexionBD.java
├── MenuTienda.java
│
├── modelo/
│ ├── Producto.java
│ ├── Cliente.java
│ └── Venta.java
│
└── bd/
├── ProductoBD.java
├── ClienteBD.java
└── VentasBD.java


---

##  Tecnologías utilizadas

- **Java 21**
- **Apache Maven**
- **MySQL 8.x**
- **Conector JDBC**: `mysql:mysql-connector-j:8.0.33`

---

##  Dependencias (pom.xml)

```xml
<dependencies>
    <dependency>
        <groupId>mysql</groupId>
        <artifactId>mysql-connector-j</artifactId>
        <version>8.0.33</version>
    </dependency>
</dependencies>

<properties>
    <maven.compiler.source>21</maven.compiler.source>
    <maven.compiler.target>21</maven.compiler.target>
</properties>

🔌 Configuración de la conexión

La conexión se gestiona desde ConexionBD.java.

public class ConexionBD {

    private static final String URL = "jdbc:mysql://localhost:3306/bd_tienda";
    private static final String USER = "root";
    private static final String PASS = "";

    public static Connection getConnection() {
        try {
            return DriverManager.getConnection(URL, USER, PASS);
        } catch (SQLException e) {
            System.out.println("error en la conexion: " + e.getMessage());
            return null;
        }
    }
}

Script SQL completo (tablas + procedimientos + función)
DROP DATABASE IF EXISTS bd_tienda;
CREATE DATABASE bd_tienda;
USE bd_tienda;

CREATE TABLE producto (
    id_producto INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    precio DECIMAL(10,2) NOT NULL,
    stock INT NOT NULL DEFAULT 0,
    activo TINYINT(1) NOT NULL DEFAULT 1
);

CREATE TABLE cliente (
    id_cliente INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    email VARCHAR(100),
    telefono VARCHAR(20)
);

CREATE TABLE venta (
    id_venta INT AUTO_INCREMENT PRIMARY KEY,
    fecha DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    id_cliente INT,
    total DECIMAL(10,2) DEFAULT 0,
    FOREIGN KEY (id_cliente) REFERENCES cliente(id_cliente)
        ON UPDATE CASCADE ON DELETE SET NULL
);

CREATE TABLE detalle_venta (
    id_detalle INT AUTO_INCREMENT PRIMARY KEY,
    id_venta INT NOT NULL,
    id_producto INT NOT NULL,
    cantidad INT NOT NULL,
    precio DECIMAL(10,2) NOT NULL,
    subtotal DECIMAL(10,2) NOT NULL,
    FOREIGN KEY (id_venta) REFERENCES venta(id_venta)
        ON UPDATE CASCADE ON DELETE CASCADE,
    FOREIGN KEY (id_producto) REFERENCES producto(id_producto)
        ON UPDATE CASCADE ON DELETE RESTRICT
);

INSERT INTO producto (nombre, precio, stock, activo)
VALUES
('Teclado mecanico', 59.99, 10, 1),
('Auriculares gaming', 39.95, 20, 1),
('Raton inalambrico', 24.50, 15, 1);

INSERT INTO cliente (nombre, email, telefono)
VALUES
('Carlos Lopez', 'carlos@mail.com', '600123123'),
('Maria Perez', 'maria@mail.com', '611998877'),
('Lucia Gomez', 'lucia@mail.com', '722445566');

DROP PROCEDURE IF EXISTS sp_insertar_cliente;
DELIMITER $$
CREATE PROCEDURE sp_insertar_cliente(
    IN p_nombre VARCHAR(100),
    IN p_email VARCHAR(100),
    IN p_telefono VARCHAR(20)
)
BEGIN
    INSERT INTO cliente(nombre,email,telefono)
    VALUES(p_nombre,p_email,p_telefono);
END $$
DELIMITER ;

DROP FUNCTION IF EXISTS fn_total_venta;
DELIMITER $$
CREATE FUNCTION fn_total_venta(p_id_venta INT)
RETURNS DECIMAL(10,2)
DETERMINISTIC
BEGIN
    DECLARE v_total DECIMAL(10,2);
    SELECT IFNULL(SUM(subtotal),0)
    INTO v_total
    FROM detalle_venta
    WHERE id_venta=p_id_venta;
    RETURN v_total;
END $$
DELIMITER ;

Ejecución del programa

Desde la raíz del proyecto:

mvn clean package
mvn exec:java -Dexec.mainClass="com.diego.tienda.MenuTienda"

Ejemplo de uso del menú
--------- GESTION TIENDA ---------
1. gestionar productos
2. gestionar clientes
3. registrar venta simple
4. listar ventas
5. mostrar total de una venta
0. salir

 Funcionalidades demostradas

CRUD completo (create/read/update/delete)

Transacción con savepoint en registro de ventas

Función SQL fn_total_venta

Procedimiento sp_insertar_cliente

ResultSet y ResultSetMetaData

Manejo seguro de excepciones

try-with-resources aplicado en todas las operaciones BD

 Licencia
Proyecto académico con fines educativos.

Autor
Diego
DAM — Acceso a Datos (Práctica PEC)
