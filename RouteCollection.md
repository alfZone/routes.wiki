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

## Método público where()
```php
public function where($request_type, $pattern)
```
Este método procura uma rota específica com base no tipo de requisição e no padrão fornecido. Dependendo do tipo de requisição, chama o método adequado (por exemplo, findPost() para o tipo post).

## Método protegido parseUri()
```php
protected function parseUri($uri)
```
Este método divide uma URI em partes e remove elementos vazios, retornando a URI limpa. Isso facilita a manipulação da URI quando se busca ou define padrões de rotas.

## Método protegido definePattern()
```php
protected function definePattern($pattern)
```
Este método transforma o padrão da rota numa expressão regular. Isso é útil para permitir a correspondência dinâmica de rotas com parâmetros, como {id}, que podem ser usados para capturar valores variáveis em uma rota.

## Métodos addPost(), addGet(), addPut(), addDelete()
Estes métodos adicionam rotas específicas para cada tipo de requisição HTTP (POST, GET, PUT e DELETE). O padrão da rota é definido, e o callback associado é armazenado no array correspondente ($routes_post, $routes_get, etc.).

```php
protected function addPost($pattern, $callback)
```
Cada método primeiro verifica se o padrão da rota é um array (permitindo configurações adicionais).
Em seguida, mapeia o padrão para capturar variáveis usando o método toMap().
O padrão é transformado em uma expressão regular usando definePattern(), e o callback é armazenado no array correspondente (por exemplo, routes_post).

## Métodos findPost(), findGet(), findPut(), findDelete()

Estes métodos são usados para procurar rotas correspondentes ao tipo de requisição. Verificam se o padrão da URI fornecida corresponde a algum dos padrões de rota armazenados, usando expressões regulares.

```php
protected function findPost($pattern_sent)
```
A URI é limpa usando parseUri().
O método percorre as rotas registradas e usa preg_match() para verificar se a URI corresponde ao padrão da rota.
Se uma correspondência for encontrada, retorna o callback associado e a URI correspondente.

## Métodos auxiliares parsePattern(), strposarray(), toMap(), convert()

* parsePattern(): Analisa um array de padrões de rota e permite definir o nome da rota, namespace, entre outros.
* strposarray(): Verifica a existência de um conjunto de caracteres em uma string. É usada para identificar a presença de parâmetros dentro do padrão da rota (como {id}).
* toMap(): Mapeia padrões que contenham parâmetros dinâmicos, como {id}, para facilitar a substituição de variáveis na rota.
* convert(): Converte um padrão de rota, substituindo parâmetros dinâmicos com os valores fornecidos, gerando uma URI.

## Fluxo geral

* Adicionando rotas: Quando uma rota é adicionada, o padrão é convertido em uma expressão regular e armazenado com o callback associado no array correspondente.
* Buscando rotas: Quando uma requisição é feita, o método where() é chamado para buscar a rota correspondente. O método verifica se a URI fornecida corresponde a algum padrão de rota e, se houver correspondência, retorna o callback para ser executado.
* Execução de callbacks: Depois de encontrar uma rota correspondente, o callback associado é executado.

