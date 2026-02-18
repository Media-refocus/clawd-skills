---
name: holded-api
description: Integración con Holded API para facturación, contactos y contabilidad. Usar para crear facturas, gestionar clientes y sincronizar datos contables desde aplicaciones externas.
---

# Holded API - Integración

## Descripción

Holded es un ERP cloud español que ofrece API REST para:
- **Contactos**: Clientes y proveedores
- **Documentos**: Facturas, presupuestos, albaranes
- **Productos**: Catálogo y stock
- **Pagos**: Control de cobros
- **Contabilidad**: Asientos y cuentas

**URL base**: `https://api.holded.com`

## Autenticación

```bash
# Header requerido en todas las peticiones
curl -H "key: TU_API_KEY" https://api.holded.com/api/invoices/v1/...
```

La API key se obtiene en: Holded → Configuración → API → Crear nueva key

## Endpoints Principales para Taller MVP

### 1. Contactos (Clientes)

```bash
# Listar contactos
GET /api/contacts/v1/contacts

# Crear contacto
POST /api/contacts/v1/contacts
{
  "name": "Nombre Cliente",
  "email": "cliente@email.com",
  "phone": "612345678",
  "vatNumber": "12345678A",
  "type": "client",  // client, provider, lead
  "address": "Calle Ejemplo 123",
  "city": "Madrid",
  "postalCode": "28001",
  "customFields": {
    "matricula": "1234ABC",
    "vehiculo": "Seat Ibiza 2020"
  }
}

# Obtener contacto por ID
GET /api/contacts/v1/contacts/{contactId}

# Actualizar contacto
PUT /api/contacts/v1/contacts/{contactId}

# Buscar por email/teléfono
GET /api/contacts/v1/contacts?email=cliente@email.com
```

### 2. Documentos (Facturas/Presupuestos)

```bash
# Listar facturas
GET /api/invoices/v1/documents/invoice

# Crear factura
POST /api/invoices/v1/documents/invoice
{
  "contactId": "contact_123",
  "desc": "Factura por reparación vehículo",
  "date": "2024-01-15",
  "dueDate": "2024-02-15",
  "items": [
    {
      "name": "Cambio de aceite",
      "desc": "Aceite 5W30 + filtro",
      "units": 1,
      "price": 45,
      "vat": 21
    },
    {
      "name": "Mano de obra",
      "desc": "30 minutos",
      "units": 0.5,
      "price": 40,
      "vat": 21
    }
  ],
  "notes": "Gracias por confiar en nosotros",
  "tags": ["taller", "mantenimiento"]
}

# Crear presupuesto (proforma)
POST /api/invoices/v1/documents/proforma
{
  "contactId": "contact_123",
  "desc": "Presupuesto reparación",
  "items": [...],
  "validUntil": "2024-02-15"
}

# Obtener PDF de documento
GET /api/invoices/v1/documents/invoice/{docId}/pdf

# Marcar como pagada
POST /api/invoices/v1/documents/invoice/{docId}/pay
{
  "amount": 100,
  "date": "2024-01-15",
  "paymentMethod": "card"
}

# Enviar por email
POST /api/invoices/v1/documents/invoice/{docId}/send
{
  "to": "cliente@email.com",
  "subject": "Tu factura",
  "message": "Adjunto encontrarás la factura..."
}
```

### 3. Productos/Servicios

```bash
# Listar productos
GET /api/invoices/v1/products

# Crear producto/servicio
POST /api/invoices/v1/products
{
  "name": "Mano de obra mecánica",
  "desc": "Hora de trabajo en taller",
  "price": 80,
  "vat": 21,
  "type": "service",
  "sku": "MO-001"
}
```

### 4. Pagos

```bash
# Listar pagos
GET /api/invoices/v1/payments

# Registrar pago
POST /api/invoices/v1/payments
{
  "contactId": "contact_123",
  "amount": 150,
  "date": "2024-01-15",
  "paymentMethod": "cash",
  "docId": "invoice_456"  // Opcional: vincular a factura
}
```

### 5. Cuentas Contables

```bash
# Listar cuentas
GET /api/accounting/v1/accounts

# Crear asiento
POST /api/accounting/v1/journalentries
{
  "date": "2024-01-15",
  "desc": "Venta servicios taller",
  "lines": [
    {
      "account": "43000000",  // Clientes
      "debit": 121
    },
    {
      "account": "70000000",  // Ventas servicios
      "credit": 100
    },
    {
      "account": "47700000",  // IVA repercutido
      "credit": 21
    }
  ]
}
```

## Integración con Taller MVP

### Flujo recomendado:

```
[Cliente nuevo en Taller] → [Crear contacto en Holded] → [Guardar holdedContactId]
         ↓
[Trabajo completado] → [Crear factura en Holded] → [Enviar PDF al cliente]
         ↓
[Pago recibido] → [Registrar pago en Holded] → [Actualizar estado en Taller]
```

### Estructura de datos en Taller MVP:

```typescript
// En src/lib/db.ts - añadir a tipos existentes

interface Cliente {
  // ... campos existentes
  holdedContactId?: string;  // ID del contacto en Holded
  syncedWithHolded?: boolean;
  lastSyncAt?: Date;
}

interface Factura {
  // ... campos existentes
  holdedInvoiceId?: string;  // ID de la factura en Holded
  holdedPdfUrl?: string;
}

interface Presupuesto {
  // ... campos existentes
  holdedProformaId?: string;  // ID del presupuesto en Holded
}
```

