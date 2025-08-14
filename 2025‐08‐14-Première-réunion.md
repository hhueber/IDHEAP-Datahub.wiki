- Priorité par rapport aux rendus : frontend, puis backend, puis processing, dans cet ordre.
- On se concentre sur avoir une application UI/UX agréable, efficace, et "shiny".
- Première tâche : Script de mise en base de données des données brutes historiques.
  1. Traverser les données existantes pour analyse préliminaire.
  2. Script Python de traitement des données (e.g., `pandas`) pour conversion en base de données.
  3. Base de données PostgrsSQl pour stockage des données, en se basant sur https://github.com/hhueber/IDHEAP-Datahub/issues/6.

Choix technologie :
- PostgreSQL
- FastAPI
- React
- Tailwind CSS

Actions :
- @hhueber (deadline : 2025-08-15)
  - Donner accès aux données.
  - Créer nouvelle branche main, archiver ancienne branche main.
  - Mettre en ligne CONTRIBUTING + configuration linter.
- @Np93 @Karilla (deadline : 2025-08-20)
  - Réaliser première tâche
