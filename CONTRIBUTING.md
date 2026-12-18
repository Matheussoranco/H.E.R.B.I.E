# Contribuindo

Obrigado pelo interesse em contribuir!

> **Nota:** O H.E.R.B.I.E. é um workspace de pesquisa pessoal e, no momento, **não aceita issues nem pull requests externos** — contribuições ao RP1 devem ser enviadas aos repositórios upstream (consulte a seção *Contact* do `README.md`). Este documento registra os padrões de commit e de segurança seguidos pelo mantenedor e passa a valer como guia caso o repositório venha a aceitar contribuições.

## Fluxo

1. Abra uma issue descrevendo o bug, a sugestão ou a funcionalidade antes de começar trabalho grande.
2. Trabalhe em branches curtas e focadas, a partir da branch padrão.
3. Faça commits pequenos e atômicos, com mensagem clara (imperativo; escopo quando fizer sentido, ex.: `fix(web): ...`).
4. Abra um Pull Request explicando o quê, por quê e como testou.

## Regras de segurança para commits e contribuições

- **Nunca commite segredos**: senhas, tokens, chaves de API, certificados ou dados pessoais. Use variáveis de ambiente ou arquivos ignorados pelo git (ex.: `.env`).
- **Revise o diff antes de commitar** (`git diff --staged`). Se possível, rode um verificador de segredos (ex.: gitleaks) antes do push.
- **Assine seus commits** (GPG ou SSH) quando possível — isso comprova a autoria e a integridade do histórico.
- **Não faça force push** em branches compartilhadas nem reescreva o histórico da branch padrão.
- **Não desative verificações de segurança** (secret scanning, auditoria de dependências, linters, CI) apenas para "passar".
- **Dependências**: adicione ou atualize com critério — verifique manutenção, licença e vulnerabilidades conhecidas antes de incluir.
- **Código de terceiros**: não cole trechos sob licença incompatível com a deste projeto; cite a origem.
- **Vulnerabilidades**: reporte pelo canal privado descrito em `SECURITY.md` — nunca em issue pública.

## Testes

- Rode os testes existentes e acrescente ou ajuste testes para o que mudar.
- PRs devem passar nos testes e na CI configurados.
