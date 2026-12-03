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
## Diagramme du workflow « Création du profil »

```mermaid
flowchart TD
    A[Début] --> B{Source du profil}
    B -->|URL| C[Lire la page]
    B -->|Texte collé| E[Texte brut]
    C -->|Succès| E
    C -->|Échec| D[Demander à coller le texte]
    D --> E
    E --> F[Extraction du profil structuré]
    F --> G[Relecture et correction]
    G --> H{Profil validé ?}
    H -->|Non| G
    H -->|Oui| I[Verrouiller le profil]
    I --> J[(Profil enregistré)]
```