### Variables de entorno:

```env
# .env.local
HOLDED_API_KEY=hk_live_xxxxxxxxxxxxx
HOLDED_ENABLED=true
```

### Cliente API para Taller MVP:

```typescript
// src/lib/holded.ts

const HOLDED_BASE_URL = "https://api.holded.com";

async function holdedRequest(
  endpoint: string,
  options: RequestInit = {}
) {
  const apiKey = process.env.HOLDED_API_KEY;
  if (!apiKey) throw new Error("HOLDED_API_KEY no configurada");

  const response = await fetch(`${HOLDED_BASE_URL}${endpoint}`, {
    ...options,
    headers: {
      "key": apiKey,
      "Content-Type": "application/json",
      ...options.headers,
    },
  });

  if (!response.ok) {
    const error = await response.text();
    throw new Error(`Holded API error: ${error}`);
  }

  return response.json();
}

// Contactos
export async function crearContactoHolded(cliente: {
  nombre: string;
  telefono: string;
  email?: string;
  dni?: string;
}) {
  return holdedRequest("/api/contacts/v1/contacts", {
    method: "POST",
    body: JSON.stringify({
      name: cliente.nombre,
      phone: cliente.telefono,
      email: cliente.email,
      vatNumber: cliente.dni,
      type: "client",
    }),
  });
}

export async function buscarContactoPorTelefono(telefono: string) {
  const contactos = await holdedRequest(
    `/api/contacts/v1/contacts?phone=${telefono}`
  );
  return contactos[0] ?? null;
}

// Facturas
export async function crearFacturaHolded(data: {
  contactId: string;
  trabajo: string;
  items: Array<{
    nombre: string;
    cantidad: number;
    precio: number;
  }>;
}) {
  return holdedRequest("/api/invoices/v1/documents/invoice", {
    method: "POST",
    body: JSON.stringify({
      contactId: data.contactId,
      desc: data.trabajo,
      items: data.items.map((item) => ({
        name: item.nombre,
        units: item.cantidad,
        price: item.precio,
        vat: 21,
      })),
    }),
  });
}

export async function obtenerPdfFactura(invoiceId: string) {
  return holdedRequest(
    `/api/invoices/v1/documents/invoice/${invoiceId}/pdf`
  );
}

// Presupuestos
export async function crearPresupuestoHolded(data: {
  contactId: string;
  descripcion: string;
  items: Array<{ nombre: string; cantidad: number; precio: number }>;
  validoHasta?: string;
}) {
  return holdedRequest("/api/invoices/v1/documents/proforma", {
    method: "POST",
    body: JSON.stringify({
      contactId: data.contactId,
      desc: data.descripcion,
      validUntil: data.validoHasta,
      items: data.items.map((item) => ({
        name: item.nombre,
        units: item.cantidad,
        price: item.precio,
        vat: 21,
      })),
    }),
  });
}

// Pagos
export async function registrarPagoHolded(data: {
  invoiceId: string;
  cantidad: number;
  metodo: string;
}) {
  return holdedRequest(
    `/api/invoices/v1/documents/invoice/${data.invoiceId}/pay`,
    {
      method: "POST",
      body: JSON.stringify({
        amount: data.cantidad,
        paymentMethod: data.metodo,
      }),
    }
  );
}
```

## Webhooks de Holded

Holded puede enviar webhooks cuando ocurren eventos:

```typescript
// src/app/api/holded/webhook/route.ts

export async function POST(request: Request) {
  const payload = await request.json();

  switch (payload.event) {
    case "invoice.paid":
      // Actualizar estado de factura en Taller
      await actualizarEstadoFactura(payload.data.id, "pagada");
      break;
    case "contact.created":
      // Sincronizar nuevo contacto
      break;
  }

  return Response.json({ received: true });
}
```

### Eventos disponibles:
- `invoice.created`
- `invoice.paid`
- `invoice.sent`
- `proforma.accepted`
- `proforma.rejected`
- `contact.created`
- `contact.updated`
- `payment.received`

## Rate Limits

- **Límite**: 100 peticiones/minuto
- **Retry**: Implementar backoff exponencial si se recibe 429

## Errores Comunes

| Código | Significado | Solución |
|--------|-------------|----------|
| 401 | API key inválida | Verificar HOLDED_API_KEY |
| 404 | Recurso no encontrado | Verificar IDs |
| 422 | Datos inválidos | Revisar formato del body |
| 429 | Rate limit excedido | Esperar y reintentar |

## Beneficios para Taller MVP

1. **Sin desarrollo de facturación**: Holded ya tiene todo legalmente correcto
2. **Contabilidad automática**: Cada factura genera asientos
3. **PDFs profesionales**: Plantillas personalizables
4. **Envío automático**: Email al cliente con un click
5. **Control de pagos**: Seguimiento de cobros pendientes
6. **Integración bancaria**: Conciliación automática
7. **Reporting**: Informes fiscales y contables

## Referencias

- Documentación API: https://developers.holded.com/
- Postman Collection: https://www.postman.com/holded/workspace/holded-public-api
- Status API: https://status.holded.com/
