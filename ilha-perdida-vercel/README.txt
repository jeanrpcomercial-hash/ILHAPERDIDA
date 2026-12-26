ILHA PERDIDA — PACOTE PARA VERCEL

Este pacote publica o jogo como site estático.

PUBLICAR:
1. Acesse https://vercel.com/new
2. Importe um repositório GitHub com estes arquivos ou use a opção de deploy por CLI.
3. Framework Preset: Other.
4. Build Command: deixe vazio.
5. Output Directory: .
6. Faça Deploy.

O arquivo index.html é a página inicial.

MULTIPLAYER:
A publicação na Vercel hospeda o jogo, mas não cria por si só um mundo multiplayer.
A versão HTML inclui configuração para Supabase Realtime; configure URL e chave anon/public do seu projeto Supabase dentro do menu do jogo. Nunca use service_role/secret key no navegador.
