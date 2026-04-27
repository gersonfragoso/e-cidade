# Guia de Instalação — e-cidade (Fork ltdufpb)

## Pré-requisitos

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) instalado e rodando
- Git instalado
- Terminal: **Git Bash** (Windows) ou terminal padrão (Linux/Mac)

> **Atenção (Windows):** Os comandos `docker exec` com caminhos como `//var/...` são necessários no Git Bash para evitar conversão automática de caminhos. No Linux/Mac use `/var/...` normalmente.

---

## 1. Clone o repositório

```bash
git clone https://github.com/ltdufpb/e-cidade.git
cd e-cidade
```

---

## 2. Suba os containers

```bash
docker compose down -v
docker compose build --no-cache
docker compose up -d
```

> O `-v` remove volumes antigos do PostgreSQL (necessário para o banco ser recriado do zero).  
> O `--no-cache` garante que as imagens sejam reconstruídas com as configurações corretas.  
> Aguarde até os dois containers aparecerem como `running` antes de continuar.

Verifique se estão rodando:
```bash
docker compose ps
```

---

## 3. Instale as dependências PHP

```bash
docker exec ecidade_php56 composer install --working-dir=//var/www/html
```

> Aguarde a instalação de todos os pacotes (pode demorar alguns minutos).

---

## 4. Crie os arquivos de configuração

```bash
cp libs/db_conn.php.dist libs/db_conn.php
cp config/ecidade_config.php.dist config/ecidade_config.php
cp config/application.default.php config/application.php
cp config/plugins.json.dist config/plugins.json
cp libs/db_acessa.php.dist libs/db_acessa.php
cp .env.example .env
```

---

## 5. Configure a conexão com o banco de dados

Edite o arquivo `libs/db_conn.php` e preencha as variáveis:

```php
$DB_USUARIO   = "ecidade";
$DB_SENHA     = "ecidade";
$DB_SERVIDOR  = "ecidade_database";
$DB_PORTA     = "5432";
$DB_PORTA_ALT = "5432";
$DB_BASE      = "ecidade";
```

Edite o arquivo `.env` e substitua o bloco de banco de dados pelo abaixo:

```env
DB_CONNECTION=pgsql
DB_HOST=ecidade_database
DB_PORT=5432
DB_DATABASE=ecidade
DB_USERNAME=ecidade
DB_PASSWORD=ecidade
```

---

## 6. Gere a chave da aplicação Laravel

```bash
docker exec ecidade_php56 bash -c "cd /var/www/html && php artisan key:generate"
```

---

## 7. Gere as chaves OAuth

```bash
docker exec ecidade_php56 bash -c "cd /var/www/html && php artisan passport:keys"
```

---

## 8. Importe o banco de dados

```bash
docker cp docker/database/ecidade_base.sql.gz ecidade_database:/tmp/
docker exec ecidade_database bash -c "gunzip -c /tmp/ecidade_base.sql.gz | psql -U ecidade -d ecidade"
```

> Este passo pode demorar alguns minutos.

---

## 9. Crie a pasta de logs da extensão

```bash
docker exec ecidade_php56 bash -c "mkdir -p /var/www/html/extension/log && chmod -R 777 /var/www/html/extension/log"
```

---

## 10. Instale a extensão Desktop

```bash
docker exec ecidade_php56 bash -c "cd /var/www/html && php5.6 bin/console extension:pack Desktop"
docker exec ecidade_php56 bash -c "cd /var/www/html && php5.6 bin/console extension:unpack desktop-package.tar.gz --force"
docker exec ecidade_php56 bash -c "cd /var/www/html && php5.6 bin/console extension:install Desktop dbseller"
```

---

## 11. Corrija as permissões

```bash
docker exec ecidade_php56 bash -c "chown -R www-data:www-data /var/www/html/extension"
```

---

## 12. Primeiro acesso

Acesse no navegador: **http://localhost:8080**

| Campo   | Valor      |
|---------|------------|
| Usuário | `dbseller` |
| Senha   | `dbseller` |

---

## Troubleshooting

**Erro 500 ao acessar o sistema:**
```bash
docker exec ecidade_php56 bash -c "tail -50 /var/log/php_errors.log"
```

**Ver logs do Apache:**
```bash
docker exec ecidade_php56 bash -c "tail -50 /var/log/apache2/error.log"
```

**Reiniciar tudo do zero:**
```bash
docker compose down -v
docker compose up -d
```

---

## Observações

- O banco de dados **não é persistido** por padrão. Para habilitar persistência entre reinicializações, descomente as linhas de `volumes` no `docker-compose.yml` no serviço `database`:
  ```yaml
  volumes:
    - './docker/database/pgsql:/var/lib/postgresql/data'
  ```
- Ao reativar a persistência, o `docker compose down -v` irá **apagar os dados**. Use `docker compose down` (sem `-v`) para preservá-los.
