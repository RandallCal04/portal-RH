El módulo **Aprobadores** permite administrar el flujo de autorización de las solicitudes generadas por los colaboradores dentro de la plataforma. Mediante este módulo, los usuarios con permisos de aprobación pueden consultar, revisar, aprobar o rechazar solicitudes, garantizando un proceso controlado, transparente y con trazabilidad.

Las solicitudes disponibles dependerán de la configuración realizada por el administrador y pueden incluir permisos, vacaciones, incidencias, documentos, entre otros procesos definidos por la organización.

---

# 4.1 Consultar Solicitudes de Aprobación

## Objetivo

Permitir a los usuarios autorizados visualizar y administrar las solicitudes que requieren su aprobación.

---

## Descripción

Cada vez que un colaborador genera una solicitud, el sistema la envía automáticamente al aprobador correspondiente de acuerdo con las reglas configuradas.

Desde este módulo es posible consultar:

- Solicitudes pendientes.
    
- Solicitudes aprobadas.
    
- Solicitudes rechazadas.
    
- Solicitudes canceladas.
    
- Historial de aprobaciones.
    

Dependiendo de los permisos asignados, un usuario podrá visualizar únicamente las solicitudes que le correspondan o todas las solicitudes de la organización.

---

## Requisitos

Antes de consultar las solicitudes:

- Contar con un usuario activo.
    
- Tener permisos como aprobador.
    
- Haber iniciado sesión en la plataforma.
    

---

## Acceso

Desde el menú principal seleccione:

**Aprobadores → Solicitudes**

> **Figura 4.1**
> ![[public/images/docs/protal-RH/Pasted image 20260710130540.png]]
> Bandeja de Solicitudes.

---

## Procedimiento

### Paso 1. Acceder al módulo

Seleccione **Aprobadores** en el menú principal.
![[public/images/docs/protal-RH/Pasted image 20260711134114.png]]
Posteriormente haga clic en **Solicitudes**.

El sistema mostrará la bandeja de solicitudes.

---

### Paso 2. Consultar las solicitudes

En la pantalla principal podrá visualizar información como:
![[public/images/docs/protal-RH/Pasted image 20260711134201.png]]


---

### Paso 3. Aplicar filtros

Para localizar una solicitud específica utilice los filtros disponibles.
![[public/images/docs/protal-RH/Pasted image 20260710130656.png]]
Generalmente podrá filtrar por:

- Fecha inicial
    
- Fecha final
    
- Estado
    
- Tipo de solicitud
    
- Colaborador
    
- Oficina
    
- Área
    
- Aprobador
    
Después de configurar los filtros, seleccione **Buscar**.

---

### Paso 4. Consultar el detalle

Seleccione una solicitud para visualizar toda la información relacionada.

Dependiendo del tipo de solicitud podrá consultar:

- Información general.
    
- Justificación.
    
- Fechas involucradas.
    
- Documentos adjuntos.
    
- Comentarios.
    
- Historial de aprobaciones.
    

---

## Estados de una Solicitud

Durante su ciclo de vida una solicitud puede encontrarse en alguno de los siguientes estados:

|Estado|Descripción|
|---|---|
|Pendiente|Esperando revisión del aprobador.|
|En Proceso|Se encuentra dentro del flujo de aprobación.|
|Aprobada|Fue autorizada exitosamente.|
|Rechazada|Fue rechazada por un aprobador.|
|Cancelada|El solicitante canceló la solicitud antes de finalizar el proceso.|

---

## Buenas prácticas

- Revisar diariamente las solicitudes pendientes.
    
- Utilizar filtros para localizar solicitudes específicas.
    
- Verificar la información antes de emitir una respuesta.
    
- Consultar los documentos adjuntos cuando existan.
    

---

# 4.2 Autorizar una Solicitud

## Objetivo

Revisar y emitir una respuesta sobre una solicitud pendiente de aprobación, garantizando el cumplimiento de las políticas establecidas por la organización.

---

## Descripción

Cuando una solicitud llega al aprobador correspondiente, éste deberá analizar la información y decidir si la solicitud será aprobada o rechazada.

