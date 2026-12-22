# mentoria-med-ia-site

## Estado e turno da noite
- Estado: ler TODO.md (EM PROGRESSO, depois PROXIMOS PASSOS NA ORDEM) e BACKLOG.md na raiz antes de agir. A /stop atualiza o TODO.md.
- Turno da noite (/night-review): branch noite/AAAA-MM-DD, relatório NOITE-AAAA-MM-DD.md na raiz, só commit local.
- Push de branch própria e PR em rascunho, quando o Fabiano pediu o trabalho: ok. Push na main, merge, deploy, publicação e envio externo: só com ok explícito dele (no turno da noite, nada disso).
- Segredo, .env e dado de paciente nunca entram em TODO, BACKLOG, CLAUDE.md ou relatório.

## Sobre
Site estático da Mentoria Med IA (mentoria em ML e IA para profissionais da saúde). Landing page em um único index.html, com formulário de captura de leads. O domínio fica no arquivo CNAME. Branch padrão: master.

## Comandos
Sem build, sem dependências e sem testes. Para ver localmente: `python3 -m http.server 4173` na raiz e abrir index.html pelo navegador.

## Estrutura
- index.html: a página inteira (HTML, CSS e JS embutidos). O formulário de leads envia por fetch a uma função de borda (a URL está no próprio index.html, na função submitLead).
- CNAME: domínio do site.
- Branch gh-pages no remoto: tem index.html, CNAME, robots.txt, sitemap.xml, llms.txt e um arquivo de verificação de domínio. Qual branch publica o site é a conferir (não rodei nada na rede).
