# Configuração e publicação

## Aprovação de origens visuais no Studio

No painel Imagens, um slide com referência de domínio ainda não autorizado oferece a ação Autorizar com o nome exato do domínio e o link da página. Essa ação usa a sessão do proprietário protegida pelo Access. O Worker verifica DNS público e emite uma autorização assinada para o domínio e a identidade daquela sessão. O navegador guarda até 12 autorizações, válidas por até um ano. Um novo navegador exige nova aprovação.

A aprovação só entra na investigação de páginas e no download com ticket. As regras de endereços privados, redirecionamentos e permissões de caminho para as CDNs compartilhadas já conhecidas continuam aplicadas. Mantenha a política Access de produção restrita ao proprietário da ferramenta.

## Desenvolvimento

Pré-requisito: Node 24 LTS (24.15+), npm e Git.

```sh
npm ci
npm run dev
npm run lint
npm test
npm run build
npx playwright install chromium
npm run test:e2e
npm run deploy:check
```

No ambiente original npm não estava no PATH. Foi usado temporariamente o npm 11.6.2 oficial baixado de registry.npmjs.org, fora do repositório. Em instalações normais de Node, os comandos acima funcionam diretamente. Não versionar ferramentas temporárias.

`npm run preview` serve o build de produção local. A aplicação não pede credenciais, não implementa login frontend e salva campanhas, projetos e arquivos no IndexedDB deste navegador. Faça backups antes de limpar os dados do site.

## Cloudflare — passos dependentes da conta

1. Usar somente Workers Free e Zero Trust/Access gratuito compatível com um usuário. Não contratar upgrades, serviços pagos ou billing por uso adicional. Conferir o plano real antes de publicar.
2. Fazer `npx wrangler login` no seu ambiente ou disponibilizar credenciais pelo mecanismo de segredos do CI. Nunca colar tokens no chat, código ou arquivos públicos.
3. Configurar uma aplicação Access para `posts.marioserafim.com.br`, com política Allow restrita à sua identidade e demais usuários negados. Verificar autenticação em sessão anônima e sessão autorizada. Não usar política bypass pública.
4. A rota `posts.marioserafim.com.br` já está no wrangler.jsonc. Antes de novos deploys, confirmar que o Access continua protegendo o hostname e seus arquivos estáticos.
5. Manter `workers_dev: false` e `preview_urls: false`. Se habilitar qualquer URL alternativa para testes, proteger essa URL com Access antes de disponibilizar dados.
6. Para deploy local, executar `npm run deploy` com Wrangler autenticado e plano Free. Para deploy automatizado, configurar o ambiente abaixo.
7. Verificar: sessão anônima recebe desafio/negação Access; sessão autorizada abre o app; refresh/link direto funciona; assets carregam; cabeçalhos de segurança chegam; URLs alternativas não contornam Access.

O comando dry-run valida empacotamento; NÃO comprova deploy, DNS, Access ou gratuidade da configuração da conta.

## GitHub Actions

`ci.yml` valida main e pull requests em runners Linux públicos padrão. `deploy.yml` roda em main manualmente e às 06:17, 12:17 e 18:17 (Brasília). O workflow exige CI aprovado para o mesmo SHA antes de coletar e publicar. Em caso de falha, corrija e envie um novo commit. Se a execução foi cancelada ou não existe, execute o CI na main antes de tentar publicar novamente. A coleta restaura o último artefato válido ou usa a edição inicial de `public/radar.json`, coleta, valida e gera o build. O job seguinte publica exatamente esse build.

Configurar no environment `production`:

- Secret `CLOUDFLARE_API_TOKEN`: token da conta Cloudflare com a função Editor limitada ao Worker `post-machine`. O workflow envia uma versão com `wrangler versions upload` e publica essa versão com `wrangler versions deploy`. O domínio já vinculado é administrado na Cloudflare. Nunca use uma variável VITE_ para o token.
- Secret `CLOUDFLARE_ACCOUNT_ID`.
- Variable `CLOUDFLARE_ACCESS_READY=true` somente depois de confirmar a política Access e a rota no wrangler.jsonc. É uma trava operacional, não autenticação e não prova automática da política.

