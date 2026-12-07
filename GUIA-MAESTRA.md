# Guía maestra · E-commerce contra entrega en Ecuador

Documento de trabajo de Naru. Cómo funciona cada herramienta y cómo ganar dinero sin morir en el intento.

---

# PARTE 1 · Tu stack actual, herramienta por herramienta

## 1. Dropy (`app.dropi.ec`)
**Qué es:** el proveedor. Catálogo de productos de bodegas ecuatorianas con stock real, costos y logística contra entrega.

**Para qué te sirve:**
- Ver costo del producto y stock
- Ver cuántos proveedores tiene cada SKU (menos de 4 = poca saturación)
- Crear el pedido cuando un cliente compra
- Consultar la "huella digital" del cliente antes de despachar

**Lo que debes mirar siempre antes de vender un producto:**
| Dato | Por qué importa |
|---|---|
| Costo | Define tu margen real |
| Stock | Si tiene 50 unidades, no puedes escalar |
| Número de proveedores | 1-2 bueno · 3-4 medio · 5+ saturado |
| Horario de despacho | Afecta tu promesa de entrega |
| Huella del cliente | Evita devoluciones |

**Regla de oro del margen:** costo + flete no debe pasar del **55%** de tu precio de venta. Si vendes a $24,99, tu costo total no debe pasar $13,75. Menos de eso, no pautes.

## 2. Flay Bot (`flaybot.tech/panel`)
**Qué es:** bot de WhatsApp que atiende, califica y crea pedidos en Dropy automáticamente.

