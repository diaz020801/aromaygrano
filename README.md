# Aroma & Grano

Aplicación móvil de comandas para una cafetería (mesero → cocina), desarrollada en Kotlin con Jetpack Compose y Material Design 3.

Curso: Desarrollo de Aplicaciones Móviles II · UNAMAD 2026-II
Autor: Diaz Ancco, Jorge Antonio

## Funciones principales
- Puestos de trabajo: mesero, cocina y administrador (con PIN).
- Comandas con notas, pedidos adicionales, monitor de cocina con avisos y productos agotados.
- Carta, mesas y resumen del día administrables desde la app.
- Precios con IGV incluido y caja con método de pago y cálculo de vuelto.
- Sincronización entre celulares con un servidor propio (Python) publicado con Cloudflare Tunnel.

## Contenido
- `2_Codigo_Fuente_AromaGrano.zip`: código fuente completo del proyecto de Android Studio, junto con el servidor de comandas (`servidor/`) y los scripts de documentación.

## Cómo abrirlo
1. Descomprimir el ZIP.
2. Abrir la carpeta `aroma_grano` en Android Studio y ejecutar la app.
3. Opcional, para sincronizar varios celulares: `.\servidor\iniciar.ps1 -Apk` (requiere Python y cloudflared).
