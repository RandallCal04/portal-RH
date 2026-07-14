El módulo **Administradores** concentra las configuraciones avanzadas del sistema que permiten establecer comunicación con plataformas y servicios externos. Estas integraciones automatizan procesos como el control de acceso, la sincronización de colaboradores y la validación de ubicaciones geográficas.

> **Importante:** Las operaciones descritas en este capítulo deben ser realizadas únicamente por usuarios con perfil de **Administrador del Sistema**, ya que una configuración incorrecta puede afectar el funcionamiento general de la plataforma.

---

# 6.1 Integración con Control ID

## Objetivo

Configurar la comunicación entre la plataforma y los dispositivos **Control ID** para sincronizar colaboradores y recibir registros de acceso.

---

## Descripción

La integración con Control ID permite que el sistema intercambie información con los dispositivos biométricos compatibles, facilitando la administración centralizada de usuarios y registros de asistencia.

Entre las funciones disponibles se encuentran:

- Sincronización de colaboradores.
    
- Consulta de dispositivos registrados.
    
- Recepción de registros de acceso.
    
- Actualización de información de usuarios.
    
- Administración de múltiples dispositivos.
    

---

## Requisitos

Antes de iniciar la configuración verifique que:

- Los dispositivos Control ID se encuentren instalados y funcionando correctamente.
    
- El servidor tenga conectividad con los dispositivos.
    
- Disponga de las credenciales de acceso al equipo.
    
- El firewall permita la comunicación entre la plataforma y los dispositivos.
    
- El usuario tenga permisos de administrador.
    

---

## Acceso

Seleccione:

**Administradores → Integraciones → Control ID**

> **Figura 6.1**
> ![[public/images/docs/portal-RH/Pasted image 20260710131425.png]]
> Configuración de Control ID.

---

## Procedimiento

### Paso 1. Crear una nueva integración

Seleccione **Nueva Integración**.

---

### Paso 2. Capturar los datos de conexión

Complete la información requerida.
![[public/images/docs/portal-RH/Pasted image 20260711135257.png]]

---

### Paso 3. Probar la conexión

Seleccione **Probar Conexión**.

Si la comunicación es correcta, el sistema mostrará un mensaje de conexión exitosa.

---

### Paso 4. Guardar

Seleccione **Guardar** para registrar la configuración.

---

### Paso 5. Sincronizar dispositivos

Una vez creada la integración podrá:

- Sincronizar colaboradores.
    
- Descargar registros de acceso.
    
- Consultar el estado de los dispositivos.
    

---

## Validación

Después de guardar la configuración:

- Verifique que el dispositivo aparezca como **Conectado**.
    
- Realice una sincronización de prueba.
    
- Confirme que los registros llegan correctamente a la plataforma.
    

---

## Errores comunes

### No se establece la conexión

**Posible causa**

La dirección IP o el puerto son incorrectos.

**Solución**

Verifique los datos de conexión y la disponibilidad del dispositivo.

---

### Error de autenticación

**Posible causa**

Las credenciales son incorrectas.

**Solución**

Revise el usuario y la contraseña configurados en el dispositivo.

---

### No llegan registros de acceso

**Posible causa**

La sincronización automática está deshabilitada.

**Solución**

Active la sincronización y revise los servicios asociados.

---

## Buenas prácticas

- Asignar nombres descriptivos a cada dispositivo.
    
- Documentar las direcciones IP utilizadas.
    
- Mantener actualizado el firmware de los equipos.
    
- Verificar periódicamente la conectividad.
    

---

# 6.2 Integración con Hikvision

## Objetivo

Configurar la comunicación entre la plataforma y los dispositivos Hikvision para administrar colaboradores y registros de acceso.

---

## Descripción

La integración con Hikvision permite administrar múltiples dispositivos desde una única plataforma.

Las funciones disponibles incluyen:

- Registro de dispositivos.
    
- Sincronización de colaboradores.
    
- Descarga de eventos.
    
- Validación del estado de conexión.
    
- Administración centralizada.
    

---

## Requisitos

Antes de configurar la integración:

- Contar con dispositivos Hikvision compatibles.
    
- Tener habilitado el acceso remoto o la comunicación local.
    
- Disponer de las credenciales administrativas.
    
- Verificar la conectividad de red.
    

---

## Acceso

Seleccione:

**Administradores → Integraciones → Hikvision**

> **Figura 6.2**
> ![[public/images/docs/portal-RH/Pasted image 20260710131551.png]]
> Configuración de Hikvision.

---

