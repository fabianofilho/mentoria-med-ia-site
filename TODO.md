# TODO, mentoria-med-ia-site

Landing page estática da Mentoria Med IA (index.html e CNAME, sem build). O trabalho em aberto é o SEO, que está numa branch fora da master.

---

## STATUS ATUAL DO ROADMAP

### Concluido e deployado
- [x] **Landing page da mentoria** (commit `daccb40`)
- [x] **Ícones SVG no lugar de emojis e três formatos** (commit `b0da201`)
- [x] **Formulário de captura de leads e SEO inicial** (commits `3ac8eb9`, `f465b18`)
- [x] **Foto do mentor no card** (commit `6f9172c`)
- [x] **Animações e microinterações** (commit `a4c0eec`)
- [x] **Acentuação corrigida em todo o site** (commit `a85a8ff`, 09/04/2026)
- [x] **Redesign em preto e branco minimalista** (commit `73488dd`, 11/04/2026, último da master)

### EM PROGRESSO (parado aqui, para retomar)
- [ ] **SEO: robots, sitemap, canônico, Open Graph, JSON-LD e llms.txt**: está na branch seo/robots-sitemap-schema (commit `75b9eb1`), que existe também no remoto. Falta abrir o PR e ter o ok do Fabiano. A branch foi cortada antes do redesign de 11/04 (a base é `6f9172c`), então o PR vai precisar de conferência de conflito em index.html.
  - **Como retomar:** `cd ~/Projetos/mentoria-med-ia-site && git switch seo/robots-sitemap-schema && git diff origin/master --stat`

### PROXIMOS PASSOS NA ORDEM
- [ ] **Conferir a branch de SEO contra a master atual**: a branch diverge do redesign de 11/04; fonte: `git log` das duas pontas.
- [ ] **Abrir o PR da branch de SEO e esperar o ok do Fabiano para o merge**: merge e publicação só com ok explícito.
- [ ] **Decidir qual branch publica o site (master ou gh-pages)**: a gh-pages do remoto já tem robots.txt, sitemap.xml e llms.txt, e a master não (a conferir; não consultei a configuração do GitHub Pages).

---

## INFRA
- Domínio no arquivo CNAME. Hospedagem provável: GitHub Pages, por causa da branch gh-pages (a conferir).
- Sem build, sem CI e sem testes no repositório.
- O formulário envia os leads por fetch a uma função de borda (URL em index.html, função submitLead). Segredo nunca entra neste repositório.

## HISTORICO
- 06/04/2026 a 11/04/2026: da landing inicial ao redesign em preto e branco (commits na lista de Concluido).
- 15/12/2026: TODO, BACKLOG e CLAUDE.md criados pela auditoria de estrutura (branch organiza/2026-12-15).