**Qué hace por ti:**
- Responde al instante 24/7 (la velocidad es la métrica #1 en COD)
- Toma nombre, teléfono, dirección, sector
- Crea el pedido en Dropy solo
- Recuerda al indeciso a las 2 horas
- Manda la guía al cliente
- Te da contabilidad real: ventas menos publicidad

**Tu configuración:**
```
WhatsApp    593995865586 (conectado)
Proveedor   Dropi Ecuador (conectado)
Producto    Restauración Hepática 60ml · SKU 99874 · $24,99
Plan        Básico $15/mes (trial vence 8 dic)
```

**Cómo se usa bien:**
1. **Producto activo** — sin el toggle en azul, el bot no responde nada
2. **Etiquetas** — "Atiéndelo tú" significa que el bot se rindió; entra ahí
3. **Botones rápidos** — `Pedir datos`, `Envío gratis`, `2 a 3 días`, `Gracias`
4. **Pausa automática** — si escribes manual, el bot se pausa 30 min en ese chat
5. **Plantillas** — guarda tus mejores respuestas y reúsalas

**El único límite real:** el bot crea pedidos, pero tú confirmas por teléfono antes de despachar. Ahí filtras devoluciones.

## 3. Product Maker AI (`productmaker.app`)
**Qué es:** genera landing, creativos y videos desde una foto de producto.

**Cómo se usa (flujo real):**
1. Entras a `productmaker.app/en/login?returnTo=/ingest`
2. **Subes la foto del producto** (la limpia, sin logos de proveedor)
3. La IA genera: landing page, 3 ángulos de venta, creativos estáticos, videos UGC
4. Descargas o publicas directo a Shopify

**Precios verificados:**
| Plan | Precio | Incluye |
|---|---|---|
| Landing | desde $1.40 | 1 landing |
| Creativo | desde $0.20 | 1 imagen |
| Video | desde $3 | 1 video |
| Starter | $19/mes | 19.000 créditos |
| Growth | $39/mes | 46.000 créditos |
| Packs | desde $15 | sin suscripción |

**Cuándo usarlo:** cuando lanzas un producto nuevo y necesitas 10 creativos rápido. Para Hepatex ya tienes los creativos hechos a mano, así que Product Maker te serviría para **el siguiente producto** o para **videos UGC** que es lo que más convierte ahora.

**Lo que NO hace:** no te da tráfico. Genera el material, no la distribución.

## 4. Meta Ads (Ads Manager)
**Qué es:** donde compras atención. Tu campaña actual:
```
Campaña   Hepatex | Trafico | Ecuador     ACTIVA
Adset     EC 30-60 · $5/día               ACTIVA
Ads       glutation · sintomas · liquido · oferta
Tarjeta   VISA *0320
```

**Las 4 métricas que importan:**
| Métrica | Qué mide | Objetivo sano |
|---|---|---|
| **CTR** | Si el anuncio atrae | > 2% |
| **CPC** | Cuánto pagas por clic | < $0.15 |
| **CPM** | Costo por mil impresiones | < $8 |
| **Costo por conversación** | Lo que pagas por un chat | < $2 |

**Cómo se lee un anuncio:**
- CTR alto + costo por chat alto = el anuncio atrae pero la landing no convierte
- CTR bajo = el creativo no funciona, cámbialo
- Gasta mucho y no hay clics = problema de público

**Regla de escalado:** no subas presupuesto hasta tener **3 ventas confirmadas** con el mismo creativo. Si subes antes, Meta vuelve a aprender y gastas de más.

## 5. Shopify (`naruluru.myshopify.com`)
**Qué es:** la tienda formal. Da legitimidad y permite catálogo.

**Tu estado:** producto Hepatex activo, 2 variantes ($24,99 y $44,99), publicado global.

**Para qué sirve en COD:** catálogo de respaldo. El cliente que desconfía entra a la tienda y ve que existe. No necesitas checkout si vendes por WhatsApp, pero la tienda suma confianza.

## 6. GitHub Pages (tu hosting)
**Qué es:** donde vive tu landing. Gratis, rápido, HTTPS incluido.
```
https://ludfandrade.github.io/naru-landing/hepatex.html
```

**Por qué importa:** una landing propia carga en 1-2 segundos. Las de proveedor tardan 5-8 y pierden 40% del tráfico. Tú ya tienes 124 KB total.

---

# PARTE 2 · Cómo funciona el negocio de verdad

## El embudo completo

```
ANUNCIO (Meta)
   ↓  CTR > 2%
LANDING (tu página)
   ↓  formulario o botón WhatsApp
WHATSAPP (Flay Bot)
   ↓  confirma datos
DROPY (pedido creado)
   ↓  despacho 1-2 días
ENTREGA
   ↓  paga contra entrega
GANANCIA
```

## Las 4 fugas donde se pierde el dinero

| Etapa | Pérdida típica | Cómo se arregla |
|---|---|---|
| Anuncio → clic | 95% ven, no hacen clic | Mejor creativo, mejor gancho |
| Clic → landing | 10-40% | Imagen liviana, carga rápida |
| Landing → WhatsApp | 80-90% | Oferta clara, formulario corto |
| WhatsApp → pedido | 30-60% | Respuesta rápida, confirmación |
| **Pedido → entrega** | **20-40%** | **Confirmar por teléfono antes** |

**La fuga que más te va a doler es la última.** En COD, 3 de cada 10 pedidos se devuelven si no confirmas. Cada devolución te cuesta el flete (~$3-8).

## La fórmula de rentabilidad

```
Ganancia = (Precio venta − costo producto − flete) × pedidos entregados
           − publicidad − devoluciones × flete
```

**Ejemplo con Hepatex a $24,99:**
```
Precio            24,99
Costo Dropy       -8,00   (estimado, confírmalo)
Flete             -4,00
─────────────────────────
Margen bruto       12,99

Si vendes 10 pedidos:
Ingreso bruto     129,90
Publicidad        -35,00  ($5/día × 7 días)
Devoluciones 3×4  -12,00
─────────────────────────
GANANCIA           82,90
```

Ese es el número real. No el ingreso, no las ventas: **la ganancia después de todo**.

## Cuándo matar un producto

Si gastas **$30-50** en publicidad y no tienes **una sola venta confirmada**, el producto no funciona. No es la campaña, no es el creativo: es el producto o el precio.

Si tienes ventas pero **más del 40% se devuelven**, el problema es el product-market fit o la promesa.

Si tienes ventas entregadas pero **el costo por pedido supera el margen**, sube el precio o busca otro proveedor.

---

# PARTE 3 · Cómo usar Product Maker AI paso a paso

## Cuándo encenderlo

**Ahora NO.** Hepatex ya tiene landing, creativos y campaña funcionando. Meter otra herramienta en medio ahora rompe lo que ya mide.

**Cuándo sí:**
- Cuando quieras **videos UGC** (es lo que más convierte en 2026)
- Cuando lances el **segundo producto**
- Cuando los 4 anuncios actuales se agoten y necesites 10 creativos nuevos

## El flujo completo

**Paso 1 — Prepara la foto**
Sube una foto del producto con fondo limpio, sin logos de proveedor. La que ya tienes (`hepatex-producto.webp`) sirve.

**Paso 2 — Entra y sube**
```
https://productmaker.app/en/login?returnTo=/ingest
```
Creas cuenta → subes la foto → la IA analiza el producto.

**Paso 3 — Revisa lo que genera**
Te da 3 cosas:
- **Landing** con ángulos de venta
- **Creativos estáticos** con copy incluido
- **Videos UGC** estilo TikTok/Reels

**Paso 4 — No publiques directo**
Descarga todo y revísalo. La IA comete errores de precio, de claims y de marca. Tú corriges antes de publicar.

**Paso 5 — Sube a Meta**
Los creativos descargados los subes a tu campaña existente como nuevos anuncios.

## Lo que Product Maker NO resuelve
- No te da tráfico
- No responde WhatsApp
- No crea pedidos en Dropy
- No confirma entregas

Es una **fábrica de material**. El negocio sigue siendo: anuncio → conversación → pedido → entrega.

---

# PARTE 4 · El sistema semanal (rutina de 30 min/día)

## Cada mañana (10 min)
1. Abre **Flay Bot → Chats**
2. Responde los "Atiéndelo tú"
3. Confirma los pedidos nuevos por teléfono
4. Crea pedidos en Dropy

## Cada noche (10 min)
1. Revisa gasto del día en Ads Manager
2. Revisa cuántos chats entraron vs. clics
3. Anota: clics, chats, pedidos, entregas

## Cada domingo (30 min)
1. **Ads:** qué anuncio tiene mejor CTR; pausa el peor
2. **Producto:** cuántos pedidos, cuántas devoluciones
3. **Dinero:** ingreso − costo − flete − publicidad = ganancia real
4. **Decisión:** escalar, mantener o matar el producto

## La tabla que debes llenar siempre
| Día | Gasto | Clics | Chats | Pedidos | Entregas | Ganancia |
|---|---|---|---|---|---|---|
| | | | | | | |

Sin esta tabla estás adivinando. Con ella, en 2 semanas sabes si el producto vive o muere.

---

# PARTE 5 · Reglas para no morir en el intento

## Dinero
1. **Nunca** pongas en publicidad dinero que necesites para vivir
2. Empieza con $5/día. No subas hasta 3 ventas confirmadas
3. Si un producto no vende en $50 de gasto, mátalo. No "le des otra oportunidad"
4. Ten un fondo de **$100-200** para devoluciones y fletes antes de escalar
5. Calcula la ganancia **después** de devoluciones, no antes

## Operación
6. **Confirma todo pedido por teléfono** antes de despachar. Es la diferencia entre ganar y perder
7. Revisa la huella digital del cliente en Dropy. Si tiene más devoluciones que entregas, pide adelanto
8. Responde WhatsApp en menos de 30 minutos. La velocidad cierra ventas
9. No prometas fechas que el proveedor no confirmó
10. Guarda la guía de cada pedido; el cliente la pide

## Salud y legal (tu producto es un suplemento)
11. **Nunca** digas "cura", "elimina", "garantiza resultados"
12. Siempre incluye "consulta a tu médico"
13. No vendas a embarazadas, lactantes ni menores
14. Si alguien describe síntomas graves, derívalo a un médico. No diagnostiques
15. Un reclamo de salud mal manejado te tumba la cuenta de Meta y el negocio

## Escalado
16. Un producto que funciona tiene **20+ pedidos/día sostenidos**. No 3
17. Si un producto se satura (5+ proveedores o todos lo venden), busca otro
18. Contrata ayuda **después** de $2.000/mes de ganancia, no antes
19. Cambia a número dedicado cuando pases $20-30/día de gasto
20. Documenta cada producto que lances: qué funcionó y qué no. Ahí está tu ventaja real

---

# PARTE 6 · Qué hacer ahora mismo

## Esta semana (validar Hepatex)
1. Activar producto en Flay Bot
2. Confirmar costo real en Dropy y calcular margen
3. Dejar la campaña a $5/día sin tocarla 5 días
4. Anotar diario: clics, chats, pedidos, entregas
5. Al día 5: decidir con números

## Si funciona (escalar)
1. Subir a $10/día (no más de golpe)
2. Duplicar el mejor creativo con variaciones de copy
3. Generar 3 videos UGC con Product Maker
4. Pasar a número dedicado de WhatsApp

## Si no funciona
1. Con $50 gastados y 0 ventas → matar Hepatex
2. Buscar producto nuevo en Dropy (1-2 proveedores, stock 500+)
3. Repetir el playbook de `DATOS-MAESTROS.md`
4. No enamorarse del producto. El mercado decide

---

# Glosario rápido

| Término | Qué es |
|---|---|
| COD | Cash on delivery — pago contra entrega |
| CTR | % de gente que hace clic al ver el anuncio |
| CPC | Lo que pagas por cada clic |
| CPM | Lo que pagas por 1.000 impresiones |
| ROAS | Retorno por dólar gastado en publicidad |
| Huella digital | Historial de entregas/devoluciones de un cliente |
| UGC | Contenido estilo usuario real (videos caseros) |
| Creativo | La imagen o video del anuncio |
| Ángulo | El argumento de venta (dolor, precio, mecanismo) |
| Lead | Persona que mostró interés (dio datos o escribió) |
