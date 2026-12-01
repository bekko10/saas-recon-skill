---
name: saas-recon
description: >-
  Reverse engineering completo de sites e SaaS para mapeamento de clone/recriação.
  Use esta skill SEMPRE que o usuário pedir para mapear, analisar, clonar ou fazer
  reverse engineering de qualquer site, SaaS, plataforma web ou aplicação. Gatilhos:
  "mapeie este SaaS", "utilize a skill saas-recon", "clone este site", "reverse
  engineering de", "analise esta plataforma", "mapeamento completo de", "entenda como
  funciona este site". Mesmo que o usuário não mencione explicitamente "recon" ou
  "mapeamento", se ele colar uma URL de um SaaS/site e pedir para entender, copiar,
  recriar ou analisar a estrutura, ATIVE ESTA SKILL. Inclui navegação de rotas, captura
  de screenshots categorizados, mapeamento de UI/componentes, fluxos de criação/cadastro,
  extração de links/materiais de cursos, análise de vídeos promocionais e registro no Obsidian.
---

# SaaS Recon — Reverse Engineering Completo de Sites e SaaS

Esta skill guia o agente passo a passo pelo processo completo de mapeamento de um SaaS ou site, garantindo cobertura total de rotas, componentes, fluxos e funcionalidades. Baseada na metodologia validada no projeto Clone NaiaFlow REA.

## Visão Geral do Processo

O RE de um SaaS segue 7 fases sequenciais. Cada fase produz artefatos específicos que alimentam a próxima. **Nunca pule fases** — cada uma constrói sobre a anterior.

```
Fase 1: Setup e Reconhecimento Inicial
Fase 2: Mapeamento de Rotas e Estrutura
Fase 3: Captura Sistemática de Screenshots
Fase 4: Mapeamento de Componentes e UI
Fase 5: Fluxos Interativos (cadastro, criação, edição)
Fase 6: Extração de Conteúdo (cursos, tutoriais, materiais)
Fase 7: Análise de Vídeos Promocionais + Registro Final
```

## Pré-requisitos

Antes de começar, confirme com o usuário:

1. **URL alvo** — qual site/SaaS mapear
2. **Credenciais** — login/senha ou sessão ativa no navegador
3. **Restrições de gasto** — há limite de créditos/dinheiro? (padrão: ZERO gasto real)
4. **Destino do registro** — caminho do vault Obsidian ou outro formato
5. **Escopo** — mapeamento completo ou focado em áreas específicas?
6. **Stack alvo** — qual tecnologia será usada para o clone? (ajuda a priorizar o que mapear)

Se o usuário já tiver o navegador aberto com sessão ativa, use CDP/DevTools MCP. Caso contrário, peça para abrir e logar antes de iniciar.

---

## Fase 1: Setup e Reconhecimento Inicial

### Objetivo
Estabelecer conexão com o site, identificar tecnologia base e criar estrutura de diretórios.

### Passos

1. **Conectar ao navegador** via CDP/DevTools MCP ou Playwright
2. **Identificar stack** inspecionando headers, source maps, meta tags:
   - Framework (Next.js, React, Vue, etc.)
   - CSS approach (Tailwind, CSS Modules, styled-components)
   - State management (Redux, Zustand, Context)
   - Auth mechanism (JWT, session, OAuth)
3. **Criar estrutura de diretórios** no workspace:
   ```
   <project-dir>/
   ├── screenshots/
   │   ├── 01-pages/          # Páginas principais
   │   ├── 02-modals-dialogs/ # Modais, dropdowns, overlays
   │   ├── 03-flows/          # Fluxos passo-a-passo
   │   ├── 04-components/     # Componentes isolados
   │   └── 05-courses/        # Screenshots de cursos/tutoriais
   ├── cursos/                # Links e materiais extraídos
   ├── videos/                # Frames extraídos de vídeos
   └── docs/                  # Documentação gerada
   ```
4. **Criar nota inicial no Obsidian** com metadados do projeto:
   - URL, data de início, stack identificada, escopo, restrições

### Artefatos
- Estrutura de diretórios criada
- Nota Obsidian inicial com metadados
- Stack documentada

---

## Fase 2: Mapeamento de Rotas e Estrutura

### Objetivo
Descobrir TODAS as rotas/páginas do SaaS e suas relações.

### Passos

1. **Listar rotas visíveis** na sidebar/navbar/footer
2. **Navegar sistematicamente** por cada rota, registrando:
   - URL path
   - Nome da seção/página
   - Componentes principais visíveis
   - Sub-rotas ou rotas dinâmicas descobertas
3. **Verificar rotas ocultas**:
   - Links em emails, tooltips, breadcrumbs
   - URLs mencionadas em JS/source code
   - Rotas de API (via Network tab)
4. **Mapear hierarquia** de navegação (sidebar → submenu → página)
5. **Registrar tabela de rotas** no Obsidian:

