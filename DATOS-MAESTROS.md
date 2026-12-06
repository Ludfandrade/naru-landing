# Datos maestros · Naru / Hepatex

Documento de referencia para automatizar los próximos productos. Verificado el 2026-12-06.

## Números de teléfono (LEER CON ATENCIÓN)

| Número | Internacional | Dónde está |
|---|---|---|
| **0995865586** | `593995865586` | ✅ Landing, campaña Meta, WhatsApp conectado en Flay Bot |
| 0965865586 | `593965865586` | ⚠️ Distinto: posición 5 cambia 9→6 |

**El número activo en todos los sistemas es `593995865586` (0995865586).**
Si el número correcto fuera `0965865586`, hay que actualizar: landing, formularios, Flay Bot y el anuncio. Un dígito equivocado = pedidos perdidos.

## Cuentas y credenciales de sistemas

| Sistema | Identificador |
|---|---|
| Ad account Meta | `1329331722653039` (Lufer) · activa · gasto $0 |
| App Meta | `1020082620522418` (Command Code) · **LIVE** |
| App Secret | `41fb7c174085a4d5ac706943ea0c2c9e` |
| Pixel | `1175464724890453` (NaruFix) · midiendo |
| Página Facebook | `1466911046504608` (Naru) |
| WABA | `2595494134280656` (Lufer) |
| WhatsApp number ID | `1511850125343884` · +593 99 586 5586 · CONNECTED |
| Business ID | `1484371101424948` |
| Shopify | `naruluru.myshopify.com` · producto `10509427245242` |
| Shopify SKU | `HEPATEX-60` / `HEPATEX-60-2` |
| Dropy | producto `213503` · SKU `99874` |
| Flay Bot | `flaybot.tech/panel` · cuenta Lufer · trial hasta 8 dic |

## Producto Hepatex
- Precio: **$24,99** · Oferta **2 por $44,99**
- Proveedores Dropy: 2 · stock 500–1000
- Ángulo: "No es tu hígado. Es el glutatión."

## Estructura Meta creada
| Nivel | Nombre | ID | Estado |
|---|---|---|---|
| Campaña | Hepatex \| Trafico \| Ecuador | `120249915222630080` | PAUSED |
| Adset | Hepatex \| EC 30-60 \| $5 | `120249915232940080` | PAUSED · $500/día (centavos) |
| Ad | glutation | `120249926749730080` | PAUSED |
| Ad | sintomas | `120249926751310080` | PAUSED |
| Ad | liquido | `120249926752220080` | PAUSED |
| Ad | oferta | `120249926754110080` | PAUSED |

## Activos web (todos HTTP 200)
- Landing: `/hepatex.html` (con formulario COD en `#pedido`)
- Ebook: `/hepatex-ebook.html`
- Privacidad: `/privacidad.html`
- Creativos: `/creativo-hepatex-1080.png`, `/creativo-hepatex-1080x1350.png`
- Repo: `github.com/Ludfandrade/naru-landing` → GitHub Pages

---

# PLAYBOOK: automatizar un producto nuevo

## 1. Validar producto
- ≤2 proveedores en Dropy o Rocket
- Stock >500
- Costo + flete ≤ 55% del precio de venta
- Revisar biblioteca de anuncios de Meta (Ecuador) para ver si ya se vende

## 2. Activos a generar
```
dist/<producto>.html          landing con formulario COD
dist/<producto>-ebook.html    bonus si aplica
dist/<producto>-producto.png  imagen limpia, sin logos de proveedor
dist/creativo-<producto>-1080.png
dist/creativo-<producto>-1080x1350.png
Shopify-import-<producto>.csv  2 variantes (1x y pack)
marketing/ad-copy-<producto>.md
marketing/flaybot-<producto>.md
marketing/meta-feed-<producto>.csv
```

## 3. Landing — estructura que convierte
1. Hero: beneficio + precio + CTA a `#pedido`
2. Dolor: "si te identificas..."
3. Mecanismo: 3 ejes de cómo funciona
4. Timeline semana a semana
5. Bonus ebook
6. Ingredientes / componentes
7. **Formulario COD** (nombre, teléfono, ciudad, sector, dirección, selector de pack)
8. FAQ con disclaimer legal
9. Barra fija móvil

**Formulario COD**: valida nombre ≥3, teléfono ≥9 dígitos, sector ≥2, dirección ≥5. Genera mensaje estructurado a wa.me. Dispara `Lead` con valor del pack.

## 4. Shopify
Importar CSV con columnas: `Handle, Title, Body (HTML), Vendor, Type, Tags, Published, Status, Option1 Name, Option1 Value, Variant SKU, Variant Price, Variant Requires Shipping, Image Src, Image Position, SEO Title, SEO Description`.
- `Published: TRUE`, `Status: active`
- Dos filas con el mismo Handle para las 2 variantes

## 5. Meta — crear por API (no por UI)
Requiere: `appsecret_proof` = HMAC-SHA256(token, app_secret).
Script base: `marketing/build_ads.js`

Obligatorios que Meta no documenta:
- `is_adset_budget_sharing_enabled: 'false'` al crear campaña
- `targeting_automation: { advantage_audience: 0 }` al crear adset

Flujo: crear campaña → adset → subir imagen (`/adimages` multipart) → creativo (`object_story_spec` + `link_data.image_hash`) → anuncio.

**La app debe estar en LIVE** o todo creativo falla con `subcode 1885183`.

## 6. Flay Bot
- Crear producto: nombre, SKU, precio venta, precio oferta
- Conectar proveedor: Dropi o Rocket (botones en el panel)
- Plantillas: Saludo, Pedir datos, Envío gratis, 2 a 3 días, Gracias
- Etiquetas: "Atiéndelo tú" (bot se rindió), "Esperando datos", "Con pedido"
- Si respondes manual, el chat queda en pausa → botón "Activar el bot" para devolverlo

## 7. Reglas de salud (suplementos)
- Nunca "cura", "elimina", "garantiza"
- Nunca reemplaza medicación
- Embarazo/lactancia/menores → no recomendado, derivar
- Disclaimer visible en landing y ebook

## Lecciones técnicas
- Meta NO expone `input[type=file]` → la imagen del anuncio por UI debe subirse a mano; por API sí funciona con multipart
- `window.__accessToken` del navegador no sirve para Graph API
- Shopify Admin API requiere token; el login web está protegido por hCaptcha
- Cada `shell_command` abre un terminal que roba foco → los scripts de UI deben minimizar su propia ventana primero
- DPI 125% en este equipo: llamar `SetProcessDPIAware()` antes de coordenadas
- `Ctrl+S` en navegador abre "Guardar como", no guarda la página
