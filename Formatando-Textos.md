# Índice

[1. Unidades de Medida](#unidades-de-medida)

[2. Medidas Absolutas](#medidas-absolutas) 

[3. Medidas Relativas](#medidas-relativas) 

[4. Outras Unidades de Medidas](#outras-unidades-de-medidas)

[5. Função CALC](#fun%C3%A7%C3%A3o-calc)

[![Voltar](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Voltar.png)](./#css-3---desenvolvimento-web-b%C3%A1sico)

***

## Font-family
* A propriedade font-family é utilizada para definir o nome da fonte a ser utilizada em um documento.
* Pode-se declarar mais de um tipo de fonte. Assim, caso a primeira fonte declarada não seja encontrada no sistema operacional do usuário, a segunda será utilizada e assim por diante. 
* Os nomes de fontes que possuem espaços devem vir entre aspas:

_Exemplo:_

```html
p{
  font-family: "Times New Roman", Tahoma, arial;
}
```

### @font-face
* A regra @font-face é utilizada para se utilizar fontes hospedadas em servidores remotos.
* Essa funcionalidade é utilizada para resolver o problema caso o sistema operacional do usuário não tenha a fonte utilizada no website.
* O arquivo da fonte que será utilizada deverá estar hospedado na mesma pasta onde está o arquivo de estilo ou o arquivo HTML caso o código CSS estiver incorporado ao arquivo HTML.
* A propriedade “font-family” é o nome que está sendo dado a fonte que está sendo carregada do arquivo passado em “src”. 

_Exemplo:_

```html
@font-face {
  font-family: NovaFonte;
  src: url("NOVAFONTE.ttf");
}

p {
  font-family: NovaFonte;
}
```

## API de fontes do Google
* A API de fontes criado pelo Google tem como objetivo acessar de forma remota fontes hospedadas no servidor do Google criando apenas um link na seção <head> do site. 
* Com o uso desta API não há a necessidade de baixar e hospedar as fontes. Basta apenas indicar qual fonte deseja utilizar (desde que ela esteja disponível no servidor remoto do Google).
* Acessar o endereço http://www.google.com/webfonts para ver as fontes disponíveis.

_Exemplo HTML:_

```html
<head>
  <link href="https://fonts.googleapis.com/css2?family=Oswald:wght@200&display=swap" rel="stylesheet">
</head>
```

_Exemplo CSS:_

```html
font-family: 'Oswald', sans-serif;
```

## font-style
* A propriedade font-style é utilizada para definir o estilo da fonte, sendo que os valores possíveis são:   
    * italic
    * normal
    * oblique

_Exemplo:_

```html
p{
  font-family: "Times New Roman", Tahoma, arial;
  font-style: italic;
}
```

## font-variant
* A propriedade font-variant é usada para escolher entre as variantes normal ou small-caps.

_Exemplo:_

```html
p{
  font-family: "Times New Roman", Tahoma, arial;
  font-variant: small-caps;
}
```

## font-weight
* A propriedade font-weight é utilizada para definir o peso da fonte.
* O peso da fonte é a espessura dos traços que formam o caractere. É normalmente utilizado para definir um maior ou menor grau de destaque para o texto. 
* Os seguintes valores são aceitos:
    * Thin
    * Extra light
    * Light
    * Normal
    * Medium
    * Semi bold
    * Bold
    * Extra bold
    * Black

_Exemplo:_

```html
p{
   font-weight: bold;
}
```

## font-weight
* A propriedade font-weight é utilizada para definir o peso da fonte.
* O peso da fonte é a espessura dos traços que formam o caractere. É normalmente utilizado para definir um maior ou menor grau de destaque para o texto. 
* Os seguintes valores são aceitos:
    * Thin
    * Extra light
    * Light
    * Normal
    * Medium
    * Semi bold
    * Bold
    * Extra bold
    * Black

_Exemplo:_

```html
p{
   font-weight: bold;
}
```

