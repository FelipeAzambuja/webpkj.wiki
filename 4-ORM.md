# Cuidado em desenvolvimento

# Introdução
O ORM do webpkj é bem simples e IDE friend, ou seja, o autocomplete funciona. Apesar de ainda estar no começo e ter muitos recursos a ser implantado.

Primeiramente você cria uma classe com o nome da tabela e sua primeira letra maiúscula, muito importante usar o extends DBTable 
```php
class Pessoas extends ORM {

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

# Outros Relacionamentos

O método magico `__get` pode ser usado para criar um relacionamento personalizado, veja um exemplo : 

```php
    public function __get($name) {
        switch ($name) {
            case "modulos":
                return col(orm_usuarios_modulos()->select([
                            "usuario" => $this->id
                        ]), "modulo");
                break;
        }
    }
```

Dica: Como a propriedade realmente não existe, você pode declarar ela no inicio da sua classe com um comentário
```php
/**
 * @property Modulos $modulos Description
 */
class Usuarios extends \ORM {

```