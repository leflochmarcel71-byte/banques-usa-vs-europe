# Banques américaines vs banques européennes : benchmark sur 5 ans

Depuis la crise de 2008, les banques européennes avaient la réputation d'être le « parent pauvre » des marchés face aux géants américains. Ce projet regarde si c'était encore vrai entre fin 2021 et fin 2026.

![Graphique](chart.png)

## Univers comparé

| Ticker | Quoi |
|---|---|
| XLF | Financial Select Sector SPDR : le secteur financier américain du S&P 500 |
| EUFN | iShares MSCI Europe Financials : les financières européennes, cotées en dollars |
| SPY | S&P 500, la référence |

## Résultats (déc. 2021 → déc. 2026, clôtures mensuelles)

| Ticker | Groupe | Perf. totale | Perf. annualisée | Volatilité ann. | Rendement/risque | Pire baisse |
|:--|:--|:--|:--|:--|--:|:--|
| EUFN | Banques Europe | +87.0% | +13.3% | 20.2% | 0.66 | -33.1% |
| SPY | Marché | +55.6% | +9.2% | 15.6% | 0.59 | -24.8% |
| XLF | Banques US | +44.9% | +7.7% | 18.0% | 0.43 | -22.3% |

Corrélation mensuelle XLF / EUFN : **0,71**.

## Ce que j'en retiens

1. **Les banques européennes ont nettement battu les américaines** : +87 % contre +45 %, et elles battent même le S&P 500.
2. **Tout s'est joué après 2022.** En 2022, les deux reculent d'environ 12 %. À partir de 2023, EUFN prend +114 % contre +65 % pour XLF.
3. **Le prix de cette surperformance, c'est la volatilité** (20 % contre 18 %). En revanche, le rapport rendement/risque reste meilleur côté Europe.
4. **XLF a mieux tenu dans les creux** (pire baisse −22 % contre −33 %) : le secteur américain est plus défensif.
5. Une piste à creuser : la fin des taux négatifs de la BCE en 2022 a pu redonner des marges aux banques européennes. Ce projet ne teste pas cette hypothèse.

## Lancer l'analyse

```bash
pip install -r requirements.txt
python benchmark.py        # tableau, corrélations, régénère chart.png
python benchmark.py --md   # tableau au format Markdown
```

## Méthode et limites

- Données : clôtures mensuelles Interactive Brokers (`data/prices_monthly.csv`).
- **Les dividendes ne sont pas inclus.** Les banques européennes versent des dividendes élevés, donc leur avance réelle est probablement sous-estimée.
- EUFN est coté en dollars : sa performance inclut l'effet du taux de change euro/dollar.
- Le ratio « rendement/risque » vaut perf. annualisée / volatilité, sans taux sans risque. Une seule période de 5 ans : **ce n'est pas un conseil d'investissement.**
