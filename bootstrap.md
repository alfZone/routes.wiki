# bootstrap.php

Este ficheiro é responsável por ativar o sistema de rotas.

`<?php`

`error_reporting(E_ALL);`
`ini_set('display_errors', true);`

`//echo __DIR__;`

`require __DIR__ . '/autoload.php';`

`@session_start();`

`try {`

	`include __DIR__ . '/routes/routes.php';`

`} catch(\Exception $e){`
	`echo $e->getMessage();`
`}`

`?>`

Neste arquivo, estamos capturando erros para tratá-los, mas também habilitamos explicitamente o log e apresentação de erros do php. Em alguns casos, você não precisa desta informação porque em seu ambiente de desenvolvimento já deve estar configurado. Mas em muitos sistemas não estará, por isso acredito ser importante deixar essas declarações error_reporting() e ini_set() explícitas neste arquivo.

Além disso, também estamos iniciando a sessão. Pode ser que nestes artigos não seja feito uso deste recurso, mas apenas para que você possa entender onde deve ficar esta instrução. Também, quando crio frameworks, costumo definir aqui as configurações de banco de dados para as classes de ORM.

Este arquivo é o ponto de partida fria da nossa aplicação! Isto significa que, iniciamos todos recursos necessários para então dar vida a aplicação aqui. Em muitos frameworks, será instanciado um container App, se estivéssemos construindo uma aplicação completa, seria nesse script que estariamos instanciando um App. Normalmente esse App que iria instanciar um objeto da classe roteadora. Como não estaremos nesses detalhes aqui, vamos encurtar o caminho!

Por isso, instanciamos aqui um objeto roteador e logo em seguida, importamos o arquivo, onde serão declarados as rotas que serão adicionadas a coleção de rotas. Voltaremos a esse arquivo mais tarde, por enquanto não vamos mais fazer nada nele.

Então, abra o arquivo index.php dentro do diretório public e aqui vamos adicionar uma linha para importar esse arquivo bootstrap.php: