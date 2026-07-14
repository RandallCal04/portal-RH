# 1.1 Registrar un Nivel de Puesto

## Objetivo

Registrar los diferentes niveles jerárquicos que conforman la estructura organizacional de la empresa, permitiendo clasificar los puestos según su responsabilidad y facilitar la generación del organigrama, asignación de permisos y administración del personal.

---

## Descripción

Un **Nivel de Puesto** representa la jerarquía que ocupa un puesto dentro de la organización.

Este catálogo funciona como la base sobre la cual posteriormente se crean los puestos de trabajo.

Por ejemplo:

|Nivel|Ejemplo|
|---|---|
|Dirección|Director General|
|Gerencia|Gerente Administrativo|
|Jefatura|Jefe de Recursos Humanos|
|Coordinación|Coordinador de Sistemas|
|Operativo|Auxiliar Administrativo|

Cada puesto pertenece únicamente a un nivel.

---

## Requisitos

Antes de registrar un nivel de puesto es necesario:

- Contar con permisos de Administrador o Recursos Humanos.
- Haber iniciado sesión.
- Tener acceso al módulo Organización.

---

## Procedimiento

### Paso 1. Acceder al módulo

Desde el menú principal seleccione:

**Organización → Niveles de Puesto**

> **Figura 1.1**
> ![[images_RH/Pasted image 20260710122638.png]]
> Menú Organización.

---

### Paso 2. Crear un nuevo nivel

Seleccione el botón:

**Nuevo**
![[images_RH/Pasted image 20260710122731.png]]
El sistema abrirá el formulario de captura.

---

### Paso 3. Capturar la información

Complete todos los campos obligatorios.
![[images_RH/Pasted image 20260710122755.png]]

---

### Paso 4. Guardar

Seleccione **Guardar**.
![[images_RH/Pasted image 20260711131319.png]]
El sistema validará la información.

Si no existen errores aparecerá un mensaje indicando que el registro fue creado correctamente.

---

### Paso 5. Validar

Compruebe que:

- El nuevo nivel aparece en el listado.
- Puede editarse.
- Puede utilizarse al crear nuevos puestos.

---

### Descripción

Permite agregar información adicional sobre el nivel.

Su uso es opcional, pero recomendable para facilitar la administración.

---

### Estatus

Define si el nivel estará disponible para utilizarse.

Valores posibles:

- Activo
- Inactivo

Los niveles inactivos no podrán asignarse a nuevos puestos.

---

## Resultado esperado

Una vez guardado correctamente:

- El nivel aparecerá en el catálogo.
- Podrá asignarse a nuevos puestos.
- Estará disponible para la generación del organigrama.

---

## Errores frecuentes

### El nombre ya existe

**Causa**

Ya existe un registro con el mismo nombre.

**Solución**

Utilizar un nombre diferente o editar el existente.

---

### No es posible guardar

**Causa**

Existen campos obligatorios vacíos.

**Solución**

Complete toda la información requerida.

---

### El nivel no aparece al crear un puesto

**Causa**

El nivel se encuentra inactivo.

**Solución**

Cambiar el estatus a Activo.

---

## Buenas prácticas

- Mantener una jerarquía clara.
- Evitar niveles duplicados.
- Utilizar nombres estándar.
- No eliminar niveles utilizados por colaboradores.

---

# 1.2 Registrar un Área

## Objetivo

Registrar las áreas organizacionales de la empresa para agrupar colaboradores, puestos y procesos administrativos.

---

## Descripción

Un **Área** representa una unidad organizacional dentro de la empresa, como Recursos Humanos, Sistemas, Finanzas o Ventas.

Cada colaborador pertenece a un área y cada puesto se encuentra asociado a una de ellas.

Las áreas permiten organizar la estructura interna de la empresa, facilitar la búsqueda de colaboradores y generar reportes segmentados.

---

## Requisitos

Antes de registrar un área asegúrese de:

- Contar con permisos de administrador.
- Tener acceso al módulo **Organización**.
- Definir previamente la estructura organizacional de la empresa.

---

## Procedimiento

### Paso 1. Acceder al catálogo de áreas

En el menú principal seleccione:

**Organización → Áreas**

> **Figura 1.2**
> ![[images_RH/Pasted image 20260710123153.png]]
> Catálogo de Áreas.

---

### Paso 2. Crear un nuevo registro

Haga clic en el botón **Nuevo**.
![[images_RH/Pasted image 20260710123213.png]]
El sistema mostrará el formulario para registrar una nueva área.

---

### Paso 3. Capturar la información

Complete los datos solicitados.
![[images_RH/Pasted image 20260711131434.png]]

---

### Paso 4. Guardar la información

Seleccione **Guardar**.
![[images_RH/Pasted image 20260710123238.png]]
El sistema validará los datos y registrará el área.

---

### Paso 5. Verificar el registro

Compruebe que:

- El área aparece en el listado.
- Puede editarse.
- Está disponible para asignar puestos y colaboradores.

---

## Editar un área

1. Localice el área en el listado.
2. Seleccione **Editar**.
![[images_RH/Pasted image 20260710123345.png]]
3. Modifique la información requerida.
4. Presione **Guardar** para aplicar los cambios.
![[images_RH/Pasted image 20260710123359.png]]

---

## Desactivar un área

Cuando un área ya no se utilice:

1. Abra el registro correspondiente.
2. Cambie el **Estatus** a **Inactivo**.
3. Guarde los cambios.

> **Nota:** Se recomienda desactivar las áreas en lugar de eliminarlas para conservar el historial de los colaboradores y procesos asociados.

---

## Ejemplo práctico

Supongamos que la empresa crea un nuevo departamento de **Innovación**.

El administrador deberá:

1. Ingresar al catálogo de Áreas.
2. Crear el área con el nombre **Innovación**.
3. Asignar un responsable.
4. Guardar el registro.
5. Posteriormente podrá crear puestos y asignar colaboradores a esta nueva área.