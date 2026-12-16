# BRAN — Brazilian Research Archive Network

<p align="left">
  <img src="https://img.shields.io/badge/Bases%20Abertas-5-2ea44f" alt="Bases Abertas">
  <img src="https://img.shields.io/badge/Artigos%20Catalogados-11.937-blue" alt="Artigos Catalogados">
  <a href="https://www.budapestopenaccessinitiative.org/"><img src="https://img.shields.io/badge/BOAI-Ci%C3%AAncia%20Aberta-orange" alt="BOAI"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/Licen%C3%A7a-GPLv3%20%7C%20CC%20BY--NC--SA%204.0-lightgrey" alt="Licença"></a>
</p>

Coletivo independente de infraestrutura científica dedicado a resgatar, estruturar e preservar dados bibliométricos da produção acadêmica brasileira com transparência metodológica, schemas auditáveis e softwares livres.

---

## Bases de Dados Abertas (`*-open-database`)

Acervos públicos em formatos abertos (`JSON`, `CSV`, `SQLite`), validados contra [`BRAN-Org/schemas`](https://github.com/BRAN-Org/schemas) e acompanhados de mapa de cobertura temporal.

| Base | Acervo / Evento | Cobertura | Registros | Confiabilidade | Zenodo |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [enancib-open-database](https://github.com/BRAN-Org/enancib-open-database) | ENANCIB (`1994–2026`) | `25/25 edições` | **6.998** | 🟢 `100/100` | [DOI](https://doi.org/10.5281/zenodo.23593583) |
| [datagramazero-open-database](https://github.com/BRAN-Org/datagramazero-open-database) | DataGramaZero (`1999–2015`) | `17/17 anos` | **487** | 🟢 `100/100` | [DOI](https://doi.org/10.5281/zenodo.23593504) |
| [ebbc-open-database](https://github.com/BRAN-Org/ebbc-open-database) | EBBC (`2008–2026`) | `8/10 edições` | **808** | 🟡 `84/100` | [DOI](https://doi.org/10.5281/zenodo.23653261) |
| [abec-open-database](https://github.com/BRAN-Org/abec-open-database) | ABEC Meeting (`2013–2025`) | `13/13 anos` | **259** | 🟠 `69/100` | [DOI](https://doi.org/10.5281/zenodo.23595236) |
| [cbbd-open-database](https://github.com/BRAN-Org/cbbd-open-database) | CBBD (`1954–2026`) | `17/31 edições` | **3.385** | 🔴 `39/100` | — |

<details>
<summary><b>Como funciona o Índice de Confiabilidade BRAN (0–100)</b></summary>
<br>

Cada base recebe uma pontuação automática (`0–100`) calculada pelo motor da CRONA com base em 5 dimensões auditáveis (schema JSON, cobertura histórica de edições, rastreabilidade por ID/DOI, completude de metadados na origem e preservação criptográfica/Zenodo):

- 🟢 **85 – 100 (Verde — Auditado e Completo):** Acervo completo, schema validado, rastreabilidade íntegra e preservação verificada.
- 🟡 **70 – 84 (Amarelo — Fiel à Fonte / Cobertura Parcial):** Dados íntegros, mas o acervo possui lacunas históricas documentadas na fonte original (ex.: edições pré-OJS ausentes no EBBC).
- 🟠 **40 – 69 (Laranja — Em Averiguação):** Base em processo ativo de saneamento, conferência de autoria ou revisão de metadados.
- 🔴 **0 – 39 (Vermelho — Acervo Fragmentado / Crítico):** Grande proporção de edições históricas não digitalizadas (ex.: lacuna 1983–2011 do CBBD) ou base ainda não auditada.

> **Regra de Origem:** A BRAN preserva fidelidade estrita à fonte primária e nunca inventa dados ausentes.

</details>

---

## Softwares, Aplicativos & Padrões

| Repositório | Tipo | Descrição |
| :--- | :---: | :--- |
| [bran-api](https://github.com/BRAN-Org/bran-api) | `Web / API REST` | Portal oficial e API REST federada para consulta e exportação dos acervos. |
| [bibliolatam](https://github.com/BRAN-Org/bibliolatam) | `Pacote R / Shiny` | Coletores e normalizadores de bases latino-americanas (SciELO, BDTD, Oasisbr, Redalyc) para `bibliometrix`. |
| [schemas](https://github.com/BRAN-Org/schemas) | `JSON Schema` | Contratos canônicos (`article.v1`, `event.v1`, `provenance.v1`) e fórmula de confiabilidade. |

---

## Governança & Participação

- **[Governança e Princípios Éticos](https://github.com/BRAN-Org/.github/blob/main/GOVERNANCE.md)** — Diretrizes sobre ciência aberta, pesquisas pessoais, ética de dados e Zenodo.
- **[Guia de Contribuição](https://github.com/BRAN-Org/.github/blob/main/CONTRIBUTING.md)** — Como reportar inconsistências em dados ou contribuir com código.
- **[Código de Conduta](https://github.com/BRAN-Org/.github/blob/main/CODE_OF_CONDUCT.md)** & **[Segurança e LGPD](https://github.com/BRAN-Org/.github/blob/main/SECURITY.md)**.
- **Contato:** `gabrielngama@gmail.com` · [Submeter dataset ou acervo](https://forms.gle/jNBuP1mjyUXc6v1fA)
