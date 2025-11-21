# Proyecto Maven – Gestor de Tienda (Java + MySQL)

Este proyecto implementa una aplicación Java de consola para gestionar una pequeña tienda.  
Permite administrar productos y clientes, así como registrar ventas simples sobre una base de datos MySQL.  
Se ha desarrollado como proyecto **Maven**, utilizando **JDBC** para el acceso a datos y cumpliendo los requisitos de:

* Operaciones CRUD desde código.
* Uso de transacciones con `savepoint` y rollback parcial.
* Llamadas a un procedimiento almacenado y a una función SQL.
* Procesamiento de resultados con `ResultSet` y `ResultSetMetaData`.
* Menú de consola como interfaz principal.

---

## Funcionalidad principal

* Gestión de productos:
  * Alta, baja, modificación y listado de productos.
  * Visualización dinámica de productos usando `ResultSetMetaData`.
* Gestión de clientes:
  * CRUD completo de clientes.
  * Inserción de clientes mediante SQL normal o mediante un procedimiento almacenado (`sp_insertar_cliente`).
* Gestión de ventas:
  * Registro de una venta simple (un solo producto y cantidad).
  * Control de stock y actualización del total de la venta.
  * Uso de una función SQL (`fn_total_venta`) para calcular el total almacenado en la base de datos.
* Conexión centralizada a MySQL mediante la clase `ConexionBD`.
* Menú principal controlado desde la clase `MenuTienda`.

---

## Tecnologías empleadas

* Java 21
* Apache Maven
* MySQL 8.x
* JDBC – `mysql-connector-j`
* MySQL Workbench (para ejecutar el script SQL)

---

## Estructura del proyecto

