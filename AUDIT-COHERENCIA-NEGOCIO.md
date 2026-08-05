# Auditoría de coherencia de negocio — Saurina Clothing

**App:** https://saurina-clothing.lovable.app  
**Supabase:** `gjhgjlaajmunmeqnbucy`  
**Fecha auditoría:** 2026-08-05  
**Método:** reverse-engineering de bundles JS desplegados (source no está en GitHub).

> **Nota de hashes:** los nombres del request (`index-CIF5PG12.js`, `pos-cwRq8Tlz.js`, etc.) ya no existen (404). El deploy actual usa hashes nuevos. Equivalencias usadas:

| Módulo pedido | Bundle actual analizado |
|---|---|
| main / supabase / routing | `index-W9kkazh8.js`, `route-BM3WbPLz.js`, `useRole-C7kvvFoI.js` |
| clientes | `clientes-CUa0SinQ.js` |
| pos | `pos-DtGMxoKf.js` |
| ventas | `ventas-C_qRElnV.js` |
| ventas/$saleId | `ventas_._saleId-JIbMGJLM.js` |
| contabilidad | `contabilidad-DweDRIBu.js` |
| recordatorios | `recordatorios-Bh1S4VaK.js` |
| inventario | `inventario-BUvh80gf.js` |
| auth | `auth-7mm0Khn0.js` |
| home/dashboard | `index-5lQLggYr.js` |
| abastecimientos | `abastecimientos-fdsV50TH.js` |
| usuarios | `usuarios-Du52Ex8K.js` |

Notas técnicas y snippets: `/tmp/saurina-audit/` (bundles + `pretty/` + `notes/snippets.md`).

---

## Verdict

**Issues — coherencia parcial, con fallos críticos en caja/abonos.**

El cálculo de balance pendiente (`price - sum(payments)`) es **consistente** entre Inicio, POS créditos, Clientes (lista con balance), Ventas, Contabilidad “A crédito” y Recordatorios. El ciclo “crédito → abonos → Pagado (venta permanece)” está **alineado** entre módulos de UI.

Lo que rompe la coherencia operativa es la **caja (`cash_movements`)**: el mismo abono se trata distinto según el módulo, y el enganche inicial de una venta a crédito **no entra a caja**. Además, borrar ventas/abonos **no revierte** stock ni movimientos de efectivo.

---

## Critical issues

### 1. Abono inicial de crédito no genera movimiento de caja
En POS, al cobrar una venta:
- `sale_type = "credito"` y `payment_method = "credito"`
- si hay enganche (`re > 0`), se inserta `payments` con `method: "credito"`
- `cash_movements` solo se crea si `u === "efectivo"`

**Efecto:** el efectivo recibido en el enganche **no suma** al `expected` de la sesión de caja. En Contabilidad → Formas de pago, ese dinero aparece bajo **“Crédito (abonos)”** (porque `method === "credito"`), no en Efectivo.

Ref: `pos-DtGMxoKf.js` / `pretty/pos.js` ~780–817.

### 2. Tres caminos de abono, tres comportamientos distintos

| Origen | Guarda overpayment | `payments.method` | Crea `cash_movements` | Al saldar |
|---|---|---|---|---|
| POS (créditos pendientes) | Sí (`a > N` → error) | hardcode `"efectivo"` | Sí (si hay caja abierta) | Sale permanece; sale de listas pendientes |
| Clientes (balance) | **No** | hardcode `"efectivo"` | **No** | Sale permanece |
| Ventas detalle | **No** | elegido en UI | **No** | Toast “Crédito saldado… queda registrada como Pagada”; **no borra** |

Refs:
- POS abono: `pretty/pos.js` ~263–299
- Clientes abono: `pretty/clientes.js` ~663–701
- Ventas detalle: `pretty/ventas_saleId.js` ~24871–24906

**Impacto:** abonar desde Clientes/Ventas deja la caja descuadrada respecto a POS; se puede overpayear desde Clientes/Ventas.

### 3. Borrar abono / venta no revierte caja ni stock
- `payments.delete` (Clientes y Ventas detalle): solo borra el payment; **no** busca/borra `cash_movements` con `reference = sale_id`.
- `sales.delete` (Ventas lista/detalle): borra la venta (y presumiblemente payments por FK/RLS); **no** llama `cajera_decrement_stock` inverso; **no** revierte gift card; **no** limpia `cash_movements.reference`.

