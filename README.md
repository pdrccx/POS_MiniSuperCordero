# POS Mini Super Cordero

Punto de venta para la tienda de mi familia en Zacatecas. Lo usan a diario mi mamá y mi hermana, que no tenían experiencia con computadoras, así que todo está pensado para que se use sin explicaciones: escanear, cobrar y listo.

## Qué hace

- **Ventas** con lector de código de barras, cobro de contado, a crédito (fiado) o mitad y mitad, y ticket.
- **Deudores**: perfil de cada cliente, abonos, pago completo y gráficas de quién debe cuánto.
- **Historial** de ventas con cancelaciones.
- **Catálogo** de productos y resumen del día por turno.
- **Respaldo** de la base de datos con un botón ("Guardar copia").

## Tecnologías

Node.js, Express 5, SQLite (better-sqlite3), HTML, CSS y JavaScript sin frameworks.

## Cómo correrlo

En Windows, doble clic a `arrancar.bat`. La primera vez instala Node.js y las dependencias solo, y abre el sistema en `http://localhost:3000`.

Manual:

```
npm install
npm start
```

`actualizar.bat` descarga la versión nueva sin tocar `database/tienda.db`, donde viven las ventas y las deudas. Las instrucciones para la tienda están en [LEEME.txt](LEEME.txt).

## Estructura

```
server.js        servidor Express
routes/          API: productos, ventas, clientes, historial, gráficas
database/        conexión a SQLite y datos de prueba
public/          pantallas (HTML + JS por pantalla)
```

## Cómo lo hice

Por fases, revisando cada una con quienes lo usan antes de seguir. Lo construí con ayuda de herramientas de IA, revisando y probando cada cambio en la tienda real.
