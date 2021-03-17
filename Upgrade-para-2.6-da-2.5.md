Requisitos para a versão [2.6](https://github.com/portabilis/i-educar/tree/2.6).

1. Versão `13` do Postres `psql --version`.

Para fazer o upgrade para a versão [2.6](https://github.com/portabilis/i-educar/tree/2.6) da versão [2.5](https://github.com/portabilis/i-educar/tree/2.5) do i-Educar, você precisará executar os seguintes passos:

- [Upgrade em linha de comando](#upgrade-em-linha-de-comando)
- [Upgrade através da instalação em servidor](#upgrade-através-da-instalação-em-servidor)

> **Importante: faça o backup do seu banco de dados, antes de iniciar estes procedimentos.**

## Upgrade em linha de comando

> Para usuários Docker, executar os comandos `# (Docker)` ao invés da linha seguinte.

```bash
git fetch
git checkout 2.5.4-upgrade

git -C ieducar/modules/Reports fetch
git -C ieducar/modules/Reports checkout 2.5.2-upgrade

# (Docker) docker-compose exec php artisan migrate
php artisan migrate

# (Docker) docker-compose down
```

**Neste ponto é necessário fazer backup do seu banco de dados versão 9.5, instalar a versão 13 e fazer a restauração na nova versão.**
Caso você utilize Docker, faça a restauração logo após o comando `docker-compose up -d` abaixo.

Atualize o código fonte:

```bash
git checkout 2.6.0

git -C ieducar/modules/Reports checkout 2.6.0

rm -rf tests/Browser/
mkdir -p packages/portabilis/
mv ieducar/modules/Reports packages/portabilis/i-educar-reports-package

# (Docker) docker-compose build
# (Docker) docker-compose up -d

# (Docker) docker-compose exec php composer update-install
# (Docker) docker-compose exec php composer update --plug-and-play
composer update-install
composer update --plug-and-play

# (Docker) docker-compose exec php artisan community:reports:link
php artisan community:reports:link
```

Sua instalação estará atualizada e você poderá realizar seu
[primeiro acesso](https://github.com/portabilis/i-educar#primeiro-acesso) na nova versão do i-Educar.

## Upgrade através da instalação em servidor

1. Baixe a última **pre-release** de upgrade `2.5.x-upgrade` em https://github.com/portabilis/i-educar/releases.
2. Substitua sua instalação do i-Educar pelo conteúdo do arquivo `ieducar-2.5.x.tar.gz`.
3. Faça as configurações conforme instruções do instalador.
4. Clique no botão "atualizar instalação" (**este passo irá levar alguns minutos**).
5. Aguarde a atualização da instalação e a mensagem "Atualização realizada com sucesso!" ser exibida, clique em "OK".
6. Baixe a última **release** da versão `2.6.x` em https://github.com/portabilis/i-educar/releases.
7. Substitua a instalação do i-Educar pelo conteúdo do arquivo `ieducar-2.6.x.tar.gz`.
8. Faça as configurações conforme instruções do instalador.
9. Clique no botão "atualizar instalação".
10. Aguarde a atualização da instalação e a mensagem "Atualização realizada com sucesso!" ser exibida, clique em "OK".
11. Clique em "Clique aqui para acessar o i-Educar" para acessar o i-Educar atualizado.
