# Quem Aqui — Working Day (GitHub Pages + Supabase)

Arquivos:
- index.html     jogo completo (painel da TV + celular), já com a camada Supabase embutida
- config.js      URL e chave anon do Supabase (edite este arquivo)
- supabase.sql   cria a tabela kv, as políticas e o tempo real

Passos:
1. Supabase: crie um projeto, abra SQL Editor, rode supabase.sql.
2. Project Settings > API: copie a Project URL e a chave anon public para config.js.
3. Suba index.html, config.js e README.md para um repositório no GitHub.
4. Settings > Pages: Deploy from a branch, main, pasta /(root).
5. Painel na TV: https://SEU-USUARIO.github.io/SEU-REPO/#apresentar
6. Jogadores: https://SEU-USUARIO.github.io/SEU-REPO/ no celular.
7. Jogo novo: no painel, em Preparar, o botão "Começar o jogo" limpa a tabela sozinho.
   Para limpar à mão: no SQL Editor, delete from public.kv;

Observações:
- Só quem abre com #apresentar controla o jogo.
- A chave anon é pública por desenho; não use a service_role.
- Para trocar o visual ou as regras, edite index.html (o código do jogo começa no segundo <script>).
