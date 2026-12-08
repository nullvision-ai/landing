# DESIGN.md — landing nullvision

Guia de marca da página. Os valores abaixo são os que estão no CSS de `index.html`; quem for
mudar a página segue este arquivo em vez de inventar tamanho, cor ou espaçamento. Se o CSS
mudar, este arquivo muda no mesmo commit.

Fonte da identidade: `identidade/gráficos/nullvision_brand_identity_v2.html` (v2.4), no Drive.

## Cores

| Token | Valor | Uso |
| --- | --- | --- |
| `--bg` | `#0a0a0a` | fundo da página |
| `--surface` | `#111` | fundo de card |
| `--ink` | `#e8e4dc` | texto principal (15,6:1 sobre o fundo) |
| `--muted` | `#888` | texto secundário, descrição de card (5,6:1; 5,3:1 sobre card) |
| `--dim` | `#7d7d7d` | rótulos em mono (4,8:1; 4,6:1 sobre card) |
| `--line` | `#1e1e1e` | hairline: borda de card e divisão de seção |
| `--signal` | `#c0392b` | acento: fundo do botão principal, `◉`, cursor, barras |
| `--signal-txt` | `#e74c3c` | vermelho quando é **texto pequeno** (5,2:1) |

Regras:
- Contraste mínimo de 4,5:1 em todo texto. `--signal` sobre o fundo dá 3,6:1: serve para
  `◉`, ícone, barra e texto grande, nunca para texto pequeno (aí entra `--signal-txt`).
- Texto branco sobre botão vermelho: 5,4:1.
- Vermelho é acento, uma vez por bloco. Nada de gradiente, roxo ou cor fora desta tabela.

Exceções registradas (fora da tabela, de propósito):
- `#9a9a9a` no subtítulo do topo (`.hero-sub`, 7,0:1): um degrau mais claro que `--muted` só ali.
- `#0b141a` atrás dos prints de WhatsApp nos depoimentos: é o fundo do próprio WhatsApp.
- Bordas e traços `#2a2a2a`, `#333`, `#3a3a3a`, `#555`: hairlines e hover, nunca texto.
- Demo de identidade: cada marca de exemplo tem as suas cores (`--b-*`). Texto sobre o acento usa `--b-on`, escolhido pelo contraste (mínimo 4,5:1).

## Tipografia

- **Poppins** (`--sans`): títulos, texto e botão principal.
- **Space Mono** (`--mono`): rótulos, tags de vídeo, botão secundário, números.
- Caixa baixa intencional em quase tudo. Símbolo da casa: `◉`.

Escala de títulos, com função fixa:

| Nível | Onde | Tamanho | Peso |
| --- | --- | --- | --- |
| Hero | `.hero h1` | `clamp(36px, 7vw, 76px)` | 500, com a segunda linha em 800 |
| Fecho | `.final h2` | `clamp(32px, 6vw, 60px)` | 600 |
| Seção | `.sec-head h2` | `clamp(28px, 4.4vw, 44px)` | 600 |
| Card | `.need h3`, `.vit h3`, `.step h3` | `21px` | 600 |

Texto: subtítulo de seção `16px` em `--muted`; descrição de card `14px` em `--muted`.
Rótulo (`.label`): mono `11px`, `letter-spacing .12em`, em `--dim`, com `//` ou `◉` em vermelho.
Tag sobre vídeo (`.tag`): mono `10px`, fundo `rgba(10,10,10,.72)`, raio `4px`.

## Espaçamento

- Conteúdo: `max-width 1120px`, margem lateral `40px` (`16px` até 640 px de largura).
- Seção: `96px` em cima e embaixo (`64px` no celular), separada por hairline.
- Cabeçalho de seção: rótulo → `16px` → título → `16px` → texto → `48px` (`32px` no celular) até o conteúdo.
- Grade de cards: `14px` entre cards (needs, vitrine, imobiliário, depoimentos, passos; `12px` no carrossel do celular).
- Corpo do card: `22px` de padding, `8px` entre título e texto.

## Botões

| Tipo | Classe | Visual |
| --- | --- | --- |
| Principal | `.btn.btn-primary` | Poppins 600 `14px`, fundo `--signal`, texto branco, padding `14px 26px`, raio `30px` |
| Secundário | `.btn.btn-ghost` | Space Mono `13px`, borda `#2a2a2a`, texto `#bbb`; no hover, borda `#555` e texto `--ink` |
| Pequeno | `.btn-small` | padding `9px 18px`, `13px` |

Todo botão de contato é um `<a data-wa>` com `href` direto para `wa.me` (funciona sem JavaScript),
`target="_blank"` e `rel="noopener"`. Botão "quero algo assim" leva `aria-label` com o título do card.

## Cards

- `.need`, `.vit` e `.prova`: fundo `--surface`, borda `1px --line`, raio `16px`; no hover (`.need`), borda `#3a3a3a`.
- Mídia em cima (`aspect-ratio 4/5`, vídeo `object-fit: cover`), corpo embaixo.
- Título do card diz **o que é** (ex.: "maquete 3D navegável", "comercial de bebida"), não frase de efeito.
  Descrição em uma ou duas frases, de tamanho parecido entre cards da mesma grade.
- No celular (até 640 px), grades de cards viram carrossel horizontal com `scroll-snap`
  e o aviso "arraste para o lado →".

## Movimento e fundo

- Código e glitch no fundo fazem parte da identidade (decorativos, com `aria-hidden="true"`).
- Animação entra com função: revelar título, trocar estado. Respeitar `prefers-reduced-motion`.
- Vídeo carrega só quando chega na tela (`data-src` + `preload="none"`), com pôster.

## Texto

- Frases curtas, diretas, sem clichê de agência e sem se vender.
- Toda mudança de texto vai nas três línguas: PT no HTML, EN e ES no objeto `I18N`.
- "influencer digital", nunca "influencer de IA".