```plaintext
ProyectoMavenSQL/
├── pom.xml
├── bd_tienda.sql
└── src/
    └── main/
        └── java/
            └── com/
                └── diego/
                    └── tienda/
                        ├── ConexionBD.java
                        ├── MenuTienda.java
                        ├── Producto.java
                        ├── Cliente.java
                        ├── ProductoBD.java
                        ├── ClienteBD.java
                        └── VentasBD.java
Script de base de datos
El fichero bd_tienda.sql crea la base de datos, las tablas, el procedimiento almacenado, la función y algunos datos de ejemplo.
Fragmento del script:

sql
Copiar código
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
Procedimiento y función:

sql
Copiar código
DELIMITER $$

CREATE PROCEDURE sp_insertar_cliente(
    IN p_nombre   VARCHAR(100),
    IN p_email    VARCHAR(100),
    IN p_telefono VARCHAR(20)
)
BEGIN
    INSERT INTO cliente (nombre, email, telefono)
    VALUES (p_nombre, p_email, p_telefono);
END $$

DELIMITER ;

DELIMITER $$

CREATE FUNCTION fn_total_venta(p_id_venta INT)
RETURNS DECIMAL(10,2)
DETERMINISTIC
BEGIN
    DECLARE v_total DECIMAL(10,2);

    SELECT IFNULL(SUM(subtotal), 0)
    INTO v_total
    FROM detalle_venta
    WHERE id_venta = p_id_venta;

    RETURN v_total;
END $$

DELIMITER ;
Dependencias (pom.xml)
Las dependencias principales se gestionan desde pom.xml:

xml
Copiar código
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>com.diego.tienda</groupId>
    <artifactId>proyectomavensql</artifactId>
    <version>1.0-SNAPSHOT</version>

    <properties>
        <maven.compiler.source>21</maven.compiler.source>
        <maven.compiler.target>21</maven.compiler.target>
    </properties>

    <dependencies>
        <!-- Driver JDBC para MySQL -->
        <dependency>
            <groupId>mysql</groupId>
            <artifactId>mysql-connector-j</artifactId>
            <version>8.0.33</version>
        </dependency>
    </dependencies>
</project>
Conexión a la base de datos
La clase ConexionBD centraliza la obtención de conexiones:

java
Copiar código
public class ConexionBD {

    private static final String URL  = "jdbc:mysql://localhost:3306/bd_tienda";
    private static final String USER = "root";
    private static final String PASS = "TU_PASSWORD";

    public static Connection getConnection() {
        try {
            return DriverManager.getConnection(URL, USER, PASS);
        } catch (SQLException e) {
            System.out.println("error al conectar con la base de datos, mensaje, " + e.getMessage());
            return null;
        }
    }
}
En un entorno real se recomienda externalizar las credenciales en un fichero de configuración o variables de entorno.

Compilación y ejecución
Desde la raíz del proyecto:

bash
Copiar código
mvn clean package
mvn exec:java -Dexec.mainClass="com.diego.tienda.MenuTienda"
También puede ejecutarse la clase MenuTienda directamente desde el IDE.

Menú principal y navegación
La clase MenuTienda contiene el punto de entrada main y el menú de consola:

java
Copiar código
public static void main(String[] args) {
    Scanner sc = new Scanner(System.in);
    boolean salir = false;

    while (!salir) {
        System.out.println("--------- GESTION TIENDA ---------");
        System.out.println("1. gestionar productos");
        System.out.println("2. gestionar clientes");
        System.out.println("3. registrar venta simple");
        System.out.println("4. listar ventas");
        System.out.println("5. mostrar total de una venta con funcion");
        System.out.println("0. salir");
        System.out.print("elige una opcion: ");

        String opcion = sc.nextLine();

        switch (opcion) {
            case "1": menuProductos(sc); break;
            case "2": menuClientes(sc); break;
            case "3": VentasBD.registrarVentaConTransaccion(); break;
            case "4": VentasBD.listarVentas(); break;
            case "5": pedirYMostrarTotalVenta(sc); break;
            case "0":
                System.out.println("saliendo de la aplicacion");
                salir = true;
                break;
            default:
                System.out.println("opcion no valida");
        }
        System.out.println();
    }

    sc.close();
}
Desde este menú se accede a las operaciones de productos, clientes y ventas.

Ejemplo de CRUD de productos
La clase ProductoBD implementa las operaciones CRUD sobre la tabla producto.
Ejemplo de inserción:

java
Copiar código
public static void insertarProducto(Producto producto) {
    try (Connection conn = ConexionBD.getConnection();
         PreparedStatement ps = conn.prepareStatement(SQL_INSERT, Statement.RETURN_GENERATED_KEYS)) {

        if (conn == null) {
            System.out.println("no se pudo obtener la conexion con la base de datos");
            return;
        }

        ps.setString(1, producto.getNombre());
        ps.setDouble(2, producto.getPrecio());
        ps.setInt(3, producto.getStock());
        ps.setBoolean(4, producto.isActivo());

        int filas = ps.executeUpdate();

        if (filas > 0) {
            try (ResultSet rs = ps.getGeneratedKeys()) {
                if (rs.next()) {
                    producto.setIdProducto(rs.getInt(1));
                }
            }
            System.out.println("producto insertado correctamente");
        } else {
            System.out.println("no se inserto ningun producto");
        }

    } catch (SQLException e) {
        System.out.println("error al insertar producto, mensaje de error: " + e.getMessage());
    }
}
Además, se incluye un método para listar productos usando ResultSetMetaData, lo que permite mostrar los nombres de columnas de forma dinámica.

Ejemplo de venta con transacción y savepoint
La clase VentasBD gestiona las ventas.
En el registro de una venta se utiliza una transacción con savepoint:

java
Copiar código
public static void registrarVentaConTransaccion() {
    Scanner sc = new Scanner(System.in);
    Connection conn = null;

    try {
        conn = ConexionBD.getConnection();
        if (conn == null) {
            System.out.println("no se pudo obtener la conexion con la base de datos");
            return;
        }

        conn.setAutoCommit(false);

        // insertar cabecera de la venta
        // ...

        Savepoint spDespuesVenta = conn.setSavepoint("despues_venta");

        // leer producto y cantidad, comprobar stock
        // si no hay stock suficiente se hace rollback al savepoint
        if (stock < cantidad) {
            System.out.println("no hay stock suficiente, rollback al savepoint");
            conn.rollback(spDespuesVenta);
            conn.commit();
            return;
        }

        // insertar detalle, actualizar stock y total
        // ...

        conn.commit();
        System.out.println("venta registrada correctamente");

    } catch (Exception e) {
        System.out.println("error al registrar la venta, mensaje de error: " + e.getMessage());
        if (conn != null) {
            try {
                conn.rollback();
            } catch (SQLException ex) {
                System.out.println("error al hacer rollback, mensaje de error: " + ex.getMessage());
            }
        }
    } finally {
        if (conn != null) {
            try {
                conn.setAutoCommit(true);
                conn.close();
            } catch (SQLException e) {
                System.out.println("error al cerrar la conexion, mensaje de error: " + e.getMessage());
            }
        }
    }
}
Esta parte demuestra el uso de transacciones, savepoints y manejo de errores para garantizar la coherencia de los datos.

Recomendaciones de entrega
En el repositorio o entrega final se recomienda incluir únicamente:

plaintext
Copiar código
ProyectoMavenSQL/
├── pom.xml
├── bd_tienda.sql
└── src/
    └── main/
        └── java/
Evita subir carpetas generadas o de configuración como target/, .idea/, .vscode/, etc.

.gitignore recomendado
gitignore
Copiar código
target/
.idea/
.vscode/
*.iml
*.log
.DS_Store
Notas finales
Se trata de un proyecto académico orientado a practicar acceso a datos con Java y MySQL.
La estructura del código se ha mantenido sencilla para facilitar su comprensión, defensa oral y futuras ampliaciones (por ejemplo, separar capas en paquetes, añadir interfaz gráfica o tests automatizados).

makefile
Copiar código
::contentReference[oaicite:0]{index=0}
