# Potencia en banco de bomba

Herramienta web para medir **par, velocidad y potencia en el eje** en un banco de pruebas de bombas, leyendo directamente los puertos serie de:

- **Binsfeld TorqueTrak 10K** (receptor RX10K): salida digital RS-232, 115200 baudios, 2400 muestras/s (tramas `SOH · lo · hi · CR`, entero de 16 bits = mV de la salida).
- **Monarch ACT-3X** (tacómetro de panel con opción USB o RS232): comandos ASCII `@D3` (sondeo de la última medida) o `@D1` (flujo del valor de pantalla).

**Abrir la app:** https://oscarvib.github.io/banco-bomba/

## Requisitos

- Chrome o Edge de escritorio (usa la API **Web Serial**).
- Adaptador USB-RS232 para el RX10K (y para el ACT-3X si es la versión RS232).
- La opción Ethernet del ACT-3X **no** sirve: un navegador no puede abrir sockets TCP.

## Funciones

- Calibración del par por geometría del eje (Apéndice B1 del manual del TT10K) o por factor directo en kN·m/V; valores esperados de los shunts REF1/REF2; tara por software.
- Lecturas promediadas con σ, gráficos de par, rpm y potencia.
- Registro continuo a 20 Hz y captura de puntos de ensayo promediados, con Q y Δp para obtener potencia hidráulica y rendimiento.
- Curvas características de la bomba (H–Q, η–Q, P–Q) a velocidad de referencia por leyes de semejanza, con ajuste, BEP y punto garantizado; exportación a PNG y CSV.
- Exportación a CSV (separador `;`, coma o punto decimal).
- Guardar y abrir configuraciones de medida (fichero `.json` o en el navegador).
- Manual integrado (botón «Manual»): técnicas de medida del par y la velocidad, calibración, incertidumbre, conexionado y procedimiento de ensayo; imprimible.
- Panel de configuración plegable (Ctrl+B) y tema claro u oscuro.
- Modo simulación para probar sin equipos.
- Instalable como app con icono y funciona sin conexión.

## Puesta en marcha

1. ACT-3X en modo RPM (1 pulso/vuelta) o SCALE = 60/N; puerta STD; baudios iguales a los de la página.
2. RX10K: AutoZero con el eje parado; no conectar a la vez la salida analógica y el puerto serie a equipos con masa (lazos de masa).
3. Conectar cada puerto desde la página, hacer la tara y medir.
