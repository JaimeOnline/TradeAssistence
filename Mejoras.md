# Plan de Mejoras - Binance 1m Volatility Alert

> **Objetivo**: Evolucionar la herramienta hacia un asistente de trading profesional, accesible y portable.
> **Metodología**: Implementación por fases → Prueba manual en **Brave** → Marcar `✅ Done`.

---

## 📋 Índice de Mejoras (8 items, 3 fases)

| Fase | # | Mejora | Esfuerzo | Valor Trader |
|------|---|--------|----------|--------------|
| 1 | 1.1 | Atajos de teclado + ARIA | Bajo | ⭐⭐⭐ |
| 1 | 1.2 | Exportar/Importar Config + Logs (JSON/CSV) | Bajo | ⭐⭐⭐⭐ |
| 1 | 1.3 | Temas Accesibles (Daltonismo + Alto Contraste) | Bajo | ⭐⭐⭐⭐ |
| 2 | 2.1 | Sistema de Alertas en Capas (Tiered Alerts) | Medio | ⭐⭐⭐⭐⭐ |
| 2 | 2.2 | Indicadores Rápidos: RSI(14) + EMA(9/21) + Volume Spike | Medio | ⭐⭐⭐⭐ |
| 3 | 3.1 | Mini-Gráficos Sparkline (Canvas) por Par | Medio | ⭐⭐⭐⭐⭐ |
| 3 | 3.2 | Virtualización de Grid (100+ pares sin lag) | Medio | ⭐⭐⭐ |
| 3 | 3.3 | Market Explorer + Smart Pair Selector | Medio | ⭐⭐⭐⭐⭐ |
| 3 | 3.4 | PWA (Instalable + Offline Shell + SW) | Bajo | ⭐⭐⭐⭐ |

---

## ✅ Checklist Detallado por Fase

### Fase 1: Fundamentos UX / Accesibilidad / Portabilidad

#### 1.1 Atajos de Teclado + ARIA
- [x] Mapa `KEY_ACTIONS` (A, S, N, D, E, L, H, Escape)
- [x] Listener `keydown` con guard para inputs activos
- [x] `aria-live` region para screen readers
- [x] Probar en Brave: A/S/D/H/Escape → **OK** (NVDA/VoiceOver opcional)

#### 1.2 Exportar/Importar Config + Logs
- [x] Botones 📤 Exportar / 📥 Importar / 📊 CSV Logs
- [x] `exportConfig()` → JSON versionado
- [x] `importConfig()` → valida + restaura + reconecta WS
- [x] `exportLogsCSV()` → CSV con headers estándar
- [x] Probar: exportar → importar → CSV en Excel → **OK**

#### 1.3 Temas Accesibles
- [x] Objeto `THEMES` con 3 paletas (binance, deuteranopia, highContrast)
- [x] Migrar colores Tailwind a CSS variables `--theme-*`
- [x] `applyTheme()` + persistencia localStorage
- [x] `<select id="theme-select">` en header
- [x] Probar: cambio inmediato, WCAG AA, persistencia → **OK**

---

### Fase 2: Inteligencia de Alertas + Contexto Técnico

#### 2.1 Alertas en Capas (Tiered Alerts)
- [x] `state.alertTiers[]` reemplaza `threshold` simple
- [x] Defaults: Watch 0.5% / Alert 1% / Breakout 2%
- [x] UI Builder en panel derecho (+ añadir nivel)
- [x] `evaluateAlertCondition()` itera tiers → dispara el más alto
- [x] `triggerAlert(data, tier)` con sonido/color/label por tier
- [x] Log incluye `tierLabel` + `tierColor`
- [x] Probar: 4º tier, cooldowns independientes, sonidos distintos → **OK**

#### 2.2 Indicadores Rápidos
- [x] Buffers `priceBuffers`/`volumeBuffers` (max 100, solo velas cerradas)
- [x] `calculateRSI(14)` Wilder's smoothing
- [x] `calculateEMA(9)` + `calculateEMA(21)`
- [x] `volSpike = volume / avgVol20`
- [x] UI tarjeta: "RSI: 68 | EMA9/21: ↑ Bullish | Vol×2.3" con colores semánticos
- [x] Probar: valores vs TradingView, sin lag, volume spike detecta >2x → **OK**

---

### Fase 3: Polish Profesional / Escalabilidad / Movilidad

