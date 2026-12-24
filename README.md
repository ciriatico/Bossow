# (BD - 2021.2): Bossow, rede social de jogos
Projeto final da disciplina de Bancos de Dados, ofertada na Universidade de Brasília (UnB) no semestre 2021.2.

## Executando o projeto

Requer apenas [Docker](https://docs.docker.com/get-docker/).

```bash
git clone https://github.com/ciriatico/Bossow.git
cd Bossow/bossow-app
docker compose up --build
```

Acesse `http://localhost:5001/`. O banco MySQL já é criado com jogos, imagens e usuários de teste, então a primeira execução leva alguns minutos.

Para apagar tudo e recomeçar do zero: `docker compose down -v`.

> Projeto didático: as senhas são guardadas em texto puro no banco. Não use senhas reais nem publique na internet.

## Interface com usuário

A interface permite a interação com as entidades de usuário, jogo, avaliações, reclamações, lembretes e imagens.

O acesso à biblioteca geral de jogos do Bossow é livre para qualquer pessoa (mesmo as não autenticadas), resultando na tela abaixo.

<p align="center"><img src="media/jogos.png" alt="all_games" style="width:55%;"/></p>

Cada jogo tem sua tela própria, onde é possível que os usuários logados façam avaliações, com notas, assim como façam reclamações para os administradores, pedindo alterações na página.

<p align="center"><img src="media/reviews.png" alt="game_reviews" style="width:55%;"/></p>

As notas dadas nas avaliações dos usuários são então usadas como base para o ranking de jogos cadastrados na plataforma.

<p align="center"><img src="media/ranking.png" alt="ranking" style="width:55%;"/></p>

As informações gerais de cada usuário podem ser acessadas na sua página de perfil, onde há informações sobre a conta, jogos adquiridos e avaliações publicadas.

<p align="center"><img src="media/profile.png" alt="profile" style="width:55%;"/></p>

Outras telas foram implementadas.

## Usuários de teste

O banco já está populado com vários perfis de teste. No entanto, os dois perfis básicos para testar os acessos ao site são os seguintes, com as permissões de administrador e usuário comum, respectivamente:

```
E-mail: admin@bossow.com
Senha: admin123
```

```
E-mail: luigi_fantasma@bossow.com
Senha: teste123
```

---

> **Sobre esta versão:** o projeto original foi feito sem IA. Em 24/12/2026, o repositório foi revitalizado com auxílio de IA (Claude). [Ver a versão original](https://github.com/ciriatico/Bossow/tree/v1.0.0).
>
> O que a IA fez:
> - Deixou a execução mais confiável com Docker: o site espera o banco ficar pronto.
> - Corrigiu falhas de permissão: qualquer usuário podia virar administrador, e algumas páginas não exigiam login.
> - Tirou a chave de sessão do código.
