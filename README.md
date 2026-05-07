# marfin-content-calendar-30

Calendário de 30 dias estruturado em torno de 1 tema central, com hooks pré-escritos, mix de 5 formatos e 3 tentpoles marcados.

## O que essa Skill faz

- Recebe tema central + ICP + 1-2 frases sobre você + canal principal
- Gera 30 dias de conteúdo com hook (1-2 frases prontas), ângulo e CTA específico cada
- Distribui em 5 formatos (post curto / thread-carrossel / vídeo / newsletter / case)
- Mistura tons: 50% educativo, 30% storytelling, 20% promocional
- Marca 3 tentpole posts (alta produção, alto leverage)
- Distribui por dia da semana respeitando peak-time do canal

Recusa "10 ideias de post" genéricas. Recusa repetir hook formula 30 vezes.

## Demo

Pergunta no Claude: *"calendário de 30 dias pra LinkedIn sobre `<tema>`"* + ICP.

Resposta: tabela 30 linhas pronta pra colar em Notion. [Veja exemplo](examples/example-output-pt.md)

## Como instalar

### One-liner (recomendado)

```bash
curl -sSL https://raw.githubusercontent.com/marfin-lab/skills/main/install.sh | sh -s content-calendar-30
```

### Manual

```bash
git clone https://github.com/marfin-lab/skills-marfin-content-calendar-30.git ~/.claude/skills/marfin-content-calendar-30
```

## Pré-requisitos

- Nenhum obrigatório.
- **Recomendado:** Web Search built-in — fetcha tendências do tema pra surfar a onda em tentpoles. Sem isso, hooks ficam evergreen mas perdem timeliness.
- **Recomendado:** Filesystem MCP — escreve calendar em `~/content-calendar/<YYYY-MM>.csv` (Notion-importable).

## Quando usar

- Início de mês quando você não sabe o que postar
- Antes de campanha de lançamento (30-45 dias)
- Quando engagement caiu e precisa testar formatos novos

## Quando NÃO usar

- Single-post copywriting (use `marfin-landing-copy-engine` pra sales, ou peça 1 post)
- Strategy de 90 dias / quarterly (escala diferente — calendar é tactical)
- Repurposing existing content ("transforma esse vídeo em 5 posts" — outro problema)
- Ad copy variations (calendar é organic-first)
- Newsletter editorial isolada (1 formato — calendar mistura 5)

## Princípios

- Hook concreto sempre (cite número, ferramenta, situação) — não "5 dicas de marketing"
- CTA específico ("manda DM com `audit`") — não "siga pra mais"
- Mix de formatos intencional (não 30 posts curtos seguidos)
- 3 tentpoles marcados (sem tentpole, calendário vira churn)
- Distribuição respeita peak-time do canal (LinkedIn ter/qua/qui é peak)

## Frases banidas

- "você sabia que" / "hoje quero falar sobre"
- "5 dicas" sem ângulo
- "vamos ao que interessa" / "deixa eu te contar"
- "engagement orgânico" / "thought leadership"
- "stay tuned" / "siga pra mais" / "don't miss"

## Roadmap

- [x] V1: 30 ideias com hook + ângulo + CTA, 5-format mix, 3 tentpoles, dia da semana
- [ ] V2: integração com `marfin-linkedin-postmortem` — pegar padrões dos 30 posts anteriores e calibrar mix
- [ ] V3: re-prioritização automática se 1 tentpole performar 3x acima da média (vira série)

## Licença

MIT.

## Outras Skills da Marfin

| Skill | O que faz |
|---|---|
| [marfin-landing-copy-engine](https://github.com/marfin-lab/skills-marfin-landing-copy-engine) | Copy completo de landing PAS |
| [marfin-linkedin-postmortem](https://github.com/marfin-lab/skills-marfin-linkedin-postmortem) | Diagnóstico de 30 posts anteriores |
| [marfin-cold-email-engine](https://github.com/marfin-lab/skills-marfin-cold-email-engine) | Cold email 1:1 ancorado em hook real |

Catálogo completo: https://marfin.co/skills

---

Feito por [Marfin Co.](https://marfin.co) — venture builder de produtos com IA.
