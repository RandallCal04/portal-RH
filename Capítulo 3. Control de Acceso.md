El módulo **Control de Acceso** permite administrar la integración entre la plataforma y los dispositivos biométricos o de control de asistencia, facilitando el registro, consulta y administración de las entradas y salidas de los colaboradores.

A través de este módulo es posible consultar los registros de acceso, sincronizar colaboradores con dispositivos biométricos y verificar el correcto funcionamiento de las integraciones.

---

# 3.1 Consultar los Registros de Acceso

## Objetivo

Permitir al usuario consultar el historial de entradas y salidas registradas por los dispositivos de control de acceso, facilitando la supervisión de asistencia y puntualidad de los colaboradores.

---

## Descripción

Los **Registros de Acceso** contienen la información generada por los dispositivos biométricos o terminales de acceso cada vez que un colaborador realiza una marcación.

Dependiendo de la configuración del sistema, cada registro puede incluir:

- Nombre del colaborador.
    
- Número de empleado.
    
- Fecha.
    
- Hora.
    
- Tipo de evento.
    
- Dispositivo.
    
- Oficina o sucursal.
    
- Método de autenticación.
    

Estos registros sirven como base para procesos de asistencia, incidencias y cálculo de nómina.

---

## Requisitos

Antes de consultar los registros:

- Contar con permisos para acceder al módulo.
    
- Tener dispositivos sincronizados.
    
- Haber importado registros desde los equipos biométricos.
    

---

## Acceso

Desde el menú principal seleccione:

**Control de Acceso → Registros**

> **Figura 3.1**
> ![[public/images/docs/portal-RH/Pasted image 20260710125847.png]]
> Consulta de Registros de Acceso.

---

## Procedimiento

### Paso 1. Abrir el módulo

Seleccione **Control de Acceso** y posteriormente **Registros**.
![[public/images/docs/portal-RH/Pasted image 20260710125909.png]]
El sistema mostrará el historial de accesos.

---

### Paso 2. Aplicar filtros

Para facilitar la búsqueda utilice los filtros disponibles.
![[public/images/docs/portal-RH/Pasted image 20260710125948.png]]
Generalmente podrá filtrar por:

- Fecha inicial
    
- Fecha final
    
- Colaborador
    
- Número de empleado
    
- Oficina
    
- Dispositivo
    
- Tipo de acceso
    
- Estatus
    

Seleccione los criterios necesarios y presione **Buscar**.

---

### Paso 3. Consultar un registro

Seleccione cualquier registro del listado para visualizar su información completa.

Dependiendo de la configuración podrá visualizar:

- Fecha y hora exacta
    
- Dispositivo que generó el evento
    
- Dirección IP
    
- Tipo de autenticación
    
- Estado de sincronización
    

---

### Paso 4. Exportar información

Si cuenta con permisos, podrá exportar la información en formatos como:

- Excel
    
- CSV
    
- PDF
    

Seleccione **Exportar** y elija el formato correspondiente.

---

## Resultado esperado

El usuario podrá consultar y analizar los registros de acceso de cualquier colaborador dentro del periodo seleccionado.

---

## Errores comunes

### No aparecen registros

**Posible causa**

Los dispositivos aún no han sincronizado la información.

**Solución**

Verifique la sincronización de los equipos.

---

### El colaborador no aparece

**Posible causa**

El colaborador aún no se encuentra asociado al dispositivo biométrico.

**Solución**

Realice la sincronización correspondiente.

---

### La búsqueda no devuelve resultados

**Posible causa**

El rango de fechas es incorrecto.

**Solución**

Revise los filtros aplicados.

---

# 3.2 Integrar Colaboradores con Control ID

## Objetivo

Sincronizar los colaboradores registrados en la plataforma con los dispositivos Control ID para permitir el registro correcto de accesos y asistencias.

---

## Descripción

La integración con **Control ID** permite enviar automáticamente la información de los colaboradores hacia los dispositivos biométricos compatibles.

Una vez sincronizado un colaborador, podrá registrar entradas y salidas utilizando los métodos configurados por la empresa.

---

## Requisitos

Antes de iniciar la integración:

- Tener configurada la conexión con Control ID.
    
- Verificar que el dispositivo esté en línea.
    
- Confirmar que el colaborador exista en el sistema.
    
- Contar con permisos de administrador.
    

---

## Acceso

Seleccione:
![[public/images/docs/portal-RH/Pasted image 20260710130116.png]]
**Control de Acceso → Control ID → Sincronización de Colaboradores**

---

## Procedimiento

### Paso 1. Buscar al colaborador

Utilice el buscador para localizar al colaborador que será sincronizado.
![[public/images/docs/portal-RH/Pasted image 20260711133305.png]]
Puede buscar por:

- Nombre
    
- Número de empleado
    
- Correo electrónico
    

---

### Paso 2. Seleccionar el colaborador

