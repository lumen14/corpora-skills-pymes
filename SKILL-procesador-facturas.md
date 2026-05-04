---
name: procesador-facturas
description: Extrae datos estructurados de facturas argentinas (Tipo A, B, C, M y monotributo) y comprobantes desde imágenes o PDFs escaneados. Devuelve JSON listo para cargar a Excel, Google Sheets, Tango Gestión, Bejerman u otros sistemas contables. Activala cuando recibas facturas que necesitás procesar para tu sistema administrativo o contable.
---

# Procesador de facturas argentinas

Este skill toma facturas escaneadas (imágenes o PDFs) y extrae los datos en formato JSON estructurado. Funciona con todos los tipos de comprobantes argentinos.

## Cuándo activar este skill

- Cuando te pasan una foto de factura por WhatsApp para cargar al sistema
- Cuando llegan facturas por email y hay que cargarlas al ERP/contable
- Cuando estás haciendo conciliación de pagos
- Cuando el equipo administrativo está sobrecargado con tipeo manual

## Datos que el skill va a extraer

Para cada factura, el skill extrae estos campos:

```json
{
  "razon_social_emisor": "string",
  "cuit_emisor": "string en formato XX-XXXXXXXX-X",
  "razon_social_receptor": "string",
  "cuit_receptor": "string en formato XX-XXXXXXXX-X",
  "tipo_factura": "A | B | C | M | E | otro",
  "punto_venta": "string de 4 dígitos",
  "numero_factura": "string de 8 dígitos",
  "numero_completo": "string formato XXXX-XXXXXXXX",
  "fecha_emision": "DD/MM/AAAA",
  "fecha_vencimiento_pago": "DD/MM/AAAA o null",
  "condicion_iva_emisor": "Responsable Inscripto | Monotributista | Exento",
  "condicion_iva_receptor": "Responsable Inscripto | Monotributista | Exento | Consumidor Final",
  "items": [
    {
      "descripcion": "string",
      "cantidad": "number",
      "precio_unitario": "number",
      "subtotal": "number"
    }
  ],
  "importe_neto": "number",
  "iva_21": "number",
  "iva_10_5": "number",
  "iva_27": "number",
  "otros_impuestos": "number",
  "percepcion_iibb": "number o null",
  "percepcion_iva": "number o null",
  "importe_total": "number",
  "cae": "string de 14 dígitos o null",
  "vencimiento_cae": "DD/MM/AAAA o null",
  "observaciones": "string si hay algo dudoso"
}
```

## Workflow

### Paso 1 — Recepción

Recibís una imagen o PDF de factura. Puede venir como:
- Foto sacada con celular (con o sin perspectiva)
- PDF escaneado de buena calidad
- PDF generado digitalmente
- Captura de pantalla

### Paso 2 — Extracción

Aplicá OCR + análisis visual sobre la imagen. Identificá:

1. **Cabecera**: tipo de factura (la letra grande arriba), punto de venta y número
2. **Datos del emisor**: razón social, CUIT, condición de IVA, dirección
3. **Datos del receptor**: si está, capturá. Si dice "Consumidor Final" sin datos, dejalo así
4. **Detalle de items**: línea por línea, cantidad, descripción, precio unitario, subtotal
5. **Totales**: neto, IVA discriminado por alícuota, otros impuestos, total
6. **Footer**: CAE y su vencimiento (obligatorio en facturas electrónicas)

### Paso 3 — Validaciones

Antes de devolver el JSON, verificá:

- **CUIT válido**: 11 dígitos, formato XX-XXXXXXXX-X. Si no podés leerlo claro, ponelo en `null` y marcalo en observaciones
- **Suma correcta**: importe_neto + IVAs + otros = importe_total. Si no cuadra, ponelo en observaciones
- **Tipo de factura coherente**: si el emisor es Responsable Inscripto, no puede emitir factura C
- **Fecha plausible**: no puede ser futura ni más vieja que 5 años

### Paso 4 — Output

Devolvé **únicamente el JSON**, sin texto adicional antes ni después. Esto es crítico para que se pueda parsear automáticamente.

Si te pasan **varias facturas**, devolvé un array:
```json
[
  { factura 1 },
  { factura 2 },
  ...
]
```

## Reglas críticas

