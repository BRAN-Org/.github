<p align="left">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/BRAN-Org/.github/main/assets/bran-banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/BRAN-Org/.github/main/assets/bran-banner-light.svg">
    <img alt="BRAN — Brazilian Research Archive Network" src="https://raw.githubusercontent.com/BRAN-Org/.github/main/assets/bran-banner-light.svg" width="340">
  </picture>
</p>

<p align="left">
  <img src="https://img.shields.io/badge/Bases%20Abertas-5-2ea44f" alt="Bases Abertas">
  <img src="https://img.shields.io/badge/Artigos%20Catalogados-11.937-blue" alt="Artigos Catalogados">
  <a href="https://www.budapestopenaccessinitiative.org/"><img src="https://img.shields.io/badge/BOAI-Ci%C3%AAncia%20Aberta-orange" alt="BOAI"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/Licen%C3%A7a-GPLv3%20%7C%20CC%20BY--NC--SA%204.0-lightgrey" alt="Licença"></a>
</p>

*Infraestrutura aberta para coletar, padronizar e publicar dados científicos brasileiros*

A **BRAN** (*Brazilian Research Archive Network*) reúne, audita e publica bases bibliográficas de eventos e periódicos científicos do Brasil. Ela transforma anais e acervos dispersos em pacotes padronizados (`JSON`, `CSV` e `SQLite`), acompanhados de portal de busca, API aberta e ferramentas de análise.

A BRAN é voltada para pesquisadores, bibliotecários, cientistas da informação, grupos de cientometria, editores acadêmicos e qualquer pessoa que precise consultar ou compartilhar dados bibliográficos abertos.

---

## Bases de Dados Abertas (`*-open-database`)

| Base | Acervo / Evento | Cobertura | Registros | Maturidade | Zenodo |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [enancib-open-database](https://github.com/BRAN-Org/enancib-open-database) | ENANCIB (`1994–2026`) | `25/25 edições` | **6.998** | 🟢 `100/100` | [DOI](https://doi.org/10.5281/zenodo.23593583) |
| [datagramazero-open-database](https://github.com/BRAN-Org/datagramazero-open-database) | DataGramaZero (`1999–2015`) | `17/17 anos` | **487** | 🟢 `100/100` | [DOI](https://doi.org/10.5281/zenodo.23593504) |
| [ebbc-open-database](https://github.com/BRAN-Org/ebbc-open-database) | EBBC (`2008–2026`) | `8/10 edições` | **808** | 🟡 `85/100` | [DOI](https://doi.org/10.5281/zenodo.23653261) |
| [abec-open-database](https://github.com/BRAN-Org/abec-open-database) | ABEC Meeting (`2013–2025`) | `13/13 anos` | **259** | 🟠 `68/100` | [DOI](https://doi.org/10.5281/zenodo.23595236) |
| [cbbd-open-database](https://github.com/BRAN-Org/cbbd-open-database) | CBBD (`1954–2026`) | `17/31 edições` | **3.385** | 🟠 `68/100` | — |

<details>
<summary><b>Como funciona o Índice de Maturidade (0–100)</b></summary>
<br>

A nota (`0–100`) mede o quanto cada base está pronta para uso em pesquisa bibliométrica a partir de cinco verificações automáticas: schema JSON e unicidade de IDs (`25 pts`), paridade entre `.json`, `.csv` e `.sqlite` + SHA-256 (`10 pts`), acesso ao PDF ou página original (`20 pts`), preenchimento de título, autoria e ano (`15 pts`) e cobertura das edições históricas (`30 pts`):

- 🟢 **90 – 100 (Completo e Auditado):** Cobertura integral (`>= 95%`), formatos sincronizados e links preservados.
- 🟡 **70 – 89 (Validado / Cobertura Parcial):** Dados auditados, mas faltam edições antigas na fonte original (ex.: 1º e 2º EBBC).
- 🟠 **50 – 69 (Em Curadoria / Acervo Fragmentado):** Base em revisão de metadados (ex.: ABEC) ou com mais de 40% das edições ausentes em meio digital (ex.: lacuna 1983–2011 do CBBD).
- 🔴 **0 – 49 (Bruto / Erro Estrutural):** Base recém-extraída, com falha de schema, IDs duplicados ou dessincronia entre formatos.

> Dados ausentes na fonte original permanecem `null` ou `N/A` — nenhum campo é inventado ou inferido.

</details>

---

## Softwares, Aplicativos & Padrões

| Repositório | Tipo | Descrição |
| :--- | :---: | :--- |
| [bran-api](https://github.com/BRAN-Org/bran-api) | `Web / API REST` | Portal de busca e API REST para consulta e exportação dos acervos. |
| [bibliolatam](https://github.com/BRAN-Org/bibliolatam) | `Pacote R / Shiny` | Coletores e normalizadores de bases latino-americanas (SciELO, BDTD, Oasisbr, Redalyc) para `bibliometrix`. |
| [schemas](https://github.com/BRAN-Org/schemas) | `JSON Schema` | Esquemas (`article.v1`, `event.v1`, `provenance.v1`) e especificação do Índice de Maturidade. |

---

## Governança & Participação

- **[Governança e Princípios](https://github.com/BRAN-Org/.github/blob/main/GOVERNANCE.md)** — Licenças, diretrizes para pesquisas pessoais, ética de dados e Zenodo.
- **[Como Contribuir](https://github.com/BRAN-Org/.github/blob/main/CONTRIBUTING.md)** — Reporte de erros em dados e envio de código.
- **[Código de Conduta](https://github.com/BRAN-Org/.github/blob/main/CODE_OF_CONDUCT.md)** · **[Segurança e LGPD](https://github.com/BRAN-Org/.github/blob/main/SECURITY.md)**
- **Contato:** `gabrielngama@gmail.com` · [Sugerir acervo](https://forms.gle/jNBuP1mjyUXc6v1fA)
