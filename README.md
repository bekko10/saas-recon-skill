# saas-recon

Skill para [Claude Code](https://docs.anthropic.com/en/docs/claude-code) que automatiza o **reverse engineering completo de sites e SaaS**, guiando o agente por 7 fases sequenciais de mapeamento.

Baseada na metodologia validada no projeto Clone NaiaFlow REA.

## O que faz

- Mapeia todas as rotas, componentes e fluxos de um SaaS/site
- Captura screenshots categorizados de cada estado da UI
- Documenta fluxos interativos passo a passo (cadastro, criação, edição)
- Extrai links, materiais e conteúdo de cursos/tutoriais
- Analisa vídeos promocionais para descobrir o motor/core do produto
- Registra tudo no Obsidian em formato estruturado
- Adapta o processo ao tipo de SaaS (IA, e-commerce, LMS, B2B, social)

## Instalação

Copie a pasta `saas-recon/` para o diretório de skills do Claude Code:

```bash
# Linux/macOS
cp -r saas-recon/ ~/.claude/skills/

# Windows (PowerShell)
Copy-Item -Recurse saas-recon\ $env:USERPROFILE\.claude\skills\
```

## Uso

No Claude Code, use qualquer um destes gatilhos:

- `mapeie este SaaS https://exemplo.com`
- `utilize a skill saas-recon`
- `clone este site`
- `reverse engineering de https://exemplo.com`
- `analise esta plataforma`

A skill guiará o agente pelas 7 fases automaticamente.

## Estrutura

```
saas-recon/
└── SKILL.md # Instruções completas da skill (7 fases + checklist)
```

## Fases do RE

1. **Setup e Reconhecimento Inicial** — conexão, stack, estrutura de diretórios
2. **Mapeamento de Rotas e Estrutura** — descoberta de todas as páginas
3. **Captura Sistemática de Screenshots** — documentação visual completa
4. **Mapeamento de Componentes e UI** — catálogo de componentes e design tokens
5. **Fluxos Interativos** — documentação passo a passo de cada fluxo
6. **Extração de Conteúdo** — cursos, tutoriais, links, materiais
7. **Análise de Vídeos + Registro Final** — motor/core do produto + consolidação no Obsidian

## Licença

MIT