**Impacto especial:** borrar una venta a crédito **aún no pagada** deja el stock ya descontado (el ítem “desapareció” del inventario sin venta).

Refs: `pretty/ventas.js` ~38–46; `pretty/ventas_saleId.js` ~24909–24924; stock en alta: `pretty/pos.js` ~827–832 (`cajera_decrement_stock`).

### 4. Permisos de pantalla solo ocultan el menú (no guardan la ruta)
- `beforeLoad` de `/_authenticated` solo exige sesión Supabase.
- Nav filtra con `can(perm)` / `adminOnly`.
- `contabilidad`, `abastecimientos`, `impresora` **no** tienen `can()` dentro del componente.
- Solo `usuarios` bloquea en UI con `isAdmin`.

Una cajera que conozca `/contabilidad` puede abrir la pantalla (la protección real, si existe, queda solo en RLS de Supabase — no verificable al 100% desde el cliente).

Refs: `index-W9kkazh8.js` `Wj=$n("/_authenticated")({beforeLoad:...})`; `pretty/route.js` ~2959–2990; `pretty/usuarios.js` ~80–112.

---

## Medium issues

### 5. Overpayment / edición de abonos
- POS bloquea abono > balance.
- Clientes/Ventas permiten insert/update de monto sin tope.
- Contabilidad **cap**a el pago efectivo al precio (`Math.min(be, rt)`), así que overpay no infla “pagado” contable, pero el exceso queda en `payments` y puede mostrar balance negativo en detalle (`Se = price - Ce` sin `Math.max`).

### 6. Contabilidad: “Ventas del mes” vs “Cobrado”
- **Ventas del mes** = `sum(sales.price)` del mes (devengo / full price al crear).
- **Cobrado hoy** (Inicio) = `sum(payments.amount)` del día.
- Una venta a crédito cuenta completa en “Ventas del mes” aunque esté impaga.

Ref: `pretty/contabilidad.js` ~1630–1632; `pretty/home.js` ~47–55.

### 7. “Saldadas” incluye contado
```js
o.pending <= 0 && o.price > 0 ? (Ce += 1) : o.price > 0 && (Me += 1)
```
El subtítulo “X venta(s) saldadas” bajo Ganancia realizada cuenta **todas** las ventas con pending≤0 (contado + crédito pagado). No es bug de math, pero el copy sugiere ciclo de crédito.

Ref: `pretty/contabilidad.js` ~1496–1503, ~1740–1748.

### 8. Recordatorios exige `due_date`
Créditos sin fecha de vencimiento:
- aparecen en POS pendientes y Clientes con balance
- **no** aparecen en Recordatorios ni en “Vencidas” del dashboard

Ref: `pretty/recordatorios.js` ~71–77, ~121–127.

### 9. Permisos definidos pero no usados
En `useRole-C7kvvFoI.js`:
- `pos.discount` y `totals.view` existen en la matriz y en Usuarios, pero **POS no llama `can("pos.discount")` ni `can("totals.view")`**.
- Descuentos en POS usan flujo `isAdmin` / `sale_approvals`, no el permiso.

### 10. Etiqueta “Transferencia” engañosa en Clientes
En el desglose de cliente: `Transferencia = totalAbonado - efectivo` → incluye cualquier método no-efectivo (`tarjeta`, `gift_card`, `credito`, etc.).

Ref: `pretty/clientes.js` ~503–518.

### 11. Carrera (race) en abonos POS
POS lee payments → calcula balance → inserta. Dos cajas/abonadores concurrentes pueden overpayear pese al check local. No hay RPC atómica de abono.

### 12. Venta POS no es transacción atómica
Secuencia: `sales.insert` → `payments.insert` → `cash_movements` → `cajera_redeem_gift_card` → `cajera_decrement_stock` (por ítem). Un fallo a mitad deja estado parcial.

### 13. Invalidaciones parciales (mitigadas por realtime)
Hay canal `app-realtime-sync` que invalida **todas** las queries ante cambios en `sales`, `payments`, `cash_*`, etc. (`index-W9kkazh8.js`, tablas `$j`). Eso reduce inconsistencias de UI, **pero no corrige** la lógica faltante de caja/stock.

### 14. Cliente “huérfano” / mostrador
- Directorio = tabla `customers` completa.
- “Con balance” = solo créditos con `balance > 0`.
- Contado crea/usa `Cliente mostrador` con `phone: "-"`.
- Alta manual y crédito exigen teléfono en UI; no hay dedupe fuerte (POS busca por nombre exacto al crear desde botón; venta crédito inserta customer nuevo si no hay `f` seleccionado → posibles duplicados).

