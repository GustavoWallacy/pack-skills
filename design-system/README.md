# Design system

Montar e ver o design system do projeto: tokens e componentes, cada um
renderizado com seus estados.

| Skill | Para quê | Onde está | Licença |
|---|---|---|---|
| `building-components` | componente novo ou alterado no DS: props, acessibilidade, teclado, composição, tipos | 🔗 [vercel/components.build](https://github.com/vercel/components.build/tree/main/skills/building-components) | Apache-2.0 |
| **Storybook** (6 skills, instalam juntas) | ver e documentar o DS no navegador | 🔗 [storybookjs/skills](https://github.com/storybookjs/skills) | não declarada ¹ |
| ↳ `storybook-init` | instala o Storybook num projeto que ainda não tem | | |
| ↳ `storybook-setup` | configura o preview e cria stories dos componentes reais | | |
| ↳ `write-stories` | regras para escrever stories (estados, play functions, mocks) | | |
| ↳ `ui-review` | página de revisão com os componentes e estados renderizados | | |
| ↳ `test-stories` | roda os testes das stories, com checagem de acessibilidade | | |
| ↳ `component-docs` | consulta props e uso dos componentes documentados | | |

¹ O repositório do Storybook não declara licença: por isso as skills ficam só
como endereço (🔗), nunca copiadas para cá.

## Instalar

```bash
npx skills add vercel/components.build --skill building-components -a claude-code
npx skills add storybookjs/skills --skill storybook-init --skill storybook-setup --skill write-stories --skill ui-review --skill test-stories --skill component-docs -a claude-code
```

Links das skills de terceiros: [`externas.yaml`](externas.yaml).