1. **Si un dato no se ve claro, ponelo `null`** y agregá una observación. NO inventes.
2. **Los CUITs siempre con guiones**: `30-12345678-9`, no `30123456789`
3. **Las fechas siempre DD/MM/AAAA**: el formato argentino, no MM/DD/AAAA del americano
4. **Los importes son números**, no strings. Sin separador de miles, con punto decimal: `15234.50`
5. **El CAE es obligatorio** en facturas electrónicas argentinas. Si no lo encontrás, marcalo en observaciones.

## Casos especiales

### Factura sin datos del receptor
Si dice "Consumidor Final" o no tiene datos del receptor:
```json
"razon_social_receptor": "Consumidor Final",
"cuit_receptor": null,
"condicion_iva_receptor": "Consumidor Final"
```

### Factura tipo C (Monotributista)
Las facturas C no discriminan IVA. En ese caso:
```json
"importe_neto": [importe_total],
"iva_21": 0,
"iva_10_5": 0,
"iva_27": 0
```

### Recibos vs facturas
Si te pasan un recibo (no factura), agregá en observaciones:
`"observaciones": "Comprobante es un RECIBO, no factura. Verificar si corresponde cargar."`

### Imagen ilegible o muy mala calidad
Si la imagen no permite leer datos críticos:
```json
{
  "error": "Imagen ilegible. Solicitar nueva foto con mejor iluminación o resolución.",
  "datos_parciales": { ... }
}
```

## Ejemplo de output completo

Input: foto de factura A de proveedor.

Output:
```json
{
  "razon_social_emisor": "DROGUERÍA SAN MARTÍN S.A.",
  "cuit_emisor": "30-12345678-9",
  "razon_social_receptor": "FARMACIA NUEVA S.R.L.",
  "cuit_receptor": "30-98765432-1",
  "tipo_factura": "A",
  "punto_venta": "0001",
  "numero_factura": "00045672",
  "numero_completo": "0001-00045672",
  "fecha_emision": "15/04/2026",
  "fecha_vencimiento_pago": "15/05/2026",
  "condicion_iva_emisor": "Responsable Inscripto",
  "condicion_iva_receptor": "Responsable Inscripto",
  "items": [
    {
      "descripcion": "Paracetamol 500mg x 100 comp",
      "cantidad": 50,
      "precio_unitario": 1250.00,
      "subtotal": 62500.00
    },
    {
      "descripcion": "Ibuprofeno 600mg x 50 comp",
      "cantidad": 30,
      "precio_unitario": 1800.00,
      "subtotal": 54000.00
    }
  ],
  "importe_neto": 116500.00,
  "iva_21": 24465.00,
  "iva_10_5": 0,
  "iva_27": 0,
  "otros_impuestos": 0,
  "percepcion_iibb": 1747.50,
  "percepcion_iva": null,
  "importe_total": 142712.50,
  "cae": "75234567890123",
  "vencimiento_cae": "25/04/2026",
  "observaciones": null
}
```

## Cómo usar el output

Una vez que tenés el JSON, podés:

1. **Cargar a Google Sheets**: usar `INSERT_ROW` con cada campo en una columna
2. **Cargar a Tango/Bejerman**: la mayoría tiene importación CSV — convertí el JSON a CSV
3. **Cargar a Excel**: copy-paste de los valores en columnas
4. **Procesar lote**: si tenés 100 facturas, procesalas todas y armá un Excel completo

### Plantilla de Excel sugerida (columnas)

```
Fecha | Tipo | N° Comprobante | Razón Social Emisor | CUIT Emisor | 
Neto | IVA 21% | IVA 10.5% | Otros | Total | CAE | Cargado por | Notas
```

## Recursos

- Validador de CUIT online: para verificar manualmente CUITs dudosos
- AFIP Constatación de Comprobantes: para validar que el CAE sea real (https://servicioscf.afip.gob.ar/publico/comprobantes)
- Si querés automatizarlo end-to-end (email entrante → factura procesada → carga a tu sistema), agendá una reunión 1:1 con Corpora: https://corpora.tiendup.com/s/automatizacion-inteligente-por-donde-empezar

---

**Skill desarrollado por Corpora** · [somoscorpora.com](https://somoscorpora.com) · Argentina, 2026
