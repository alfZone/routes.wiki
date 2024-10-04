# Criando os ficheiros .htaccess 

Neste sistema temos dois ficheiros .htaccess, um na raiz outro dentro da pasta public

Por defeito todas as páginas que compõem o site constituem caminhos possível. A utilização do ficheiro .htaccess tem como objetivo que apenas o script index.php seja a porta de entrada para o nosso site.

Pretendemos criar URL virtuais para aceder a locais e serviços do site. Todas essa URL partem de:

http://www.omeudominio.com/public

O servidor receberá uma configuração para entender que deve ignorar qualquer diretório ou script diferente dessa origem. Só será executado o ficheiro index.php que se encontra dentro do public. Desta forma todo o caminho para além de /public será uma rota virtual que incluir serviços e parâmetros passados.

Assim vamos organizar os serviços do site em caminhos que nos remetem para páginas físicas armazenadas noutras pastas e remetem para controllers que executam leituras à base de dados.

## .htaccess na pasta public

O ficheiro .htaccess que está alojado na pasta public e que vai ser responsavel por remeter todas as urls para o ficheiro index.php tem a seguinte composição:

```
		<IfModule mod_rewrite.c>
		RewriteEngine On
		RewriteBase /public
		RewriteCond %{REQUEST_FILENAME} !-f
		RewriteCond %{REQUEST_FILENAME} !-d
		RewriteRule ^([A-Za-z0-9\\\/\-]+)$ index.php?uri=$1 [QSA,L]
```

A linha <IfModule mod_rewrite.c> garante que é verificada, pelo servidor, se o mod_rewrite está ativo, e se estive, execute os comandos seguintes. 

RewriteEngine On atica o mod_rewrite

O RewriteBase /public indica que a pasta public se encontra na raiz do site e é lá que se encontra o script index.php. Se a pasta public estivar deutro de alguma paste a partir da raiz então o RewriteBase deve apontar /pastaAnterior/public

A linha RewriteCond %{REQUEST_FILENAME} !-f não deixa entrar em outro script, se receber um outro nome tipo tentativa.php, vai ignorar e não vai abri-lo

A linha RewriteCond %{REQUEST_FILENAME} !-d é semelhante à anterior, não deixa entrar em outro diretório, se receber uma url que inclua uma paste depois de public não a vai procura.
		
RewriteRule ^(.+)$ index.php?uri=$1 [QSA,L] será responsavel pela reestruturação da URI. Definimos como queremos recolher as informações, para isso usamos uma expressão regular. 

* ^ – Indica o início de tudo o que vais ser recolhido na string, ou seja, tudo **depois **de http://www.omeudominio.com/
* () – Determinam um grupo, tudo que estiver aqui dentro será testado para ver se casa com a informação
* .* – Significa “qualquer coisa”
* $ – Indica que é o fim da linha ou da recolha, então numa url http://www.omeudominio.com/public/contatos/1/editar desde ^ até $ teríamos /public/contatos/1/editar

A linha	RewriteRule ^([A-Za-z0-9_\\\/\-]+)$ index.php?uri=$1 [QSA,L] é uma melhora da anteriror e permite limitar os caracteres que podem ser usados.

Agora estamos usando uma lista representado pelos caracteres []. Somente os caracteres que estão nesta lista serão válidos. Note que a barra e a contra barra, bem como o sinal de subtração foram escapados com uma barra “\”. Aquele “+”, significa um ou mais caracteres daquela lista. Se vocÊ realmente gostou de expressões regulares e não tem pouco ou nenhum conhecimento, ou mesmo quer melhorar, recomendo o livro “Expressões Regulares – Uma abordagem divertida” de Aurélio Marinho Jargas publicado pela Novatec. Este sem dúvida é um excelete livro para todos que querem de fato compreender bem expressões regulares.

QSA – Qualquer cadeia de caracteres passado com a URI original, deve ser reescrita para $1 de index.php?=$1

Significa que tudo que casar com aquele padrão, será reescrito para index.php?uri=$i, onde a cadeia de strings será lançada naquela variável uri. Sendo assim para http://www.meusite.com.br/contatos/1/editar teremos http://www.meusite.com.br/index.php?uri=contatos/1/editar

L – Se a regra casar com a cadeia de caracteres, não processar mais qualquer RewriteRules abaixo desta.

Ufa! Espero ter conseguido ser meio termo entre objetivo mas também esclarecedor o suficiente! O arquivo .htaccess ficará assim: