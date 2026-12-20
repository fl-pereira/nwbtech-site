# NWBTech · Site de serviços de TI

Frente 17 da NWBSOFT. Página estática para pequenos negócios de Londrina, Ibiporã, Jataizinho, Cambé e Sertanópolis. Domínio previsto `tech.nwbsoft.com.br`.

## Estrutura

Apenas `public/` vai para o Cloudflare Pages. A pasta contém a página inicial, a política em `/privacidade/`, a página de erro `404.html`, os recursos locais, os cabeçalhos, o sitemap e as instruções aos buscadores. O botão de atendimento abre o WhatsApp. O código da página não usa cookies, rastreadores nem armazenamento persistente no navegador.

## Primeira publicação

Após revisão e aprovação do PR inicial, integrar a v4 à `main`. Confirmar a política de privacidade, o canal de atendimento e a autorização para publicar antes de iniciar o primeiro deploy, que já cria uma versão pública em `pages.dev`.

1. No painel Cloudflare, em Workers & Pages, abrir Create application, seguir para Pages e selecionar Import an existing Git repository.
2. Conectar o GitHub. Conceder à integração acesso apenas a este repositório para a NWBTech, preservando outros acessos já em uso. Escolher `fl-pereira/nwbtech-site` e Begin setup.
3. Usar os valores abaixo. Conferir se o deploy automático de produção está habilitado e salvar para publicar. A integração é nativa, sem workflow adicional nem token no repositório.

| Campo | Valor |
| --- | --- |
| Project name | `nwbtech` se disponível |
| Production branch | `main` |
| Framework preset | None |
| Build command | `exit 0` |
| Build output directory | `public` |
| Root directory | Padrão, deixar em branco |
| Environment variables | Nenhuma |

4. Conferir a entrega na URL atribuída. Para ativar o domínio após autorização, abrir Custom domains → Set up a custom domain e informar `tech.nwbsoft.com.br`. Verificar possíveis registros conflitantes antes de confirmar o CNAME de `tech`. Preservar o domínio raiz, `www` e o e-mail. Aguardar HTTPS ativo.

## Manutenção e conferência

- Para testar localmente a partir da raiz, executar `python -m http.server 8080 --bind 127.0.0.1 --directory public` e abrir http://127.0.0.1:8080/. Ver a página de erro em `/404.html`. O servidor simples não interpreta `_headers` nem as regras de erro do Pages.
- Trabalhar em branch e abrir PR. Quando a integração estiver ativa, as branches de prévia habilitadas geram URLs públicas por padrão. Para restringir o acesso às prévias, configurar Cloudflare Access. Nunca incluir arquivos internos, segredos ou dados de clientes em `public/`.
- Cada atualização da `main` dispara uma publicação quando a automação estiver ligada. Revisar a prévia antes de aprovar o merge. Conferir no painel se o deploy corresponde ao commit esperado.
- Testar no domínio final a inicial e `/privacidade/` com HTTP 200, duas rotas inexistentes como `/teste-404` e `/a/b/teste-404` com HTTP 404 e a página personalizada. Conferir links, WhatsApp em celular, HTTPS, cabeçalhos, scripts e cookies da hospedagem, Lighthouse, canônicas, `robots.txt` e `sitemap.xml`. Depois conferir Search Console.
- Em caso de regressão, restaurar a última publicação de produção estável pelo painel quando disponível e corrigir a `main` por PR antes da próxima atualização.

[Registro da v4](https://github.com/fl-pereira/nwbsoft-engineering/pull/55) · [Integração Git](https://developers.cloudflare.com/pages/get-started/git-integration/) · [HTML estático](https://developers.cloudflare.com/pages/framework-guides/deploy-anything/) · [Prévias](https://developers.cloudflare.com/pages/configuration/preview-deployments/) · [Domínio personalizado](https://developers.cloudflare.com/pages/configuration/custom-domains/)
