# Formato de datos del panel

Todos los archivos van en `datos/`, en UTF-8. Las horas están en hora de Chile (America/Santiago). Las fechas completas usan ISO 8601 con desfase, por ejemplo `2026-12-03T12:43:00-03:00`.

## 1. Briefing: `datos/AAAA-MM-DD_HHMM.json`

```json
{
  "version": 2,
  "id": "2026-12-03_1243",
  "fecha": "2026-12-03",
  "hora": "12:43",
  "generado": "2026-12-03T12:43:00-03:00",
  "titulo": "Pánico cuántico y Fed subiendo",
  "resumen": "Frase de qué está pasando (1–2 oraciones).",
  "alarma_noticias": [
    {
      "titular": "EE.UU. advierte sobre fallas de cifrado; BTC cae 10%",
      "hora": "2026-12-03T11:55:00-03:00",
      "fuentes": ["CoinDesk 04:28", "BBC 11:55"]
    }
  ],
  "critico_faltante": {
    "calendario": [],
    "ballenas": ["Flujos de ETF de BTC del último día hábil: NO VERIFICADO"],
    "noticias": []
  },
  "eventos_rojos": [
    {
      "fecha": "2026-12-04",
      "hora": "10:30",
      "inicio": "2026-12-04T10:30:00-03:00",
      "evento": "Empleos nuevos (NFP)",
      "previo": "165K",
      "forecast": "92K",
      "real": ""
    }
  ],
  "horarios": [
    {
      "hora": "Vie 04-12 10:30",
      "inicio": "2026-12-04T10:30:00-03:00",
      "evento": "Empleos nuevos (NFP)",
      "nota": "Previo 165K, forecast 92K"
    }
  ],
  "agentes": {
    "calendario": { "estado": "listo", "hora": "12:42", "resumen": "…", "fuentes": ["…"], "detalle": "markdown completo" },
    "tecnico":    { "…": "…" },
    "ballenas":   { "…": "…" },
    "noticias":   { "…": "…" },
    "jefe":       { "…": "el informe completo del día en markdown" }
  },
  "contradicciones": ["texto"],
  "escenarios": [
    {
      "activo": "BTC",
      "precio_referencia": "54.130 USDT (Binance, 12:42)",
      "alza": ["factor"],
      "baja": ["factor"],
      "confirmaciones": [ { "escenario": "Sigue la caída", "senales": "niveles o eventos" } ]
    }
  ],
  "no_verificados": ["texto"]
}
```

Campos:

- `titulo`: titular del día, 40 caracteres como máximo, sin etiquetas de riesgo. Se muestra en la lista de briefings anteriores. `resumen`: 1–2 oraciones.
- `critico_faltante`: listas por puesto (`calendario`, `ballenas`, `noticias`) con los datos **críticos** que faltan. Solo cuentan: el dato real de una noticia roja ya publicada (calendario), los flujos de ETF de BTC del último día hábil (ballenas) y que fallen dos o más canales RSS de `scripts/noticias.py` (noticias). Si una lista tiene algo, el letrero de ese puesto muestra "revisar" y punto amarillo. Los demás datos sin verificar se ven solo dentro de la hoja de cada agente.
- `alarma_noticias`: noticias mundiales de **alto impacto** que el agente de noticias marcó y que están **confirmadas por dos fuentes**. `hora` es la hora de la noticia (ISO con desfase). Si no hay, va `[]`. Si una noticia tiene menos de 3 horas, la luz de alarma del panel se pone roja.
- `eventos_rojos`: **todas** las noticias rojas (alto impacto) de EE.UU. de la semana según `scripts/calendario.py`, incluidas las que ya pasaron. `inicio` es obligatorio (ISO con desfase); `fecha` y `hora` son la misma hora escrita para personas. `real` va vacío si aún no sale o no se verificó.
- `horarios[].inicio` es opcional. Si está, el panel lo usa para mostrar el próximo horario a vigilar.
- `agentes.*.estado`: `listo` (todo verificado), `parcial` (hay datos sin verificar) o `falló`.
- `agentes.*.resumen`: de 1 a 3 frases cortas, sin jerga.
- `agentes.*.detalle`: el trabajo **completo** del agente en markdown, con fuentes y horas. No se resume.
- `agentes.*.fuentes`: lista corta de fuentes con su hora.
- Ya no se usa `semaforo`.

### Pizarra

Muestra solo la próxima noticia de `eventos_rojos` con su cuenta regresiva y, debajo, el titular más reciente de `alarma_noticias`. Si no hay ninguna de las dos cosas: "Sin alertas por ahora".

### Punto de estado de cada letrero

Azul: trabajando. Rojo: falló. Amarillo con "revisar": hay algo en `critico_faltante` de ese puesto. Verde: en cualquier otro caso (aunque el estado sea `parcial`).

### Luz de alarma (se calcula en el navegador, con la hora de Chile)

- **Apagada**: no hay eventos importantes.
- **Ámbar**: hay un evento de `eventos_rojos` en menos de 60 minutos. Muestra cuenta regresiva en vivo.
- **Roja parpadeando**: desde el `inicio` de un evento rojo hasta 30 minutos después, o si hay una noticia en `alarma_noticias` con `hora` en las últimas 3 horas.

La alarma siempre usa el briefing más reciente, aunque se esté mirando uno anterior.

## 2. Índice: `datos/indice.json`

Va del más nuevo al más antiguo y guarda como máximo 60 briefings.

```json
{
  "actualizado": "2026-12-03T12:43:00-03:00",
  "briefings": [
    { "id": "2026-12-03_1243", "fecha": "2026-12-03", "hora": "12:43", "titulo": "Pánico cuántico y Fed subiendo", "alertas": 1 }
  ]
}
```

`alertas` es la cantidad de noticias en `alarma_noticias`.

## 3. Estado en vivo: `datos/estado.json`

```json
{
  "actualizado": "2026-12-03T12:43:00-03:00",
  "briefing": "2026-12-03_1243",
  "puestos": {
    "calendario": { "estado": "trabajando", "actualizado": "2026-12-03T12:30:00-03:00" },
    "tecnico":    { "estado": "listo",      "actualizado": "…" },
    "ballenas":   { "estado": "parcial",    "actualizado": "…" },
    "noticias":   { "estado": "falló",      "actualizado": "…" },
    "jefe":       { "estado": "listo",      "actualizado": "…" }
  }
}
```

- `puestos.*.estado` puede ser `trabajando`, `listo`, `parcial` o `falló`.
- Mientras corre un briefing, `briefing` sigue apuntando al último briefing terminado.

## 4. Técnica en vivo (sin archivos)

El puesto de la Técnica no depende del briefing para su letrero: el navegador descarga cada 60 segundos las velas de BTCUSDT de `https://data-api.binance.vision/api/v3/klines` (1m, 5m, 15m y 1h) y calcula EMA 9/21, RSI 14, volumen promedio y máximos/mínimos. Las señales son: cruce de EMA 9/21 en 1m y 5m, RSI de 5m bajo 30 o sobre 70, ruptura del máximo o mínimo de los últimos 15 minutos y volumen sobre 2 veces el promedio (1m, 5m y 15m). Si Binance no responde, el panel muestra "sin conexión con Binance" y no muestra datos viejos. El análisis del agente `analista-tecnico` sigue apareciendo al abrir su puesto, bajo "Análisis del último briefing".
