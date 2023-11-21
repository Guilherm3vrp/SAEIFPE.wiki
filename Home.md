# Sejam bem-vindos(a) a wiki do SAEIFPE!

Segue o passo a passo para instalar e executar a aplicação do SAEIFPE em sistemas operacionais convencionais, como Windows e Linux.

## Requisitos
* Composer
* PHP 8.1+
* npm 9+
* node 18+
* MySql 8

## Instalação
Utilizando um terminal, entre na pasta da aplicação e execute os seguintes comandos:
* `cp .env.example .env` : copie o arquivo e forneça as informações das variáveis de seu ambiente, como o banco de dados por exemplo;
* `npm install` : execute para instalar as dependências do projeto;
* `composer install` : também gerencia as dependências do projeto, mais especificamente bibliotecas e pacotes PHP.

Uma vez instalada, não é necessário executar novamente esses comandos.

## Execução
Ainda no terminal, na pasta da aplicação, execute os seguintes comandos em ordem para execução:
* `php artisan migrate --seed` : cria todas as tabelas do banco de dados, executando as migrações (migrations);
* `php artisan serve` : Execute este comando no terminal que já vem sendo utilizado para iniciar um servidor de desenvolvimento integrado;
* `npm run dev` :  Abra outro terminal, na mesma pasta, para executar este comando e iniciar a compilação de ativos.

Agora a aplicação já está em execução em `localhost` na porta 8000 para utilização, testes e desenvolvimento.
