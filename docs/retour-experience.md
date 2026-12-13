# Retour d'expérience

**Difficulté rencontrée.** Ma principale difficulté a été de savoir ce qui était local et ce qui était publié sur GitHub. Après mes premiers commits, mon `git push` a été refusé avec un message disant que la branche n'avait pas de branche distante associée, et je ne voyais pas clairement l'état de mon dépôt.

**Méthode de résolution.** J'ai lu le message d'erreur calmement, qui proposait la commande à utiliser. J'ai ensuite vérifié l'adresse du dépôt avec `git remote -v` et le suivi des branches avec `git branch -vv`. J'ai publié avec `git push -u origin feature/charte-collaboration`, ce qui a relié ma branche locale à sa branche distante une fois pour toutes. Enfin, `git log --graph --oneline --all --decorate` m'a donné une vue complète de l'historique, de la branche et de la fusion, et m'a confirmé que tout était aligné avec GitHub.

**Pratique DevOps retenue.** Je retiens le travail par petites branches courtes, avec des commits atomiques et une revue avant toute fusion dans `main`. Cette pratique rend l'historique lisible, facilite le retour en arrière et limite les conflits. Je retiens aussi la vérification par un clone neuf : c'est la preuve que le dépôt est réellement utilisable par une autre personne, sans dépendre de mon poste.
