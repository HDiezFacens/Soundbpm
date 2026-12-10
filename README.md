<div align="center">

<img src="./assets/banner.svg" alt="SoundBPM" width="100%">

<br><br>

<img src="./Logo.png" alt="Logo do SoundBPM" width="140">

### O diário e catálogo para as suas avaliações musicais

Descubra álbuns, avalie faixa por faixa, escreva resenhas<br>
e acompanhe o que seus amigos estão ouvindo.

<br>

<a href="https://hdiezfacens.github.io/Soundbpm/"><img src="./assets/btn-site.svg" alt="SOUNDBPM - Acessar o site" height="48"></a>&nbsp;
<a href="https://www.linkedin.com/in/henry-diez-581b0a3b8/"><img src="./assets/btn-henry.svg" alt="LinkedIn de Henry Diez" height="48"></a>&nbsp;
<a href="https://www.linkedin.com/in/gustavo-levino"><img src="./assets/btn-gustavo.svg" alt="LinkedIn de Gustavo Levino" height="48"></a>

</div>

---

## Sobre o projeto

O SoundBPM nasceu da vontade de ter um lugar só para guardar o que a gente ouve e o que pensa sobre isso. Funciona como um diário musical: você busca um álbum, dá uma nota, escreve o que achou e vai montando, com o tempo, o seu próprio acervo.

Em volta disso existe uma comunidade. Dá para ver as resenhas de outras pessoas, adicionar amigos, curtir, comentar e até gravar reviews em vídeo. E, para dar um empurrão no hábito de ouvir com atenção, há níveis, conquistas e um ranking.

## O que dá para fazer

### Catalogar e avaliar
* **Buscar álbuns e artistas** e abrir a página de cada disco, com a lista de faixas.
* **Avaliar com estrelas**, de 0,5 a 5, o álbum inteiro ou **faixa por faixa** (a média é calculada para você).
* **Escrever resenhas** e acompanhar tudo no seu **Diário de Resenhas**.
* **Favoritar** os discos da sua vida e montar a seção "Meus Álbuns Favoritos" do perfil.
* **Fila de desejos** para guardar o que você ainda quer ouvir.
* **"Surpreenda-me"**: quando falta ideia, o site escolhe um álbum para a sua próxima escuta.

### Ouvir
* **Player integrado** com prévias das músicas, para ouvir sem sair da página.

### Acompanhar o mundo da música
* **Notícias diárias** sobre música, direto no site.
* **Radar de lançamentos** com os álbuns recentes e destaques.
* **Populares e obras-primas** e **resenhas mais bem avaliadas** na página inicial.

### Perfil
* Foto e banner personalizados, com recorte feito na hora.
* Estatísticas, atividade recente e lista de amigos.
* **Compartilhar perfil** e compartilhar cada atividade, inclusive como imagem para os **Stories do Instagram**.
* Tema **claro e escuro**.

### Comunidade
* **Diário Global**: um feed com as resenhas de todo mundo, com curtidas e comentários.
* **Reviews em vídeo**: um criador de vídeos curtos no formato TikTok/Reels para falar do seu álbum.
* **Amizades**: busque pessoas, envie pedidos e receba notificações.
* **Ranking da comunidade**.

### Jogo dentro do site
Cada ação rende **XP**: resenha, resenha longa e álbum favoritado. Com o XP você sobe de classificação:

| XP | Classificação |
|---:|---|
| 0 | 🎧 Ouvinte |
| 100 | 🎵 Curioso |
| 300 | ✍️ Crítico |
| 700 | 📀 Audiófilo |
| 1500 | 👑 Lenda |

Também há **conquistas** (primeira resenha, avaliar faixa a faixa, colecionar favoritos...) e uma **sequência de login** 🔥 para quem volta sempre.

### Segurança e conta
* Login com e-mail e senha ou com **Google**.
* **Moderação automática** de nomes e fotos de perfil.
* **Exclusão de conta** feita pelo próprio usuário, removendo os dados associados.
* Páginas de **Termos de Uso**, **Política de Privacidade** e **Contato**.

## Como foi feito

O site é um projeto estático (HTML, CSS e JavaScript puro, sem framework), organizado em arquivos pequenos por assunto. O que precisa de servidor roda no **Supabase** (login, banco de dados, armazenamento e funções).

| Parte | O que usa |
|---|---|
| Interface | HTML, CSS e JavaScript |
| Conta, banco e arquivos | Supabase (Auth, Postgres e Storage) |
| Busca de álbuns e prévias | Spotify e iTunes |
| Notícias | Feed do G1 Pop & Arte |
| Moderação de perfil | OpenAI, via função no servidor |
| Vídeos curtos | FFmpeg rodando no navegador |

## Estrutura das pastas

```text
Soundbpm/
├── index.html          # Página única do site
├── scripts/            # Funcionalidades (catálogo, perfil, comunidade, XP...)
├── estilos/            # Estilos separados por área
├── supabase/functions/ # Funções de servidor (busca, moderação, exclusão de conta)
├── supabase_*.sql      # Tabelas e regras de segurança do banco
├── vendor/ffmpeg/      # FFmpeg usado no criador de vídeos
└── CONFIGURAR_*.md     # Passo a passo de cada configuração
```

## Rodando localmente

Não há etapa de build. Basta servir a pasta com qualquer servidor estático, por exemplo a extensão **Live Server** do VS Code, ou:

```sh
npx serve .
```

Depois abra o endereço indicado no navegador.

> Para que login, busca e comunidade funcionem, o projeto precisa estar ligado a um projeto no Supabase. Veja a seção abaixo.

## Configuração do Supabase

Cada recurso que depende do servidor tem um guia próprio:

| Recurso | Guia |
|---|---|
| Login com Google | [CONFIGURAR_LOGIN_GOOGLE.md](./CONFIGURAR_LOGIN_GOOGLE.md) |
| Cache da busca do Spotify | [CONFIGURAR_CACHE_SPOTIFY.md](./CONFIGURAR_CACHE_SPOTIFY.md) |
| Moderação de nomes e fotos | [CONFIGURAR_MODERACAO.md](./CONFIGURAR_MODERACAO.md) |
| Exclusão de conta | [CONFIGURAR_EXCLUSAO_CONTA.md](./CONFIGURAR_EXCLUSAO_CONTA.md) |

Os arquivos `supabase_*.sql` criam as tabelas e as regras de acesso. Execute-os no **SQL Editor** do seu projeto.

> Chaves secretas (`service_role`, Spotify, OpenAI) ficam apenas nos *secrets* do Supabase. Nunca as coloque no código do site nem no Git.

## Contato

Dúvidas, sugestões ou problemas? Abra uma *issue* neste repositório ou use a página de Contato do próprio site.

---

<div align="center">
<sub>Feito por quem gosta de disco, de nota e de opinião.</sub>
</div>
