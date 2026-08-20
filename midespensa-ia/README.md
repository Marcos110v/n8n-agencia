# 🛒 MiDespensa IA

Asistente inteligente para las compras del hogar.

> **"Sé qué tengo, qué necesito comprar y cuánto estoy gastando."**

MVP funcional en **un solo archivo** (`index.html`) — HTML + CSS + JavaScript, sin librerías externas. Toda la memoria del usuario (historial, precios, frecuencias) se guarda en el navegador con `localStorage`.

---

## ✨ Funciones incluidas

**3 pantallas conectadas** con navegación inferior:

1. **Mi Cocina** — gasto de la semana y del mes, productos comprados, presupuesto con barra de progreso, productos por acabarse, próxima compra, botones *Agregar compra* y *Preparar próxima*.
2. **Lista de compras** — agregar / editar / eliminar / marcar como comprado, categoría, cantidad, precio, supermercado, gasto estimado y gasto real.
3. **Historial y Despensa** — compras anteriores, gasto semanal/mensual, evolución del gasto, productos más comprados, último precio, variación de precio, frecuencia de compra y productos que probablemente hacen falta.

**Memoria inteligente**
- Guarda por producto: nombre, categoría, cantidad, precio, precio/unidad, supermercado, fecha, nº de veces comprado, frecuencia aproximada y última compra.
- Sugerencias tipo: *"Normalmente compras leche cada 7 días y han pasado 6. ¿Agregar a tu próxima compra?"* con botones **Agregar** / **No necesito**.

**Preparar mi próxima compra** — revisa el historial y arma la lista automáticamente (aceptar, quitar, cambiar cantidades) con gasto estimado.

**Presupuesto mensual** con barra visual (Presupuesto / Gastado / Disponible).

**Comparación de precios** — guarda precios históricos y el supermercado, y muestra la variación (`▲ +$0,40` / `▼ -$0,10`).

**Monetización** — dos niveles (Gratis / Premium) con las funciones PRO desbloqueables desde el interruptor de demo.

---

## 🚀 Desplegar en Vercel

Este es un sitio **100% estático**, no necesita build ni backend.

### Opción A — desde el dashboard de Vercel (recomendado)
1. Entra en [vercel.com](https://vercel.com) → **Add New… → Project**.
2. Importa este repositorio de GitHub.
3. En **Root Directory** selecciona la carpeta **`midespensa-ia`**.
4. Framework Preset: **Other** (no hace falta build command ni output dir).
5. **Deploy**. Listo — tendrás una URL pública tipo `midespensa-ia.vercel.app`.

### Opción B — con la CLI
```bash
npm i -g vercel
cd midespensa-ia
vercel        # despliegue de previsualización
vercel --prod # despliegue a producción
```

---

## 🗄️ ¿Hace falta Supabase?

**Para este MVP, no.** La memoria del usuario funciona completa con `localStorage` en el propio dispositivo, sin cuentas ni servidores.

Supabase (u otra base de datos) solo sería necesario cuando quieras activar las **funciones futuras**:
- **Sincronización entre dispositivos** (misma cuenta en móvil y web).
- **Lista familiar compartida** (varios usuarios editando la misma lista).
- **Escaneo de tickets** con almacenamiento en la nube.

El código está estructurado para migrar fácilmente: toda la lectura/escritura pasa por las funciones `load()` y `save()`, que en el futuro pueden apuntar a Supabase en lugar de `localStorage`.

### Cómo se añadiría Supabase más adelante (resumen)
1. Crear proyecto en [supabase.com](https://supabase.com) y tablas `purchases`, `list_items`, `settings` (con `user_id`).
2. Activar Auth (email o Google) y Row Level Security por `user_id`.
3. Sustituir `load()`/`save()` por llamadas al cliente `@supabase/supabase-js`.
4. Guardar la `SUPABASE_URL` y `SUPABASE_ANON_KEY` como variables de entorno en Vercel.

---

## 🧪 Probar en local

No requiere servidor. Abre `index.html` en el navegador, o sirve la carpeta:

```bash
cd midespensa-ia
python3 -m http.server 8080
# abre http://localhost:8080
```

La app arranca con un **historial de ejemplo** para que la memoria inteligente tenga datos desde el primer momento. Puedes reiniciarlo en **Premium → Reiniciar datos del demo**.
