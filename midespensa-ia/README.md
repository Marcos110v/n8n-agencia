# 🛒 MiDespensa IA

Asistente inteligente para las compras del hogar. MVP funcional en **un solo archivo**
(`index.html`) — HTML + CSS + JavaScript, **sin librerías externas**.

> "Sé qué tengo, qué necesito comprar y cuánto estoy gastando."

## Funciones del MVP

**Pantalla 1 — Mi Cocina**
- Gasto de la semana y del mes
- Nº de productos comprados y compras registradas
- Productos posiblemente por acabarse (predicción por frecuencia)
- Próxima compra y accesos rápidos
- Presupuesto mensual con barra de progreso

**Pantalla 2 — Lista de compras**
- Agregar / editar / eliminar productos
- Categorías (Frutas, Verduras, Carnes, Lácteos, Despensa, Bebidas, Limpieza, Higiene, Congelados, Otros)
- Cantidad, precio, supermercado
- Marcar como comprado
- Gasto estimado vs. gasto real
- Sugerencias inteligentes basadas en el historial

**Pantalla 3 — Historial y Despensa**
- Compras anteriores
- Gasto semanal / mensual
- Productos más comprados
- Último precio y evolución de precios (comparación entre compras)
- Frecuencia y última fecha de compra
- Productos que probablemente hacen falta

Incluye **memoria inteligente**, **Preparar mi próxima compra** con estimación de gasto,
**comparación de precios** por supermercado y planes **Free / Premium**.

## Almacenamiento

Los datos (historial, memoria, presupuesto) se guardan en el **`localStorage`** del
navegador — esto simula el backend y persiste por dispositivo, sin coste ni servidor.

### ¿Necesito Supabase?
**No para este MVP.** `localStorage` cubre historial y memoria. Supabase (u otro backend)
solo hace falta cuando quieras las funciones futuras: **lista familiar compartida**,
**sincronización entre dispositivos/usuarios** y **login**. El código está aislado en las
funciones `save()` / `load()`, así que migrar a Supabase después es directo.

## Deploy en Vercel

Es un sitio estático. Basta con desplegar esta carpeta:

- **Framework preset:** Other (estático)
- **Root directory:** `midespensa-ia`
- **Build command:** _(ninguno)_
- **Output:** la propia carpeta (`index.html`)

## Probar en local

Abre `index.html` en el navegador, o sirve la carpeta:

```bash
npx serve midespensa-ia
```

## Roadmap (preparado, no incluido en el MVP)
Escaneo de tickets con cámara · lista compartida familiar · sincronización entre usuarios ·
recetas según despensa · IA para sugerir compras · comparación de supermercados ·
alertas de aumentos de precios.
