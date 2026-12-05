# Protótipo

Telas clicáveis antes do código real, para aprovar layout e fluxo.

| Skill | Para quê | Onde está | Licença |
|---|---|---|---|
| **OpenDesign** (8 skills, instalam juntas) | protótipos em HTML no estilo do Claude Design, numa pasta local do projeto | 🔗 [manalkaff/opendesign](https://github.com/manalkaff/opendesign) | MIT |
| ↳ `opendesign` | entrada: entrevista, lê o design system e escolhe a skill do artefato | | |
| ↳ `wireframe` | 3 a 5 esboços de baixa fidelidade (esqueleto) lado a lado | | |
| ↳ `interactive-prototype` | protótipo clicável de alta fidelidade, com moldura de celular ou desktop | | |
| ↳ `make-tweakable` | painel "Tweaks" para trocar variantes, cores e textos ao vivo | | |
| ↳ `create-design-system` | importa o design system do código para a pasta do OpenDesign | | |
| ↳ `handoff-to-claude-code` | especificação da tela aprovada para implementar | | |
| ↳ `setup-opendesign` · `run-opendesign` | criam a pasta `opendesign/` e sobem o preview local | | |

Ficam de fora `frontend-design` (mesmo nome da skill da Anthropic, com
estética própria) e `make-a-deck` (slides).

## Cuidados ao usar

Escreva no `CLAUDE.md` do projeto (o `/start-project` já escreve):

- **Preview só da pasta e só no localhost.** A `run-opendesign` serve a raiz
  do projeto em todas as interfaces de rede, o que expõe o `.env`. Use:
  `python -m http.server 8289 --bind 127.0.0.1 --directory opendesign`.
- **Visualizador local.** A `setup-opendesign` baixa o `viewer.html` da
  branch main do GitHub; copie o que vem com a skill
  (`.claude/skills/opendesign/viewer.html`) para `opendesign/index.html`.
- **`/opendesign/` no `.gitignore`** (com a barra inicial; sem ela, ignora também a skill `.claude/skills/opendesign`): protótipo é local, não vai para a
  produção.
- **O design system de verdade é o do código**; o de
  `opendesign/design-systems/` é cópia gerada dele.

## Instalar

```bash
npx skills add manalkaff/opendesign --skill opendesign --skill setup-opendesign --skill run-opendesign --skill wireframe --skill interactive-prototype --skill make-tweakable --skill create-design-system --skill handoff-to-claude-code -a claude-code
```

Links das skills de terceiros: [`externas.yaml`](externas.yaml).
