# Charte de collaboration

## 1. Convention de nommage des branches
Format : `type/description-courte`, en minuscules, mots séparés par des tirets.
- `feature/…` : nouvelle fonctionnalité ou nouveau document
- `fix/…` : correction
- `docs/…` : documentation seule
- `chore/…` : maintenance

Exemple : `feature/charte-collaboration`. La branche `main` est protégée : aucun commit direct, on passe par une branche et une revue.

## 2. Règles de commits
- Un commit = un changement logique (atomique) ; le dépôt reste cohérent après chaque commit.
- Message : `type: résumé à l'impératif` (72 caractères maximum). Un corps optionnel explique le pourquoi.
- Types : `feat`, `fix`, `docs`, `chore`, `refactor`, `test`.
- Jamais de secret, token ou mot de passe dans un commit.

## 3. Critères de revue
- Le nom de la branche est conforme et la branche part d'un `main` à jour.
- Les commits sont atomiques et leurs messages explicites.
- Le diff ne contient que ce qui est annoncé (pas de fichier parasite, pas de secret).
- Le contenu est relu : clarté, orthographe, liens valides.
- Au moins une approbation d'un pair avant la fusion.

## 4. Traitement des conflits
1. `git fetch origin`, puis intégrer `origin/main` dans la branche (`git merge origin/main`).
2. Ouvrir les fichiers marqués (`<<<<<<<`, `=======`, `>>>>>>>`) et choisir ou combiner le contenu.
3. `git add` sur les fichiers résolus, puis terminer le merge avec un commit.
4. En cas de doute, en parler à l'auteur de l'autre modification ; ne jamais écraser sans accord.

## 5. Definition of Done
- [ ] Branche à jour avec `main`, sans conflit
- [ ] Au moins deux commits atomiques et explicites
- [ ] Revue faite et approuvée
- [ ] Aucun secret ni donnée personnelle inutile
- [ ] Fusion dans `main` et `main` publiée
- [ ] Clone de vérification : fichiers et historique présents
