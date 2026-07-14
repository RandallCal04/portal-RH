El módulo **Nómina** permite administrar la información necesaria para el cálculo y control de los pagos de los colaboradores. A través de este módulo es posible crear centros de costos, definir conceptos de pago y establecer la configuración que será utilizada durante el procesamiento de la nómina.

---

# 2.1 Crear Centros de Costos

## Objetivo

Registrar los centros de costos de la organización para clasificar a los colaboradores y distribuir los gastos de nómina de acuerdo con la estructura financiera de la empresa.

---

## Descripción

Un **Centro de Costos** es una unidad administrativa o financiera utilizada para identificar el origen de los gastos relacionados con uno o varios colaboradores.

Cada colaborador puede estar asociado a un centro de costos, lo que facilita la generación de reportes financieros, el análisis de presupuestos y la distribución de gastos entre departamentos, sucursales o proyectos.

### Ejemplo

|Centro de Costos|Descripción|
|---|---|
|RH001|Recursos Humanos|
|FIN001|Finanzas|
|VEN001|Ventas|
|SIS001|Sistemas|
|OPE001|Operaciones|

---

## Requisitos

Antes de registrar un centro de costos asegúrese de que:

- Cuenta con permisos de Administrador o Nómina.
    
- Ha iniciado sesión en la plataforma.
    
- La estructura organizacional de la empresa ya se encuentra definida.
    

---

## Acceso

Desde el menú principal seleccione:

**Nómina → Centros de Costos**

> **Figura 2.1**
> ![[public/images/docs/portal-RH/Pasted image 20260710124848.png]]
> Catálogo de Centros de Costos.

---

## Procedimiento

### Paso 1. Crear un nuevo registro

Seleccione el botón **Nuevo**.
![[public/images/docs/portal-RH/Pasted image 20260710124911.png]]
El sistema mostrará el formulario para registrar un nuevo centro de costos.

---

### Paso 2. Capturar la información

Complete los datos solicitados.
![[public/images/docs/portal-RH/Pasted image 20260711131721.png]]

---

### Paso 3. Guardar la información

Después de completar todos los campos, haga clic en **Guardar**.
![[public/images/docs/portal-RH/Pasted image 20260710124931.png]]
El sistema validará que no existan claves duplicadas y registrará la información.

---

### Paso 4. Verificar el registro

Confirme que el nuevo centro de costos aparece en el listado y se encuentra disponible para ser asignado a colaboradores.

---

## Editar un Centro de Costos

Para modificar un registro existente:

1. Localice el centro de costos en el listado.
    
2. Seleccione la opción **Editar**.
     ![[public/images/docs/portal-RH/Pasted image 20260710125004.png]]
3. Realice los cambios necesarios.
    
4. Presione **Guardar**.
     ![[public/images/docs/portal-RH/Pasted image 20260710125024.png]]

---

## Desactivar un Centro de Costos

Cuando un centro de costos deje de utilizarse:

1. Abra el registro correspondiente.
    
2. Cambie el **Estatus** a **Inactivo**.
     ![[public/images/docs/portal-RH/Pasted image 20260711131825.png]]
3. Guarde los cambios.
    

> **Importante:** Se recomienda desactivar los centros de costos en lugar de eliminarlos para conservar la información histórica asociada a los colaboradores y reportes financieros.

---

## Asignar un Centro de Costos a un Colaborador

Una vez creado el centro de costos:

1. Acceda al módulo **Organización → Colaboradores**.
     ![[public/images/docs/portal-RH/Pasted image 20260710125108.png]]
2. Abra el expediente del colaborador.
     ![[public/images/docs/portal-RH/Pasted image 20260711132113.png]]
3. Ubique el campo **Centro de Costos**.
     
4. Seleccione el registro correspondiente.
    
5. Guarde los cambios.
    

A partir de ese momento, los movimientos de nómina del colaborador quedarán asociados al centro de costos seleccionado.

---

## Resultado esperado

El centro de costos queda registrado y disponible para su asignación dentro de los expedientes de los colaboradores y para la generación de reportes financieros.

---

## Errores comunes

### La clave ya existe

**Causa**

Ya existe un centro de costos registrado con la misma clave.

**Solución**

Capture una clave diferente o modifique el registro existente.

---

### No es posible guardar

**Causa**

Existen campos obligatorios sin completar.

**Solución**

