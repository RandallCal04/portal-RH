El módulo **Configuraciones** permite administrar los parámetros generales de la plataforma, estableciendo las reglas que gobiernan el funcionamiento de los distintos procesos del sistema. Desde este módulo es posible configurar flujos de aprobación, administrar oficinas y generar paquetes de documentación para los colaboradores.

Una configuración adecuada garantiza que los procesos se ejecuten de manera uniforme y conforme a las políticas de la organización.

---

# 5.1 Crear Reglas de Aprobación

## Objetivo

Configurar los flujos de aprobación que utilizará el sistema para gestionar las solicitudes realizadas por los colaboradores.

---

## Descripción

Las **Reglas de Aprobación** determinan quién debe revisar y autorizar cada tipo de solicitud.

Dependiendo de la configuración, una solicitud puede requerir:

- Un único aprobador.
    
- Varios niveles de aprobación.
    
- Aprobadores según el área.
    
- Aprobadores según el puesto.
    
- Aprobadores según la oficina.
    
- Aprobaciones condicionales.
    

Estas reglas automatizan el proceso y reducen la intervención manual.

---

## Requisitos

Antes de crear una regla:

- Tener permisos de Administrador.
    
- Contar con colaboradores registrados.
    
- Tener definidos los puestos y áreas.
    
- Contar con usuarios que actuarán como aprobadores.
    

---

## Acceso

Seleccione:

**Configuraciones → Reglas de Aprobación**

> **Figura 5.1**
> ![[public/images/docs/portal-RH/Pasted image 20260710130947.png]]
> Catálogo de Reglas de Aprobación.

---

## Procedimiento

### Paso 1. Crear una nueva regla

Seleccione el botón **Nuevo**.
![[public/images/docs/portal-RH/Pasted image 20260710131011.png]]
El sistema abrirá el formulario de configuración.

---

### Paso 2. Capturar la información general

Complete los datos principales.
![[public/images/docs/portal-RH/Pasted image 20260711134718.png]]


---

### Paso 3. Configurar el flujo de aprobación

Defina los niveles necesarios.

Ejemplo:
![[public/images/docs/portal-RH/Pasted image 20260711134819.png]]

El sistema ejecutará el flujo respetando el orden configurado.

---

### Paso 4. Configurar condiciones (si aplica)

Algunas reglas pueden ejecutarse únicamente bajo ciertas condiciones, por ejemplo:

- Área del colaborador.
    
- Oficina.
    
- Puesto.
    
- Tipo de solicitud.
    
- Monto.
    
- Centro de costos.
    

---

### Paso 5. Guardar

Seleccione **Guardar**.
![[public/images/docs/portal-RH/Pasted image 20260710131035.png]]
La regla quedará disponible para utilizarse en las solicitudes correspondientes.

---

## Prioridad de las reglas

Cuando existen varias reglas para un mismo proceso, el sistema evaluará la prioridad definida.

Se recomienda asignar prioridades de menor a mayor para evitar conflictos entre reglas.

---

## Resultado esperado

Las nuevas solicitudes utilizarán automáticamente la regla configurada para determinar el flujo de aprobación.

---

## Errores comunes

### La regla no se ejecuta

**Causa**

Se encuentra inactiva.

**Solución**

Cambiar el estatus a Activo.

---

### La solicitud llega al aprobador incorrecto

**Causa**

La condición configurada no corresponde con la información del colaborador.

**Solución**

Revisar las condiciones y prioridades de la regla.

---

## Buenas prácticas

- Documentar cada regla creada.
    
- Evitar reglas duplicadas.
    
- Revisar periódicamente los flujos de aprobación.
    
- Probar las reglas antes de utilizarlas en producción.
    

---

# 5.2 Agregar Oficinas

## Objetivo

Registrar las oficinas, sucursales o centros de trabajo de la organización para asociarlas con colaboradores, dispositivos y procesos administrativos.

---

## Descripción

Las oficinas representan las ubicaciones físicas donde laboran los colaboradores.

Su configuración permite organizar la información por sede y facilita la administración de procesos como:

- Control de acceso.
    
- Nómina.
    
- Directorio.
    
- Organigrama.
    
- Reportes.
    
- Dispositivos biométricos.
    

---

## Requisitos

Antes de registrar una oficina:

- Contar con permisos administrativos.
    
- Definir la estructura organizacional.
    

---

## Acceso

Seleccione:

**Configuraciones → Oficinas**

> **Figura 5.2**
> ![[public/images/docs/portal-RH/Pasted image 20260710131111.png]]
> Catálogo de Oficinas.

---

## Procedimiento

### Paso 1. Crear una oficina

Seleccione **Nuevo**.
![[public/images/docs/portal-RH/Pasted image 20260710131130.png]]

---

### Paso 2. Capturar la información

Complete los datos correspondientes.
![[public/images/docs/portal-RH/Pasted image 20260711134908.png]]