| Rota | Seção | Descrição | Observações |
|------|-------|-----------|-------------|
| `/` | Início | Dashboard principal | Banner promo, carrossel |
| `/generations` | Galeria | Estúdio de criação | Overlay de clones |

### Pontos de Atenção
- SPAs podem ter rotas que não aparecem na URL bar — inspecionar router config
- Rotas protegidas podem exigir plano específico — documentar mas não tentar acessar sem permissão
- Algumas rotas são carregadas lazy — navegar até elas para garantir descoberta

### Artefatos
- Tabela completa de rotas no Obsidian
- Mapa de navegação (hierarquia)

---

## Fase 3: Captura Sistemática de Screenshots

### Objetivo
Documentar visualmente CADA estado significativo da interface.

### Estratégia de Captura

Para CADA página/rota:
1. Screenshot do estado inicial (topo da página)
2. Scroll completo com screenshots a cada viewport
3. Expandir TODOS os dropdowns, menus, accordions
4. Abrir TODOS os modais/dialogs disponíveis
5. Hover sobre elementos com tooltips
6. Estados vazios vs. populados
7. Estados de erro/loading (se acessíveis sem risco)

### Categorização Obrigatória

Nomeie screenshots com prefixo numérico para ordenação:
```
01-pages/01-dashboard-top.png
01-pages/02-dashboard-scroll-bottom.png
02-modals-dialogs/01-modal-criar-clone.png
03-flows/01-flow-upload-step1.png
```

### Regras Críticas
- **NUNCA gastar créditos/recursos** durante captura
- Parar ANTES de qualquer ação que consuma recursos (botão "Gerar", "Comprar", etc.)
- Navegar até o último passo seguro de cada fluxo
- Se um modal tem múltiplas abas/steps, capturar TODAS
- Para formulários: preencher com dados fictícios e capturar estados validados

### Artefatos
- Screenshots categorizados cobrindo todas as páginas e estados
- Índice de screenshots no Obsidian

---

## Fase 4: Mapeamento de Componentes e UI

### Objetivo
Documentar cada componente reutilizável, suas props/estados e padrões de design.

### Passos

1. **Identificar componentes persistentes**:
   - Sidebar/navbar (itens, badges, menus expandíveis)
   - Footer (links, textos legais)
   - Bate-papo/painéis laterais
   - Botões flutuantes/FABs
   - Toasts/notificações

2. **Para cada componente, documentar**:
   - Elementos visuais (ícones, textos, cores)
   - Estados (default, hover, active, disabled, expanded)
   - Interações (clique, drag, resize)
   - Responsividade (breakpoints observados)

3. **Mapear padrões de UI**:
   - Cards (tamanho, layout, ações)
   - Tabelas/listas (colunas, filtros, paginação)
   - Formulários (campos, validação, feedback)
   - Modais (tamanho, posição, fechamento)
   - Dropdowns (trigger, posicionamento, busca)

4. **Extrair tokens de design** (se possível via DevTools):
   - Cores primárias/secundárias
   - Tipografia (fontes, tamanhos, pesos)
   - Espaçamento (padding, gap, margin)
   - Border radius, shadows

### Artefatos
- Catálogo de componentes no Obsidian
- Tokens de design documentados
- Padrões de UI identificados

---

## Fase 5: Fluxos Interativos

### Objetivo
Mapear COMPLETAMENTE cada fluxo de criação/cadastro/edição, passo a passo.

### Metodologia

Para CADA fluxo identificado:

1. **Identificar entrada** — botão/link que inicia o fluxo
2. **Percorrer passo a passo** preenchendo com dados fictícios
3. **Documentar cada step**:
   - Campos disponíveis (tipo, validação, defaults)
   - Opções/selects (todas as alternativas)
   - Botões de ação (habilitado/desabilitado, condições)
   - Transições entre steps
   - Feedback visual (loading, progresso, erros)
4. **Testar variações**:
   - Diferentes métodos/modos de entrada
   - Upload de arquivos (tipos aceitos, limites)
   - Campos opcionais vs. obrigatórios
5. **Parar ANTES da execução final** se houver custo/risk
6. **Capturar screenshot de CADA step**

### Fluxos Prioritários
- Cadastro/login
- Criação de entidade principal (clone, projeto, post, etc.)
- Edição/modificação
- Upload de mídia
- Configurações/perfil
- Pagamentos/planos (apenas UI, NUNCA executar)
- Exclusão/desativação

### Artefatos
- Documentação passo-a-passo de cada fluxo no Obsidian
- Screenshots de cada step
- Diagrama de estados/transições (se complexo)

---

## Fase 6: Extração de Conteúdo

### Objetivo
Extrair links, materiais, textos e metadados de cursos, tutoriais, docs e conteúdo gerado pelo usuário.

### Passos

