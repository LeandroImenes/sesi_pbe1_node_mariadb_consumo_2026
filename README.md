# Registro do Consumo de Energia
O SESI precisa de um sistema para registrar equipamentos ou locais e acompanhar o consumo energético, identificando possíveis desperdícios.

## Diagrama de classes
<img src="docs/der_energia.png">
<img src="docs/der.png">

<br>

|Tecnologias utilizadas|Para que foi utilizada|
|-|-|
|VS code|Programação dos códigos|
|Draw.io|Desenho do MER DER|
|Node.js|Rodar o javascript|
|GitHub|Armazenar o projeto|
|Insomnia|Teste do CRUD|
|XAMPP|Utilizar o banco de dados MySQL|

<br>

## Passo a passo para testar
- Clone este repositório em seu pc
- Abra a pasta com um compilador (geralmente VS code)
- Rode o servidor no cmd utilizando o comando <kbd>npm run dev</kbd>
- Abra o Insomnia e teste as HTTP requests seguindo o CRUD (Create, Read, Update, Delete), adicionando também o resumo (consumo), login (usuário) e o patch (substitui o PUT no usuário)

<br>

## Prints dos testes no Insomnia
- Usuários
<img src="docs/usuario/getusu.png">
<img src="docs/usuario/postusu.png">
<img src="docs/usuario/patchusu.png">
<img src="docs/usuario/deleteusu.png">
<img src="docs/usuario/loginerrado.png">
<img src="docs/usuario/logincerto.png">
- Consumo
<img src="docs/consumo/getcon.png">
<img src="docs/consumo/postcon.png">
<img src="docs/consumo/putcon.png">
<img src="docs/consumo/deletecon.png">
<img src="docs/consumo/resumocon.png">
