# Carpinter Soft

Sistema de escritorio para la gestión de una carpintería. Permite administrar clientes, generar presupuestos con control de stock y seguir las órdenes de fabricación, con usuarios, permisos, auditoría y respaldo de la información.

Trabajo de Diploma de **Alvaro Pistelli**, Universidad Abierta Interamericana (UAI). Profesor: Ing. Pablo Audoglio.

![Menú principal](Trabajo%20de%20Campo%20y%20Diploma/Documentacion/Prototipo/2_Menu_Principal.png)

## Funcionalidades

| Módulo | Qué permite |
|---|---|
| **Ventas** | Alta, modificación, baja lógica y búsqueda de clientes. Generar, imprimir y borrar presupuestos, con descuento y devolución automática del stock. |
| **Producción** | Crear órdenes de fabricación y cambiar su estado: Pendiente, Suspendido o Completado. |
| **Seguridad** | Inicio de sesión, usuarios, grupos y permisos por pantalla y por botón. Clave provisoria en el primer ingreso. |
| **Auditoría** | Registro de ingresos y salidas, y de los cambios en las órdenes de fabricación. |
| **Reportes** | Producción por estado y producto, y conversión de presupuestos por cliente. |
| **Backup** | Respaldo y restauración de la base de datos. |

## Tecnologías

- C# y Windows Forms (.NET Framework 4.7.2)
- Entity Framework 6.5.1
- SQL Server Express

## Diseño

El código está separado en **Vista** (pantallas), **Controladora** (lógica) y **Modelo** (entidades y acceso a datos).

| Patrón | Dónde se usa |
|---|---|
| **Singleton** | Instancia única de las controladoras y de la sesión |
| **Composite** | Permisos simples y grupos de permisos |
| **Facade** | `FachadaSeguridad`: acceso único al login, la sesión y los permisos |
| **State** | Estados de la orden de fabricación y sus cambios permitidos |

## Instalación

**Requisitos:** Windows, Visual Studio 2022 con la carga de trabajo de desarrollo de escritorio de .NET, y SQL Server Express con la instancia `SQLEXPRESS`.

1. Clonar el repositorio:

   ```
   git clone https://github.com/AlvaroPis/Carpinter-Soft.git
   ```

2. En SQL Server Management Studio, ejecutar los scripts de la carpeta `BaseDeDatos` en este orden:

   1. `CrearBase.sql`: crea la base `MiBaseDeDatos`, las tablas y los datos iniciales.
   2. `Auditoria.sql`: agrega las tablas y los *triggers* de auditoría.
   3. `PermisosBotones.sql`: agrega los permisos de los botones.
   4. `DatosDePrueba.sql` (opcional): carga datos de ejemplo ficticios. Antes de ejecutarlo, seleccionar la base `MiBaseDeDatos`.

3. Abrir `Trabajo de Campo y Diploma.sln` en Visual Studio, restaurar los paquetes NuGet y ejecutar.

4. Ingresar con el usuario `admin` y la clave provisoria `Admin123`. El sistema pide elegir una contraseña nueva en el primer ingreso.

Si la instancia de SQL Server tiene otro nombre, cambiarlo en la cadena de conexión de `App.config`.

## Documentación

Está en la carpeta [`Documentacion`](Trabajo%20de%20Campo%20y%20Diploma/Documentacion):

- [Manual de usuario](Trabajo%20de%20Campo%20y%20Diploma/Documentacion/Manual%20de%20Usuario/Manual_de_Usuario.pdf)
- [Casos de uso](Trabajo%20de%20Campo%20y%20Diploma/Documentacion/Casos%20de%20Uso)
- [Diagramas](Trabajo%20de%20Campo%20y%20Diploma/Documentacion/Diagramas)
- [Auditoría](Trabajo%20de%20Campo%20y%20Diploma/Documentacion/Auditoria)
- [Pruebas](Trabajo%20de%20Campo%20y%20Diploma/Documentacion/Pruebas)
- [Prototipo de interfaz](Trabajo%20de%20Campo%20y%20Diploma/Documentacion/Prototipo)

## Próximas etapas

- Pantallas de gestión de pedidos, productos e insumos.
- Suma automática al stock al completar una orden de fabricación.
