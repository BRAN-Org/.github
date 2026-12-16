# Governança e Princípios da BRAN Org

A **BRAN Org** (**Brazilian Research Archive Network**) é um coletivo independente voltado à ciência aberta, preservação bibliométrica e desenvolvimento de infraestrutura de dados e softwares livres para pesquisa.

---

## 1. Licenciamento e Acesso Aberto

- **Código e Softwares:** Distribuídos sob licença livre **GNU GPLv3** (ou compatível declarada no repositório).
- **Bases de Dados e Acervos:** Disponibilizados sob **CC BY-NC-SA 4.0** (uso acadêmico e científico aberto, com atribuição).
- **Compromisso Público:** Os acervos e ferramentas da organização permanecem gratuitos, auditáveis e abertos.

---

## 2. Princípios Culturais e Compromissos dos Membros

A BRAN Org existe para conectar pesquisadores, bibliotecários e desenvolvedores comprometidos com a **ciência aberta** e o **manejo ético de dados** — tanto nos projetos da organização quanto em suas pesquisas pessoais:

1. **Abertura de Dados nas Pesquisas Pessoais:**
   Todo membro compromete-se a disponibilizar publicamente os dados e bancos de dados estruturados de suas próprias pesquisas acadêmicas em formatos abertos (`JSON`, `CSV`, `SQLite` ou equivalentes), promovendo transparência e reuso científico.
2. **Postura Ética no Manejo e Coleta de Dados:**
   É incompatível com os princípios da organização a criação, publicação ou distribuição — mesmo em projetos pessoais — de scripts de *scraping* ou *parsing* antiéticos, contorno de *paywalls*/CAPTCHAs, violação deliberada de bloqueios ou exposição de dados pessoais sensíveis. Ferramentas mantidas pelo grupo operam exclusivamente sobre fontes públicas oficiais, APIs abertas ou arquivos exportados legitimamente.
3. **Reprodutibilidade via Zenodo (Quando Possível):**
   Incentiva-se que membros e mantenedores preservem versões citáveis de suas pesquisas e bases no **Zenodo** (com `CITATION.cff` e `.zenodo.json`) sempre que técnica e legalmente possível.
4. **Inviolabilidade da Fonte Primária:**
   Em qualquer base de dados mantida ou publicada pelos membros, é proibido inventar, interpolar ou deduzir metadados ausentes na fonte original. Campos inexistentes na origem permanecem estritamente `null` ou `N/A`.

---

## 3. Papéis e Decisões

- **Mantenedores de Projeto:** Conduzem a arquitetura, validação de schemas, curadoria e releases dos repositórios sob sua responsabilidade.
- **Colaboradores:** Contribuem com código, testes, apontamento de inconsistências e melhorias de documentação via Issues e Pull Requests.
- **Automações Auditáveis:** Processos de validação estrutural e cálculo do Índice de Confiabilidade (`0–100`) são executados de forma transparente via GitHub Actions.
