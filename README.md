# Analizador de Backtest (MT5)

Página web de un solo archivo que lee el reporte HTML del Strategy Tester de MetaTrader 5 y muestra:
métricas (beneficio, profit factor, drawdown, rachas), curva de balance, resultados por mes,
compras vs ventas y un simulador de cuenta de fondeo.

Todo se calcula en el navegador; el reporte no se sube a ningún servidor.

## Usar
1. Abre `index.html` con doble clic (o publícalo en GitHub Pages / Netlify).
2. En MT5: Strategy Tester > pestaña Backtest > clic derecho > Report > HTML.
3. Arrastra el archivo a la página. Para probar: `ejemplos/reporte_ejemplo.html` (datos sintéticos).

## Límites
Usa solo operaciones cerradas (no ve caídas flotantes). Un backtest no garantiza resultados futuros.
