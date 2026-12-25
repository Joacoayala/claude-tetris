---
name: clima
description: Consulta el clima actual y el pronóstico de una ciudad con Open-Meteo. Usar cuando el usuario pregunte por el clima, el tiempo, la temperatura, la lluvia, el viento o el índice UV, o si necesita paraguas o abrigo.
argument-hint: "[ciudad]"
---

# Clima

Ciudad pedida: $ARGUMENTS

## Ubicación por defecto

Si no se indica ciudad, usar esta y saltar el paso 1:

- Santiago, Chile: latitud -33.45, longitud -70.65

## Pasos

1. Obtener las coordenadas de la ciudad. Buscar solo el nombre, sin país ni región, entre comillas y con los caracteres especiales del shell escapados:

   ```bash
   curl -sS --max-time 15 -G https://geocoding-api.open-meteo.com/v1/search --data-urlencode "name=CIUDAD" -d count=5 -d language=es
   ```

   - Si el usuario mencionó país o región, elegir el resultado que coincida (`country`, `admin1`). Si no, usar el primero.
   - Si no hay `results`, decir que no se encontró la ciudad y pedir otra. No inventar coordenadas.

2. Consultar el clima, reemplazando LAT y LON:

   ```bash
   curl -sS --max-time 15 -G https://api.open-meteo.com/v1/forecast -d latitude=LAT -d longitude=LON -d timezone=auto -d forecast_days=3 -d current=temperature_2m,apparent_temperature,relative_humidity_2m,precipitation,weather_code,wind_speed_10m -d daily=weather_code,temperature_2m_max,temperature_2m_min,precipitation_probability_max,uv_index_max
   ```

   Si piden más días, subir `forecast_days` (máximo 16).

3. Responder en español y en pocas líneas:
   - Ciudad, región y país, con la hora local del dato (`current.time`).
   - Ahora: estado, temperatura, sensación térmica, humedad y viento.
   - Una tabla con los próximos días: estado, mínima, máxima, probabilidad de lluvia e índice UV.
   - Si preguntaron algo concreto (por ejemplo, "¿llevo paraguas?"), contestar eso primero.

Si la consulta falla, mostrar el error. Nunca dar datos del clima de memoria.

## Códigos de estado (weather_code)

| Código | Estado |
| --- | --- |
| 0 | Despejado |
| 1 | Mayormente despejado |
| 2 | Parcialmente nublado |
| 3 | Nublado |
| 45, 48 | Niebla |
| 51, 53, 55 | Llovizna |
| 56, 57 | Llovizna helada |
| 61, 63, 65 | Lluvia débil, moderada, fuerte |
| 66, 67 | Lluvia helada |
| 71, 73, 75, 77 | Nieve |
| 80, 81, 82 | Chubascos |
| 85, 86 | Chubascos de nieve |
| 95 | Tormenta eléctrica |
| 96, 99 | Tormenta con granizo |
