# Sistema de Rotas

O objetivo deste sistema e fornecer um mecanismo de rotas simples para web site.

As rotas simples facilitam a escrita de URL e permitem criar caminhos virtuais que não tem correspondência a página ficas, permitindo organizar e mascarar o site.

O presente sistema dispõem de um conjunto de ficheiros e pastas de devem ser colocadas na raiz do site.

# Configuração Inicial

Depois de copiados todos os ficheiros e pastas para a raiz do site, começamos por editar o ficheiro config.php para que sejam efetuadas as definições iniciais.


```php
define("_URL", 'https://mydomais.org/');

define("_SERVER", 'localhost');
define("_BDUSER", 'USERNAME');
define("_BDPASS", 'PASSWORD');
define("_BD", 'DBNAME');

define("_CAMINHO_TEMPLATE", '../templates/base/');
define("_CAMINHO_ADM", '../admin/');
define("_CAMINHO_ERROS", "../templates/Errors/");
```

Indicar a URL do site (_URL), as configurações da Base de Dados e os caminhos para os ficheiros (começam sempre por ../ porque vão se considerados a partir da pasta public)

Dentro da pasta public existem dois ficheiros: index.php - responsável por tratar todas as rotas; e .htaccess que permite aceitar rotas virtuais.

Vamos escrever rotas que não tem correspondência à estrutura do sistema de ficheiros e por isso vamos precisar desses dois ficheiros.

O ficheiro .htaccess pode precisar de configurações suplementares sempre o site não estive na raiz do domínio. Nesse caso tem de ser alterada a RewiteBase. Por exemplo se existir uma pasta siteA dentro do domínio então essa pasta em de ser acrescentada.

```
<IfModule mod_rewrite.c>
RewriteEngine On
RewriteBase /siteA/public/
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule ^([A-Za-z0-9\\\/\-\_\+]+)$ index.php?uri=$1 [QSA,L]
```


# Sistema de Ficheiros

As principais pastas a serem consideradas serão apresentadas nos tópicos seguintes.

## Pasta src

Na pasta src (source) existem 7 ficheiros e uma pasta. Estão implementadas 6 classes:

Vamos criar seis classes:
* Router – A classe roteadora
* RouteCollection – A classe que mantém a coleção de rotas
* Dispacher – O despachante
* Request – Um classe para manipular a requisição
* Connection - Estabelece a relação com a base de dados 
* Response - Padroniza as resposta json



## Pasta app

Nesta pasta estão implementados os controladores que vão ser usados nas rotas. Um controlador é código de negócio que interliga as rotas aos dados.

Exemplos de controllers:

* Controller – Um controller para prover algumas actions


## Pasta public

Esta pasta vai ser o caminho virtual para as nossas URL. A URL vão ser iniciadas por `/public/restoDaRota `.

Dentro dessa página só vão existir 2 ficheiro:

* index.php – A entrada das solicitações
* .htaccess – Arquivo no diretório public onde criaremos algumas regras


## Pasta routes

Nesta pasta vamos ter um ou vários ficheiros com as rotas disponíveis no site

* route.php – O arquivo onde declaramos as routas


## Na raiz do site

Temos 4 ficheiros:

* .htaccess – Arquivo no diretório raiz onde criaremos algumas regras
* bootstrap.php
* autoload.php - registo automático das classes
* config.php - ficheiro de configuração