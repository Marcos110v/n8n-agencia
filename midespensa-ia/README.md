# 🛒 MiDespensa IA

Asistente inteligente para las compras del hogar. MVP funcional en **un solo archivo** (`index.html`), sin librerías externas, sin build.

> "Sé qué tengo, qué necesito comprar y cuánto estoy gastando."

## ✨ Qué hace

**Pantalla 1 · Mi Cocina** — gasto de la semana y del mes, productos comprados, presupuesto con barra visual, productos por acabarse, próxima compra, y los botones *Agregar compra* / *Preparar mi próxima compra*.

**Pantalla 2 · Lista de compras** — agrega, edita, elimina y marca productos como comprados; categoría, cantidad, precio y supermercado; gasto estimado vs. gasto real; filtro por categoría; *Guardar compra* pasa lo comprado al historial.

**Pantalla 3 · Historial y Despensa** — compras anteriores, gasto semanal/mensual, productos más comprados, último precio, evolución de precios, última fecha, frecuencia aproximada y sugerencias de lo que probablemente hace falta.

### 🧠 Memoria inteligente
Por cada producto guarda: nombre, categoría, cantidad, precio, precio por unidad, supermercado, fecha, número de veces comprado, frecuencia aproximada y última compra. Con eso genera sugerencias del tipo:

> "Normalmente compras leche cada 7 días y han pasado 6. ¿Agregar leche a tu próxima compra?" → **Agregar** / **No necesito**

### 💰 Presupuesto y 📈 comparación de precios
Presupuesto mensual con barra de progreso (verde / ámbar / rojo) y comparación entre el precio anterior y el actual de cada producto, con el supermercado donde se compró.

### 💎 Free vs Premium
- **Gratis:** listas, historial básico, registro de precios, control básico de gastos.
- **Premium:** memoria inteligente, sugerencias automáticas, estadísticas avanzadas, lista familiar, escaneo de tickets, comparación de precios, recetas.

Toca la píldora **Gratis / ⭐ Premium** de la cabecera para alternar (demo).

## 💾 Almacenamiento

El MVP usa **`localStorage`** del navegador para simular la memoria del usuario y el historial. No necesita backend ni base de datos. Al abrir por primera vez se cargan datos de ejemplo para que la app se sienta real.

### ¿Y Supabase?
**No hace falta para este MVP.** Se vuelve necesario cuando quieras las funciones futuras que sí requieren servidor:
- Lista familiar compartida
- Sincronización entre usuarios / dispositivos
- Cuentas de usuario

Cuando llegue ese momento, la capa de datos ya está aislada en el objeto `state` + funciones `loadState()` / `save()`, así que migrar a Supabase es reemplazar esas dos funciones por llamadas a la API.

## 🚀 Desplegar en Vercel

Este archivo vive dentro de la carpeta `midespensa-ia/` del repositorio. Al importar el proyecto en Vercel:

1. **New Project** → importa este repositorio de GitHub.
2. En **Root Directory**, selecciona `midespensa-ia`.
3. **Framework Preset:** `Other` (es un sitio estático).
4. Deja Build Command y Output vacíos → Deploy.

Vercel servirá `index.html` automáticamente. También puedes probarlo localmente abriendo `index.html` en el navegador.

## 🧪 QA incluido
Verificado: las 3 pantallas conectadas por la barra inferior · agregar/editar/eliminar productos · marcar como comprado · cálculos de gasto automáticos · historial que se actualiza al guardar compra · sugerencias basadas en compras anteriores · todos los botones con función.
