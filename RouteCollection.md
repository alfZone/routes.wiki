# RouteCollection.php

Esta classe é responsável por gerir um conjunto de rotas numa aplicação web, permitindo registar rotas para diferentes tipos de requisições HTTP (POST, GET, PUT, DELETE) e procurar a rota correta quando uma requisição é feita. Suporta a criação de rotas dinâmicas, que podem incluir variáveis (como {id}), e transforma padrões de rotas em expressões regulares para corresponder URIs dinamicamente.

## Propriedades protegidas:
$routes_post, $routes_get, $routes_put, $routes_delete: Arrays que armazenam as rotas correspondentes aos métodos HTTP (POST, GET, PUT e DELETE, respectivamente).

$route_names: Armazena nomes de rotas para identificá-las mais facilmente.

## Método público add()
```php
public function add($request_type, $pattern, $callback)
```
Este método adiciona uma nova rota com base no tipo de requisição (POST, GET, PUT, DELETE), no padrão da URL ($pattern) e no callback a ser executado.
Dependendo do tipo de requisição, ele chama o método correspondente (por exemplo, addPost() para o tipo post).