## Procedimiento

### Paso 1. Crear una integración

Seleccione **Nueva Integración**.

---

### Paso 2. Capturar la información

Complete los datos solicitados.

---

### Paso 3. Validar la conexión

Seleccione **Probar Conexión**.

El sistema verificará que la comunicación sea correcta.

---

### Paso 4. Guardar

Seleccione **Guardar**.
![[public/images/docs/portal-RH/Pasted image 20260710131611.png]]

---

### Paso 5. Sincronizar

Después de guardar podrá:

- Enviar colaboradores.
    
- Descargar registros.
    
- Actualizar información.
    
- Consultar el estado del dispositivo.
    

---

## Validación

Verifique que:

- El dispositivo aparezca conectado.
    
- La sincronización finalice correctamente.
    
- Los colaboradores sean visibles en el dispositivo.
    
- Los registros comiencen a recibirse.
    

---

## Errores comunes

### El dispositivo no responde

Verifique:

- Dirección IP.
    
- Puerto.
    
- Firewall.
    
- Estado del dispositivo.
    

---

### Error de credenciales

Confirme que el usuario tenga permisos administrativos sobre el dispositivo.

---

### No se sincronizan colaboradores

Revise:

- Estado de la integración.
    
- Disponibilidad del dispositivo.
    
- Registros de errores del sistema.
    

---

## Buenas prácticas

- Utilizar usuarios exclusivos para la integración.
    
- Evitar modificar credenciales sin actualizar la configuración.
    
- Verificar diariamente la conectividad.
    

---

# 6.3 Integración con IP2Location

## Objetivo

Configurar el servicio IP2Location para identificar la ubicación aproximada desde la cual los usuarios realizan determinadas operaciones dentro de la plataforma.

---

## Descripción

IP2Location es un servicio de geolocalización basado en direcciones IP que permite determinar información como:

- País.
    
- Estado o provincia.
    
- Ciudad.
    
- Zona horaria.
    
- Proveedor de Internet.
    

Esta información puede utilizarse para reforzar políticas de seguridad, auditoría y generación de reportes.

---

## Casos de uso

Algunos escenarios donde esta integración resulta útil son:

- Validar accesos desde ubicaciones permitidas.
    
- Detectar conexiones desde países no autorizados.
    
- Registrar la ubicación aproximada de los usuarios.
    
- Generar reportes geográficos.
    
- Complementar procesos de auditoría.
    

---

## Requisitos

Antes de configurar la integración:

- Contar con una cuenta activa del servicio IP2Location.
    
- Disponer de la clave de API correspondiente.
    
- Tener acceso a Internet desde el servidor donde se ejecuta la plataforma.
    

---

## Acceso

Seleccione:

**Administradores → Integraciones → IP2Location**

> **Figura 6.3**
> ![[public/images/docs/portal-RH/Pasted image 20260710131644.png]]
> Configuración de IP2Location.

---

## Procedimiento

### Paso 1. Crear la integración

Seleccione **Nueva Integración**.

---

### Paso 2. Capturar la información

Complete los campos requeridos.

|Campo|Descripción|
|---|---|
|Nombre|Nombre de la integración.|
|API Key|Clave proporcionada por IP2Location.|
|Estatus|Activo o Inactivo.|

---

### Paso 3. Probar la conexión

Seleccione **Validar API**.

El sistema realizará una consulta de prueba para verificar que la clave sea válida.

---

### Paso 4. Guardar

Presione **Guardar**.
![[public/images/docs/portal-RH/Pasted image 20260710131713.png]]
La integración quedará disponible para ser utilizada por la plataforma.

---

## Validación

Después de guardar:

- Realice una consulta de prueba.
    
- Verifique que se muestre la información geográfica esperada.
    
- Confirme que los eventos del sistema registran correctamente la ubicación.
    

---

## Errores comunes

### API Key inválida

**Causa**

La clave configurada es incorrecta o ha expirado.

**Solución**

Genere una nueva clave desde el proveedor del servicio.

---

### Error de conexión

**Causa**

El servidor no tiene acceso a Internet.

**Solución**

Revise la configuración de red y firewall.

---

### No se obtiene información geográfica

**Causa**

La dirección IP consultada no puede resolverse o el servicio no responde.

**Solución**

Verifique la conectividad y el estado del servicio.

---

## Buenas prácticas

- Mantener protegida la API Key.
    
- Renovar las credenciales cuando sea necesario.
    
- Supervisar el consumo de consultas del servicio.
    
- Revisar periódicamente el estado de la integración.
