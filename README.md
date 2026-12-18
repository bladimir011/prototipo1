# AguaCerca — Prototipo

Prototipo web de **AguaCerca**, una app de abastecimiento de agua potable que conecta a pobladores con distribuidores.

Es un único archivo `index.html` (HTML + CSS + JavaScript), sin dependencias ni backend. Los datos viven solo en memoria: se pierden al recargar la página.

## Cómo usarlo

Abre `index.html` en cualquier navegador. Para probar rápido, pulsa **"Cargar datos de ejemplo"**.

## Pantallas

| Pantalla | Qué hace |
|---|---|
| Acceso | Ingreso como poblador o distribuidor |
| Inicio | Resumen de solicitudes y accesos rápidos según el rol |
| Solicitud | Datos del hogar, cálculo del total y registro del pago |
| Operación | Validación de pagos, ruta simulada y registro de entregas |
| Tarifas | Precios por litro y servicios, capacidad del camión |
| Reportes | Litros, facturación y entregas por periodo; exportar a PDF |

## Limitaciones del prototipo

- Sin persistencia ni servidor: todo es simulado (pagos, correos, rutas).
- Tarifas y datos de ejemplo.
