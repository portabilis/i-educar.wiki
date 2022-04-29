Requisitos para a versão [2.7](https://github.com/portabilis/i-educar/tree/2.7).

1. Versão `8` do PHP `php --version`.
2. Versão `14` do Postres `psql --version`.

Para fazer o upgrade para a versão [2.7](https://github.com/portabilis/i-educar/tree/2.7) a partir da versão [2.6](https://github.com/portabilis/i-educar/tree/2.6) do i-Educar você precisará executar os seguintes passos:

- [Upgrade em linha de comando](#upgrade-em-linha-de-comando)

> **Importante: faça o backup do seu banco de dados, antes de iniciar estes procedimentos.**

## Upgrade em linha de comando

> Para usuários Docker, executar os comandos `# (Docker)` ao invés da linha seguinte.

```bash
git fetch
git checkout 2.6

# (Docker) docker-compose exec php artisan migrate
php artisan migrate

# (Docker) docker-compose down
```

**Neste ponto é necessário fazer backup do seu banco de dados versão 13, instalar a versão 14 e fazer a restauração na nova versão.**
Caso você utilize Docker, faça a restauração logo após o comando `docker-compose up -d` abaixo.

Atualize o código fonte:

```bash
git checkout 2.7.0

# (Docker) docker-compose build
# (Docker) docker-compose up -d

# (Docker) docker-compose exec php composer update-install
# (Docker) docker-compose exec php composer plug-and-play:update 
composer update-install
composer plug-and-play:update
```

Sua instalação estará atualizada e você poderá realizar seu
[primeiro acesso](https://github.com/portabilis/i-educar#primeiro-acesso) na nova versão do i-Educar.
