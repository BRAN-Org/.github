# Guia de Contribuição — BRAN Org

Toda a comunidade acadêmica e técnica — pesquisadores, bibliotecários, cientistas de dados e desenvolvedores — é bem-vinda para colaborar com a **BRAN Org**.

---

## 1. Apontamento de Inconsistências em Bases de Dados (`*-open-database`)

Se você encontrou um título truncado, autor incorreto, DOI quebrado ou lacuna documental em alguma base:

1. Acesse o repositório correspondente (ex.: [`enancib-open-database`](https://github.com/BRAN-Org/enancib-open-database)).
2. Abra uma **Issue** descrevendo o registro e informe o **link oficial da publicação primária**.
3. **Política de PRs em Dados:** Para preservar a rastreabilidade e os hashes em `provenance.json`, correções em arquivos `data/*` são consolidadas pelos mantenedores a partir das Issues reportadas (PRs externos diretos em dados brutos não são aceitos).

---

## 2. Contribuição com Código, Apps e Schemas

Pull Requests são muito bem-vindos em [`bran-api`](https://github.com/BRAN-Org/bran-api), [`bibliolatam`](https://github.com/BRAN-Org/bibliolatam) e [`schemas`](https://github.com/BRAN-Org/schemas):

1. Faça um *fork* do repositório e crie uma branch (`feature/nome` ou `fix/descricao`).
2. Inclua ou atualize os testes automatizados correspondentes.
3. Utilize commits objetivos no padrão [Conventional Commits](https://www.conventionalcommits.org/) (`feat:`, `fix:`, `docs:`, `test:`).
4. Abra o Pull Request descrevendo o problema resolvido e os testes executados.

---

## 3. Indicação de Novos Acervos Científicos

Conhece anais de conferências ou periódicos brasileiros em risco de desaparecimento digital (*link rot*)?

- Envie a sugestão pelo **[Formulário de Submissão de Datasets](https://forms.gle/jNBuP1mjyUXc6v1fA)** ou abra uma Issue em [`BRAN-Org/.github`](https://github.com/BRAN-Org/.github/issues).

---

## 4. Diretrizes Obrigatórias

- **Fidelidade à origem:** Nunca invente ou deduza valores ausentes na fonte original.
- **Ética de dados:** Não envie scripts de scraping abusivo, bypass de paywalls/CAPTCHAs ou coleta de dados pessoais sensíveis.
- **Conduta e Segurança:** Respeite o [Código de Conduta](CODE_OF_CONDUCT.md) e a [Política de Segurança e LGPD](SECURITY.md).
