# Site d'Hexavore : consignes pour Claude

Le site statique `hexavore.app` : vitrine, politique de confidentialité, mentions légales, en français et en anglais. React 19 + Vite + TypeScript, rendu en HTML à la construction, publié par GitHub Pages. L'application vit dans le dépôt `hexavore-app/hexavore`. Le `README.md` détaille l'organisation et la publication.

## Commandes

```
npm run check     # types et tests (vitest) : la CI les joue
npm run build     # dist/, une page HTML complète par adresse, sans JavaScript
npm run dev       # serveur de développement
```

Node 24. La construction lit la politique dans une copie du dépôt de l'application : `HEXAVORE_APP_DIR` dans `.env.local` (modèle `.env.example`). Sans elle, la construction s'arrête.

## Règles fermes

- **Aucun JavaScript chez le visiteur.** `scripts/prerender.ts` retire les `.js` de `dist/`, et la construction échoue s'il en reste un.
- **Rien qui vienne d'ailleurs** : pas de statistiques, pas de cookie, pas de police ni de ressource chez un tiers.
- **La politique de confidentialité ne s'écrit pas ici.** Elle vit dans `confidentialite/` du dépôt de l'application et change dans la même PR que le flux qu'elle décrit. Une fusion qui la touche y pousse un commit vide ici (« chore: republier… »), qui republie le site.
- **Les pages ne contiennent aucune phrase.** Les mots vivent dans `src/i18n/fr.tsx` et `en.tsx`, la structure dans les composants. Une page nouvelle s'ajoute à `src/routing/routes.ts` **et** à `src/pages/registry.tsx` ; un lien interne passe toujours par `routes.ts`.
- **Le design suit l'application** (`docs/interface.md` du dépôt de l'application) : sombre par défaut, clair quand le système le demande, les six teintes de macro réservées aux macros. Les jetons sont dans `src/styles/tokens.css`.
- Le site vouvoie (l'application tutoie). La typographie française passe par `src/i18n/typography.ts`.
- Jamais de test sur la valeur d'un texte affiché.
- Le favicon (`public/favicon.svg`) suit l'icône de l'application : il change dans une PR de ce dépôt, en même temps que celle de l'application.

## Git

Une branche depuis `origin/main` à jour (`type/sujet-en-francais`), push, `gh pr create` vers `main`. Jamais de fusion locale ni de push sur `main`. Messages de commit en français ASCII : `type: phrase courte`. Le workflow `publier.yml` vérifie chaque PR et publie à chaque arrivée sur `main`.
