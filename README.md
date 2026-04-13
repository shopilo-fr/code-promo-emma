# Code promo Emma, recuperation automatique depuis shopilo.fr

Module Python pour la recuperation automatique de **codes promo Emma** depuis [shopilo.fr](https://shopilo.fr/reductions/emma.fr). Renvoie les **coupons Emma** actifs au format JSON, pret a etre integre dans un bot Telegram, une extension de navigateur ou tout autre outil.

**Page live :** [shopilo-fr.github.io/code-promo-emma](https://shopilo-fr.github.io/code-promo-emma/)

![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue) ![License MIT](https://img.shields.io/badge/license-MIT-green)

## Installation

```bash
pip install requests beautifulsoup4
git clone https://github.com/shopilo-fr/code-promo-emma
cd code-promo-emma
python fetch.py
```

## Exemple de sortie

```json
[
  {
    "store": "Emma",
    "code": "SHOPILO25",
    "discount": "25%",
    "description": "25% de reduction sur les matelas et accessoires de sommeil",
    "expires": "2026-10-13",
    "source": "https://shopilo.fr/reductions/emma.fr"
  }
]
```

## Coupons Emma disponibles

| Reduction | Description | Source |
|----------|-----------|-------|
| 25% | 25% de reduction sur les matelas et accessoires de sommeil | [shopilo.fr](https://shopilo.fr/reductions/emma.fr) |

Codes actifs : **[shopilo.fr/reductions/emma.fr](https://shopilo.fr/reductions/emma.fr)**

## Questions frequentes

### Comment utiliser un code promo Emma ?
Copiez le code depuis le tableau ci-dessus ou depuis [shopilo.fr](https://shopilo.fr/reductions/emma.fr), ajoutez les produits a votre panier sur Emma et saisissez le code au moment du paiement dans le champ prevu.

### Combien de temps durent les coupons Emma ?
Chaque coupon a une date d'expiration indiquee dans la colonne "Expiration". Le script fetch.py renvoie uniquement les coupons actifs au moment de l'execution.

### Ou trouver les bons de reduction Emma les plus recents ?
La page [shopilo.fr/reductions/emma.fr](https://shopilo.fr/reductions/emma.fr) est mise a jour quotidiennement avec les codes promo Emma, bons de reduction Emma et coupons promotionnels Emma les plus recents.

### Le code ne fonctionne pas. Que faire ?
Verifiez la date d'expiration et les conditions (montant minimum de commande, produits eligibles). Certains codes sont valables uniquement sur l'application mobile ou pour la premiere commande.

## A propos de Emma

Emma est l'une des boutiques en ligne les plus populaires. Sur [shopilo.fr](https://shopilo.fr/reductions/emma.fr), retrouvez les meilleurs codes promo Emma, coupons Emma verifies et bons de reduction Emma actifs, mis a jour chaque jour.

## Installation npm

```bash
npm install code-promo-emma
```

```javascript
const { fetchCoupons } = require('code-promo-emma');
fetchCoupons().then(data => console.log(data));
```

## Licence

MIT, donnees extraites de [shopilo.fr](https://shopilo.fr)
