# Como Contribuir — BRAN Org

Pesquisadores, bibliotecários e desenvolvedores são bem-vindos para colaborar com as bases e softwares da **BRAN Org**.

---

## 1. Corrigir Dados em `*-open-database`

Encontrou título cortado, autor ausente, DOI incorreto ou erro de registro?

1. Acesse o repositório da base (ex.: [`enancib-open-database`](https://github.com/BRAN-Org/enancib-open-database)).
2. Abra uma **Issue** informando o registro e o **link da fonte oficial** com o dado correto.
3. Os mantenedores consolidam a correção nos arquivos `.json`, `.csv` e `.sqlite` e atualizam o `provenance.json` (PRs externos diretos em `data/` não são mesclados para manter a rastreabilidade dos hashes).

---

## 2. Contribuir com Código (`bran-api`, `bibliolatam`, `schemas`)

1. Faça um *fork* do repositório e crie uma branch (`feature/nome` ou `fix/descricao`).
2. Adicione ou atualize os testes automatizados.
3. Use commits claros no padrão [Conventional Commits](https://www.conventionalcommits.org/) (`feat:`, `fix:`, `docs:`, `test:`).
4. Abra o Pull Request explicando o que mudou.

---

## 3. Indicar Novos Acervos

Conhece anais de eventos ou periódicos brasileiros em risco de perda digital?

- Preencha o **[Formulário de Submissão](https://forms.gle/jNBuP1mjyUXc6v1fA)** ou abra uma Issue em [`BRAN-Org/.github`](https://github.com/BRAN-Org/.github/issues).

---

## 4. Regras Básicas

- Não envie scripts de scraping agressivo, bypass de bloqueios/CAPTCHAs ou dados pessoais privados.
- Nunca invente valores ausentes na publicação original.
- Siga o [Código de Conduta](CODE_OF_CONDUCT.md) e a [Política de Segurança e LGPD](SECURITY.md).