Sem esses valores, apenas a publicação falha com mensagem explícita. Configure em **Settings → Environments → production** no GitHub. Depois execute **Actions → Radar e deploy protegido → Run workflow → main**. Compare `collectedAt` no artefato `radar-snapshot` com [radar.json](https://posts.marioserafim.com.br/radar.json) em sessão autorizada. O workflow verifica redirecionamento anônimo antes e depois da publicação.

Para reproduzir localmente, use `npm run radar:collect`, `npm run build` e `npm run preview`. Edite `radar/sources.json` para ajustar fontes, nichos, destinos de redirecionamento e palavras-chave. Os favoritos ficam no IndexedDB do navegador e não são enviados ao servidor.

## Dados e segredos

### Pesquisa visual em produção

1. Confirme Workers Free e a política Access atual em **Zero Trust → Access controls → Applications → Post Machine**. Em **Settings**, copie o domínio de equipe. Nas configurações da aplicação, copie o **Application Audience (AUD) Tag**. Use o emissor HTTPS `https://<equipe>.cloudflareaccess.com`, sem barra final. [Configuração oficial do Access](https://developers.cloudflare.com/cloudflare-one/access-controls/applications/http-apps/authorization-cookie/validating-json/).
2. No ambiente GitHub `production`, registre `CLOUDFLARE_ACCESS_ISSUER` e `CLOUDFLARE_ACCESS_AUD` nas variáveis, e `VISUAL_DOWNLOAD_KEY` nos secrets. Gere a chave de assinatura aleatória com pelo menos 32 bytes. O workflow envia os secrets como vínculos do Worker na mesma versão que promove após o CI. A configuração local do Vite usa o Openverse. A API local do Wrangler recusa acesso sem JWT válido.
3. Para Brave, confirme no painel o pré-pago, os créditos disponíveis, a recarga automática desligada e o teto de uso da conta. O teto por requisições pode limitar o consumo dos créditos. Com saldo gratuito e recarga desligada, grave a chave em `BRAVE_SEARCH_API_KEY` no secret do ambiente `production` e marque a variável `BRAVE_VISUAL_ZERO_SPEND=confirmed`. Em implantação autorizada fora do CI, o comando de cadastro é `npx wrangler secret put BRAVE_SEARCH_API_KEY`. Use entrada protegida e nunca `VITE_*`. A tarefa de publicação mantém Brave desligada quando a chave ou a confirmação está ausente. A extração direta e o Openverse continuam disponíveis. O Worker usa limites por localidade como contenção de abuso e trata HTTP 402 e 429. [Painel de limites Brave](https://api-dashboard.search.brave.com/app/subscriptions/usage-limits), [saldo pré-pago](https://api-dashboard.search.brave.com/app/credits) e [limites por janela da API](https://api-dashboard.search.brave.com/documentation/guides/rate-limiting).
4. `VISUAL_EXTERNAL_HOSTS` aceita hosts adicionais separados por vírgula. `VISUAL_OFFICIAL_HOSTS` aceita domínios verificados de marcas, estúdios e salas de imprensa que recebem a indicação de fonte oficial. Inclua nomes exatos, sem curingas ou URLs. Para reproduzir a regressão documental, cadastre `www.geico.com` como oficial. As URLs do JSON passam por essa lista no servidor.
   Em CDNs compartilhadas, prefira regras de caminho por editor em `worker/security.ts`. A exceção para HOW+HOW permite `how.studio/work/pets` e rasters em `images.prismic.io/how-and-how/`. Outros caminhos desses dois hosts continuam bloqueados, inclusive se o nome estiver em uma variável de produção.
5. Dispare o workflow de publicação existente quando a configuração estiver pronta. Ele verifica a proteção anônima das cinco rotas visuais e da SPA. Na sessão autenticada, abra um projeto com fonte aprovada e confira a aplicação progressiva, os créditos e a reabertura com a imagem salva.

### Pilotos de inteligência visual

Execute `node benchmarks/prepare-models.mjs clip` para preparar os pesos locais. `VITE_VISUAL_SEMANTIC=clip` habilita a comparação limitada e `VITE_VISUAL_OCR=true` habilita o OCR no Vite. A compilação de piloto inclui somente os pesos e idiomas dos recursos habilitados. Os padrões de produção deixam ambos desligados. O SigLIP 2 é carregado pelo ensaio comparativo com `node benchmarks/prepare-models.mjs siglip2`. [Benchmark visual](VISUAL_BENCHMARK.md).

### Descoberta complementar opcional

- Para YouTube, use a chave `YOUTUBE_API_KEY` já usada pelo coletor. Confirme no projeto Google o limite de `search.list` e mantenha a chave restrita à YouTube Data API. O ambiente `production` aceita `VISUAL_YOUTUBE_CHANNELS` com uma linha por canal verificado no formato `Entidade=UC…` e `VISUAL_YOUTUBE_QUOTA=confirmed` após a verificação. Uma busca usa uma chamada `search.list` para até cinco vídeos e uma `videos.list` para detalhes. O Google documenta 100 chamadas de busca por dia por padrão, em uma cota própria. [Cotas do YouTube](https://developers.google.com/youtube/data/determine_quota_cost).
- Para Browser Run, use a conta Workers Free e confirme o limite de 10 minutos por dia. O binding opcional é `BROWSER`, declarado como `browser.binding` no Wrangler apenas para o piloto autenticado. Defina `VISUAL_BROWSER_HOSTS` com os hosts exatos aprovados para renderização e `VISUAL_BROWSER_FREE=confirmed` após verificar o plano. Os hosts também devem estar na lista de saída do Worker. A sessão usa prazo de script de 6,5 s e fecha após a extração. [Configuração Wrangler](https://developers.cloudflare.com/browser-run/reference/wrangler/) e [preços e franquia](https://developers.cloudflare.com/browser-run/pricing/).
- A rota complementar limita a dois pedidos por minuto por localidade e o cliente usa um pedido compartilhado por acervo, dentro do prazo total. As cotas diárias são impostas pelos provedores. A publicação normal mantém a rota autenticada e os dois provedores desativados até a validação de ganho e custo.
- O Worker pode emitir um ticket de canal para uma origem oficial autorizada quando o JSON-LD de organização aponta para um ID de canal do YouTube em `sameAs` e a URL da organização pertence à mesma origem. A configuração de canais continua disponível quando essa evidência falta. O cliente solicita vídeo somente para slides audiovisuais pendentes.
- O workflow manual **Diagnóstico visual com franquia gratuita** verifica até cinco consultas Brave Images e tenta baixar até dois candidatos por consulta, sujeitos à lista de hosts. A Brave exige a confirmação de custo zero já configurada. O artefato `brave-image-check` registra disponibilidade, classificação e limites indicados pelo provedor.

### YouTube opcional em Virais e Formatos

No Google Cloud, habilite a YouTube Data API v3 e use uma chave dedicada com restrição à YouTube Data API. Cadastre a chave em **Settings → Secrets and variables → Actions → Repository secrets**, com o nome `YOUTUBE_API_KEY`. No mesmo painel, em **Variables**, configure `YOUTUBE_VIDEO_IDS` com IDs públicos separados por vírgula. Use apenas IDs autorizados para publicação no snapshot. A biblioteca pessoal e as notas não alimentam essa variável e ficam no navegador. Rode o workflow `Radar e deploy protegido` para atualizar.

O coletor usa lotes de até 50 IDs e aceita no máximo 200 IDs. `YOUTUBE_REQUESTS_PER_RUN` (padrão 2, máximo 4) e `YOUTUBE_REQUESTS_PER_DAY` (padrão 6, máximo 20) são limites opcionais deste workflow. O orçamento diário segue o fuso do Pacífico. O cache evita nova consulta ao mesmo vídeo por 24 h e descarta observações após sete dias. Artefatos de cache duram sete dias. Sem chave ou sem lista pública, o modo manual continua disponível. Consulte [videos.list](https://developers.google.com/youtube/data/reference/rest/v3/videos/list) e as [políticas de dados](https://developers.google.com/youtube/terms/developer-policies).

Repositório público: não salvar uploads, projetos pessoais, backups, tokens ou arquivos .env. Somente código e futuros metadados públicos das fontes. O domínio de produção está publicado com Access; a validação da sessão autorizada e do agendamento deve ser registrada separadamente em STATE.

QA do build com os cabeçalhos reais: `npm run test:e2e:production` usa Wrangler local na porta 44174. A suíte de desenvolvimento usa 44173; nenhuma utiliza a porta 4173 do BRasa.

## Primeira publicação do Budget Guard SQLite

A primeira migração `brave-budget-v1` usa Durable Object SQLite e só pode ser aplicada pelo workflow protegido **Radar e deploy protegido**, com `apply_budget_migration=true`, depois de confirmar Workers Free. Esse workflow publica Brave sempre como `disabled`; variáveis e segredos de saldo não são encaminhados. O guard só deve ser habilitado depois de uma verificação manual da conta, do ciclo, do crédito, do saldo, do consumo externo, do preço e da atribuição. Valores ausentes mantêm o bloqueio. Não coloque esses valores no Git. A rotina de diagnóstico testa os guards localmente e não consulta Brave.

Rollback: publicar novamente o Worker anterior com `BRAVE_VISUAL_ZERO_SPEND=disabled`; não apagar a classe SQLite nem seus dados. A feature visual não depende dela para abrir projetos existentes.
