# Festivals that are supported by the Loader
- IFFR (International Film Festival Rotterdam)
- IDFA (International Documentary Festival Amsterdam)
- Imagine (Imagine Film Festival)
- MTMF (Movies that Matter Festival The Hague)
- NFF (Netherlands Film Festival Utrecht)

## Code status per festival

| Festival | Last supported edition | Parse techniques | Uses parse tools        | Combination handling      | *Sold Out* support | Failures |
|----------|:----------------------:|------------------|:-----------------------:|---------------------------|:------------------:|----------|
| IDFA     | 2025    | `Enum`              |$\color{rgb(0,204,0)}{\textsf{yes}}$ | Coinciding screenings     |$\color{rgb(255,0,0)}{\textsf{no}}$| Couldn't parse AZ page, added all film URLs by hand|
| IFFR     | 2026    | `Enum`,             |$\color{rgb(0,204,0)}{\textsf{yes}}$ | From the film webpage     |$\color{rgb(255,0,0)}{\textsf{no}}$||
| Imagine  | 2025    | `Enum`              |$\color{rgb(0,204,0)}{\textsf{yes}}$ | Filter out screened films |$\color{rgb(255,0,0)}{\textsf{no}}$||
| MTMF     | 2025    | `Enum`, `regex`     |$\color{rgb(0,204,0)}{\textsf{yes}}$ | From section name         |$\color{rgb(255,140,0)}{\textsf{not in all cases}}$||
| NFF      | 2020    | `regex`, `Booleans` |$\color{rgb(255,140,0)}{\textsf{some}}$|                         |$\color{rgb(255,0,0)}{\textsf{no}}$||
