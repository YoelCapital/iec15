# IEC15 — Índice Equiponderado Chile 15

Proyecto educativo que construye, con reglas públicas y versionadas, un índice bursátil chileno de las **15 acciones más líquidas, todas con el mismo peso**, y lo compara contra el S&P IPSA.

La pregunta que responde: **¿qué pasa si cada empresa grande pesa lo mismo, en vez de dominar las de mayor capitalización?**

> ⚠️ **Rendimiento hipotético (backtest).** Todos los resultados de este repositorio se calcularon hacia atrás con reglas definidas en septiembre de 2026. No son resultados de una inversión real, pueden tener sesgo de supervivencia y no garantizan resultados futuros. Ver el [disclaimer](#disclaimer).

## Cómo se calcula

La fuente de verdad es la **[metodología v0.5](methodology/metodologia.md)**. Las reglas se fijaron antes de calcular cualquier resultado y cada cambio queda registrado con su versión en el historial de commits.

| Parámetro | Regla |
| --- | --- |
| Universo | 90 acciones candidatas de la Bolsa de Santiago, de 568 valores revisados ([lista y motivos](data/reference/universo_candidatos.csv)) |
| Selección | Frecuencia de negociación mínima (criterio MSCI: 80% nuevas, 70% vigentes, últimos 3 meses) y ranking por mediana del valor diario transado de 6 meses, con colchón de entrada y salida |
| Componentes | 15 (mínimo 12) |
| Ponderación | Igual para todas: 1/15 ≈ 6,67% en cada rebalanceo |
| Rebalanceo | Trimestral (tercer viernes de marzo, junio, septiembre y diciembre), con unidades fijadas con precios de 7 días hábiles antes, como hace S&P |
| Tope de resguardo | Si un componente supera 10%, rebalanceo extraordinario 5 días hábiles después |
| Fórmula | $I_t = \sum_i Q_i P_{i,t} / D_t$, con divisor ajustado para que el rebalanceo no mueva el nivel |
| Versión | Price Return en pesos chilenos: no reinvierte dividendos (igual que el IPSA de precio) |
| Base | 30-dic-2019 = 1.000 puntos (último día hábil de 2019) |
| Benchmark | S&P CLX IPSA diario, normalizado a 1.000 en la fecha base |

### Por qué frecuencia de negociación y no volumen

El volumen de Yahoo Finance no es comparable entre años: contra los montos transados del Banco Central, la razón salta de 222–284% (2019–2023) a 675–1.135% (desde 2024). La frecuencia de negociación solo necesita saber si hubo transacciones ese día, así que no depende de ese nivel (sección 3 de la metodología).

## Resultados hipotéticos (30-dic-2019 al 15-jul-2026)

![IEC15 vs IPSA, base 1.000, con caída desde máximo. Rendimiento hipotético (backtest).](docs/iec15_vs_ipsa.png)

| Métrica | IEC15 | IPSA |
| --- | ---: | ---: |
| Retorno total | +46,0% | +134,4% |
| Retorno anualizado | 6,0% | 13,9% |
| Volatilidad anual | 21,7% | 21,6% |
| Máxima caída | −42,9% | −42,4% |
| Recuperación de la máxima caída | 15-ene-2025 (1.249 días hábiles) | 17-may-2022 (590 días hábiles) |
| Tracking error anual | 6,4% | — |
| Correlación diaria | 0,96 | — |

| Subperiodo | IEC15 | IPSA |
| --- | ---: | ---: |
| 2020 | −15,1% | −10,6% |
| 2021–2023 | +13,0% | +48,4% |
| 2024 al 15-jul-2026 | +52,2% | +76,6% |

- **Rebalanceos:** 26 programados y 3 extraordinarios (todos en 2020 y 2022). Rotación promedio de 6,3% por rebalanceo programado.
- **Resultados brutos:** sin costos de transacción. Un equiponderado rota más que un índice por capitalización, así que los costos lo afectarían más.
- El nivel diario está en [`data/processed/iec15_nivel.csv`](data/processed/iec15_nivel.csv) y el registro de rebalanceos en [`data/processed/rebalanceos.csv`](data/processed/rebalanceos.csv).

### ¿Por qué el IEC15 rindió menos que el IPSA?

Con un riesgo casi igual, la diferencia viene de **cuánto pesa cada acción**. El [notebook 07](notebooks/07_atribucion.ipynb) reparte los puntos del IEC15 entre sus acciones y **estima** los pesos efectivos del IPSA con un análisis de estilo por retornos (Sharpe, 1992), porque los pesos históricos oficiales no son públicos. La estimación reproduce el movimiento diario del IPSA con un R² de 0,98 a 0,997.

| Parte de la diferencia | Explica | Por qué |
| --- | ---: | --- |
| SQM | ~27% | El IPSA tuvo en promedio cerca de 13% en SQM, hasta 15%; el IEC15 la devuelve a 6,67% cada trimestre |
| Bancos | ~22% | Como grupo pesan casi lo mismo en ambos (24% contra 21%). La diferencia viene de Banco de Chile (9–11% en el IPSA) y de Itaú, que el IEC15 tuvo solo en 2020 |
| Resto | ~51% | Sobre todo LATAM: el IEC15 la mantuvo durante su quiebra en 2020 y el IPSA la tuvo con 5–8% en su recuperación de 2023 a 2026. También CAP y Aguas Andinas, y acciones que no entraron al IEC15, como Parque Arauco y Quiñenco |

Cerca de un octavo de la diferencia queda sin explicar por la estimación. Estos pesos del IPSA son aproximados, no oficiales.

## Limitaciones

- **Sesgo de supervivencia:** AES Andes, Grupo Security y La Polar no tienen datos en Yahoo Finance y no participan en la selección ([notebook 04](notebooks/04_supervivencia.ipynb)).
- **Dividendos extraordinarios:** en v0.5 no se ajusta el divisor, porque las fuentes gratuitas no los distinguen de los ordinarios. Ejemplo: el dividendo de Colbún de octubre de 2021, ligado a la venta de Colbún Transmisión, hizo caer su precio 38,7% y le restó al índice cerca de 2,7% ese día.
- **Rebalanceo extraordinario con precios de una semana antes:** en junio de 2020 LATAM subió 83% entre el día en que superó el tope (29-may) y la ejecución (5-jun), así que quedó con 10,4% justo después del rebalanceo y llegó a 14,7% el 9-jun. Es la regla aplicada tal como está escrita. Los precios se revisaron y corresponden a movimientos reales (volumen alto y cobertura de prensa).
- **Fuente de precios:** Yahoo Finance vía yfinance, solo para uso personal y educativo. Los datos válidos terminan el 15-jul-2026; después yfinance repite el último precio con volumen cero.
- **Sin free float:** no hay una fuente gratuita verificada del porcentaje flotante por acción. Con pesos iguales, eso no afecta la ponderación.
- **Sin costos de transacción ni impuestos.**

## Estructura del repositorio

```
methodology/metodologia.md      Reglas del índice (fuente de verdad) e historial de versiones
notebooks/
  01_prueba_fuentes_datos       Prueba de las fuentes de precios (Yahoo Finance)
  02_prueba_banco_central       Validación del IPSA diario contra la serie del Banco Central
  03_universo                   Universo de 90 candidatas
  04_supervivencia              Control del sesgo de supervivencia
  05_seleccion                  27 revisiones trimestrales de componentes
  06_calculo_indice             Nivel diario, métricas, subperiodos y rebalanceos
  07_atribucion                 Contribución por acción y comparación con el IPSA
data/reference/                 Universo de candidatas con la decisión de cada una
data/processed/                 Composiciones, nivel del IEC15 y rebalanceos (publicables)
data/raw/                       Precios de Yahoo e IPSA de Investing (no se publica)
```

## Cómo reproducirlo

1. Crear un entorno con Python 3.11 y `pandas`, `numpy`, `scipy`, `matplotlib`, `jupyterlab`, `yfinance` y `bcchapi`.
2. Descargar el histórico diario del S&P CLX IPSA desde [Investing.com](https://www.investing.com/indices/ipsa-historical-data) y guardarlo como `data/raw/ipsa_investing.csv`. Los términos de uso no permiten publicarlo aquí.
3. Para el notebook 02, registrarse en la [API del Banco Central](https://si3.bcentral.cl/estadisticas/Principal1/Web_Services/index_API_sec1_es.htm) y guardar el token en `credenciales.txt`, que está excluido del repositorio.
4. Correr los notebooks en orden, del 01 al 07, desde la carpeta `notebooks/`. El 05 descarga los precios de Yahoo Finance a `data/raw/`.

Yahoo Finance puede corregir sus datos históricos, así que una descarga nueva podría dar cifras levemente distintas.

## Disclaimer

> Este índice y su documentación tienen fines exclusivamente educativos. No constituyen asesoría de inversión, oferta ni recomendación para comprar o vender instrumento alguno, en los términos de la Ley N°21.521. El autor es una persona natural no inscrita en el Registro de Prestadores de Servicios Financieros de la CMF. Los resultados históricos son rendimiento hipotético, pueden tener sesgo de supervivencia y no garantizan resultados futuros. Los datos de Yahoo Finance se usan solo con fines personales y no comerciales.

## Licencia

Código bajo [licencia MIT](LICENSE). Los datos de terceros (Yahoo Finance, Investing.com, Banco Central) siguen sus propios términos de uso.
