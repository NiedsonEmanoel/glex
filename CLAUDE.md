# glex — orientação para sessões de IA neste repo

Página institucional de **uma folha** do GLEX™, servida em
`glex.glia.med.br` (ver `CNAME`). HTML estático, arquivo único
(`index.html`, ~2.000 linhas com CSS e JS embutidos). Sem build, sem
dependências, sem framework.

## O que é o GLEX

**GLEX™** = *Gliamed Learning Experience Engine*. Nasceu como o motor cognitivo
do Gliamed (descontinuado por custo; repositório `MPfSML`). Hoje é o motor do
**Lister** (`lister.glia.med.br`, repositório `lister`), que herdou dele o
domínio por tema, a retenção, a confiança, o ganho com motivos e as listas, e
refez o resto para rodar inteiro no navegador, sem servidor e sem IA.

Esta página responde à pergunta "o que é isso?" que o selo **"Powered by
GLEX™"** provoca no Lister. O selo aparece no rodapé da página de entrada e nas
telas em que o motor calculou algo (Até a nota de corte, Sua memória, Onde você
errou, Sua meta) e **linka para cá**.

## Onde o motor está de verdade (no Lister)

| O quê | Onde |
|---|---|
| Visão geral do Lister | `../lister/CLAUDE.md` |
| Nota pela TRI (Rasch, parâmetros oficiais do Inep) | `../lister/app.js` → `eap`, `nota`, `rebuild` |
| Revisões (FSRS) e os sinais de comportamento | `../lister/app.js` → `fsrsGrade`, `fsrsReview` |
| Domínio, retenção, confiança, ganho com 5 fatores | `../lister/app.js` → `rebuild` (objeto `W`) |
| Motivos de cada sugestão | `../lister/app.js` → `reasonsFor` |
| Listas inteligentes | `../lister/app.js` → `LISTS` |
| Até a nota de corte, Sua memória, Onde você errou, Estudo reverso, selo | `../lister/glex.js` |

## Regras ao mexer aqui

1. **Nada de número inventado.** Toda afirmação sobre o que o motor faz precisa
   existir no código do Lister. Se a página disser "cada questão volta quando a
   chance de lembrar cai para 90%", isso tem que ser verdade em `app.js`. Os
   números dos painéis de exemplo são ilustrativos e estão marcados como
   "exemplo"; os que descrevem regras (90%, 4 alternativas, 2 trocas, 45
   segundos, 7 áreas, entre 1 e 2 pontos por acerto) são regras reais.

2. **A regra de negócio do Lister manda.** A nota é a TRI do Enamed; o Lister
   não tem cartões (flashcards), resumos por IA, tutor nem trilhas geradas por
   IA. A página não promete nada disso.

3. **A URL é contrato.** `glex.glia.med.br` está cravada em `URL_GLEX`
   (`../lister/glex.js`) e na página de entrada do Lister (`index.html`).
   Trocar o domínio exige mudar os dois no mesmo ciclo.

4. **Arquivo único, sem build.** Não introduza bundler, framework ou
   dependência. O valor deste repo é ser um arquivo que qualquer servidor
   estático publica.

5. **Identidade visual**: tema escuro "cinematográfico" da marca, tipografia
   Onest, terracota `#b15f2c` / `#d98f52` (a mesma do Lister).

6. **Idiomas**: cada texto existe duas vezes (`.i18n-pt` e `.i18n-en`). Mudou
   um, mude o outro. A troca usa o atributo `hidden` (`toggleAttribute`),
   porque os `<tspan>` dos gráficos são SVG.
