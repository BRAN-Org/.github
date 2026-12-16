# Governança e Princípios — BRAN Org

A **BRAN Org** (**Brazilian Research Archive Network**) reúne pesquisadores e desenvolvedores dedicados à preservação de acervos científicos brasileiros e ao desenvolvimento de ferramentas livres para pesquisa.

---

## 1. Licenciamento

- **Softwares e Scripts:** GNU General Public License v3 (`GPL-3.0`).
- **Bases de Dados:** Creative Commons Attribution-NonCommercial-ShareAlike 4.0 (`CC BY-NC-SA 4.0`).

---

## 2. Compromissos dos Membros

Os princípios abaixo orientam tanto os projetos da organização quanto as **pesquisas pessoais** de quem faz parte do grupo:

1. **Abertura de Dados das Próprias Pesquisas:**
   Membros publicam abertamente os dados e bancos estruturados de suas pesquisas em formatos acessíveis (`JSON`, `CSV`, `SQLite` ou equivalentes).
2. **Manejo Ético de Dados:**
   O grupo reúne pessoas que lidam com dados de forma ética. Não criamos nem publicamos — mesmo em projetos pessoais — scripts de *scraping* abusivo, contorno de *paywalls*/CAPTCHAs ou coleta de informações pessoais sensíveis. Nossas ferramentas usam apenas APIs abertas, protocolos públicos (como OAI-PMH) e exportações legítimas.
3. **Reprodutibilidade via Zenodo (Quando Possível):**
   Sempre que viável técnica e legalmente, datasets e softwares são arquivados no **Zenodo** com `CITATION.cff` e DOI citável.
4. **Fidelidade à Fonte Original:**
   Campos ausentes na publicação primária permanecem `null` ou `N/A`. Nenhum metadado é inventado ou preenchido por suposição.

---

## 3. Organização dos Projetos

- **Mantenedores:** Responsáveis pela curadoria, revisão de PRs e publicação de releases de cada repositório.
- **Colaboradores:** Contribuem com correções, testes, documentação e melhorias de código via Issues e Pull Requests.
