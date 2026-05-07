---
name: marfin-content-calendar-30
description: "Use this skill when the user wants 30 days of content ideas built around 1 central theme — for LinkedIn, X/Twitter, newsletter, or multi-channel content marketing — NOT a generic 'post ideas' brainstorm. Triggers include: 'calendário de conteúdo 30 dias', 'content calendar', '30 dias de posts', 'me ajuda a planejar conteúdo do mês', 'ideias de post pra LinkedIn', 'plano editorial mensal', 'monthly content plan'. The skill takes the central theme + ICP + 1-2 sentences about the user/company, then produces 30 dated ideas with pre-written hooks (1-2 sentences each), a format mix (50% educativo / 30% storytelling / 20% promocional), distribution across 5 formats (post curto, thread/carrossel, vídeo, newsletter, case), and 3 'tentpole posts' marked for higher production effort. Each idea has: day, format, hook, ângulo, CTA. Do NOT use this skill for single-post copywriting (use marfin-landing-copy-engine for sales copy or just ask for a single post), 90-day strategy planning (different scale — calendar is tactical, not strategy), repurposing existing content (different problem — 'turn this video into 5 posts'), or for ad copy variations (different framework — calendar is organic-first)."
license: MIT
version: 1.0.0
author: Marfin Co.
requires_mcp: []
optional_mcps:
  - name: Web Search (Claude built-in)
    why: "fetches current trending topics in the central theme so the calendar surfs the wave instead of being evergreen-only — much higher engagement on tentpole posts"
  - name: Filesystem
    why: "writes the calendar straight to ~/content-calendar/<YYYY-MM>.csv (Notion-importable) so the user doesn't paste 30 rows manually"
---

# Marfin Content Calendar 30

## What this skill does

Takes a central theme + ICP + 1-2 sentences about the user, and produces a 30-day content calendar with pre-written hooks, format mix (50% educativo / 30% storytelling / 20% promocional), distribution across 5 formats (post curto, thread/carrossel, vídeo, newsletter, case), and 3 tentpole posts marked for higher production effort. Each entry has day, format, hook (1-2 sentences ready to develop), ângulo (what the post argues), and CTA.

The skill refuses to generate "10 LinkedIn ideas about X" — calendar is structured, not a list. It refuses to repeat the same hook formula 30 times.

## When to use

Trigger on:
- "calendário de conteúdo 30 dias" / "content calendar"
- "me ajuda a planejar o conteúdo do mês"
- "ideias pra LinkedIn em 30 dias"
- "plano editorial mensal"
- Pre-launch / pre-campaign window of 30-45 days

Do NOT trigger for:
- Single-post copywriting (use `marfin-landing-copy-engine` pra sales, ou apenas peça 1 post)
- 90-day or quarterly strategy (escala diferente — calendar é tactical)
- Repurposing existing content ("transforma esse vídeo em 5 posts" — outro problema)
- Ad copy variations (framework diferente, calendar é organic-first)
- Pure newsletter editorial planning (newsletter é 1 formato — calendar mistura 5)

## Required setup

None. Pure-LLM skill.

If Web Search is enabled, the skill fetches trending topics in the central theme to surf the wave on tentpole posts. Without it, hooks são evergreen mas perdem timeliness.

If Filesystem MCP enabled, writes calendar to `~/content-calendar/<YYYY-MM>.csv` (Notion-importable).

## Workflow

### Step 1: Anchor the calendar

Confirm 4 inputs:

- **Tema central** — em 1 frase descritiva (não "marketing", mas "como founder solo escala vendas sem SDR")
- **ICP** — quem você quer alcançar (quanto mais específico, melhor o hook)
- **1-2 frases sobre você/empresa** — pra calibrar voz (ex: "Marfin: venture builder de produtos com IA, ICP agências digitais e founders solo")
- **Canal principal** — LinkedIn / X (Twitter) / newsletter / multicanal? Calendar adapta a estrutura.

If user gives "qualquer tema sobre marketing", push back: "Tema genérico vira calendário genérico. Qual é o tema ÚNICO que você quer dominar nos próximos 30 dias?"

### Step 2: Define format split

Default split (override se canal exigir):

- **10 posts curtos** (LinkedIn nativo, X single, post de feed) — alta cadência, baixo custo
- **8 threads / carrosséis** — saving + share, alta retenção
- **6 vídeos** (Reels, TikTok, LinkedIn vídeo nativo) — algoritmo prioriza
- **4 newsletters** — 1/sem, profundidade, propriedade do canal
- **2 cases** (depoimento, estudo, breakdown) — proof, conversão alta

Se canal único (ex: só LinkedIn), redistribui: 15 posts curtos, 8 threads/carrosséis, 5 vídeos LinkedIn nativo, 2 cases.

### Step 3: Define content type split (tom)

Cada item se enquadra num dos 3:

- **Educativo (50%)** — frame de "como fazer X", "5 erros que...", "lista", "lessons learned". Trazer estrangeiro pra dentro do funil.
- **Storytelling (30%)** — relato pessoal, behind-the-scenes, mistake, win com contexto. Cria affinity.
- **Promocional (20%)** — case, demo, CTA pra produto/skill. Convertido (não disfarçado).

Misture intencionalmente — não 5 educativos seguidos. Cadência ideal: 1 promocional a cada 4-5 posts.

### Step 4: Generate 30 ideas with hooks

Pra cada um dos 30 dias, gere:

```
Dia N · <Canal> <Formato> (<Tom>)
Hook: "<1-2 frases prontas pra postar>"
Ângulo: <o que o post argumenta — não escreva o post inteiro>
CTA: <call to action específico — não "siga pra mais">
```

