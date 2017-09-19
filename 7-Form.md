# Forms
Existem algumas funções no pkj que tem ajudam a criar um formulário de forma mais prática.
* text
* radio
* check
* combo
* mask
* calendar
* number
* money
* password
* auto
* upload
* hidden

````php
    <?php
    text("nome","placeholder='Seu nome'",6);
    radio("entrega","Casa","entrega","value='1'",3);
    radio("entrega","Buscar","entrega","value='2'",3);
    check("doce","Doce",3);
    check("salgado","Salgado","checked='true'");
    
    foreach(range(1,6) as $i){
        if($i === 4){
            check("pratos","Prato {$i}","pratos","checked='true' value='$i'",1);
        }else{
            check("pratos","Prato {$i}","pratos","value='$i'",1);
        }
        
    }
    
    button("Mostrar","click='mostrar()' lock color='default'",6);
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
````
##falta documentar cada uma