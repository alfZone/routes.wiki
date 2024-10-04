# Criando os ficheiros .htaccess 

Neste sistema temos dois ficheiros .htaccess, um na raiz outro dentro da pasta public

Por defeito todas as páginas que compõem o site constituem caminhos possível. A utilização do ficheiro .htaccess tem como objetivo que apenas o script index.php seja a porta de entrada para o nosso site.

Pretendemos criar URL virtuais para aceder a locais e serviços do site. Todas essa URL partem de:

http://www.omeudominio.com/public

O servidor receberá uma configuração para entender que deve ignorar qualquer diretório ou script diferente dessa origem. Só será executado o ficheiro index.php que se encontra dentro do public. Desta forma todo o caminho para além de /public será uma rota virtual que incluir serviços e parâmetros passados.

Assim vamos organizar os serviços do site em caminhos que nos remetem para páginas físicas armazenadas noutras pastas e remetem para controllers que executam leituras à base de dados.



Nesse momento vou apresentando linha a linha e explicando logo abaixo. Se você já conhece estas configurações, então pode passar adiante, mas se não conhece, sugiro procurar entender bem a idéia.

		<IfModule mod_rewrite.c>
	
Queremos que seja verificado pelo servidor se o mod_rewrite está ativo, e se estive, execute os comandos seguintes. (Lembra do mod_rewrite.so lá em cima? é esse mesmo) E o comando é todo junto assim mesmo, alí não errei na digitção! rs

		RewriteEngine On
	
Então ative o mod_rewrite

		RewriteBase /rotas/public
	
Esta linha diz onde é o diretório base, onde fica o script index.php. Talvez em seu ambiente de desenvolvimento, você vai utilizar um endereço no browser assim http://localhost/rotas/public. Note que neste caso você criou um subdiretório para este projeto, e deve indicar o diretório base dele desde o raiz até o public. Então, se for http://localhost/projetos/joao/maria/familia/rotas/public o RewriteBase alí deve ser /projetos/joao/maria/familia/rotas/public, certo?