---

## Coherence notes por módulo

### Auth / roles (`auth-7mm0Khn0.js`, `useRole-C7kvvFoI.js`, `usuarios-Du52Ex8K.js`)
- Login PIN (server fn → `setSession`) o email admin.
- Roles: `admin` (todo `can() === true`) vs `cajera` (defaults: pantallas operativas sí; `abastecimientos`/`contabilidad`/`impresora` no; acciones sensibles no).
- Gaps: ver críticos #4 y medium #9.

### Inicio (`index-5lQLggYr.js`)
- `pendienteTotal`: solo `sale_type === "credito" && balance > 0` — coherente con Clientes/POS.
- `cobradoHoy`: suma payments del día — base caja, no ventas.
- `vencidas`: crédito con `due_date < hoy` y balance > 0.

### POS (`pos-DtGMxoKf.js`)
- Caja abierta obligatoria para vender.
- Crédito: nombre+teléfono obligatorios; cajera necesita aprobación admin.
- Stock: **sí se descuenta en crédito** vía `cajera_decrement_stock`.
- Gift cards: lookup/redeem RPC; creables desde POS (admin UI).
- Créditos pendientes: filtro `balance > 0` — coherente.
- Bug caja enganche: crítico #1.

### Clientes (`clientes-CUa0SinQ.js`)
- Dos vistas: **Clientes con balance** (créditos abiertos) + **Directorio completo**.
- Abonos inline sin caja ni tope — crítico #2.
- Al saldar, el cliente **desaparece** de “con balance” pero **permanece** en directorio (comportamiento actual deseable).

### Ventas lista (`ventas-C_qRElnV.js`)
- Chip: Contado / Pagado / Vencido / balance.
- Delete/edit gated por `sales.delete` / `sales.edit`.
- Delete no revierte stock/caja.

### Ventas detalle (`ventas_._saleId-JIbMGJLM.js`)
- Balance = `price - sum(payments)`.
- Al llegar a 0: toast **“Crédito saldado — La venta queda registrada como Pagada.”** → **no elimina** la venta.
- Abono sin caja; delete payment/sale sin side-effects.
- Comprobantes PDF/JPG/WhatsApp coherentes con balance post-abono.

### Contabilidad (`contabilidad-DweDRIBu.js`)
- “A crédito” = suma pending de créditos — alineado.
- Saldadas/por cobrar: ver #7.
- Capital/ganancia prorrateados por pagos (capeados al precio) — sólido.
- Edición/borrado de `cash_movements` manual; no hay vínculo automático con abonos de Clientes/Ventas.
- Gift cards: saldo emitido / activo / canjes.

