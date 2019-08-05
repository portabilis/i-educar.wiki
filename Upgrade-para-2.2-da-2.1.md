Para fazer o upgrade para a versão [2.2](https://github.com/portabilis/i-educar/releases/tag/2.2.0) da versão [2.1](https://github.com/portabilis/i-educar/releases/tag/2.1.23-upgrade) do i-Educar, você precisará
executar os seguintes passos:

**Importante: faça o backup do seu banco de dados, antes de iniciar estes procedimentos.**

> Para usuários Docker, executar os comandos `# (Docker)` ao invés da linha seguinte.

```bash
git fetch
git checkout 2.1.23-upgrade

git -C ieducar/modules/Reports fetch
git checkout 2.1.1-upgrade

# (Docker) docker-compose exec php artisan migrate
php artisan migrate
```

Então atualize o código fonte:

```bash
# (Docker) docker-compose down

git checkout 2.2.0
git pull

git -C ieducar/modules/Reports checkout 2.2.0
git -C ieducar/modules/Reports pull

# (Docker) docker-compose build
# (Docker) docker-compose up -d
# (Docker) docker-compose exec php composer update-install
composer update-install

# Apague a pasta após validar suas configurações
rm -rf ieducar/configuration
```

Sua instalação estará atualizada e você poderá realizar seu
[primeiro acesso](https://github.com/portabilis/i-educar#primeiro-acesso) na nova versão do i-Educar.
