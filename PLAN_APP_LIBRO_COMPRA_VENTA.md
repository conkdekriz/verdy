# Plan base para app web interna de Libro de Compra y Venta (PHP + MVC)

## 1) Objetivo del sistema
Construir una aplicación interna, modular y escalable para gestionar documentos tributarios/comerciales, iniciando por documentos de venta:

- Factura
- Nota de crédito
- Nota de débito
- Boleta
- Canje

El diseño debe permitir extender fácilmente a:

- Documentos de compra
- Hojas de ruta
- Despacho/logística
- Reportería tributaria y operativa

---

## 2) Stack sugerido (práctico y mantenible)

### Backend
- **PHP 8.3+**
- **Framework MVC recomendado:** Laravel (por ecosistema, migraciones, colas, autenticación, pruebas)
- Alternativa liviana: Symfony o CodeIgniter 4

### Base de datos
- **PostgreSQL 15+** (ideal para escalabilidad y reportes)
- Alternativa: MySQL 8 (si equipo ya tiene experiencia)

### Frontend interno
- Blade + Tailwind (rápido para sistema interno)
- Opcional progresivo: Vue/React por módulos complejos

### Infraestructura inicial
- Nginx + PHP-FPM
- Deploy por **SFTP** a servidor interno
- Backups diarios de DB + versionado SQL/migraciones en Git

---

## 3) Diseño modular (dominios)
Separar por módulos desde el inicio:

1. **Core**
   - Usuarios, roles, permisos
   - Auditoría
   - Parámetros globales

2. **Terceros**
   - Clientes
   - Proveedores
   - Sucursales

3. **Documentos de Venta (fase 1)**
   - Encabezado + detalles por ítem
   - Flujo: borrador, emitido, anulado
   - Referencias entre documentos (ej. NC sobre factura)

4. **Inventario (fase 2)**
   - Productos/servicios
   - Stock (si aplica)

5. **Compras (fase 3)**
   - Facturas/boletas de compra
   - Libros de compra

6. **Ruta y despacho (fase 4)**
   - Hojas de ruta
   - Asignación a vehículos/conductores
   - Estado de entrega

7. **Reportes (transversal)**
   - Libro venta/compra por período
   - Resumen por tipo de documento
   - Exportaciones CSV/Excel/PDF

---

## 4) Modelo de datos escalable (base)

> Recomendación clave: usar una tabla `documents` genérica para todos los tipos de documento, y tablas de apoyo por especialización.

### 4.1 Tablas principales

#### `organizations`
- `id` (PK)
- `name`
- `tax_id`
- `status`
- timestamps

#### `users`
- `id` (PK)
- `organization_id` (FK)
- `name`
- `email` (único)
- `password_hash`
- `status`
- timestamps

#### `roles`
- `id` (PK)
- `organization_id` (FK)
- `name`

#### `user_roles`
- `user_id` (FK)
- `role_id` (FK)
- PK compuesta (`user_id`, `role_id`)

#### `permissions`
- `id` (PK)
- `code` (ej. `sales_document.create`)
- `name`

#### `role_permissions`
- `role_id` (FK)
- `permission_id` (FK)
- PK compuesta

#### `parties` (clientes/proveedores)
- `id` (PK)
- `organization_id` (FK)
- `party_type` (`customer`, `supplier`, `both`)
- `tax_id`
- `legal_name`
- `trade_name`
- `email`
- `phone`
- `address`
- `status`
- timestamps

#### `document_types`
Catálogo parametrizable:
- `id` (PK)
- `code` (`INV`, `CRN`, `DBN`, `TKT`, `EXC`)
- `name`
- `direction` (`sale`, `purchase`)
- `affects_stock` (bool)
- `is_fiscal` (bool)
- `active`

#### `document_series`
- `id` (PK)
- `organization_id` (FK)
- `document_type_id` (FK)
- `series`
- `next_number`
- `active`

#### `documents`
Tabla núcleo:
- `id` (PK)
- `organization_id` (FK)
- `document_type_id` (FK)
- `series_id` (FK nullable)
- `number`
- `full_number` (ej. `F001-000123`)
- `issue_date`
- `due_date` (nullable)
- `party_id` (FK a `parties`)
- `currency_code` (ej. `CLP`, `USD`)
- `exchange_rate` (nullable)
- `status` (`draft`, `issued`, `voided`)
- `subtotal`
- `discount_total`
- `tax_total`
- `grand_total`
- `notes`
- `metadata` (JSONB para extensiones futuras)
- `created_by`, `updated_by` (FK users)
- timestamps

Índices sugeridos:
- único: (`organization_id`, `document_type_id`, `full_number`)
- índice: (`organization_id`, `issue_date`)
- índice: (`organization_id`, `status`)

#### `document_items`
- `id` (PK)
- `document_id` (FK)
- `line_number`
- `item_code`
- `description`
- `unit`
- `quantity`
- `unit_price`
- `discount_percent`
- `discount_amount`
- `tax_percent`
- `tax_amount`
- `line_subtotal`
- `line_total`
- `metadata` (JSONB)

#### `document_relations`
Para enlazar NC/ND/Canje con documentos base:
- `id` (PK)
- `from_document_id` (FK)
- `to_document_id` (FK)
- `relation_type` (`credit_of`, `debit_of`, `exchange_of`, `references`)
- `amount_applied`
- `notes`

#### `payments`
- `id` (PK)
- `organization_id` (FK)
- `document_id` (FK)
- `payment_method`
- `payment_date`
- `amount`
- `reference`
- `status`

