# Bind

Bind é um recurso que transforma um form padrão em um ajax, faz a request ao devido controller e executa na pagina a resposta do controller.
Assim você não precisa carregar a pagina novamente só para adicionar uma linha a uma tabela, ou ter que se preocupar com rotas e padrões únicos do framework.

***
## Exemplo
Veja um exemplo funcional
```html
        <form>
            <div class="col-md-6">
                <input type="text" id="nome" placeholder="Seu nome" >
            </div>
            <div class="col-md-6">
                <input type="button" click="mostrar()" page="index.php" lock color="default" value="Mostrar">
            </div>
            <?php
            function mostrar($form){
                if(len($form["nome"]) === 0){
                    focus("#nome");
                    attr("#nome","placeholder","O nome não pode ficar em branco");
                    exit();
                }
                alert("$form[nome]");
                setValue("#nome","");
                focus("#nome");
                cd($form);
            }
            ?>
        </form>
```
Ou se preferir 
```php
<form>
    <?php
    text("nome","placeholder='Seu nome'",6);
    button("Mostrar","click='mostrar() lock color='default'",6);
    function mostrar($form){
        if(len($form["nome"]) === 0){
            focus("#nome");
            attr("#nome","placeholder","O nome não pode ficar em branco");
            exit();
        }
        alert("$form[nome]");
        setValue("#nome","");
        focus("#nome");
        cd($form);
    }
    ?>
</form>
```

### Falta documentar todos os componentes 