Complete toda la información requerida antes de guardar.

---

### El centro de costos no aparece al registrar un colaborador

**Causa**

El registro se encuentra en estado Inactivo.

**Solución**

Cambie el estatus a Activo desde el catálogo de Centros de Costos.

---

## Buenas prácticas

- Utilizar claves estandarizadas.
    
- Mantener una nomenclatura consistente.
    
- Evitar registros duplicados.
    
- No eliminar centros de costos utilizados en procesos anteriores.
    

---

# 2.2 Generar Conceptos de Pago

## Objetivo

Registrar los conceptos de pago que serán utilizados durante el cálculo de la nómina, permitiendo clasificar correctamente las percepciones, deducciones e incidencias aplicadas a los colaboradores.

---

## Descripción

Los **Conceptos de Pago** representan cada uno de los movimientos económicos que pueden afectar el salario de un colaborador.

Estos conceptos permiten automatizar el cálculo de la nómina y mantener un control adecuado sobre los ingresos y descuentos aplicados.

---

## Tipos de Conceptos

Los conceptos pueden clasificarse en:
![[public/images/docs/portal-RH/Pasted image 20260711132415.png]]

---

## Acceso

Seleccione:

**Nómina → Conceptos de Pago**

> **Figura 2.2**
> ![[public/images/docs/portal-RH/Pasted image 20260710125545.png]]
> Catálogo de Conceptos de Pago.

---

## Procedimiento

### Paso 1. Crear un nuevo concepto

Seleccione **Nuevo**.
![[public/images/docs/portal-RH/Pasted image 20260710125615.png]]
El sistema abrirá el formulario de captura.

---

### Paso 2. Capturar la información

Complete los campos solicitados.
![[public/images/docs/portal-RH/Pasted image 20260711132607.png]]

Dependiendo de la configuración del sistema, podrán mostrarse campos adicionales como:

- Fórmula de cálculo.
    
- Monto fijo.
    
- Porcentaje.
    
- Base gravable.
    
- Exento.
    
- Prioridad.
    
- Aplicación automática.
    


---

### Paso 3. Guardar

Seleccione **Guardar**.
![[public/images/docs/portal-RH/Pasted image 20260710125639.png]]
El sistema validará la configuración antes de registrar el concepto.

---

### Paso 4. Validar

Compruebe que el nuevo concepto aparece en el catálogo y puede seleccionarse durante los procesos de nómina.

---

## Modificar un Concepto

Para actualizar un concepto:

1. Localice el registro.
    
2. Seleccione **Editar**.
    
3. Realice las modificaciones.
    
4. Guarde los cambios.
    

---

## Desactivar un Concepto

Cuando un concepto deje de utilizarse:

1. Abra el registro.
    
2. Cambie el estatus a **Inactivo**.
    
3. Guarde la información.
    

> **Importante:** Los conceptos utilizados en procesos de nómina anteriores no deben eliminarse, ya que forman parte del historial de pagos.

---

## Uso durante la Nómina

Una vez registrado, el concepto podrá utilizarse para:

- Calcular percepciones.
    
- Aplicar deducciones.
    
- Registrar incidencias.
    
- Generar recibos de nómina.
    
- Elaborar reportes.
    
- Integrarse con sistemas contables, según la configuración de la plataforma.
    

---

## Resultado esperado

El concepto queda disponible para ser utilizado durante el procesamiento de la nómina y demás procesos relacionados.

---

## Errores comunes

### La clave ya existe

**Causa**

Ya existe un concepto registrado con la misma clave.

**Solución**

Capture una clave diferente o edite el registro existente.

---

### El concepto no aparece durante la nómina

**Causa**

El concepto se encuentra en estado Inactivo.

**Solución**

Cambie el estatus a Activo.

---

### El cálculo no es correcto

**Causa**

La configuración del concepto o su fórmula de cálculo es incorrecta.

**Solución**

Revise los parámetros configurados y valide las reglas de cálculo antes de procesar la nómina.

---

## Buenas prácticas

- Definir una nomenclatura uniforme para todos los conceptos.
    
- Evitar duplicar conceptos con la misma finalidad.
    
- Documentar la finalidad de cada concepto.
    
- Revisar periódicamente las configuraciones fiscales y laborales.
    
- Probar los conceptos en un ambiente de pruebas antes de utilizarlos en producción.
    
