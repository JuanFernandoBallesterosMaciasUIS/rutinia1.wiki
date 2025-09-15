## Requerimientos Funcionales - Resumen

- RF1: Registro e inicio de sesión de usuario.  
- RF2: Creación de hábitos con opciones de frecuencia (diaria, semanal, mensual).  
- RF3: Registro manual o automático de hábitos.  
- RF4: Visualización de hábitos en un calendario.  
- RF5: Notificaciones y recordatorios configurables para cada hábito.  
- RF6: Notificación de hábitos en el calendario.  
- RF7: Gráficos de progresos y reportes semanales o mensuales.  
- RF8: Interfaz visual amigable con personalización de temas.  
- RF9: Configuración de recordatorios.  
- RF10: Notificación de recordatorios.  
- RF11: Consultar estadísticas.  
- RF12: Personalizar interfaz.  
- RF13: Visualización de gráficos de progreso.  
- RF14: Generación de reportes semanales.  
- RF15: Generación de reportes mensuales.  
- RF16: Gestión de usuarios por administrador.  
- RF17: Creación de usuarios por administrador.  
- RF18: Eliminación de usuarios por administrador.  
- RF19: Actualización de datos de usuario por administrador.  
- RF20: Visualización de progreso de usuarios por supervisor.  
- RF21: Visualización de estadísticas detalladas por supervisor.  

---

## Especificación de Requerimientos Funcionales

(Se incluye cada RF con su respectiva tabla de especificación, tal como en el PDF)

---

### RF1 - Registro de Usuario
- **Fuente:** Development Team  
- **Complejidad:** Media  
- **Prioridad:** 5  
- **Tipo:** Necesario  
- **Crítico:** Sí (sin autenticación no se puede acceder al sistema).  
- **Usuarios:** Clientes  
- **Entrada:** Nombre de usuario, correo, contraseña  
- **Salida:** Creación de cuenta  
- **Descripción:** Permitir al usuario registrarse y acceder a su cuenta.  
- **Precondición:** El usuario debe proporcionar datos válidos (correo no registrado previamente).  
- **Postcondición:** Se crea una nueva cuenta de usuario y se le da acceso al sistema.  
- **Consideraciones:** Manejar duplicidad de correos electrónicos y nombres de usuario.  
- **Criterios de aceptación:** El usuario puede registrarse exitosamente; los errores en los datos se muestran de forma clara.  

---

### RF2 - Inicio de Sesión de Usuario
- **Fuente:** Development Team  
- **Complejidad:** Baja  
- **Prioridad:** 5  
- **Tipo:** Necesario  
- **Crítico:** Sí (sin autenticación no se puede acceder al sistema).  
- **Usuarios:** Clientes  
- **Entrada:** Correo, contraseña  
- **Salida:** Acceso a la cuenta del usuario  
- **Descripción:** Permitir a un usuario registrado acceder a su cuenta.  
- **Precondición:** El usuario debe tener una cuenta registrada.  
- **Postcondición:** El sistema habilita acceso a funciones personalizadas.  
- **Consideraciones:** Manejar errores como credenciales incorrectas y bloqueo por intentos fallidos.  
- **Criterios de aceptación:** Un usuario registrado puede iniciar sesión correctamente.  

---

### RF3 - Crear Hábitos
- **Fuente:** Development Team  
- **Complejidad:** Media  
- **Prioridad:** 5  
- **Tipo:** Necesario  
- **Crítico:** Sí (funcionalidad central del sistema).  
- **Usuarios:** Clientes o usuario final  
- **Entrada:** Nombre del hábito, frecuencia (diaria, semanal, mensual), descripción  
- **Salida:** Confirmación y hábito registrado  
- **Descripción:** Permite al usuario crear hábitos personalizados.  
- **Precondición:** Usuario debe estar autenticado.  
- **Postcondición:** El hábito aparece en el calendario.  
- **Consideraciones:** Validar datos, evitar duplicados, permitir edición posterior.  
- **Criterios de aceptación:** El hábito queda guardado correctamente y visible en el calendario.  

---

