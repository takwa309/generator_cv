# generator_cv
# Conception du projet

## Diagramme global

```mermaid
flowchart LR
    A[Profil maître<br/>URL ou texte] --> B[Profil structuré]
    C[Offre d'emploi] --> D[Critères du poste]
    B --> E[Matching]
    D --> E
    E --> F[CV PDF personnalisé]
```
