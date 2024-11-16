Clases Principales:
Clase Empleado (abstracción general):

Representa a cualquier empleado de la empresa.
Atributos comunes: nombre, ID, rol, nivelAcceso.
Métodos: asignarRol(), mostrarInfo().

Clases Específicas de Empleados (herencia de Empleado):

Investigador:
Atributos: especializacion.
Métodos: accederLaboratorio().

Operario:
Atributos: plantaAsignada, turno, uniforme.
Métodos: accederProduccion().

Ingeniero:
Atributos: certificaciones, especializaciones.
Métodos: supervisarProceso().

Supervisor:
Atributos: areaResponsabilidad.
Métodos: gestionarPermisos().

Vendedor:
Atributos: zonaVentas.
Métodos: accederAdministrativa().

Clase Seccion:

Representa las áreas de la empresa (laboratorio, producción, administración).
Atributos: nombre, tipoAcceso, empleadosPermitidos.
Métodos: validarAcceso(empleado).

Clase SistemaDeRoles:

Administra roles, accesos y auditoría.
Atributos: listaEmpleados, registroAccesos.
Métodos: asignarRol(), modificarPermisos(), registrarAcceso().