### RF4 - Permitir Ingresar Nombre del Hábito
- **Fuente:** Development Team  
- **Complejidad:** Baja  
- **Prioridad:** 5  
- **Tipo:** Necesario  
- **Crítico:** Sí (sin nombre no puede existir el hábito).  
- **Usuarios:** Clientes o usuario final  
- **Entrada:** Nombre del hábito (texto)  
- **Salida:** Nombre registrado en el sistema como parte del hábito  
- **Descripción:** El sistema debe permitir que el usuario ingrese el nombre del hábito en un campo de texto obligatorio.  
- **Precondición:** El usuario debe estar autenticado y en el formulario de creación de hábitos.  
- **Postcondición:** El hábito aparece en el calendario.  
- **Consideraciones:** Validar que el campo no esté vacío, longitud mínima/máxima, evitar duplicados.  
- **Criterios de aceptación:** El sistema no permite guardar un hábito sin nombre.  

---

### RF5 - Permitir Ingresar Descripción del Hábito
- **Fuente:** Development Team  
- **Complejidad:** Baja  
- **Prioridad:** 4  
- **Tipo:** Opcional  
- **Crítico:** No (el hábito puede existir solo con nombre y frecuencia).  
- **Usuarios:** Clientes o usuario final  
- **Entrada:** Texto descriptivo  
- **Salida:** Descripción almacenada junto al hábito  
- **Descripción:** El sistema debe permitir que el usuario ingrese una descripción.  
- **Precondición:** Usuario debe estar autenticado.  
- **Postcondición:** La descripción se guarda en la base de datos.  
- **Consideraciones:** Límite de caracteres (ej. 200), edición posterior permitida.  
- **Criterios de aceptación:** El sistema guarda la descripción correctamente, permite omitirla, valida longitud.  

---

### RF6 - Permitir Seleccionar Frecuencia del Hábito
- **Fuente:** Development Team  
- **Complejidad:** Media  
- **Prioridad:** 5  
- **Tipo:** Necesario  
- **Crítico:** Sí (sin frecuencia no se puede planificar).  
- **Usuarios:** Clientes o usuario final  
- **Entrada:** Selección de frecuencia (diaria, semanal, mensual)  
- **Salida:** Frecuencia almacenada en el sistema  
- **Descripción:** Permitir seleccionar la frecuencia en un campo de selección.  
- **Precondición:** Usuario autenticado.  
- **Postcondición:** La frecuencia se almacena y refleja en el calendario/reportes.  
- **Consideraciones:** Campo obligatorio, solo una opción válida, coherencia con calendario.  
- **Criterios de aceptación:** El sistema no permite guardar un hábito sin frecuencia.  

---

### RF7 - Registro manual o automático de Hábitos
- **Fuente:** Development Team  
- **Complejidad:** Media  
- **Prioridad:** 4  
- **Tipo:** Necesario  
- **Crítico:** Sí (sin registros no hay seguimiento).  
- **Usuarios:** Clientes o usuario final  
- **Entrada:** Selección de hábito, acción “marcar como hecho”.  
- **Salida:** Progreso actualizado.  
- **Descripción:** Permite registrar si el hábito se cumplió.  
- **Precondición:** Hábito creado previamente.  
- **Postcondición:** El progreso se refleja en estadísticas y calendario.  
- **Consideraciones:** Debe permitir corrección de errores (ej: marcar/desmarcar).  
- **Criterios de aceptación:** Los registros se actualizan correctamente en la base de datos y estadísticas.  

---

### RF8 - Visualización de Hábitos en Calendario
- **Fuente:** Development Team  
- **Complejidad:** Baja  
- **Prioridad:** 3  
- **Tipo:** Deseable  
- **Crítico:** No (mejora la usabilidad).  
- **Usuarios:** Clientes  
- **Entrada:** Selección de vista de calendario (diaria, semanal, mensual).  
- **Salida:** Vista de calendario con hábitos programados y su estado.  
- **Descripción:** Muestra los hábitos organizados en una vista de calendario.  
- **Precondición:** El usuario debe haber creado hábitos.  
- **Postcondición:** Los hábitos y su progreso aparecen en la vista seleccionada.  
- **Consideraciones:** La vista debe ser clara y adaptable.  
- **Criterios de aceptación:** El calendario refleja correctamente los hábitos creados y su estado.  

---

### RF9 - Configuración de Recordatorios
- **Fuente:** Development Team  
- **Complejidad:** Media  
- **Prioridad:** 4  
- **Tipo:** Deseable  
- **Crítico:** No (optimiza la experiencia).  
- **Usuarios:** Clientes  
- **Entrada:** Selección de hábito, horario, tipo de recordatorio.  
- **Salida:** Recordatorio guardado en BD.  
- **Descripción:** Permite personalizar los recordatorios para cada hábito.  
- **Precondición:** Usuario debe haber creado hábitos.  
- **Postcondición:** Los recordatorios quedan almacenados.  
- **Consideraciones:** Validar horarios, permitir múltiples recordatorios.  
- **Criterios de aceptación:** El recordatorio se configura y se genera en el momento establecido.  

