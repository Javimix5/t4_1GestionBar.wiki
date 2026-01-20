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
🗂️ [Volver al Índice](https://github.com/Javimix5/t4_1GestionBar/wiki/Indice)

📄 [Siguiente página](https://github.com/Javimix5/t4_1GestionBar/wiki/Explicaci%C3%B3n-de-la-aplicaci%C3%B3n-II)