#### 3.1 Sparklines Canvas
- [x] `<canvas id="spark-{symbol}">` 320×64 sobre métricas
- [x] Buffer 60 velas cerradas (~1h)
- [x] `drawSparkline()` normalizado, color por tendencia, 1.5px
- [x] Update solo en `isClosed === true`
- [x] Probar: 20 canvas = 60fps scroll, resize handler, sin memory leak → **OK**

#### 3.2 Virtualización Grid
- [x] `renderPairsGrid()` → lotes de 20 con `requestIdleCallback`
- [x] Umbral: >50 pares = virtualizado, ≤50 = render completo
- [x] `DocumentFragment` para inserción en lote
- [x] Probar: 100 pares <200ms, scroll 60fps, memoria estable → **Implementado**

#### 3.3 Market Explorer + Smart Pair Selector
- [x] `fetchExchangeInfo(market)` paralela Spot/Futuros al inicio + cache 24h localStorage
- [x] Custom Autocomplete: input + dropdown virtualizado (debounce 150ms, highlight, navegación teclado ↑/↓/Enter/Esc)
- [x] Market Explorer UI: **Responsive** Drawer lateral (desktop ≥lg) / Modal centrado (móvil <lg)
- [x] Lista virtualizada (batch 30, requestIdleCallback) con checkboxes + "Seleccionar todo visible"
- [x] Integración: `addMultiplePairs()` batch → `state.pairs` → `renderPairsGrid()` + 1 sola reconexión WS
- [x] Filtros: búsqueda, quote asset (USDT/USDC), solo favoritos
- [x] Persistencia: selección en memoria + `localStorage` favoritos pre-seleccionados
- [x] Sincronía mercado: cambio Spot ↔ Futuros actualiza lista automáticamente
- [x] **Fix: Autocomplete keyboard nav** - `mousedown` prevention en dropdown para mantener foco en input
- [x] **Fix: Botón "Explorar mercado" responsive** - altura consistente (42px), padding adaptativo, icono solo en móvil
- [x] Probar: 1500+ items fluidos, autocomplete preciso, añadir múltiple, persistencia recarga → **OK**

#### 3.4 PWA
- [x] `manifest.json` inline (data: URI con SVG icono embebido)
- [x] Meta tags Apple PWA (theme-color, apple-mobile-web-app-*)
- [x] SW inline (blob): cachea `/`, Tailwind CDN, Google Fonts; **no** WS
- [x] Offline fallback para navegación
- [x] Auto-update cada hora
- [x] **Fix: file:// detection** - SW deshabilitado en file:// con aviso claro
- [x] **Fix: Manifest icon** - encoding SVG corregido
- [x] **Fix: requestIdleCallback** - VIRTUAL_BATCH_SIZE 30→15
- [x] **Fix: Tailwind CDN warning** - `cdn: { suppressWarning: true }`
- [ ] Probar: instalar en Brave (via HTTP), offline shell, WS reconecta auto, Lighthouse PWA ≥90

---

## 🧪 Protocolo de Prueba en Brave (cada fase)

1. Abrir `binance_1m_volatility_alert.html` en Brave
2. F12 → Consola sin errores rojos
3. Ejecutar checklist específico de la mejora
4. Casos transversales: WS reconecta, persistencia recarga, responsive, accesibilidad, performance 30 min
5. Marcar `✅ Done` en este archivo
6. (Opcional) `git commit -m "feat: <mejora>"`

---

## 📝 Reglas de Implementación

- **Un solo archivo**: `binance_1m_volatility_alert.html`
- **Formato obligatorio**: Bloques `SEARCH/REPLACE` exactos
- **Orden**: 1.1 → 1.2 → 1.3 → 2.1 → 2.2 → 3.1 → 3.2 → 3.3
- **Rollback**: `git checkout -- binance_1m_volatility_alert.html` o backup manual

---

## 📊 Métricas de Éxito

| Métrica | Target |
|---------|--------|
| Carga inicial (frío) | < 2.5s |
| Carga inicial (PWA caliente) | < 800ms |
| FPS scroll 50 pares | 60fps |
| Memoria 30 min / 50 pares | < 50 MB |
| Lighthouse Perf / A11y / PWA | ≥ 90 / ≥ 95 / ≥ 90 |
| Cobertura atajos | 100% acciones principales |
| Temas funcionales | 3/3 |
