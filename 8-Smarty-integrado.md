# Smarty 
Smarty é uma template engine escrita em php que agiliza o desenvolvimento e manutenção o código, veja no site https://www.smarty.net/docs/en/language.function.foreach.tpl a documentação completa.


```php
<?php
echo template("teste/teste 1",[
    "lista" =>range(1,100)
]);
```
Na árvore de arquivos você terá 
pkj/templates/teste/teste 1.tpl

No arquivo teste 1.tpl
```php
<ul>
    {combo('aa',$lista,$lista,12)}
    {foreach $lista as $i }
        <li>{$i}</li>
    {/foreach}
</ul>
```

Obs: todas as funções do php podem ser chamadas diretamente, como no exemplo acima.