# Prompt: Integración RooterValis → Netlify Function para Chatbot WhatsApp

## Contexto

Estás armando el backend de un chatbot de WhatsApp para **Timbres y Sellos Saldías** usando **Kapso** (plataforma WhatsApp para developers). El chatbot necesita datos de productos, precios y FAQs que ya están cargados en una **sheet de RooterValis**.

## Arquitectura

```
Kapso (WhatsApp chatbot)
  → Webhook HTTP → Netlify Function (serverless)
    → GET https://api.rootervalis.com/api/spreadsheets/:id/data
      → RooterValis lee la sheet de CockroachDB
      → Devuelve las celdas como JSON
    → Netlify Function formatea la data
  → Kapso recibe la respuesta y la usa en el chat
```

## Datos de la sheet

- **Spreadsheet ID**: `c048f7a4-3770-47ee-9ed7-9553bd4b45be`
- **Título**: "Catálogo Kapso - Chatbot WhatsApp"
- **Contenido**: 29 variantes de productos + 35 FAQs
- **Columnas esperadas** (verificar en la response real): producto, precio, stock, categoría, descripción, etc.

## Endpoint de RooterValis

```
GET https://api.rootervalis.com/api/spreadsheets/:id/data
```

### Headers requeridos

```
X-API-Key: rv_<tu-api-key>
```

> **NOTA**: RooterValis ya tiene API keys propias. Generá una desde la UI con `POST /api/keys` y usala como `X-API-Key`. Más abajo están los detalles.

### Query params opcionales

- `sheetId=<uuid>` — para elegir una tab específica (si no se pasa, toma la primera)

### Response esperada

```json
{
  "id": "c048f7a4-...",
  "title": "Catálogo Kapso - Chatbot WhatsApp",
  "sheets": [
    { "id": "uuid", "name": "Sheet1", "position": 0 }
  ],
  "activeSheetId": "uuid",
  "cells": [
    { "row": 0, "col": 0, "value": "Producto", "formula": null, "format": null },
    { "row": 0, "col": 1, "value": "Precio", "formula": null, "format": null },
    { "row": 0, "col": 2, "value": "Stock", "formula": null, "format": null },
    { "row": 1, "col": 0, "value": "Sello Personalizado 3cm", "formula": null, "format": null },
    { "row": 1, "col": 1, "value": "$2500", "formula": null, "format": null },
    { "row": 1, "col": 2, "value": "15", "formula": null, "format": null }
  ],
  "merges": [],
  "colWidths": {},
  "rowHeights": {}
}
```

Las celdas vienen como lista plana (sparse). La fila 0 suele ser el header. El `value` es string o number.

## Lo que tenés que armar

### Netlify Function

Una function serverless que:

1. **Reciba requests** de Kapso (POST o GET, según configure el webhook)
2. **Llame a la API de RooterValis** para obtener la sheet
3. **Formatee la data** en un JSON que Kapso pueda usar para armar respuestas
4. **Devuelva** la respuesta formateada

### Estructura sugerida

```
tyss/
  netlify/
    functions/
      catalogo.ts    ← la function
  netlify.toml       ← config de Netlify (si no existe)
```

### Environment variables necesarias en Netlify

```
ROOTERVALIS_API_KEY=rv_xxxxx...
```

### Cómo generar la API key

Desde RooterValis (UI o curl):

```bash
# 1. Login para obtener un token
POST /api/auth/login
{ "email": "tu@email.com", "password": "tu-password" }
# → { "accessToken": "eyJ..." }

# 2. Generar API key
POST /api/keys
Authorization: Bearer eyJ...
{ "workspaceId": "<workspace-id>", "name": "Kapso Chatbot" }
# → { "key": "rv_a1b2c3d4...", "_warning": "Guardá esta key. No se va a mostrar de nuevo." }

# 3. Copiar la key y pegarla como ROOTERVALIS_API_KEY en Netlify
```

### Lógica de la function

```typescript
// Pseudocódigo — adaptá a tu stack

export default async (req, context) => {
  // 1. Llamar a RooterValis
  const res = await fetch(
    'https://api.rootervalis.com/api/spreadsheets/c048f7a4-3770-47ee-9ed7-9553bd4b45be/data',
    {
      headers: {
        'X-API-Key': process.env.ROOTERVALIS_API_KEY
      }
    }
  );
  const data = await res.json();

  // 2. Parsear cells → array de objetos
  //    La fila 0 son los headers, el resto son datos
  const headers = data.cells
    .filter(c => c.row === 0)
    .sort((a, b) => a.col - b.col)
    .map(c => c.value);

  const rows = data.cells
    .filter(c => c.row > 0)
    .reduce((acc, cell) => {
      if (!acc[cell.row]) acc[cell.row] = {};
      acc[cell.row][headers[cell.col]] = cell.value;
      return acc;
    }, {});

  const productos = Object.values(rows);

  // 3. Formatear para Kapso (ej: buscar por categoría, precio, etc.)
  //    Esto depende de cómo Kapso consuma la data
  return new Response(JSON.stringify({ productos }), {
    headers: { 'Content-Type': 'application/json' }
  });
};
```

## Lo que NO tenés que hacer

- No toques el codebase de RooterValis (estoy armando el endpoint de API keys por separado)
- No instales SDKs de Supabase en la function — solo es un HTTP GET con un Bearer token
- No hardcodees el service role key — usá env vars

## Estado

✅ API keys ya disponibles en RooterValis (commits a0a7b2d y 955bb21).
- `POST /api/keys` — generar key (se muestra una sola vez)
- `GET /api/keys` — listar keys del usuario
- `DELETE /api/keys/:id` — revocar key
- `authenticate()` acepta `X-API-Key` header
- Formato: `rv_` + 32 hex chars, hasheada con SHA-256

## Preguntas que debés resolver

1. ¿Kapso llama por POST o GET al webhook?
2. ¿Qué formato espera Kapso en la response? (¿texto plano, JSON con campos específicos?)
3. ¿Necesitás buscar productos por nombre/categoría, o devolver todo el catálogo?
4. ¿Las FAQs van en el mismo endpoint o en otro separado?
