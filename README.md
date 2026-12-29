# boutique-react

Mini-boutique en React et TypeScript : catalogue, recherche, filtre par catégorie et panier.

## Lancer le projet

```bash
npm install
npm run dev
```

## Comparaison des ateliers 1 et 2

### Combien de fois écrivait-on afficherPanier() ou afficherCatalogue() ?

Dans l'atelier 1, j'appelais 3 fois `afficherPanier()` et 1 fois `afficherCatalogue()`, et je donnais aussi `afficherCatalogue` à 2 écouteurs d'événements. Dans l'atelier 2, je ne les écris jamais : React réaffiche quand un état change.

### Quels fichiers sont identiques, et pourquoi ?

`types.ts`, `catalogue.ts`, `outils.ts` et `panier.ts` sont repris sans modification. Ils contiennent des données et des calculs, sans manipulation de la page.

### Un avantage et une difficulté de React

Avantage : l'affichage se met à jour tout seul quand l'état change.

Difficulté : faire passer les fonctions d'un composant à l'autre avec les props.