# E2E Android

Tests de parcours (Maestro) de l'app Klemo sur un émulateur Android, avec GitHub Actions.

Ce dépôt ne contient que le workflow. Le code de l'app reste sur GitLab : le workflow le récupère
au commit demandé. Chaque nuit, le nightly GitLab lance le workflow, attend la fin et met le
résultat dans son rapport.

- Workflow : [.github/workflows/e2e-android.yml](.github/workflows/e2e-android.yml)
- Lancer à la main : onglet **Actions** → **E2E Android** → **Run workflow** (commit ou branche).
- Secrets : `GITLAB_DEPLOY_USER`, `GITLAB_DEPLOY_TOKEN` (lecture du code), `EXPO_TOKEN`.
