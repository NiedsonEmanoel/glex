# glex — orientação para sessões de IA neste repo

Página institucional de **uma folha** do GLEX™, servida em
`glex.glia.med.br` (ver `CNAME`). HTML estático, arquivo único
(`index.html`, ~4.300 linhas com CSS e JS embutidos). Sem build, sem
dependências, sem framework.

## O que é o GLEX

**GLEX™** = *Gliamed Learning Experience Engine* — o motor cognitivo do
Gliamed. Este site é a resposta pública à pergunta "o que é isso?" que o selo
**"Powered by GLEX™"** provoca dentro do produto.

O selo aparece no app e no site do Gliamed sempre que uma tela mostra algo que
o motor de fato calculou (plano de estudo, radar cognitivo, listas
inteligentes, previsão de nota) e **linka para cá**.

## Onde o motor está de verdade

| O quê | Onde |
|---|---|
| Visão geral da plataforma | `../MPfSMI/WHOAMI.md` |
| O motor, parâmetro a parâmetro | `../MPfSMI/docs/LEARNING_ENGINE.md` |
| O código | `../MPfSMI/backend/learning_engine/` |
| O selo (web) | `../MPfSMI/frontend/src/components/learning/Charts.tsx` → `SeloGlex` |
| O selo (app) | `../gliamed-mobile/src/components/learning/Charts.tsx` → `SeloGlex` |

## Regras ao mexer aqui

1. **Nada de número inventado.** Toda afirmação sobre o que o motor faz precisa
   existir em `learning_engine/`. Se a página disser "estima retenção pela curva
   do esquecimento", isso tem que ser verdade no código — este site é material
   público sobre um produto de saúde/educação.

2. **A URL é contrato.** `glex.glia.med.br` está cravada em dois clientes
   (`URL_GLEX` na web e no app). Trocar o domínio exige mudar os dois no mesmo
   ciclo.

3. **Arquivo único, sem build.** Não introduza bundler, framework ou
   dependência. O valor deste repo é ser um arquivo que qualquer servidor
   estático publica.

4. **Identidade visual** segue o tema escuro "cinematográfico" do Gliamed
   pré-login (ver `../MPfSMI/frontend/src/styles/cinematic.css` e a skill
   `gliamed-cinematic-page`). Marca: terracota `#b15f2c` / `#d98f52`.

5. **Sem CSP a atualizar aqui**, mas: se o Gliamed algum dia embutir esta página
   num `<iframe>`, o host precisa entrar na CSP de
   `../MPfSMI/backend/app.py` no mesmo commit.
