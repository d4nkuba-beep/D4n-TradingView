# MNQ Weekly Profile Zones – Forschungsergebnis: verworfen

Stand: 01.01.2027 · Script: `strategies/mnq_weekly_profile.pine` · **Nicht live handeln.**

## Frage
Haben Volumenzonen der Vorwoche einen handelbaren Vorteil auf MNQ? Anlass war die Anleitung des Indikators
„Institutional Volume Zones“. Sie enthält weder Berechnung noch Handelsregeln, und die Lizenz verbietet den Nachbau.
Getestet wurde deshalb ein eigenes, allgemein übliches Volumenprofil. **Das Ergebnis sagt nichts über die Zonen des Anbieters.**

## Regeln
- Chart: `CME_MINI:MNQ1!`, 15 Minuten, ETH. Zonen: POC, VAH, VAL der Vorwoche (70 % Value Area), Breite ± 0,5 ATR(14).
- Volumen je Kerze gleichmäßig auf ihre Spanne verteilt (Näherung, keine Tick-Daten).
- **Rejection**: Kerze berührt die Zone und schließt auf der Herkunftsseite. **Breakout**: Kerze schließt durch die Zone.
- Optional nur mit EMA-20/50-Trend. Einstiege 09:30–15:00 New York, flat ab 15:45, max. 2 Trades/Tag, jede Zone 1× pro Tag.
- Stop hinter Zone/Kerze + 0,25 ATR (min. 10 Punkte), Ziel 1,5R.
- 1 MNQ, 0,62 $ Kommission je Seite, 1 Tick Slippage.

## Ergebnisse (TradingView Deep Backtesting)
Die vier Varianten standen vor dem ersten Test fest. Die beste aus 2024–2025 lief einmal auf 2026.

| Zeitraum | Variante | Trades | Trefferquote | PF | Netto | Max. DD |
|---|---|---|---|---|---|---|
| 2024–2025 | Rejection | 269 | 40,5 % | 0,97 | −597 $ | 4.348 $ |
| 2024–2025 | Rejection + Trend | 174 | 42,5 % | 1,06 | +748 $ | 2.190 $ |
| 2024–2025 | Breakout | 262 | 45,8 % | 1,08 | +1.601 $ | 2.551 $ |
| 2024–2025 | **Breakout + Trend** | 193 | 47,7 % | **1,21** | +2.801 $ | 2.230 $ |
| **2026 (unberührt)** | **Breakout + Trend** | 84 | 42,9 % | **0,74** | **−2.871 $** | 4.272 $ |

**Fazit:** kein stabiler Vorteil. Nicht weiter an Parametern drehen: 2026 ist als Prüfzeitraum jetzt verbraucht.

## Grenzen
- MNQ1! ist ein Endloskontrakt: nach einem Rollover können die Vorwochen-Zonen verschoben sein.
- Keine echten Bid/Ask- oder Tick-Volumen; ein Profil aus Tick-Daten hätte etwas andere Kanten.