#### `audit_logs`
- `id` (PK)
- `organization_id` (FK)
- `user_id` (FK)
- `entity`
- `entity_id`
- `action` (`create`, `update`, `delete`, `void`, `restore`)
- `before_data` (JSONB)
- `after_data` (JSONB)
- `ip_address`
- `created_at`

---

## 5) Reglas funcionales clave (fase documentos de venta)

1. **Edición controlada:**
   - `draft`: editable/eliminable
   - `issued`: no editable (solo anulación con trazabilidad)
   - `voided`: no eliminable, solo visible para auditoría

2. **Numeración segura:**
   - Consecutivo por tipo + serie
   - Evitar huecos por concurrencia (transacción + lock)

3. **Canje:**
   - Registrar relación explícita entre documento origen y destino
   - Guardar montos aplicados

4. **Notas de crédito y débito:**
   - Deben referenciar documento origen
   - Validar que el monto no exceda reglas del negocio

5. **Eliminación real vs lógica:**
   - Recomendado: soft delete solo en borradores
   - Emitidos/anulados con historial permanente

---

## 6) API/Controladores MVC sugeridos (fase 1)

- `SalesDocumentController`
  - `index` (listar con filtros)
  - `create` / `store`
  - `show`
  - `edit` / `update` (solo draft)
  - `destroy` (solo draft)
  - `issue` (emitir)
  - `void` (anular)

- `SalesDocumentTypeController`
  - gestión de tipos y series

- `SalesDocumentRelationController`
  - crear relación NC/ND/Canje

Filtros recomendados en listado:
- rango de fecha
- tipo documento
- estado
- cliente
- texto libre por número/razón social

---

## 7) Roadmap por iteraciones

### Iteración 1 (2-3 semanas)
- Autenticación básica
- Roles/permisos básicos
- CRUD documentos de venta (factura, boleta)
- Emisión y anulación
- Listado con filtros
- Auditoría básica

### Iteración 2 (2 semanas)
- Nota de crédito / débito
- Canje + relaciones entre documentos
- Validaciones de negocio más estrictas
- Exportación CSV

### Iteración 3 (2-3 semanas)
- Reportes libro de venta
- Cierre mensual por período
- Performance (índices, paginación robusta)

### Iteración 4+
- Compras
- Inventario
- Hojas de ruta y despacho

---

## 8) Prompts listos para Windsurf (desarrollo por partes)

> Puedes copiar/pegar estos prompts en Windsurf para construir módulo por módulo.

### Prompt 1: Estructura base y migraciones
"Actúa como arquitecto senior PHP/Laravel. Genera la estructura inicial modular para un sistema interno de libro compra/venta. Crea migraciones para: organizations, users, roles, permissions, role_permissions, user_roles, parties, document_types, document_series, documents, document_items, document_relations, payments, audit_logs. Usa PostgreSQL, claves foráneas, índices y soft deletes donde aplique. Incluye seeders de tipos de documento: factura, nota de crédito, nota de débito, boleta y canje."

### Prompt 2: CRUD documentos de venta
"Genera un módulo MVC para documentos de venta con: listar, crear, editar, eliminar (solo draft), emitir y anular. Implementa validaciones de negocio, transacciones y auditoría en cada operación. El documento debe guardar encabezado y detalle de ítems, recalculando subtotal, impuesto y total en backend."

### Prompt 3: Numeración concurrente segura
"Implementa un servicio `DocumentNumberService` que asigne correlativos por serie y tipo de documento bajo concurrencia, usando bloqueo de fila (`SELECT ... FOR UPDATE`) dentro de transacción. Debe retornar `full_number` con formato configurable (ej. F001-000123). Agrega pruebas de concurrencia simulada."

### Prompt 4: Relaciones NC/ND/Canje
"Implementa el módulo de relaciones de documentos (credit_of, debit_of, exchange_of). Al crear una nota de crédito/débito o canje, obliga a seleccionar documento origen y valida montos aplicados. Crea endpoints, políticas de permisos y pruebas feature."

### Prompt 5: UI operativa interna
"Crea vistas Blade para operadores administrativos con formularios simples y tabla de listado con filtros por fecha, tipo, estado y cliente. Añade acciones rápidas: emitir, anular, duplicar borrador. Prioriza usabilidad y velocidad de captura de datos."

### Prompt 6: Deploy por SFTP
"Genera una guía de despliegue por SFTP para entorno productivo: estructura de carpetas, variables de entorno, permisos, migraciones, rollback y checklist post-deploy. Incluye script bash para empaquetar release y excluir archivos innecesarios."

---

## 9) Preguntas abiertas para definir contigo
Para avanzar de forma ordenada, confirma:

1. ¿País/regulación tributaria principal?
2. ¿Moneda única o múltiples monedas?
3. ¿Necesitas integración con facturación electrónica ahora o después?
4. ¿Control de stock desde fase 1 o más adelante?
5. ¿Qué perfiles de usuario tendrás (admin, operador, auditor, etc.)?
6. ¿Se requiere aprobación antes de emitir documentos?
7. ¿Qué volumen estimado mensual de documentos manejarán?

---

## 10) Recomendaciones finales
- Inicia con **núcleo sólido de datos + auditoría**.
- Evita tablas separadas por tipo de documento al inicio; usa tipo parametrizable.
- Protege consistencia con transacciones y reglas de estado.
- Diseña para reportes desde el día 1 (índices y campos normalizados).
- Mantén la capa de negocio en servicios, no en controladores.
