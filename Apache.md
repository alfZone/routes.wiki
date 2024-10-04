# Configurando servidor Web

Para conseguirmos configurar as url amigáveis, precisamos fazer algumas configurações no servidor web. Se estiver usar Apache no Linux-Ubunto, comece por verificar se o módulo rewrire está ativo. No terminal vá ao diretório do apache, neste caminho:

		`cd /etc/apache2/mods-enabled`
	
Procure o ficheiro `rewrite.load` e se existir, não precisa fazer nada nesta etapa, mas se não existir, digite este comando:

		`sudo a2enmod rewrite`
	
O módulo estando ativado, será necessário alterar um ficheiro de configuração do apache. Poderá editá-lo:

		`sudo nano /etc/apache2/apache2.conf`
	
Depois da senha de root, encontre um código como esse:

```
		<Directory /var/www/>
			Options Indexes FollowSymLinks
			AllowOverride None
			Require all granted
		</Directory>
```
	
Modifique `AllowOverride` de `None ` para `All ` e deverá ficar assim:

```
		<Directory /var/www/>
			Options Indexes FollowSymLinks
			AllowOverride All
			Require all granted
		</Directory>

```
	
Reinicie o servidor Apache utilizando este comando:

		`sudo /etc/init.d/apache2 restart`
	