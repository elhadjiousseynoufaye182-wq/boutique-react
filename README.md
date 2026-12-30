# boutique-react
La mini-boutique (catalogue, recherche, filtre, panier) en React et TypeScript.

npm install
npm run dev

## Comparaison des ateliers
1. Appels à afficherPanier() / afficherCatalogue() : ... dans l'atelier 1, aucun dans l'atelier 2, car React réaffiche quand l'état change.
2. Fichiers identiques : types.ts, catalogue.ts, outils.ts, panier.ts, car ils ne touchent pas à la page.
3. Un avantage : React met l'écran à jour tout seul. Une difficulté : comprendre le passage des props entre les composants.