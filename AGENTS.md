# NWBTech · Guia de texto e layout

Ajude o pequeno negócio a reconhecer o problema, entender como o serviço funciona e pedir atendimento pelo WhatsApp.

## Fluxo para o designer e para assistentes de IA

1. Leia o [README](README.md), confira os PRs abertos e rode `git status`. Se houver mudanças locais, preserve-as. Com a pasta limpa, rode `git fetch origin` e crie uma branch a partir da versão atual, por exemplo `git switch -c design/revisao-copy-layout origin/main`. Se a tarefa já tiver branch, retome-a.
2. Trabalhe no texto e no layout combinados. Use português do Brasil, exemplos concretos e botões que expliquem a ação. Reaproveite os estilos existentes. Não inclua dependências, rastreadores, credenciais, dados reais de clientes ou imagens sem autorização.
3. Revise o diff e rode `git diff --check`. Faça commit apenas dos arquivos da tarefa. Com autorização para enviar a branch, use `git push -u origin HEAD` após confirmar que está na branch de trabalho. Considere toda prévia pública.
4. No GitHub, abra um Pull Request (PR) para `main`. Inclua objetivo, páginas afetadas, capturas de antes e depois no celular e desktop, link da prévia quando disponível, verificações e limitações. Solicite revisão técnica e aprovação visual do gestor. Se mudar o conteúdo, peça nova revisão.
5. Pare no PR. Nunca envie diretamente à `main`, force o envio, faça merge ou publique por iniciativa própria. A integração pode disparar publicação automática. Não altere permissões, automações, DNS ou Cloudflare para entregar ajustes visuais.

**Atenção ao acesso.** Mesmo que o GitHub permita envio direto, siga o fluxo por PR. Sem acesso de escrita, trabalhe em uma cópia autorizada e entregue as alterações e capturas ao responsável por abrir o PR. Mantenha o código em ambiente privado.

## Onde editar

| Objetivo | Arquivo ou pasta |
| --- | --- |
| Textos, seções, serviços e botões da inicial | `public/index.html` |
| Layout, cores e responsividade da inicial | `public/assets/inicio.css` |
| Imagens e fontes locais | `public/assets/` |
| Comportamento do menu, se necessário | `public/assets/menu.js` |

O site é estático. A Cloudflare Pages publica o conteúdo de `public/`. Deixe rascunhos e evidências fora dessa pasta. A inicial usa uma folha própria. Preserve as folhas usadas pela política e pela página de erro. Se mudar o CSS da inicial, atualize a versão em `inicio.css?v=...` no HTML e confira a recarga.

## Decisões que precisam ser preservadas

- Mantenha a identidade violeta, Inter local, as seis opções expansíveis e o retorno à NWBSOFT. Escreva a partir do problema do cliente, como “Computador lento ou que não liga”. Mantenha a orientação sobre SSD e memória e a ajuda com sistemas e e-mail.
- Preserve a aprovação do orçamento antes do serviço, inclusive da visita. Mantenha Londrina, Ibiporã, Jataizinho, Cambé e Sertanópolis e o atendimento com horário combinado. Mudanças em cidades, preços, escopo, prazos ou garantias dependem de aprovação comercial.
- Preserve o destino e a mensagem do WhatsApp e o aviso para não enviar senhas ou códigos. Não adicione formulários, cookies ou coleta de dados.
- Preserve privacidade, página 404, canônicas, JSON-LD, verificação do Google, `robots.txt`, `sitemap.xml` e `_headers`. Se o texto divergir dos metadados, sinalize no PR.

## Como visualizar e conferir

Na raiz, com Python 3, rode `python -m http.server 8080 --bind 127.0.0.1 --directory public`. No Windows, também pode usar `py -3` no lugar de `python`. Abra [a prévia local](http://127.0.0.1:8080/).

- Em 360 e 1440 px, confira legibilidade, contraste, imagens, foco visível e ausência de rolagem lateral. Abra o menu no celular e navegue pelos seis serviços com teclado. Preserve os elementos `details` e `summary`.
- Teste as âncoras, o retorno à NWBSOFT, `/privacidade/`, `/404.html` e o destino do WhatsApp sem enviar mensagem.
- Na prévia do Pages, recarregue uma aba antiga e confira também uma nova. Teste uma rota inexistente. O servidor local não reproduz os cabeçalhos nem a página de erro automática do Pages.
