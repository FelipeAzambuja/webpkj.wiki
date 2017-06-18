# Requisitos 
* PHP 5, mas é recomendado o 7.
* Servidor apache2 ou ngix. O ISS precisa de uma configuração especial conforme veremos posteriormente.
* Editor de texto utf-8.
* Café.

# Configurando

Primeiro baixe o projeto, apenas o .htaccess e a pasta pkj é necessário, os demais são testes e exemplos.

É muito importante a configuração antes de qualquer outra coisa. Todas as informações de configuração está no .htaccess 

`php_value auto_prepend_file  "C:/xampp/htdocs/webpkj/pkj/server/pkjall.php"` Local exato aonde se localiza o arquivo pkjall.php.

`setenv pkj_dateformat "d/m/Y"` formato de data, isto é usado para formatar a data do banco de dados apenas na visualização.

`setenv pkj_servidor "sqlite"` Qual banco de dados você está usando, embora a conexão padrão suporte vários métodos, eu apenas testo no sqlite, postgresql e mysql.

`setenv pkj_endereco "../../banco.db"` Este é o endereço ou localização do banco de dados, algumas propriedades em conexões como ****COM Windows**** podem ser atribuídas aqui.

`setenv pkj_usuario  ""` Usuário do banco de dados, alguns bancos de dados isso é simplesmente ignorado.

`setenv pkj_senha  ""` Senha do banco de dados, alguns bancos de dados isso é simplesmente ignorado.

`setenv pkj_base  ""` A base do seu banco de dados, alguns bancos de dados isso é simplesmente ignorado.

`setenv pkj_sessao  "database"` Tipo da sessão podendo ser database, javascript e default
