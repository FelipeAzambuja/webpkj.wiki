# Requisitos 
* PHP 5, mas é recomendado o 7.
* Para o banco de dados é usado PDO.
* Servidor apache2 ou ngix. O ISS precisa de uma configuração especial conforme veremos posteriormente.
* Editor de texto utf-8.
* Café.

# Configurando

Primeiro baixe o projeto, apenas o .htaccess e a pasta pkj é necessário, os demais são testes e exemplos.

É muito importante a configuração antes de qualquer outra coisa. Todas as informações de configuração está no .htaccess 

`setenv pkj_dateformat "d/m/Y"` formato de data, isto é usado para formatar a data do banco de dados apenas na visualização.

`setenv pkj_servidor "sqlite"` Qual banco de dados você está usando, embora a conexão padrão suporte vários métodos, eu apenas testo no sqlite, postgresql e mysql.

`setenv pkj_endereco "../../banco.db"` Este é o endereço ou localização do banco de dados, algumas propriedades em conexões como ****COM Windows**** podem ser atribuídas aqui.

`setenv pkj_usuario  ""` Usuário do banco de dados, alguns bancos de dados isso é simplesmente ignorado.

`setenv pkj_senha  ""` Senha do banco de dados, alguns bancos de dados isso é simplesmente ignorado.

`setenv pkj_base  ""` A base do seu banco de dados, alguns bancos de dados isso é simplesmente ignorado.

`setenv pkj_sessao  "database"` Tipo da sessão podendo ser database, javascript e default

#Linha de comando
Está em teste a linha de comando, então você pode seguir o assistente usando php cmd.php config, lembrando que para isso é preciso ter o php no path ( No windows isso pode ser um pouco complicado ).


# Estrutura de pastas

A estrutura do framework ficou assim devido a grandes problemas com a localização de arquivos de include.

* `orm` Pasta com as classes do ORM ( `Model` )
* `pkj` Pasta com o framework, edite com responsabilidade
* `public` Pasta com os arquivos que compõem sua aplicação ( `View` , `Controller` )
