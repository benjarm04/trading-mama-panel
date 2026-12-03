# Formato de datos del panel

Todos los archivos van en `datos/`, en UTF-8. Las horas están en hora de Chile (America/Santiago). Las fechas completas usan ISO 8601 con desfase, por ejemplo `2026-12-03T12:43:00-03:00`.

## 1. Briefing: `datos/AAAA-MM-DD_HHMM.json`

```json
{
  "version": 1,
  "id": "2026-12-03_1243",
  "fecha": "2026-12-03",
  "hora": "12:43",
  "generado": "2026-12-03T12:43:00-03:00",
  "semaforo": {
    "color": "rojo",
    "titulo": "Alto riesgo: pánico cuántico",
    "motivo": "Frase de por qué (1–2 oraciones)."
  },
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

- `semaforo.color`: `verde`, `amarillo` o `rojo`. `titulo` tiene 40 caracteres como máximo y se muestra en la pizarra.
- `horarios[].inicio` es opcional. Si está, el panel lo usa para mostrar el próximo horario a vigilar.
- `agentes.*.estado`: `listo` (todo verificado), `parcial` (hay datos sin verificar) o `falló`.
- `agentes.*.resumen`: de 1 a 3 frases cortas, sin jerga.
- `agentes.*.detalle`: el trabajo **completo** del agente en markdown, con fuentes y horas. No se resume.
- `agentes.*.fuentes`: lista corta de fuentes con su hora.

## 2. Índice: `datos/indice.json`

Va del más nuevo al más antiguo y guarda como máximo 60 briefings.

```json
{
  "actualizado": "2026-12-03T12:43:00-03:00",
  "briefings": [
    { "id": "2026-12-03_1243", "fecha": "2026-12-03", "hora": "12:43", "semaforo": "rojo", "titulo": "Alto riesgo: pánico cuántico" }
  ]
}
```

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
