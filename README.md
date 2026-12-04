# generator_cv

# Project Design

This project generates a tailored, one-page PDF resume for each job offer. It starts from a single master profile and highlights how that profile matches the target job.

## Global diagram

The system takes two inputs, a master profile and a job offer. It compares them and produces a personalized resume.

```mermaid
flowchart LR
    A[Master profile<br/>URL or pasted text] --> B[Structured profile]
    C[Job offer] --> D[Job criteria]
    B --> E[Matching]
    D --> E
    E --> F[Tailored PDF resume]
```

## Workflow 1: Profile creation

This workflow runs once. It builds the master profile from a portfolio URL, pasted text, or an imported file, and stores it for all future resumes.

```mermaid
flowchart TD
    A[Start] --> B{Profile source}
    B -->|URL| C[Read the page]
    B -->|Pasted text| E[Raw text]
    B -->|File| F0[Read the file]
    C -->|Success| E
    C -->|Failure| D[Ask the user to choose another source]
    F0 -->|Enough text| E
    F0 -->|Unreadable or empty| D
    D --> B
    E --> F[Extract a structured profile]
    F --> G[Review and correct]
    G --> H{Profile validated?}
    H -->|No| G
    H -->|Yes| I[Lock the profile]
    I --> J[(Saved profile)]
```

**Decisions**

- Three input options: a URL, pasted text, or a file (PDF). All three produce raw text, which then follows the same path: extraction, review, lock.
- Some websites block automated reading. If a source fails (page blocked, file unreadable or empty), the user is sent back to choose another source.
- A page that loads but returns almost no text (for example a site built with JavaScript) counts as a failure. Likewise, a scanned PDF with no readable text counts as a failure, and the user is asked to paste the text instead.
- Reading a URL follows a cascade, from the simplest method to the most capable:
  1. A simple page request.
  2. An automated browser, for pages built with JavaScript.
  3. If both fail, the user is asked for pasted text or a file.
- The system never tries to bypass a protection: if a site blocks automated access, or requires a login, it stops and asks for another source.
- The extracted profile is reviewed manually once, then locked. This prevents an extraction error from appearing in every future resume.
- Tags are created automatically during extraction, and the user can correct them during the review.
- The seniority level (junior or senior) is chosen by the user during the review. It sets the resume length later: 1 page for junior, up to 2 pages for senior.
- The profile structure adapts to any type of profile: only the identity section is required, all others are optional, and an "Other" section keeps anything that does not fit elsewhere.

## Workflow 2: Resume generation

This workflow runs for every job offer. It analyzes the offer, compares it with the saved profile, and lets the user decide before the resume is created.

```mermaid
flowchart TD
    A[Start] --> B{Offer source}
    B -->|Link| C[Read the page]
    B -->|Pasted text| E[Offer text]
    C -->|Success| E
    C -->|Failure| D[Ask the user to paste the text]
    D --> E
    E --> F[Analyze the offer]
    F --> G[Criteria: required, preferred, keywords, language]
    P[(Saved profile)] --> H
    G --> H[Matching: keywords and meaning]
    H --> I[Match score]
    H --> J[Report: missing criteria]
    I --> Q{User decision}
    J --> Q
    Q -->|Stop| R[End: no resume]
    Q -->|generate the content| S[Validated content]
    S --> L[Rewrite in the offer's language]
    L --> M[Fill the template]
    M --> N[PDF resume]
```

**Decisions**

- The job offer can be a link or pasted text, with the same fallback as for the profile.
- The offer analysis separates **required** from **preferred** skills, so a missing required skill weighs more in the score.
- Matching combines exact keywords with meaning-based comparison, so synonyms and different wordings are recognized (for example, an offer written in French matched against a profile written in English).
- After matching, the user sees the score, the report of missing criteria, and the proposed content. They can **stop** (no resume is created) or **confirm or edit** the content. This is a second human checkpoint, after the profile validation.
- The resume is written in the **same language as the job offer**.
**Layout rules**

- Length: **1 page** for junior profiles (under 5 years of experience), **up to 2 pages** for senior profiles.
- Black and white only. The only image allowed is an optional photo, in color.
- The photo is optional: the layout reserves space for it only if the user asks for it.
- Output file name: `FirstName_LastName_CV_Position.pdf`.
- The resume is written in the same language as the job offer.
- Seniority level (junior or senior) is a field of the profile, chosen by the user during profile review. It sets the resume length: 1 page for junior, up to 2 pages for senior.
- Rewriting may reuse the offer's vocabulary, but it must never add a skill, a number, or a fact that is not in the profile.
- The template is fixed, simple, and readable by applicant tracking systems (ATS). The resume is limited to **one page**, so only the best-ranked items are kept.