---

### Paso 3. Guardar

Seleccione **Guardar**.
![[public/images/docs/portal-RH/Pasted image 20260710131201.png]]
El sistema registrará la nueva oficina.

---

## Asociar colaboradores

Una vez creada la oficina:

1. Abra el expediente del colaborador.
    
2. Seleccione la oficina correspondiente.
    
3. Guarde los cambios.
    

---

## Resultado esperado

La oficina queda disponible para asignarse a colaboradores y demás procesos del sistema.

---

## Errores comunes

### La oficina no aparece

**Causa**

Se encuentra inactiva.

**Solución**

Cambiar el estatus a Activo.

---

### La clave ya existe

**Causa**

Existe otra oficina registrada con la misma clave.

**Solución**

Utilice un identificador diferente.

---

## Buenas prácticas

- Mantener una nomenclatura uniforme.
    
- Registrar la dirección completa.
    
- Configurar correctamente la zona horaria.
    
- Evitar eliminar oficinas utilizadas anteriormente.
    

---

# 5.3 Generar Paquetes de Documentación

## Objetivo

Crear paquetes de documentos que podrán asignarse automáticamente a los colaboradores durante distintos procesos administrativos, como el ingreso de personal, renovaciones o actualizaciones documentales.

---

## Descripción

Un **Paquete de Documentación** es un conjunto de documentos agrupados bajo una misma configuración.

Los paquetes permiten estandarizar la documentación requerida para diferentes tipos de colaboradores o procesos.

Ejemplos:

- Expediente de nuevo ingreso.
    
- Documentación de contratistas.
    
- Renovación de contratos.
    
- Documentación administrativa.
    

---

## Requisitos

Antes de crear un paquete:

- Tener permisos administrativos.
    
- Contar con los documentos o plantillas previamente registrados.
    

---

## Acceso

Seleccione:

**Configuraciones → Paquetes de Documentación**

> **Figura 5.3**
> ![[public/images/docs/portal-RH/Pasted image 20260710131230.png]]
> Catálogo de Paquetes.

---

## Procedimiento

### Paso 1. Crear un nuevo paquete

Seleccione **Nuevo**.
![[public/images/docs/portal-RH/Pasted image 20260710131245.png]]

---

### Paso 2. Capturar la información

Complete los datos generales.
![[public/images/docs/portal-RH/Pasted image 20260711135001.png]]

---

### Paso 3. Agregar documentos

Seleccione **Agregar Documento**.

Incorpore todos los documentos que formarán parte del paquete.

Dependiendo de la configuración del sistema podrá definir:

- Documento obligatorio.
    
- Documento opcional.
    
- Orden de presentación.
    
- Fecha de vigencia.
    
- Firma electrónica requerida.
    

---

### Paso 4. Configurar asignación

Indique a quién aplicará el paquete.

Ejemplos:

- Todos los colaboradores.
    
- Una oficina específica.
    
- Un área determinada.
    
- Un puesto.
    
- Nuevos ingresos.
    

---

### Paso 5. Guardar

Seleccione **Guardar**.
![[public/images/docs/portal-RH/Pasted image 20260710131304.png]]
El paquete quedará disponible para ser utilizado en la plataforma.

---

## Publicar un paquete

Una vez finalizada la configuración:

1. Abra el paquete.
    
2. Verifique la información.
    
3. Seleccione **Publicar** o **Activar**, según la configuración del sistema.
    

A partir de ese momento podrá asignarse automáticamente a los colaboradores.

---

## Validar la configuración

Se recomienda realizar una prueba creando un colaborador o asignando el paquete manualmente para verificar que:

- Todos los documentos aparecen correctamente.
    
- Se respetan los documentos obligatorios.
    
- Las fechas de vigencia son correctas.
    
- El paquete se asigna al perfil esperado.
    

---

## Resultado esperado

El paquete de documentación queda disponible para ser asignado automáticamente a los colaboradores conforme a las reglas establecidas.

---

## Errores comunes

### No es posible publicar el paquete

**Causa**

No contiene documentos asociados.

**Solución**

Agregue al menos un documento antes de publicarlo.

---

### Los colaboradores no reciben el paquete

**Causa**

Las reglas de asignación son incorrectas.

**Solución**

Revise los criterios de asignación y confirme que los colaboradores cumplen con las condiciones definidas.

---

### Faltan documentos

**Causa**

No fueron incluidos durante la configuración del paquete.

**Solución**

Edite el paquete, agregue los documentos faltantes y vuelva a publicarlo.

---

## Buenas prácticas

- Crear paquetes específicos para cada proceso.
    
- Mantener actualizadas las plantillas de documentos.
    
- Identificar claramente los documentos obligatorios.
    
- Revisar periódicamente la vigencia de los documentos.
    
- Realizar pruebas antes de utilizar un paquete en producción.
    
