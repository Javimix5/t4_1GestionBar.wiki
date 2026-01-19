# Manual de Usuario

---

## **Portada**

# 🍹 GestionBar - Sistema de Gestión de Pedidos

<p align="center">
  <img width="399" height="549" alt="Captura de pantalla de GestionBar" src="https://github.com/user-attachments/assets/cea860ec-3d8e-4b8e-8c53-22859110eb50" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white" alt="Flutter">
  <img src="https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white" alt="Dart">
  <img src="https://img.shields.io/badge/Version-1.0.0-green?style=for-the-badge" alt="Version">
</p>

<p align="center">Desarrollado por Javier González Prados</p>
<p align="center">:email: javinano@gmail.com</p>
<p align="center">Fecha de desarrollo 19 de Enero de 2026
</p>


---

<div style="page-break-after:  always;"></div>

## **Índice**

1. [Portada](#portada) .....................................................  1
2. [Índice](#índice) ........................................................ 2
3. [Explicación de la aplicación](#explicación-de-la-aplicación) .............  3
   - 3.1. [Descripción general](#descripción-general)
   - 3.2. [Pantalla principal:  Lista de pedidos](#pantalla-principal-lista-de-pedidos)
   - 3.3. [Crear un nuevo pedido](#crear-un-nuevo-pedido)
   - 3.4. [Seleccionar y añadir productos](#seleccionar-y-añadir-productos)
   - 3.5. [Ajustar cantidades de productos](#ajustar-cantidades-de-productos)
   - 3.6. [Ver resumen del pedido](#ver-resumen-del-pedido)
   - 3.7. [Guardar pedido y validaciones](#guardar-pedido-y-validaciones)
   - 3.8. [Editar un pedido existente](#editar-un-pedido-existente)
   - 3.9. [Cerrar mesa](#cerrar-mesa)
4. [Preguntas frecuentes (FAQ)](#preguntas-frecuentes-faq) .................. 5
5. [Contacto y soporte](#contacto-y-soporte) ................................  6

---

<div style="page-break-after: always;"></div>

## **Explicación de la aplicación**

### **Descripción general**

**Bar Vader** es una aplicación móvil desarrollada en Flutter para gestionar pedidos en un bar o restaurante desde dispositivos móviles o tabletas. La aplicación permite: 

✅ Gestionar múltiples mesas simultáneamente  
✅ Seleccionar productos de un catálogo predefinido  
✅ Ajustar cantidades de productos en tiempo real  
✅ Calcular el total provisional automáticamente  
✅ Ver un resumen detallado antes de guardar  
✅ Editar pedidos existentes  
✅ Cerrar mesas al finalizar el servicio  

La aplicación sigue una arquitectura MVVM (Model-View-ViewModel) que separa la lógica de negocio de la interfaz de usuario, garantizando un código limpio y mantenible. 

---

### **Pantalla principal: Lista de pedidos**

Al abrir la aplicación, se muestra la **pantalla principal** con:

- **Lista de pedidos activos**: Cada pedido muestra: 
  - El identificador de la mesa
  - Número de productos en el pedido
  - Total acumulado en euros
  - Botón "Cerrar" para finalizar la mesa
  
- **Botón flotante "Nuevo Pedido"**: En la esquina inferior derecha, permite crear un nuevo pedido. 

Si no hay pedidos activos, aparece el mensaje: _"No hay pedidos activos"_. 

**Acciones disponibles:**
- **Pulsar sobre un pedido**: Abre la pantalla de edición del pedido. 
- **Botón "Cerrar"**:  Solicita confirmación y cierra la mesa eliminando el pedido. 
- **Botón "Nuevo Pedido"**: Crea un nuevo pedido vacío. 

---

### **Crear un nuevo pedido**

Para crear un nuevo pedido: 

1. Pulsa el botón **"Nuevo Pedido"** en la pantalla principal. 
2. Se abre la pantalla de creación con:
   - Campo de texto **"Mesa / Identificador"** (obligatorio)
   - Lista vacía de productos
   - Total provisional:  **0.00 €**
3. Introduce el identificador de la mesa (ej: "MESA12", "Terraza 3").
4. Pulsa **"Añadir Productos"** para seleccionar artículos del catálogo. 

---

### **Seleccionar y añadir productos**

Para añadir productos a un pedido: 

1. Pulsa en **"Añadir Productos"** desde la pantalla de creación/edición.
2. Se abre la pantalla de selección mostrando el catálogo completo.
3. Marca los productos que deseas incluir usando los checkboxes.
4. Pulsa el botón de confirmación para regresar. 
5. Los productos seleccionados aparecen en la lista del pedido. 
6. Un **SnackBar** confirma:  _"Productos actualizados"_.

**Nota**: Si regresas sin seleccionar productos, la lista no se modifica.

---

### **Ajustar cantidades de productos**

Cada producto en la lista del pedido incluye controles para ajustar su cantidad:

- **Botón "+"**: Incrementa la cantidad en 1 unidad.
- **Botón "-"**: Disminuye la cantidad en 1 unidad.
- **Botón de papelera (🗑️)**: Elimina el producto directamente.

**Comportamiento importante:**
- Si reduces la cantidad a **0** usando el botón "-", el producto se elimina automáticamente.
- Al eliminar un producto aparece un SnackBar: _"Producto [nombre] eliminado"_.
- El **total provisional** se actualiza automáticamente tras cada cambio.

---

### **Ver resumen del pedido**

Antes de guardar, puedes revisar el pedido completo:

1. Pulsa **"Ver Resumen"** en la parte inferior de la pantalla.
2. Se abre una nueva pantalla mostrando:
   - Identificador de la mesa
   - Nombre del bar:  **"Bar Vader"**
   - Eslogan: _"Únete al Lado Oscuro.....tenemos Happy Hour"_
   - Lista detallada de productos con cantidades y subtotales
   - **TOTAL A PAGAR** en euros
3. Pulsa **"Volver a edición"** para regresar y hacer cambios.

**Nota**: El botón "Ver Resumen" solo está habilitado si hay al menos un producto en el pedido.

---

### **Guardar pedido y validaciones**

Para guardar un pedido, debes cumplir estos requisitos: 

✔️ **Identificador de mesa**: No puede estar vacío y debe tener al menos **2 caracteres**.  
✔️ **Al menos un producto**: Debe haber productos en la lista. 

**Proceso de guardado:**

1. Completa el campo **"Mesa / Identificador"**. 
2. Añade al menos un producto. 
3. Pulsa **"Guardar Pedido"**. 
4. Si hay errores de validación: 
   - Aparece un mensaje debajo del campo (ej: _"Introduce la mesa"_)
   - Un SnackBar explica el error:  _"Corrige los errores antes de guardar"_
5. Si todo es correcto: 
   - Aparece un SnackBar: _"Pedido guardado"_
   - Tras 0.7 segundos, regresas a la pantalla principal
   - El pedido aparece en la lista de pedidos activos

**Validaciones específicas:**
- Mesa vacía → _"Introduce la mesa"_
- Mesa con menos de 2 caracteres → _"Identificador demasiado corto"_
- Sin productos → _"Rellena la mesa y añade productos antes de guardar"_
- Mesa duplicada → _"Ya existe una mesa con ese nombre o número"_

---

<div style="page-break-after: always;"></div>

### **Editar un pedido existente**

Para modificar un pedido ya creado:

1. En la pantalla principal, pulsa sobre el pedido que deseas editar.
2. Se abre la pantalla de edición con:
   - Título: **"Editar Pedido"**
   - Campo de mesa prellenado
   - Lista de productos actual
   - Botón adicional: **"Cerrar mesa"** (color rojo)
3. Modifica el identificador de la mesa si es necesario.
4. Añade, elimina o ajusta cantidades de productos. 
5. Pulsa **"Guardar Pedido"** para confirmar los cambios.

**Diferencia con crear pedido:**
- Al editar aparece el botón "Cerrar mesa" en la barra inferior.
- Los datos se precargan con la información del pedido existente.

---

### **Cerrar mesa**

Existen **dos formas** de cerrar una mesa:

#### **Opción 1: Desde la pantalla principal**
1. Pulsa el botón **"Cerrar"** junto al pedido.
2. Aparece un diálogo de confirmación:  _"¿Confirmar cierre de la mesa [nombre]?"_
3. Pulsa **"Cerrar"** para confirmar o **"Cancelar"** para abortar. 
4. Si confirmas, el pedido se elimina y aparece un SnackBar:  _"Mesa [nombre] cerrada"_. 

#### **Opción 2: Desde la pantalla de edición**
1. Abre el pedido y pulsa **"Cerrar mesa"** en la barra inferior. 
2. Aparece un diálogo:  _"¿Cerrar la mesa y eliminar el pedido?"_
3. Pulsa **"Cerrar"** para confirmar. 
4. Regresas a la pantalla principal y el pedido desaparece de la lista. 
5. Aparece un SnackBar: _"Mesa [nombre] cerrada"_.

**⚠️ Importante**:  Cerrar una mesa elimina el pedido permanentemente y no se puede deshacer.

---

<div style="page-break-after:  always;"></div>

## **Preguntas frecuentes (FAQ)**

### **P:  ¿Qué hago si quiero cambiar la mesa de un pedido ya creado?**
**R:** Abre el pedido en la pantalla de edición, modifica el campo "Mesa / Identificador" y guarda.  El identificador se actualiza en el pedido.  Asegúrate de que el nuevo nombre no esté ya asignado a otra mesa.

---

### **P: ¿Puedo deshacer una eliminación de producto?**
**R:** No, esta versión no incluye la opción "Deshacer" en los SnackBars. Si borraste un producto por error, vuelve a añadirlo desde "Añadir Productos". 

---

### **P: ¿Qué pasa si cierro la app sin guardar? **
**R:** Los cambios no guardados en el pedido se pierden. Guarda siempre antes de salir si quieres conservar el pedido.  La aplicación no guarda datos automáticamente en segundo plano.

---

### **P: ¿Se comprueba el stock de productos?**
**R:** Esta versión no valida stock automáticamente; recuerda ajustar cantidades manualmente según disponibilidad real. Es responsabilidad del usuario verificar la existencia de productos. 

---

### **P: ¿Puedo tener dos mesas con el mismo nombre?**
**R:** No, el sistema valida que no existan identificadores de mesa duplicados. Si intentas guardar un pedido con un nombre de mesa ya en uso, aparecerá un SnackBar de error.

---

### **P: ¿Cómo puedo ver el total antes de guardar?**
**R:** El total provisional se muestra siempre en la parte inferior de la pantalla de edición con formato numérico (ej: "25.50 €"). También puedes pulsar "Ver Resumen" para ver un detalle completo.

---

### **P: ¿Qué significa el icono del Imperio junto a cada mesa?**
**R:** Es el logo temático de "Bar Vader" (referencia a Star Wars). Si la imagen no carga, se muestra el número de productos como alternativa.

---

### **P: ¿Puedo cancelar un pedido mientras lo estoy creando?**
**R:** Sí, pulsa el botón **"Cancelar"** en la barra inferior.  Regresas a la pantalla principal sin guardar cambios.

---

### **P: ¿Los pedidos se guardan en una base de datos?**
**R:** En la versión actual, los pedidos se almacenan localmente en la memoria de la aplicación. Al cerrar completamente la app, los datos se pierden.  Para persistencia, se requiere integración con una base de datos (próxima versión).

---

<div style="page-break-after: always;"></div>

## **Contacto y soporte**

### **📧 Soporte técnico**

Para soporte técnico, reportar errores o sugerir mejoras:

- **Email**: javinano@gmail.com
- **Repositorio GitHub**: [Javimix5/t4_1GestionBar](https://github.com/Javimix5/t4_1GestionBar)

### **🐛 Reportar errores**

Al reportar un problema, incluye la siguiente información:

1. **Descripción del problema**: Explica qué ocurrió y qué esperabas que ocurriera.
2. **Pasos para reproducir**: Lista los pasos exactos para replicar el error.
3. **Capturas de pantalla**: Si es posible, adjunta imágenes que muestren el problema.
4. **Dispositivo y versión**: Especifica el modelo de dispositivo y versión de Android/iOS.

**Ejemplo de reporte:**
```
Asunto: Error al guardar pedido con caracteres especiales

Descripción: Al intentar guardar un pedido con el nombre de mesa "MESA#1", 
la aplicación muestra un mensaje de error. 

Pasos: 
1. Crear nuevo pedido
2. Introducir "MESA#1" en el campo de identificador
3. Añadir productos
4. Pulsar "Guardar Pedido"
5. Aparece error de validación

Dispositivo: Samsung Galaxy S21, Android 13
```

### **💡 Sugerencias de mejora**

Si tienes ideas para mejorar la aplicación, envíalas a: 
- **Email**: javinano@gmail.com
- **GitHub Issues**:  Abre un "issue" en el repositorio con la etiqueta "enhancement"

### **📚 Documentación adicional**

- **Guía de despliegue**: Consulta `guia_de_despliegue.md` en el repositorio
- **Documentación API**: Disponible en `doc/api/index.html`
- **Código fuente**: [github.com/Javimix5/t4_1GestionBar](https://github.com/Javimix5/t4_1GestionBar)

---

### **Horario de atención**

El soporte se proporciona de forma no comercial con los siguientes tiempos estimados de respuesta:

- **Errores críticos**: 24-48 horas
- **Consultas generales**: 3-5 días laborables
- **Mejoras y sugerencias**: Se evalúan mensualmente

---

**¡Gracias por usar Bar Vader!**

_"Únete al Lado Oscuro.....tenemos Happy Hour"_ 🍺

---