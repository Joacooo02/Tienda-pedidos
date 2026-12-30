# Pedidos online con control de stock

Página de pedidos para un comercio, conectada a Google Sheets con n8n y gestionada desde una app de AppSheet.

> Proyecto de demostración: la tienda, los productos y los clientes son inventados.

## Qué hace

- Muestra productos, precios y stock actualizados desde Google Sheets.
- Arma el pedido, calcula el total y permite pagar en el local.
- Guarda el pedido en la hoja y avisa al dueño por email.
- El dueño lo gestiona desde el celular con AppSheet.

## Cómo funciona

```
Página web → n8n → Google Sheets → AppSheet
              └──→ aviso por email
```

El total y el stock se calculan en n8n con los datos de la hoja. No se usan los precios que manda el navegador, para que nadie pueda modificarlos.

## Archivos

| Archivo | Contenido |
|---|---|
| `index.html` | Página de pedidos (HTML, CSS y JavaScript, sin librerías) |
| `n8n-tienda-web.json` | Flujo de n8n para importar, sin credenciales |
| `datos_demo.xlsx` | Datos de ejemplo |

## Instalación

1. Subí `datos_demo.xlsx` a Google Drive y guardalo como hoja de cálculo de Google.
2. En la pestaña `Pedidos`, agregá las columnas `Total` (F1) y `Pago` (G1).
3. Importá `n8n-tienda-web.json` en n8n, elegí tus credenciales y la hoja, y publicá el flujo.
4. En `index.html`, poné la dirección de tu n8n en `N8N_URL`. Si la dejás vacía, funciona en modo demo.

## Limitaciones

- El pago online todavía no está disponible.
- Un pedido no descuenta stock hasta que se registra la salida.