Marque uno o varios colaboradores.

---

### Paso 3. Seleccionar el dispositivo

Elija el dispositivo Control ID al cual se enviará la información.
![[public/images/docs/portal-RH/Pasted image 20260710130215.png]]
En organizaciones con múltiples sucursales, verifique seleccionar el dispositivo correcto.

---

### Paso 4. Sincronizar

Seleccione **Sincronizar**.

El sistema enviará la información del colaborador al dispositivo.

Durante este proceso podrá visualizar el estado de la sincronización.

---

### Paso 5. Validar la sincronización

Al finalizar el proceso verifique que el colaborador aparezca como sincronizado.

Realice una prueba de acceso para confirmar que el dispositivo reconoce correctamente al colaborador.

---

## Errores comunes

### Error de comunicación

**Causa**

El dispositivo no responde.

**Solución**

Verifique la conexión de red y el estado del equipo.

---

### Colaborador duplicado

**Causa**

El colaborador ya existe dentro del dispositivo.

**Solución**

Actualice la información o elimine el registro duplicado antes de sincronizar nuevamente.

---

### Sincronización incompleta

**Causa**

Interrupción de la comunicación.

**Solución**

Repita el proceso una vez restablecida la conexión.

---

## Buenas prácticas

- Sincronizar únicamente colaboradores activos.
    
- Verificar la conectividad antes de iniciar procesos masivos.
    
- Mantener actualizado el firmware de los dispositivos.
    
- Revisar los registros de sincronización periódicamente.
    

---

# 3.3 Integrar Colaboradores con HikConnect

## Objetivo

Registrar y sincronizar colaboradores con los dispositivos Hikvision administrados mediante HikConnect para permitir el control de acceso y la administración centralizada de usuarios.

---

## Descripción

La integración con HikConnect permite transferir la información de los colaboradores desde la plataforma hacia los dispositivos Hikvision compatibles.

Una vez sincronizados, los colaboradores podrán utilizar los métodos de autenticación configurados por la organización.

---

## Requisitos

Antes de sincronizar:

- Contar con una integración funcional con Hikvision.
    
- Tener acceso administrativo.
    
- Verificar que el dispositivo esté disponible.
    
- Confirmar que el colaborador esté activo.
    

---

## Acceso

Seleccione:
![[public/images/docs/portal-RH/Pasted image 20260710130244.png]]
**Control de Acceso → HikConnect → Sincronización**

---

## Procedimiento

### Paso 1. Buscar colaboradores
![[public/images/docs/portal-RH/Pasted image 20260710130348.png]]
Utilice el buscador para localizar uno o varios colaboradores.

---

### Paso 2. Seleccionar los registros
![[public/images/docs/portal-RH/Pasted image 20260711133517.png]]
Marque los colaboradores que serán enviados al dispositivo.

---

### Paso 3. Seleccionar el equipo
![[public/images/docs/portal-RH/Pasted image 20260711133648.png]]
Elija el dispositivo Hikvision correspondiente.

---

### Paso 4. Ejecutar la sincronización

Presione **Sincronizar**.
![[public/images/docs/portal-RH/Pasted image 20260711133719.png]]
El sistema iniciará el envío de información.

Durante el proceso podrá visualizar el porcentaje de avance y el estado de cada registro.

---

### Paso 5. Confirmar el resultado

Una vez finalizada la sincronización, valide que:
![[public/images/docs/portal-RH/Pasted image 20260711133817.png]]
- Todos los colaboradores fueron enviados correctamente.
    
- No existan errores.
    
- El dispositivo reconozca a los usuarios.
    

---

## Resultado esperado

Los colaboradores quedan registrados correctamente dentro del dispositivo Hikvision y pueden comenzar a registrar accesos.

---

## Validaciones posteriores

Después de la sincronización se recomienda:

- Realizar una marcación de prueba.
    
- Verificar que el registro llegue al sistema.
    
- Confirmar que la hora del dispositivo sea correcta.
    
- Revisar el estado de sincronización.
    

---

## Errores comunes

### El dispositivo no aparece

**Causa**

No se encuentra registrado o está desconectado.

**Solución**

Verifique la configuración del dispositivo.

---

### Error de autenticación

**Causa**

Las credenciales configuradas son incorrectas.

**Solución**

Revise la configuración de la integración.

---

### El colaborador no registra accesos

**Causa**

La sincronización no finalizó correctamente.

**Solución**

Repita el proceso y valide los registros del dispositivo.

---

## Buenas prácticas

- Sincronizar los dispositivos fuera del horario laboral cuando se trate de grandes volúmenes de información.
    
- Verificar periódicamente el estado de conexión de los equipos.
    
- Confirmar que la hora del servidor y los dispositivos se encuentren sincronizadas.
    
- Revisar diariamente los registros de acceso para detectar incidencias.
    
