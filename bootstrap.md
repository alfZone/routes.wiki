# bootstrap.php

Este ficheiro é responsável por ativar o sistema de rotas. Este código tem como objetivo configurar o PHP para reportar e exibir todos os erros, iniciar uma sessão e incluir um arquivo de rotas. Caso algum erro ocorra na inclusão desse arquivo, o erro será capturado e sua mensagem será exibida ao utilizador.


```php
<?php
error_reporting(E_ALL);
ini_set('display_errors', true);
require __DIR__ . '/autoload.php';
@session_start();
try {
	include __DIR__ . '/routes/routes.php';
} catch(\Exception $e){
	echo $e->getMessage();
}
?>
```

1. `error_reporting(E_ALL);`
Este comando ativa a exibição de todos os tipos de erros e avisos no PHP, garantindo que qualquer problema no código seja detetado. O valor E_ALL é uma constante que instrui o PHP a reportar todos os erros.

2. `ini_set('display_errors', true);`
Este comando define dinamicamente as configurações do PHP. A função `ini_set `é usada para alterar a configuração `display_errors`, que permite que os erros sejam exibidos no ecrã, ao invés de serem ocultados. Definindo este valor como `true`, garante-se que todos os erros detetados sejam mostrados no navegador.

3. `require __DIR__ . '/autoload.php';`
Incluímos o ficheiro `autoload.php` no script. A função `require `interrompe a execução do script caso o arquivo não seja encontrado. A constante `__DIR__ ` retorna o diretório onde o script atual está localizado, o que permite a inclusão de arquivos de maneira dinâmica e independente de onde o script está sendo executado.

4. `@session_start();`
A função session_start() inicia uma nova sessão ou resume a sessão existente. O operador @ é utilizado para suprimir quaisquer mensagens de erro que poderiam ocorrer, como um erro caso a sessão já esteja iniciada.

5. `try { include __DIR__ . '/routes/routes.php'; }`
Este bloco `try `tenta incluir o arquivo `routes.php` localizado na pasta `/routes/`. Caso o arquivo exista e seja incluído corretamente, o código continua sendo executado normalmente.

6. `catch(\Exception $e){ echo $e->getMessage(); }`
Se algum erro ocorrer durante a inclusão do arquivo `routes.php`, este bloco `catch `captura a exceção lançada e exibe a mensagem de erro utilizando o método `getMessage()` da classe `Exception`. Isso garante que o erro seja tratado de maneira apropriada, exibindo uma mensagem amigável ao invés de causar a interrupção completa do script.

