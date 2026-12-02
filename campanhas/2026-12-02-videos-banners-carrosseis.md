# 2026-12-02 — Vídeos, Banners e Carrosséis (PENDENTE)

**Status:** não subida. O plano "Fase de Testes" da OneClick venceu em 30/11/2026. Em 01/12 às 21h20
a conta caiu no plano gratuito, que só faz leitura: criar campanha e subir vídeo retornam
`FREE_PLAN_FEATURE_LOCKED`. É preciso o plano Starter (ou reativar o plano anterior).

- **Conta:** act_367662610821507
- **Criativos:** https://drive.google.com/drive/u/0/folders/1GIbudvpNIEUiUgm5K890vn4zBCTHIGF5
  (todos os arquivos já compartilhados como "qualquer pessoa com o link")
- **Início:** 02/12 às 00:01 (fuso da conta)
- **Status ao criar:** tudo ATIVO
- **Referência:** um conjunto da conta que tenha anúncio do mesmo formato (vídeo / imagem / carrossel)
- **Textos, link, CTA e UTMs:** copiar da referência, exceto o texto principal, que é o abaixo em
  **todas** as 3 campanhas (sem a data "21/11" que estava nos anúncios de imagem e carrossel)

```
🚨 INGRESSOS LIBERADOS 🚨

Engenheiro ou arquiteto: eu vou te mostrar ao vivo como atuar com regularização de imóveis do diagnóstico ao primeiro cliente, passando por Prefeitura, Cartório e Receita Federal.

Tudo em um sábado, do zero.
Ingresso por apenas R$27.

Clique em SAIBA MAIS.
```

## Campanha 1 — Vídeos (1-x-x, ABO, R$ 50/dia por conjunto = R$ 200/dia)

Um conjunto por vídeo; as variações entram no mesmo conjunto. Upload dos 16 vídeos para a
biblioteca de mídia autorizado.

| Conjunto | Anúncios (pasta VÍDEOS) |
|---|---|
| V255 | V255-V1, V255-V2, V255-V3, V255-V4 |
| V266 | V266-V1, V266-V2, V266-V3, V266-V4 |
| V268 | V268-V1, V268-V2, V268-V3, V268-V4 |
| V269 | V269-V1, V269-V2, V269-V3, V269-V4 |

Posicionamentos: `instagram:stream`, `instagram:profile_feed`, `instagram:reels`, `instagram:story`
(recolocar Feed/Perfil com `updateAdSet` se a ferramenta remover).

## Campanha 2 — Banners (1-x-1, ABO, R$ 50/dia por criativo = R$ 250/dia)

Somente os arquivos de `BANNERS/STORIES`. Posicionamentos: **somente** `instagram:reels` e
`instagram:story` (decisão nova: banners deixam de rodar no Feed).

| Conjunto | Arquivo |
|---|---|
| PR14-V255 | PR14-V255 - STORY.png |
| PR15-V266 | PR15-V266 - STORY.png |
| PR16-V268 | PR16-V268 - STORY.png |
| PR17-V269 | PR17-V269 - STORY.png |
| PR18-C68 | PR18-C68 - STORY.png |

## Campanha 3 — Carrosséis (1-x-1, ABO, R$ 50/dia por criativo = R$ 400/dia)

| Conjunto | Cards |
|---|---|
| C68-V1 | LAMINA 1–6 |
| C68-V2 | LAMINA 1–6 |
| C68-V3 | LAMINA 1–6 |
| C68-V4 | LAMINA 1–6 |
| C70-V255 | LAMINA 1–5 |
| C71-V266 | LAMINA 1–5 |
| C72-V268 | LAMINA 1–5 |
| C73-V269 | LAMINA 1–5 |

Posicionamentos: os da referência; se ela usa os 4 do Instagram, recolocar os que a ferramenta remover.

**Total previsto:** R$ 850/dia.

## Referências escolhidas (todas ABO, objetivo Vendas, Instagram nos 4 posicionamentos)

| Formato | Campanha de referência | Conjunto de referência |
|---|---|---|
| Vídeo | [REGRA] [LP] [ABO] [COMPRA] [FRIO] [2026_11_DDA] [1-5-1] - VIDEOS E | [AUTO IG] [A+] Aberto - VID_278 (120253435215270163) |
| Imagem | [LP] [ABO] [COMPRA] [FRIO] [2026_11_DDA] [1-5-X] - ESTATICOS LPs V2-V6 | [AUTO IG] [A+] Aberto - P3G V6 mercado (120253359202310163) |
| Carrossel | [LP] [ABO] [COMPRA] [FRIO] [2026_11_DDA] [1-5-1] - CARROSSEL | [AUTO IG] [A+] Aberto - CARR_69 (120253308251010163) |

Textos da referência (página 286603588447424, botão SAIBA MAIS, título "Ingressos Limitados"):
- Vídeo: link `https://evento.engbrunalacerda.com.br/especialista-regularizacao/`, texto sem data.
- Imagem: link `.../especialista-regularizacao-v6-mercado`, texto diz **"no dia 21/11"** (data antiga).
- Carrossel: link `.../especialista-regularizacao/`, texto diz **"no dia 21/11"** (data antiga).
- UTMs (todas): `utm_source=facebookads&utm_campaign={{campaign.name}}|{{campaign.id}}&utm_medium=cpc_{{adset.name}}|{{adset.id}}&utm_content={{ad.name}}|{{ad.id}}`
