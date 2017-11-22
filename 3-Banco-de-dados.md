# Resumo
Você pode usar o método tradicional ou orm, para iniciantes  ou projetos simples é recomendado o método tradicional.
```php
<?php
//$pessoas será um array [{"id"=>"1","nome"=>"felipe","dtniver"=>"26/08/1989"},{"id"=>"2","nome"=>"felipe","dtniver"=>"26/08/1989"}]

$pessoas = query("select id,nome,data_aniversario as dtniver from pessoas");
```

* Caso não tenha nenhum registro é retornado `array()`
* Caso a consulta tenha algum erro é retornado `FALSE` e o erro pode ser obtido com `db_get_error()` ou `db()->last_error`

# Usando a conexão padrão

A classe do banco de dados com a conexão padrão pode ser acessada apenas usando `db()` essa função retorna a conexão padrão do framework.

Caso seja necessário trabalhar com mais de um banco de dados, será necessário instanciar manualmente a classe `Db` que é um 'wrap' para o PDO.