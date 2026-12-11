# Mis gastos

App web de una sola página para controlar gastos y ahorros del mes en soles (S/).

## Funciones
- Registrar **gastos** por categoría y **ahorros** con teclado numérico.
- "Te quedan este mes" = sueldo + retiros de ahorro − gastos − ahorro.
- **Mis ahorros (total)**: editable; permite **retirar** dinero que se suma al saldo del mes.
- Aviso cuando un gasto supera el saldo, con atajo para retirar la diferencia de los ahorros.
- **Deshacer** tras cada movimiento y **revertir** desde el historial.
- Resumen con la regla 50/30/20 y gastos por categoría.
- **Préstamos**: registra a quién prestaste; lo que te devuelven suma al saldo.
- **Respaldo de datos** (en Resumen): copia o descarga tus datos e impórtalos en otro dispositivo.
- Datos guardados en el dispositivo (localStorage) y sincronizados con la cuenta cuando se usa como artifact de Claude.

## Uso
Abre `index.html` en el navegador. No necesita instalación ni dependencias.

## Usarla en el teléfono (sin Claude)
La app se publica con GitHub Pages. Abre la dirección en Safari (iPhone) o Chrome (Android)
y usa **Compartir → Agregar a pantalla de inicio** para instalarla como app.

Fuera de Claude los datos se guardan solo en el navegador de ese teléfono (no se sincronizan).

## Versiones
Cada cambio sube `VER` en `index.html` y el mismo valor en `version.json`.
La app compara ambos al abrirse y, si hay una versión nueva, ofrece **Actualizar**.