Hook precisa ser:
- **Específico** (cite número, ferramenta, situação concreta)
- **Tensionado** (contrarian, surpreendente, confessional, ou contraintuitivo)
- **Pronto pra postar** (1-2 frases que NÃO precisam edição)

Exemplos de hook bom:
- "Founder solo gasta 12h/semana fazendo trabalho de 3 cargos. Aqui o trabalho de qual eu cortaria primeiro:"
- "Gastei R$ 4.000 em curso de SEO em 2024. Aprendi mais em 3 dias com Claude Skills."

Hooks ruim (banidos):
- "5 dicas de marketing"
- "Você sabia que..."
- "Hoje quero falar sobre..."

### Step 5: Mark 3 tentpole posts

Marque 3 dos 30 itens como **★ tentpole** — posts pra produção mais cuidadosa (vídeo bem editado, carrossel desenhado, newsletter mais longa, post longo com data própria).

Critérios pra escolher tentpole:
- Hook com maior potencial viral (contrarian + ancorado em dado)
- Formato que recompensa effort (vídeo > thread > post curto)
- Posicionamento estratégico (perto de lançamento, ou dia da semana de melhor engagement)

Tentpole NÃO é só "post mais comprido". É post com maior LEVERAGE.

### Step 6: Distribute by day-of-week logic

Considere o ritmo dos canais:

- **LinkedIn:** terça/quarta/quinta = peak. Sexta/segunda = OK. Sábado/domingo = evite.
- **X:** todos os dias funcionam, mas tarde > manhã pra B2B
- **Newsletter:** terça ou quinta de manhã (regra geral SaaS B2B)
- **Vídeo curto (Reels/TikTok):** noite + fim de semana > horário comercial

Distribua tentpoles em dias de peak. Distribua promocional após acumular 3-4 educativos (preparou o ouvido).

### Step 7: Output em CSV/markdown

Default: tabela markdown com `dia | canal | formato | tom | hook | ângulo | CTA | tentpole?`. Pra import no Notion/Airtable, oferece versão CSV.

Termina com 1 parágrafo de "como usar este calendário" (5 linhas max): cadência sugerida de produção, qual dia separar pra preparar tentpoles, e onde redirecionar se um post performar muito acima do esperado (vira série).

## Output rules (Marfin voice)

- **Português brasileiro por padrão.** Inglês se o usuário escrever em inglês.
- No emojis nos hooks (a menos que o user use emoji intencional). No hashtags genéricas. No em-dash (— ou –).
- **Banned phrases (instant rewrite if found):** "você sabia que", "hoje quero falar sobre", "5 dicas", "vamos ao que interessa", "deixa eu te contar", "engagement orgânico", "thought leadership", "stay tuned", "don't miss", "siga pra mais".
- **Hook concreto.** "Gastei R$ 4.000 e aprendi mais em 3 dias com X" > "vale a pena investir em educação".
- **CTA específico.** "Manda DM com a palavra audit pra receber o template" > "siga pra mais".
- **Mix de formatos.** Não 30 posts curtos seguidos. Não 30 threads. Default 5-format mix.
- **3 tentpoles claros.** Sem tentpoles, calendário vira churn de output sem pico.
- **Cita real ou marca como ficção.** Se hook usa número/quote, ou cita fonte real, ou marca como exemplo ilustrativo (sem inventar dado).

## Error handling

| Situation | Action |
|---|---|
| Tema "qualquer coisa de marketing" | Refuse: "Tema genérico = calendário genérico. Qual o ÚNICO tema que você quer dominar nos próximos 30d?" |
| User pede 60+ dias | Push back: "30d é o sweet spot. Acima disso, premissas mudam (lançamento, season, dado novo) e o calendário envelhece. Faz mais 30 quando esse acabar." |
| User pede só 1 formato (ex: só LinkedIn post curto) | Adjust: redistribute pra 15 posts curtos + 8 threads/carrosséis (LinkedIn aceita) + 5 vídeos LinkedIn + 2 cases. Recusa se quiser só 30 posts curtos: "30 posts curtos seguidos viram ruído. Mistura formatos." |
| User não tem ICP claro ("público em geral") | Refuse: "Sem ICP, hooks ficam vagos. Pra QUEM você quer falar? 1 frase: cargo + contexto." |
| User pede pra fabricar dados em hooks ("inventa um número que cause impacto") | Refuse: "Não invento dado. Use número seu real, ou marca o hook como hipotético explicitamente." |
| User quer calendário só promocional ("30 posts vendendo o produto") | Refuse: "100% promocional queima audiência em 1 semana. Mínimo 50% educativo, 30% storytelling. Posso seguir nesse mix?" |
| Tentpole post precisa de produção que o user não tem (vídeo profissional pra founder solo) | Adapt: troca por carrossel desenhado ou newsletter longa. Marca tentpole como "alta produção pro seu padrão", não pro padrão geral. |

## Examples

See `examples/` folder:
- `example-input-pt.md` — input fictício (tema "skills do Claude pra founders solo", ICP founders solo SaaS early-stage, canal LinkedIn principal)
- `example-output-pt.md` — calendário 30 dias completo: distribuição por formato, hooks ready-to-post, ângulos, CTAs específicos, 3 tentpoles marcados

## Files in this skill

```
marfin-content-calendar-30/
├── SKILL.md
├── README.md
├── templates/
│   └── calendar.md
└── examples/
    ├── example-input-pt.md
    └── example-output-pt.md
```
