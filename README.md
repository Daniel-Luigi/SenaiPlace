# SenaiPlace — atualização de identidade do marketplace (HTML/CSS/JS puro)

Versão estática: **não usa Node.js, npm, build local nem PowerShell**. Front-end hospedado na Vercel; autenticação, banco e imagens no Supabase.

## O que mudou nesta atualização

- Cabeçalho com marca institucional em PNG transparente, maior e alinhada à esquerda.
- Campos de busca e seleção com contraste reforçado no tema claro e legibilidade mantida no escuro.
- Corrigido o carregamento de perfil para consultar somente as colunas públicas autorizadas (o e-mail continua privado).
- Inventário: editar e excluir os próprios itens.
- Anúncios: editar, pausar, reativar e remover da vitrine sem apagar o histórico.
- Ofertas: abrir detalhes completos, editar proposta pendente própria, retirar proposta, aceitar, recusar e enviar contraoferta.
- Ações dos cartões protegidas contra sobreposição da imagem.
- Configuração Supabase preenchida com a Project URL e Publishable key fornecidas.
- Função administrativa pronta para ser publicada pelo editor do próprio Supabase Dashboard.

## Arquivos principais

```text
bashmove-senai/
├── index.html
├── config.js
├── brand-senai.png
├── manifest.webmanifest
├── sw.js
├── icon-192.png
├── icon-512.png
├── apple-touch-icon.png
└── supabase/
    ├── schema.sql                         # schema original (não reexecutar em projeto existente)
    ├── migrations/
    │   └── 20261204_marketplace_management.sql
    └── functions/
        └── admin-create-user/index.ts
```

## Atualizar o projeto existente sem apagar dados

**Não apague o projeto Supabase, usuários, tabelas ou dados. Não execute novamente `schema.sql` em um projeto já configurado.**

### 1. Backup rápido

No Supabase Dashboard, selecione o projeto `oxdknrspwzooekuelnrm` e faça o backup/exportação disponível para o seu plano antes da migração. A migração abaixo é incremental e não contém `DROP TABLE`, `TRUNCATE` ou exclusão de registros.

### 2. Aplicar a migração SQL

1. Abra [Supabase SQL Editor](https://supabase.com/dashboard/project/oxdknrspwzooekuelnrm/sql/new).
2. Abra o arquivo `supabase/migrations/20261204_marketplace_management.sql` deste ZIP.
3. Copie o conteúdo inteiro e cole em **New query**.
4. Clique em **Run**.

Essa atualização preserva os dados. Ela reafirma as permissões públicas de perfil e cria as funções seguras usadas para editar e retirar ofertas.

### 3. Publicar a função de criação de usuários (sem PowerShell)

A opção **＋ Criar usuário** fica dentro da aba **Administração**. Ela depende da Edge Function `admin-create-user` publicada no Supabase.

1. Abra [Edge Functions](https://supabase.com/dashboard/project/oxdknrspwzooekuelnrm/functions).
2. Clique em **Deploy a new function** → **Via Editor**.
3. Dê o nome exato `admin-create-user`.
4. Abra `supabase/functions/admin-create-user/index.ts` neste ZIP, copie todo o conteúdo e cole no editor do Supabase.
5. Clique em **Deploy function**.
6. A função usa as variáveis internas do Supabase (`SUPABASE_URL`, `SUPABASE_ANON_KEY` e `SUPABASE_SERVICE_ROLE_KEY`). Elas são lidas no servidor e **não** devem ser colocadas no `config.js`.
7. O código desta versão aceita preflight CORS e permite chamadas do domínio publicado. A autorização continua sendo validada pelo token de sessão e pelo perfil administrativo no servidor.

Depois disso, a conta com perfil `admin` ou `super_admin` verá **Administração → ＋ Criar usuário**. A função cria o usuário no Auth e o perfil correspondente, e apaga a conta recém-criada no Auth caso o cadastro do perfil falhe.

Documentação Supabase: [criar/deployar Edge Functions pelo Dashboard](https://supabase.com/docs/guides/functions/quickstart-dashboard) e [Edge Function secrets](https://supabase.com/docs/guides/functions/secrets).

### 4. Atualizar o site pela Vercel/GitHub

1. Extraia este ZIP no computador.
2. Abra o repositório `bashmove-senai` no GitHub.
3. Substitua os arquivos antigos pelos arquivos desta pasta `bashmove-senai`, mantendo a estrutura e enviando também a pasta `supabase/migrations`.
4. Faça **Commit changes** na branch conectada à Vercel.
5. A Vercel publicará automaticamente a versão atualizada. Não precisa configurar Framework Preset, build ou instalar Node.js se o projeto atual já está como site estático.
6. Depois do deploy, abra o site e faça uma atualização forçada com `Ctrl + F5` (ou limpe o cache do site), pois o navegador pode manter CSS antigo no cache.

O arquivo `config.js` já contém a URL e a chave pública fornecidas para este projeto. Publishable key pode ficar no navegador; nunca substitua por Secret key ou `service_role`.

## Como testar depois da atualização

1. Entre com o administrador.
2. Abra Administração e crie uma conta de teste.
3. Na conta comum, adicione um item ao inventário; edite-o e depois teste excluir.
4. Crie um anúncio; edite-o, pause, reative e remova da vitrine.
5. Com outra conta, abra o anúncio e envie uma oferta com item ou mensagem.
6. Na aba Ofertas, abra **Ver detalhes**, edite ou retire uma proposta própria.
7. Como titular do anúncio, abra a oferta recebida e teste aceitar, recusar ou contraofertar.
8. Na conta que recebeu a contraoferta, confirme que a nova proposta aparece com os detalhes e aceite/recuse.
9. Teste no tema claro e escuro e em uma janela de celular.

## Observações

- A busca administrativa exibe nome, RA, categoria e status; o e-mail não é consultado pelo front-end porque é um dado privado da tabela `profiles`.
- `Remover` anúncio significa mudar seu status para `removed`, preservando os registros relacionados e o histórico. `Pausar` permite voltar a publicar depois.
- `Retirar` oferta preserva o histórico de negociação e só aparece para uma proposta pendente enviada pela própria conta.
- A troca continua dependendo da confirmação das duas partes para ser concluída.
- O arquivo original `supabase/schema.sql` está incluso apenas como referência para instalações novas. Para este projeto em produção use exclusivamente a migração incremental indicada acima.

## Correção da criação de usuários (SenaiPlace)

A função `admin-create-user` deve estar publicada no projeto Supabase conectado ao `config.js`.

Para corrigir o erro de comunicação com a Edge Function, atualize o código em `supabase/functions/admin-create-user/index.ts` pelo painel Supabase (Edge Functions → admin-create-user → Code → Deploy updates). O CORS desta versão responde ao preflight e permite chamadas do domínio publicado. A autorização continua protegida pela validação do token e do perfil administrativo no servidor.

Depois de publicar a função, atualize o site na Vercel e teste a criação com um usuário administrador ativo. Não coloque `service_role` ou Secret Key no `config.js`.


### Diagnóstico do erro “Failed to send a request to the Edge Function”

Essa mensagem indica que o navegador não conseguiu completar a chamada HTTP à função (por exemplo, função ainda não publicada no projeto Supabase configurado, erro de CORS/preflight ou indisponibilidade de rede). Atualizar apenas os arquivos da Vercel não publica a Edge Function. Confirme que `admin-create-user` existe no projeto `oxdknrspwzooekuelnrm`, publique o arquivo `supabase/functions/admin-create-user/index.ts` atualizado e confira os logs da função. Depois faça novo deploy do site e teste novamente.