Cada decisión queda registrada dentro del historial del sistema para mantener la trazabilidad del proceso.

---

## Requisitos

Antes de autorizar una solicitud:

- Ser el aprobador asignado.
    
- Tener permisos para aprobar el tipo de solicitud.
    
- Verificar que la solicitud se encuentre en estado **Pendiente**.
    

---

## Procedimiento

### Paso 1. Abrir la solicitud

Desde la bandeja de solicitudes seleccione el registro que desea revisar.
![[public/images/docs/protal-RH/Pasted image 20260711134336.png]]
El sistema mostrará el detalle completo.

---

### Paso 2. Revisar la información

Antes de emitir una respuesta valide cuidadosamente:
![[public/images/docs/protal-RH/Pasted image 20260711134424.png]]
- Información del colaborador.
    
- Tipo de solicitud.
    
- Fechas involucradas.
    
- Motivo o justificación.
    
- Documentación adjunta.
    
- Historial de aprobaciones anteriores.
    

En caso de detectar inconsistencias, puede solicitar información adicional al colaborador antes de emitir una resolución.

---

### Paso 3. Seleccionar una acción

Dependiendo del análisis realizado podrá elegir alguna de las siguientes opciones:

- Aprobar
    
- Rechazar
    

Seleccione la acción correspondiente.

---

### Paso 4. Agregar comentarios

Se recomienda registrar un comentario indicando el motivo de la decisión.

Ejemplos:

**Aprobación**

> Solicitud autorizada conforme a las políticas de la empresa.

**Rechazo**

> La documentación adjunta es incompleta. Favor de actualizar la información y generar nuevamente la solicitud.

Los comentarios quedan almacenados en el historial.

---

### Paso 5. Confirmar la operación

Seleccione **Confirmar** o **Guardar**, según la configuración del sistema.

El sistema actualizará automáticamente el estado de la solicitud.

---

### Paso 6. Notificación al solicitante

Una vez procesada la solicitud, el sistema podrá enviar una notificación automática al colaborador indicando el resultado de la autorización.

Dependiendo de la configuración, las notificaciones podrán enviarse mediante:

- Correo electrónico.
    
- Notificación interna.
    
- Aplicación móvil.
    

---

## Resultado esperado

La solicitud cambia de estado y continúa el flujo correspondiente.

- Si fue aprobada, podrá avanzar al siguiente aprobador o finalizar el proceso.
    
- Si fue rechazada, el solicitante será informado de la resolución.
    

---

## Historial de Aprobaciones

Cada solicitud conserva un historial con información como:

- Fecha de creación.
    
- Usuario solicitante.
    
- Fecha de revisión.
    
- Usuario aprobador.
    
- Comentarios.
    
- Estado anterior.
    
- Estado actual.
    

Este historial permite mantener la trazabilidad completa del proceso.

---

## Errores comunes

### No aparece el botón Aprobar

**Posible causa**

El usuario no cuenta con permisos suficientes o no es el aprobador asignado.

**Solución**

Verifique la configuración de permisos y el flujo de aprobación.

---

### La solicitud ya fue atendida

**Posible causa**

Otro aprobador procesó previamente la solicitud.

**Solución**

Consulte el historial para verificar quién realizó la acción.

---

### No es posible rechazar la solicitud

**Posible causa**

El flujo exige comentarios obligatorios.

**Solución**

Capture el motivo del rechazo antes de confirmar.

---

### La solicitud permanece pendiente

**Posible causa**

Existen niveles adicionales de aprobación configurados.

**Solución**

Revise el flujo de aprobación para confirmar los niveles pendientes.

---

## Buenas prácticas

- Revisar cuidadosamente la información antes de aprobar.
    
- Documentar todas las decisiones mediante comentarios.
    
- Atender las solicitudes en el menor tiempo posible.
    
- Evitar aprobar solicitudes incompletas.
    
- Verificar los documentos adjuntos cuando sean obligatorios.
    
- Consultar el historial antes de tomar una decisión.
    
