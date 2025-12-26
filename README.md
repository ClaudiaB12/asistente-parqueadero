Sistema de Gestión de Parqueadero
Este proyecto implementa una solución para la gestión automatizada de un parqueadero, permitiendo el control de usuarios, vehículos y el registro de estancias con cálculos de cobro automatizados.
---------------------------------------
Configuración y Requisitos
•	Base de Datos: El sistema requiere una instancia de PostgreSQL con una base de datos denominada parking_db.
•	Persistencia: Se utiliza Spring Data JPA con la estrategia update, lo que permite que el sistema cree y mantenga la estructura de las tablas automáticamente al iniciar la aplicación.
•	Credenciales: La configuración por defecto utiliza el usuario postgres y la contraseña postgres en el puerto 5432.
----------------------------------------
Funcionalidades Implementadas
El sistema cubre el ciclo completo de operación del parqueadero:
•	Gestión de Registros: Permite la creación de perfiles de propietarios y la vinculación de vehículos a sus respectivos dueños.
•	Control de Ingresos (HU-03): El sistema registra la entrada de vehículos validando que la placa exista previamente y que el automotor no se encuentre ya dentro de las instalaciones.
•	Cálculo de Salidas y Cobros (HU-04): Al procesar la salida, el servicio calcula la duración de la estancia. Se aplica una tarifa estándar (100.0 por minuto) con una política de cobro mínimo de 1 minuto para estancias de corta duración.
•	Patrón Outbox (HU-05): Para garantizar la integridad de los datos en integraciones externas, se implementó una tabla de eventos. Cada salida exitosa genera un registro en estado PENDING que posteriormente puede ser marcado como SENT mediante un proceso de despacho.
----------------------------------------
Puntos de Acceso (Endpoints)
•	POST /api/registration/users: Registro de nuevos propietarios.
•	POST /api/registration/vehicles: Vinculación de vehículos a usuarios.
•	POST /api/stays/entry: Registro de ingreso de vehículos.
•	POST /api/stays/{id}/exit: Registro de salida y generación de cobro.
•	POST /api/events/dispatch: Procesamiento y despacho de eventos de cobro.