---

### RF10 - Notificación de Recordatorios
- **Fuente:** Development Team  
- **Complejidad:** Alta  
- **Prioridad:** 5  
- **Tipo:** Necesario  
- **Crítico:** Sí (motiva al cumplimiento).  
- **Usuarios:** Clientes  
- **Entrada:** Programación del hábito, tiempo establecido.  
- **Salida:** Notificación en el dispositivo.  
- **Descripción:** Envía alertas al usuario cuando debe cumplir un hábito.  
- **Precondición:** Usuario debe tener hábitos y recordatorios configurados.  
- **Postcondición:** El usuario recibe la notificación.  
- **Consideraciones:** Manejar permisos de notificación en móviles.  
- **Criterios de aceptación:** Las notificaciones llegan en el tiempo configurado.  

---

### RF11 - Consultar Estadísticas
- **Fuente:** Development Team  
- **Complejidad:** Alta  
- **Prioridad:** 3  
- **Tipo:** Deseable  
- **Crítico:** No (valor agregado).  
- **Usuarios:** Clientes o usuario final  
- **Entrada:** Selección de rango (semanal, mensual).  
- **Salida:** Gráfico de progreso.  
- **Descripción:** Genera reportes visuales sobre el cumplimiento de hábitos.  
- **Precondición:** Usuario debe tener registros.  
- **Postcondición:** Los reportes muestran estadísticas actualizadas.  
- **Consideraciones:** Gráficos claros, exportables y adaptativos.  
- **Criterios de aceptación:** El sistema genera gráficas correctas.  

---

### RF12 - Personalizar Interfaz
- **Fuente:** Development Team  
- **Complejidad:** Baja  
- **Prioridad:** 2  
- **Tipo:** Deseable  
- **Crítico:** No.  
- **Usuarios:** Clientes  
- **Entrada:** Selección de tema visual.  
- **Salida:** Interfaz actualizada.  
- **Descripción:** Permite cambiar colores y temas de la app.  
- **Precondición:** Usuario autenticado.  
- **Postcondición:** El sistema aplica los cambios.  
- **Consideraciones:** Mantener accesibilidad y legibilidad.  
- **Criterios de aceptación:** Los cambios se aplican de inmediato y se guardan.  

---

### RF13 - Visualización de Gráficos de Progreso
- **Fuente:** Development Team  
- **Complejidad:** Media  
- **Prioridad:** 3  
- **Tipo:** Deseable  
- **Crítico:** No.  
- **Usuarios:** Clientes o usuario final  
- **Entrada:** Selección de rango (semanal, mensual).  
- **Salida:** Gráfico del progreso.  
- **Descripción:** Genera reportes visuales del cumplimiento.  
- **Precondición:** Usuario debe tener registros.  
- **Postcondición:** Los reportes muestran estadísticas.  
- **Consideraciones:** Gráficos deben ser claros.  
- **Criterios de aceptación:** El sistema genera gráficas correctas.  

---

### RF14 - Generación de Reportes Semanales
- **Fuente:** Development Team  
- **Complejidad:** Media  
- **Prioridad:** 2  
- **Tipo:** Deseable  
- **Crítico:** No.  
- **Usuarios:** Clientes o usuario final  
- **Entrada:** Solicitud de reporte semanal.  
- **Salida:** Reporte de cumplimiento semanal.  
- **Descripción:** Ver un resumen del progreso de la última semana.  
- **Precondición:** Existen datos de cumplimiento.  
- **Postcondición:** Se muestra un reporte conciso.  
- **Consideraciones:** Reporte fácil de entender y agradable visualmente.  
- **Criterios de aceptación:** Se genera reporte correcto y legible.  

---

### RF15 - Generación de Reportes Mensuales
- **Fuente:** Development Team  
- **Complejidad:** Media  
- **Prioridad:** 2  
- **Tipo:** Deseable  
- **Crítico:** No.  
- **Usuarios:** Clientes o usuario final  
- **Entrada:** Solicitud de reporte mensual.  
- **Salida:** Reporte de cumplimiento mensual.  
- **Descripción:** Ver un resumen del progreso del último mes.  
- **Precondición:** Existen datos de cumplimiento.  
- **Postcondición:** Se muestra un reporte conciso.  
- **Consideraciones:** Reporte fácil de entender y agradable.  
- **Criterios de aceptación:** Se genera reporte correcto y legible.  