### Recordatorios (`recordatorios-Bh1S4VaK.js`)
- Solo créditos vencidos con balance > 0.
- Upsert `payment_reminders` por `customer_id`; no toca ventas/payments.
- Coherente con dashboard “Vencidas”; incompleto vs créditos sin `due_date` (#8).

### Inventario (`inventario-BUvh80gf.js`)
- Muestra créditos pendientes por `item_id`.
- No restaura stock al borrar ventas (ningún módulo lo hace).
- Permisos `inventory.edit` / `inventory.delete` sí se usan.

### Abastecimientos (`abastecimientos-fdsV50TH.js`)
- Crea `restocks` + `inventory_items`; delete restock no muestra restore de ítems hijos en cliente (depende de FK DB).

---

## Lifecycle actual: crédito → abonos → saldado

```
POS crea sale(credito) + payment(enganche, method=credito)
      + stock-- + (NO cash_movement si method!=efectivo)
      + customer (nuevo o existente)
        │
        ├─ aparece en: POS pendientes, Clientes balance, Contabilidad pending,
        │              Recordatorios (solo si due_date vencida)
        │
        ▼
Abonos (POS|Clientes|Ventas) → payments += amount
        │   (caja solo si abono desde POS con sesión abierta)
        ▼
balance <= 0
        ├─ toast "Pagada" (Ventas detalle)
        ├─ chip "Pagado" (Ventas)
        ├─ SALE NO SE BORRA
        ├─ customer permanece en Directorio
        └─ desaparece de listas de pendiente / recordatorios
```

**Consistencia de balance entre módulos:** OK.  
**Consistencia de caja y side-effects:** NO OK.

---

## Recomendación: “al saldar, borrar la venta y dejar el cliente en directorio”

### Veredicto: **No implementar como hard-delete.**

Si se borra la venta al saldar, se rompe:

| Área | Qué pasa |
|---|---|
| Contabilidad | Pierdes fila en historial; bajan “saldadas”, capital recuperado, ganancia realizada, formas de pago, “Ventas del mes” |
| Caja | `cash_movements.reference` queda huérfano; el efectivo cobrado **sigue** en sesión (correcto que el dinero exista) pero sin trazabilidad a la venta |
| Stock | No debería restaurarse (la prenda sí salió). El delete actual tampoco restaura — coherente con entrega, peligroso si se usa delete como “deshacer” |
| Gift cards | `gift_card_txns.sale_id` / canjes quedan sin venta |
| Auditoría / comprobantes | Abonos y PDF dejan de tener entidad |
| Recordatorios / Clientes balance | OK (ya filtran `balance > 0`) |
| Directorio clientes | OK — el customer no depende de ventas abiertas |

### Alternativa recomendada (alineada al toast actual)
1. **Mantener la venta** con estado efectivo “Pagada” (`balance <= 0`), como hoy.
2. Opcional: flag `settled_at` / ocultar saldadas detrás de filtro (no borrar).
3. Unificar abonos en **un solo RPC** (`register_payment`) que: tope al balance, escriba `payments`, cree/revierta `cash_movements` según método+sesión, y sea atómico.
4. Delete de venta (admin) debe ser un RPC compensatorio: reverse stock **solo si aplica**, reverse gift card, reverse/void cash movements, luego borrar.

Si el negocio insiste en “desaparecer” la venta saldada de la UI diaria: **archivar/ocultar**, nunca `DELETE`.

---

## Bugs claros (lista corta)

1. Enganche crédito → no entra a caja; method etiquetado `"credito"`.
2. Abonos Clientes/Ventas ↔ no sincronizan caja; POS sí.
3. Overpay posible fuera de POS.
4. Delete abono/venta no compensa caja/stock/gift card.
5. Rutas sensibles sin `beforeLoad` de permisos.
6. `pos.discount` / `totals.view` dead permissions.
7. Créditos sin `due_date` invisibles en Recordatorios.
8. Copy Contabilidad “saldadas” mezcla contado + crédito pagado.
9. “Ventas del mes” (precio) vs “Cobrado” (payments) — bases distintas sin aclarar.

---

## Referencias concretas (bundles actuales)

| Tema | Archivo (pretty) | Líneas aprox. |
|---|---|---|
| Crear venta + stock + caja condicional | `pretty/pos.js` | 740–865 |
| Abono POS + overpay + cash_movement | `pretty/pos.js` | 263–320 |
| Balance clientes crédito | `pretty/clientes.js` | 71–88 |
| Abono clientes sin caja | `pretty/clientes.js` | 663–701 |
| Toast saldado / no delete | `pretty/ventas_saleId.js` | 24871–24906 |
| Delete sale/payment | `pretty/ventas_saleId.js` | 24909–24924; `pretty/ventas.js` 38–46 |
| Saldadas / pending contable | `pretty/contabilidad.js` | 1429–1503, 1740–1748 |
| A crédito + ventas mes | `pretty/contabilidad.js` | 1622–1632 |
| Dashboard | `pretty/home.js` | 39–57 |
| Recordatorios overdue | `pretty/recordatorios.js` | 65–165 |
| Permisos default | `pretty/useRole.js` | 1–71 |
| Auth gate sesión | `index-W9kkazh8.js` | `beforeLoad` de `/_authenticated` |
| Realtime invalidate-all | `index-W9kkazh8.js` | `$j` + `Hj()` `app-realtime-sync` |
| RPCs | varios | `cajera_decrement_stock`, `cajera_lookup_gift_card`, `cajera_redeem_gift_card`, `get_my_permissions` |

---

## Prioridad de arreglo sugerida

1. RPC único de abono (tope + caja + método real efectivo/transferencia).
2. Enganche de crédito: payment.method = medio real; cash_movement si efectivo.
3. Compensaciones al borrar abono/venta (caja/stock/gift).
4. Guards de ruta por `can()` / admin.
5. Cablear o eliminar permisos muertos (`pos.discount`, `totals.view`).
6. No hard-delete al saldar; archivar/filtrar si hace falta limpiar UI.
