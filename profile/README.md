<p align="left">
  <img alt="BRAN — Brazilian Research Archive Network" src="https://raw.githubusercontent.com/BRAN-Org/.github/main/assets/bran-banner-transparent.svg" width="280">
</p>

<p align="left">
  <img src="https://img.shields.io/badge/Bases%20Abertas-5-2ea44f" alt="Bases Abertas">
  <img src="https://img.shields.io/badge/Artigos%20Catalogados-12.535-blue" alt="Artigos Catalogados">
  <a href="https://www.budapestopenaccessinitiative.org/"><img src="https://img.shields.io/badge/BOAI-Ci%C3%AAncia%20Aberta-orange" alt="BOAI"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/Licen%C3%A7a-GPLv3%20%7C%20CC%20BY--NC--SA%204.0-lightgrey" alt="Licença"></a>
</p>

*Bases abertas e ferramentas para pesquisar a produção científica brasileira*

A **BRAN** (*Brazilian Research Archive Network*) reúne, audita e publica bases bibliográficas de eventos e periódicos científicos do Brasil. Transformamos anais e acervos dispersos em dados prontos para uso em `JSON`, `CSV` e `SQLite`, junto com schemas abertos e ferramentas de análise.

A BRAN é voltada para pesquisadores, bibliotecários, cientistas da informação, grupos de cientometria, editores acadêmicos e qualquer pessoa que precise consultar ou compartilhar dados bibliográficos abertos.

---

## Bases de Dados Abertas (`*-open-database`)

| Base | Acervo / Evento | Cobertura | Registros | Status | Zenodo |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [enancib-open-database](https://github.com/BRAN-Org/enancib-open-database) | ENANCIB (`1994–2026`) | `26/26 edições` | **7.595** | 🟢 Completo | [DOI](https://doi.org/10.5281/zenodo.23593583) |
| [datagramazero-open-database](https://github.com/BRAN-Org/datagramazero-open-database) | DataGramaZero (`1999–2015`) | `17/17 anos` | **487** | 🟢 Completo | [DOI](https://doi.org/10.5281/zenodo.23593504) |
| [ebbc-open-database](https://github.com/BRAN-Org/ebbc-open-database) | EBBC (`2008–2026`) | `8/9 edições` | **809** | 🟡 Parcial | [DOI](https://doi.org/10.5281/zenodo.23653261) |
| [abec-open-database](https://github.com/BRAN-Org/abec-open-database) | ABEC Meeting (`2013–2025`) | `13/13 anos` | **259** | 🟠 Em curadoria | [DOI](https://doi.org/10.5281/zenodo.23595236) |
| [cbbd-open-database](https://github.com/BRAN-Org/cbbd-open-database) | CBBD (`1954–2026`) | `17/31 edições` | **3.385** | 🟡 Parcial | — |

<details>
<summary><b>Como funciona o Status e Diagnóstico de Completude</b></summary>
<br>

Em vez de uma nota única arbitrária, cada base expõe quatro indicadores objetivos verificados automaticamente em CI (schema JSON, 0 IDs duplicados, paridade `.json`/`.csv`/`.sqlite` e hash SHA-256), além da completude real por campo (`% autores`, `% resumos`, `% keywords`, `% PDF`) e da cobertura histórica de edições:

- 🟢 **Completo:** Integridade técnica validada e série histórica integral catalogada.
- 🟡 **Parcial:** Integridade técnica validada, mas há edições ausentes na fonte digital (ex.: 2º EBBC de 2010; edições impressas/CD-ROM de 1967 e 1983–2011 do CBBD).
- 🟠 **Em curadoria:** Integridade técnica validada, com revisão ativa de metadados pendentes documentada no repositório (ex.: registros sem autor na ABEC).
- 🔴 **Erro estrutural / Bruto:** Falha de schema, IDs duplicados, erro UTF-8 ou dessincronia entre formatos.

> Dados ausentes na fonte original permanecem `null` ou `N/A` — nenhum campo é inventado ou inferido.

</details>

---

## Softwares, Aplicativos & Padrões

| Repositório | Tipo | Descrição |
| :--- | :---: | :--- |
| [bibliolatam](https://github.com/BRAN-Org/bibliolatam) | `Pacote R / Shiny` | Coletores e normalizadores de bases latino-americanas (SciELO, BDTD, Oasisbr, Redalyc) para `bibliometrix`. |
| [schemas](https://github.com/BRAN-Org/schemas) | `JSON Schema` | Esquemas (`article.v1`, `event.v1`, `provenance.v1`) para validação de acervos e proveniência. |

---

## Governança & Participação

- **[Governança e Princípios](https://github.com/BRAN-Org/.github/blob/main/GOVERNANCE.md)** — Licenças, diretrizes para pesquisas pessoais, ética de dados e Zenodo.
- **[Como Contribuir](https://github.com/BRAN-Org/.github/blob/main/CONTRIBUTING.md)** — Reporte de erros em dados e envio de código.
- **[Código de Conduta](https://github.com/BRAN-Org/.github/blob/main/CODE_OF_CONDUCT.md)** · **[Segurança e LGPD](https://github.com/BRAN-Org/.github/blob/main/SECURITY.md)**
- **Contato:** `gabrielngama@gmail.com` · [Sugerir acervo](https://forms.gle/jNBuP1mjyUXc6v1fA)
