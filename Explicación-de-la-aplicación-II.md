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

📄 [Página anterior](https://github.com/Javimix5/t4_1GestionBar/wiki/Explicaci%C3%B3n-de-la-aplicaci%C3%B3n-I)

🗂️ [Volver al Índice](https://github.com/Javimix5/t4_1GestionBar/wiki/Indice)