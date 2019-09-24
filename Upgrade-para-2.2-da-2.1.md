Para fazer o upgrade para a versão [2.2](https://github.com/portabilis/i-educar/tree/2.2) da versão [2.1](https://github.com/portabilis/i-educar/tree/2.1) do i-Educar, você precisará
executar os seguintes passos:

- [Upgrade em linha de comando](#upgrade-em-linha-de-comando)
- [Upgrade através da instalação em servidor](#Upgrade-através-da-instalação-em-servidor)

> **Importante: faça o backup do seu banco de dados, antes de iniciar estes procedimentos.**

## Upgrade em linha de comando

> Para usuários Docker, executar os comandos `# (Docker)` ao invés da linha seguinte.

```bash
git fetch
git checkout 2.1-upgrade

git -C ieducar/modules/Reports fetch
git -C ieducar/modules/Reports checkout 2.1-upgrade

# (Docker) docker-compose exec php artisan migrate
php artisan migrate
```

Então atualize o código fonte:

```bash
# (Docker) docker-compose down

git checkout 2.2

git -C ieducar/modules/Reports checkout 2.2

# (Docker) docker-compose build
# (Docker) docker-compose up -d
# (Docker) docker-compose exec php composer update-install
composer update-install

# Apague a pasta após validar suas configurações
rm -rf ieducar/configuration
```

Sua instalação estará atualizada e você poderá realizar seu
[primeiro acesso](https://github.com/portabilis/i-educar#primeiro-acesso) na nova versão do i-Educar.

## Upgrade através da instalação em servidor

1. Baixe a última **pre-release** de upgrade `2.1.x-upgrade` em https://github.com/portabilis/i-educar/releases.

<p align="center">
  <img width="986" alt="Screen Shot 2019-09-24 at 17 01 18" src="https://user-images.githubusercontent.com/957395/65546068-17d59700-deed-11e9-8925-6461879677a0.png">
</p>

2. Substitua sua instalação do i-Educar pelo conteúdo do arquivo `ieducar-2.1.x.tar.gz`.
3. Faça as configurações conforme instruções do instalador.
4. Clique no botão "atualizar instalação".

<p align="center">
  <img width="780" alt="Screen Shot 2019-09-24 at 16 38 31" src="https://user-images.githubusercontent.com/957395/65546189-62571380-deed-11e9-9478-fed66fce7061.png">
</p> 

5. Aguarde a atualização da instalação e a mensagem "Atualização realizada com sucesso!" ser exibida, clique em "OK".

<p align="center">
  <img width="782" alt="Screen Shot 2019-09-24 at 16 41 37" src="https://user-images.githubusercontent.com/957395/65546342-b82bbb80-deed-11e9-8db6-572e8ce0274f.png">
</p>

6. Baixe a última **release** da versão `2.2.x` em https://github.com/portabilis/i-educar/releases.

<p align="center">
  <img width="986" alt="Screen Shot 2019-09-24 at 17 01 18" src="https://user-images.githubusercontent.com/957395/65546068-17d59700-deed-11e9-8925-6461879677a0.png">
</p>

7. Substitua a instalação do i-Educar pelo conteúdo do arquivo `ieducar-2.2.x.tar.gz`.
8. Faça as configurações conforme instruções do instalador.
9. Clique no botão "atualizar instalação".

<p align="center">
  <img width="777" alt="Screen Shot 2019-09-24 at 16 40 58" src="https://user-images.githubusercontent.com/957395/65546583-240e2400-deee-11e9-82e2-8ce4eb4de286.png">
</p>

10. Aguarde a atualização da instalação e a mensagem "Atualização realizada com sucesso!" ser exibida, clique em "OK".

<p align="center">
  <img width="782" alt="Screen Shot 2019-09-24 at 16 41 37" src="https://user-images.githubusercontent.com/957395/65546342-b82bbb80-deed-11e9-8db6-572e8ce0274f.png">
</p>

11. Clique em "Clique aqui para acessar o i-Educar" para acessar o i-Educar atualizado.

<p align="center">
  <img width="775" alt="Screen Shot 2019-09-24 at 17 12 35" src="https://user-images.githubusercontent.com/957395/65546907-c928fc80-deee-11e9-9c6c-060789299738.png">
</p>

