# AI CV Generator (n8n)

Generates a tailored PDF resume for a job offer. The workflow compares a candidate profile with the offer, shows a match score and the gaps, then lets the user decide whether to generate the resume.

![Main workflow](screenshots/cv-generator-workflow.png)

## How it works

```mermaid
flowchart TD
    A[Form: profile + job offer text] --> B{Profile source}
    B -->|URL| C[Jina Reader]
    B -->|PDF| D[Extract from PDF]
    B -->|Pasted text| E[Raw text]
    C --> F[Gemini: structured profile]
    D --> F
    E --> F
    A --> G[Gemini: structured job criteria]
    F --> H[Keyword matching]
    G --> H
    H --> I[Semantic matching with Jina embeddings]
    I --> J[Score and missing criteria]
    J --> K{User decision}
    K -->|Stop| L[No resume]
    K -->|Generate| M[Gemini: write the resume]
    M --> N[Markdown to HTML to PDF with PDFBolt]
```

The project has three workflows: the main one, plus two sub-workflows for [profile extraction](screenshots/profile-extraction.png) and [job offer extraction](screenshots/job-offer-extraction.png).

## Match score

| Component | Weight | Method |
|---|---|---|
| Required skills | 30% | Exact keyword matching, with groups of alternatives |
| Missions | 30% | Embedding similarity with experiences and projects |
| Education | 20% | Embedding similarity with degrees |
| Preferred skills and concepts | 10% | Exact keyword matching |
| Languages | 10% | Comparison of language levels |

A component with no data is left out and the other weights are rescaled. The user is warned when fewer than four components could be evaluated.

## Design decisions

- **Structured outputs:** the profile and the job offer are extracted into JSON schemas, with temperature set to 0.
- **Score computed in code:** the LLM extracts the data, but it does not decide the score.
- **Human checkpoint:** the resume is generated only after the user has seen the score and confirmed.
- **Limiting invented content:** the writing prompt treats the profile as the only source of truth and receives the list of missing skills, which it must not add.
- **Offer language:** the resume is written in the language of the job offer, targeting one page.

## Tech stack

n8n, Google Gemini 2.5 Flash, Jina Reader, Jina Embeddings (`jina-embeddings-v3`), JavaScript, PDFBolt

## Setup

1. Import the files from `workflows/` into n8n: the two sub-workflows first, then the main one.
2. In the main workflow, reselect the sub-workflows in both "Call" nodes.
3. Create your own credentials: Google Gemini, Jina (Header Auth) and PDFBolt.
4. If the PDFBolt node is not recognized, install its community node.
5. Run the main workflow and fill in the form. Use one profile source: URL, PDF or text. The job offer is pasted as text.

## Limitations

- The profile is extracted again at each run and is not reviewed by the user.
- There is no fallback if a web page cannot be read.
- Skill matching is exact, so synonyms or translated terms can be reported as missing.
- The one-page length and the no-invention rule rely on the prompt. Check the resume before sending it.
- The similarity thresholds still need calibration on known resume and offer pairs.

## Possible improvements

- Save a master profile after a manual review.
- Accept a job offer link.
- Let the user edit the content before the PDF is created.
- Verify the generated resume against the profile automatically.
