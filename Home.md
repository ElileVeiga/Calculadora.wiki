Explicação do codigo.

HTML
<!DOCTYPE html>
<html lang="pt-br">
<head> --> head onde ficam as metatags, responsaveis em montar o esqueleto da pagina
    <meta charset="UTF-8"> --> metatag que define que tipos de caracteres serão reconhecidos na pagina
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0"> -->metatag responsavel em definir como a pagina sera mostrada e seu respectivo tamanho
    <title>calculadora</title> -->metatag de titulo da pagina no navegador
    <link rel="stylesheet" href="style.css"> -->metatag de vinculo entre HTML e CSS
</head>
<body> -->estrutura do codigo
   <div class="fundo"> -->classe que engloba todas as outras
        <h1>Eliel</h1>
        <div class="calculadora">
            <h1>Calculadora</h1> --bloco onde sera desenvolvido a calculadora
            <p id="resultado"></p>
            <table> --tabela de numeros e funções da calculadora
                <tr>
                    <td><button class="botao" onclick="clean('')" --> o onclick serve para vincular uma determinada função quando o botão for precisonado>C</button></td>
                    <td><button class="botao" onclick="menos('')"><</button></td>
                    <td><button class="botao" onclick="insert('/')">/</button></td>
                    <td><button class="botao" onclick="insert('*')">X</button></td>
                </tr>
                <tr>
                    <td><button class="botao" onclick="insert('7')">7</button></td>
                    <td><button class="botao" onclick="insert('8')">8</button></td>
                    <td><button class="botao" onclick="insert('9')">9</button></td>
                    <td><button class="botao" onclick="insert('-')">-</button></td>
                </tr>
                <tr>
                    <td><button class="botao" onclick="insert('4')">4</button></td>
                    <td><button class="botao" onclick="insert('5')">5</button></td>
                    <td><button class="botao" onclick="insert('6')">6</button></td>
                    <td><button class="botao" onclick="insert('+')">+</button></td>
                </tr>
                <tr>
                    <td><button class="botao" onclick="insert('1')">1</button></td>
                    <td><button class="botao" onclick="insert('2')">2</button></td>
                    <td><button class="botao"onclick="insert('3')">3</button></td>
                    <td rowspan="2"><button class="botao" style="height: 106px;" onclick="igual('')">=</button></td>
                </tr>
                <tr>
                    <td colspan="2"><button class="botao" style="width: 106px;" onclick="insert('0 ')">0</button></td>
                    <td><button class="botao"onclick="insert('.')">.</button></td>
                </tr>
            </table>
        </div>
   </div>
    <script src="script.js"></script> --> tag que vincula o HTML as JS
</body>
</html>


JAVASCRIPT

  function insert (num){
    var numero = document.getElementById('resultado').innerHTML; --> define que o a classe da tag P sera uma variavel chamada numero e que foi retirada do HTML
    document.getElementById('resultado').innerHTML = numero + num; 
}

function clean (){
  document.getElementById('resultado').innerHTML = " "; --> ao acionar esta função a id resultado será limpado 
}

function menos (){
  var resultado = document.getElementById('resultado').innerHTML;
  document.getElementById('resultado').innerHTML = resultado.substring (0, resultado.length -1); --> está função de subtração pega o que foi digitado em resultado e 
}

function igual(){
  var resultado = document.getElementById('resultado').innerHTML;
  if (resultado){
    document.getElementById('resultado').innerHTML = eval(resultado);
  }
   else{
    document.getElementById('resultado').innerHTML = "Nada a ser mostrado";
   }
  
}

