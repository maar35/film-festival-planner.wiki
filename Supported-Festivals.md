# Festivals that are supported by the Loader
- IFFR (International Film Festival Rotterdam)
- IDFA (International Documentary Festival Amsterdam)
- Imagine (Imagine Film Festival)
- MTMF (Movies that Matter Festival The Hague)
- NFF (Netherlands Film Festival Utrecht)

## Code status per festival

| Festival | Last supported edition | Parse techniques    | Uses parse tools       | Combination handling | *Sold Out* support |
|----------|:----------------------:|---------------------|:----------------------:|----------------------|--------------------|
| IDFA     | 2023                   | `Enum`              | $\color{#00CC00}{yes}$ | | |
| IFFR     | 2024                   | `regex`, `Enum`     | $\color{#00CC00}{yes}$ | From screened films |
| Imagine  | 2023                   | `Enum`              | $\color{#00CC00}{yes}$ | | |
| MTMF     | 2024                   | `Enum`              | $\color{#00CC00}{yes}$ | Parametrized | $\color{#00CC00}{yes}$ |
| NFF      | 2020                   | `regex`, `Booleans` | $\color{#FF8C00}{some}$| | |