1. **Cursos/Tutoriais**:
   - Listar todos os cursos com instrutor, status, duração
   - Para cada aula: título, duração, materiais anexados
   - Extrair links externos mencionados
   - Baixar materiais disponíveis (PDFs, JSONs, templates)
   - Criar arquivo `.txt` por aula com links e observações
   - **Vídeos**: documentar URL/título mas NÃO baixar automaticamente (muito grande)

2. **Conteúdo Gerado**:
   - Galeria/biblioteca do usuário
   - Templates/presets salvos
   - Histórico de gerações

3. **Textos Legais/Institucionais**:
   - Termos de uso
   - Política de privacidade
   - FAQ/perguntas frequentes
   - Preços/planos (tabela completa)

4. **Links Externos**:
   - Redes sociais
   - Comunidades (Discord, WhatsApp, Telegram)
   - Ferramentas/APIs mencionadas
   - Downloads/integrações

### Artefatos
- Arquivos `.txt` por aula/seção em `cursos/`
- Tabela de links externos no Obsidian
- Materiais baixados organizados

---

## Fase 7: Análise de Vídeos Promocionais + Registro Final

### Objetivo
Usar vídeos promocionais/demo para descobrir funcionalidades não visíveis na UI estática, especialmente o motor/core do produto.

### Análise de Vídeos

1. **Coletar vídeos** da pasta indicada pelo usuário ou do site
2. **Extrair frames** usando watch skill ou ffmpeg:
   ```bash
   python watch.py "<video>" --engine local --detail balanced --question "Descreva o fluxo..."
   ```
3. **Ler frames-chave** para identificar:
   - Telas/UI não capturadas nos screenshots estáticos
   - Fluxos de geração/processamento (o que acontece DEPOIS do botão "Criar")
   - Parâmetros/configurações visíveis apenas durante uso
   - Resultados/outputs do sistema
4. **Sintetizar descobertas** em seções estruturadas no Obsidian

### Registro Final no Obsidian

Consolidar TUDO em uma nota de projeto completa:

```markdown
# [Nome do SaaS] RE

## Status
🟢 Completo | 🟡 Parcial | 🔴 Pendente

## Objetivo
[descrição do que será feito com o mapeamento]

## Stack Identificada
[framework, CSS, auth, etc.]

## Mapa de Rotas
[tabela completa]

## Componentes e UI
[catálogo resumido com links para detalhes]

## Fluxos Mapeados
[lista de fluxos com links para documentação detalhada]

## Motor/Core do Produto
[descobertas dos vídeos + testes interativos]

## Conteúdo Extraído
[cursos, materiais, links]

## Screenshots
[índice organizado por categoria]

## Relacionamentos
[[Projetos/X]] — destino do clone
```

### Artefatos
- Nota Obsidian consolidada e completa
- Descobertas do motor/core documentadas
- Checklist de cobertura (% de rotas/fluxos mapeados)

---

## Regras de Segurança e Ética

1. **ZERO gasto real** — nunca executar ações que consomem créditos/dinheiro sem confirmação explícita
2. **Dados fictícios** — sempre usar nomes/emails/dados inventados em formulários
3. **Respeitar ToS** — documentar restrições legais encontradas, alertar o usuário
4. **Não exfiltrar dados de outros usuários** — apenas mapear a própria conta/sessão
5. **Parar antes de ações destrutivas** — exclusão, cancelamento, etc. requerem confirmação
6. **Rate limiting** — respeitar limites de API, adicionar delays entre requests automatizados

## Adaptação por Tipo de SaaS

Nem todo SaaS tem cursos ou clones. Adapte as fases conforme o alvo:

| Tipo de SaaS | Fases Prioritárias | Fases Opcionais |
|---|---|---|
| Plataforma de IA/Geração | 5 (fluxos), 7 (vídeos) | 6 (cursos) |
| E-commerce | 2 (rotas), 4 (UI), 5 (checkout) | 7 (vídeos) |
| LMS/Cursos | 6 (conteúdo), 5 (progresso) | 7 (vídeos) |
| Dashboard/SaaS B2B | 2 (rotas), 4 (componentes), 5 (CRUD) | 6, 7 |
| App Social | 4 (UI), 5 (interações) | 6, 7 |

## Checklist de Completude

Antes de declarar o RE como completo, verifique:

- [ ] Todas as rotas navegáveis foram visitadas
- [ ] Todos os dropdowns/modals foram expandidos e capturados
- [ ] Pelo menos um fluxo principal foi percorrido até o penúltimo step
- [ ] Screenshots cobrem estados vazios E populados
- [ ] Links externos foram extraídos e catalogados
- [ ] Vídeos promocionais foram analisados (se disponíveis)
- [ ] Nota Obsidian está consolidada e linkada aos índices
- [ ] Stack e arquitetura estão documentadas
- [ ] Restrições/limitações estão registradas