---

### RF16 - Gestión de Usuarios por Administrador
- **Fuente:** Development Team  
- **Complejidad:** Media  
- **Prioridad:** 4  
- **Tipo:** Necesario  
- **Crítico:** Sí (para la administración).  
- **Usuarios:** Administrador  
- **Entrada:** Búsqueda o selección de usuario.  
- **Salida:** Visualización de datos.  
- **Descripción:** Permite al administrador consultar datos de usuarios.  
- **Precondición:** Administrador autenticado.  
- **Postcondición:** Se muestran datos del usuario.  
- **Consideraciones:** Asegurar privacidad y seguridad de datos.  
- **Criterios de aceptación:** Puede buscar/ver información de usuarios.  

---

### RF17 - Creación de Usuarios por Administrador
- **Fuente:** Development Team  
- **Complejidad:** Baja  
- **Prioridad:** 3  
- **Tipo:** Deseable  
- **Crítico:** No.  
- **Usuarios:** Administrador  
- **Entrada:** Datos del nuevo usuario (nombre, correo, contraseña inicial).  
- **Salida:** Cuenta creada.  
- **Descripción:** El administrador crea nuevas cuentas.  
- **Precondición:** Administrador autenticado.  
- **Postcondición:** Usuario creado en el sistema.  
- **Consideraciones:** Generar contraseña temporal segura.  
- **Criterios de aceptación:** El administrador puede crear usuarios con éxito.  

---

### RF18 - Eliminación de Usuarios por Administrador
- **Fuente:** Development Team  
- **Complejidad:** Media  
- **Prioridad:** 4  
- **Tipo:** Necesario  
- **Crítico:** Sí (gestión de datos).  
- **Usuarios:** Administrador  
- **Entrada:** Selección de usuario a eliminar.  
- **Salida:** Confirmación de eliminación.  
- **Descripción:** Permite al administrador eliminar cuentas.  
- **Precondición:** Administrador autenticado.  
- **Postcondición:** Datos eliminados permanentemente.  
- **Consideraciones:** Confirmación para evitar errores.  
- **Criterios de aceptación:** El administrador puede eliminar cuentas.  

---

### RF19 - Actualización de Datos de Usuario por Administrador
- **Fuente:** Development Team  
- **Complejidad:** Media  
- **Prioridad:** 3  
- **Tipo:** Deseable  
- **Crítico:** No.  
- **Usuarios:** Administrador  
- **Entrada:** Selección de usuario y nuevos datos.  
- **Salida:** Datos actualizados.  
- **Descripción:** Permite modificar información de un usuario.  
- **Precondición:** Administrador autenticado.  
- **Postcondición:** Datos actualizados en la base.  
- **Consideraciones:** Registrar cambios realizados.  
- **Criterios de aceptación:** El administrador puede editar y guardar cambios.  

---

### RF20 - Visualización de Progreso de Usuarios por Supervisor
- **Fuente:** Development Team  
- **Complejidad:** Media  
- **Prioridad:** 4  
- **Tipo:** Necesario  
- **Crítico:** Sí (para seguimiento).  
- **Usuarios:** Supervisor  
- **Entrada:** Selección de usuario supervisado.  
- **Salida:** Vista del progreso.  
- **Descripción:** Supervisor ve el progreso de hábitos de sus usuarios.  
- **Precondición:** Supervisor autenticado.  
- **Postcondición:** Se muestra el progreso.  
- **Consideraciones:** Respetar privacidad.  
- **Criterios de aceptación:** Supervisor accede al progreso de sus usuarios.  

---

### RF21 - Visualización de Estadísticas Detalladas por Supervisor
- **Fuente:** Development Team  
- **Complejidad:** Alta  
- **Prioridad:** 3  
- **Tipo:** Deseable  
- **Crítico:** No.  
- **Usuarios:** Supervisor  
- **Entrada:** Selección de usuario y tipo de estadística.  
- **Salida:** Estadísticas detalladas.  
- **Descripción:** Supervisor ve estadísticas detalladas de usuarios.  
- **Precondición:** Supervisor autenticado y con acceso.  
- **Postcondición:** Se muestran estadísticas para análisis.  
- **Consideraciones:** Presentar estadísticas de forma clara para retroalimentación.  
- **Criterios de aceptación:** Supervisor puede analizar estadísticas de cumplimiento.  

---



