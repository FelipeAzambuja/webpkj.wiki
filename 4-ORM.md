# Cuidado em desenvolvimento

# Introdução
O ORM do webpkj é bem simples e IDE friend, ou seja, o autocomplete funciona. Apesar de ainda estar no começo e ter muitos recursos a ser implantado.

Primeiramente você cria uma classe com o nome da tabela e sua primeira letra maiúscula, muito importante usar o extends DBTable 
```php
class Pessoas extends DBTable {

```

A documentação dos campos é muito importante para o mapeamento
@var o tipo do campo podendo ter os valores 
integer,serial,int
float,double,double precision,number,numeric
string,text
file,blob,bytea,mediumblob,smallblob,longblob,image
date
time
datetime,timestamp

@lenght tamanho do campo


@relation a relação do campo dessa tabela com a classe . campo de outra tabela neste caso o @var fica a classe da tabela de destino|array

```php
//Pessoas.class.php
/**
 * @autoload
 * @relation id = Contatos.pessoa
 * @var Contatos|array
 */
 public $contatos;
```


```php
//Contatos.class.php
/**
 * 
 * @relation pessoa = Pessoas.id
 * @var Pessoas
 */
public $pessoa;
```

