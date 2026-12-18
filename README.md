# AguaCerca — Prototipo

Prototipo web de **AguaCerca**, una app de abastecimiento de agua potable que conecta a pobladores con distribuidores.

Es un único archivo `index.html` (HTML + CSS + JavaScript), sin dependencias ni backend. Los datos viven solo en memoria: se pierden al recargar la página.

## Cómo usarlo

Abre `index.html` en cualquier navegador. Para probar rápido, en Acceso pulsa **"Cargar datos ejemplo poblador"** o **"Cargar datos ejemplo distribuidor"**.

## Pantallas

| Pantalla | Qué hace |
|---|---|
| Acceso | Ingreso como poblador o distribuidor, o carga de datos de ejemplo |
| Inicio | Estado de la última solicitud, consumo estimado y recomendaciones |
| Perfil | Dirección, integrantes de la familia y consumo diario |
| Pedidos | Cálculo del importe y pago adelantado simulado |
| Negocio | Tarifas, capacidad del camión e indicadores del distribuidor |
| Reportes | Litros, facturación y solicitudes por periodo, estado y zona; exportar a PDF |

La pantalla de operación (validar pagos, ruta del día, historial) se abre al cargar los datos de ejemplo del distribuidor.

## Limitaciones del prototipo

- Sin persistencia ni servidor: todo es simulado (pagos, correos, rutas).
- Tarifas y datos de ejemplo.
