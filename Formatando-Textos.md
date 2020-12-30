# Índice

[1. Font-family](#font-family)

[2. API de fontes do Google](#api-de-fontes-do-google) 

[3. font-style](#font-style) 

[4. font-variant](#font-variant)

[5. font-weight](#font-weight)

[6. font-size](#font-size)

[7. font-stretch](#font-stretch)

[8. font-size-adjust](#font-size-adjust)

[9. color](#color)

[10. text-indent](#text-indent)

[11. text-align](#text-align)

[12. text-decoration](#text-decoration)

[13. text-transform](#text-transform)

[14. text-shadow](#text-shadow)

[15. letter-spacing](#letter-spacing)

[16. word-spacing](#word-spacing)

[17. line-height](#line-height)

[18. white-space](#white-space)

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

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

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

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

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

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## font-variant
* A propriedade font-variant é usada para escolher entre as variantes normal ou small-caps.

_Exemplo:_

```html
p{
  font-family: "Times New Roman", Tahoma, arial;
  font-variant: small-caps;
}
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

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

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## font-size
* Propriedade utilizada para definir o tamanho da fonte em uso.
* Pode-se definir o tamanho de uma fonte por: valores absolutos, valores relativos ou ainda por um valor de porcentagem.

    * xx-small
    * x-small
    * small
    * medium
    * large
    * x-large
    * xx-large

_Exemplo:_

```html
p {
  font-family: "Times New Roman", Tahoma, arial;
  font-size: x-large;
}
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## font-stretch
* Propriedade utilizada para indicar o grau de condensação ou expansão dos caracteres de uma fonte.
* O resultado de font-stretch varia de acordo com a família da fonte que você estiver usando.

    * normal
    * ultra-condensed
    * extra-condensed
    * condensed
    * semi-condensed
    * ultra-expanded
    * extra-expanded
    * expanded
    * semi-expanded

_Exemplo:_

```html
p{
  font-stretch: condensed;
}
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## font-size-adjust
* A propriedade font-size-adjust especifica que o tamanho da fonte deve ser escolhido baseado na altura das letras minúsculas.

_Exemplo:_

```html
p{
  font: 12px verdana;
  font-size-adjust:0.545;
}
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## color
* Ajusta a cor da fonte.

_Exemplo:_

```html
p{
  color: blue;
}
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## text-indent
* A propriedade text-indent permite aplicar espaço à primeira linha de um parágrafo.

_Exemplo:_

```html
p{
  text-indent: 20px;
}
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## text-align
* Com a propriedade text-align, os textos podem ser alinhados à esquerda (left), à direita (right) ou centralizados (center). Tem também o valor justify, que justifica o texto.
* E o alinhamento justificado é aquele que o bloco de texto tenha uma forma mais uniforme.

_Exemplo:_

```html
h1{
  text-align: left;
}

h2{
  text-align: right;
}

h3{
  text-align: center;
}
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## text-decoration
* A propriedade text-decoration possibilita aplicar "efeitos" ou "decorações" em textos. 

    * line-through (Cortado)
    * overline (Uma linha acima)
    * underline (Sublinhado)

_Exemplo:_

```html
h1{
  text-decoration: line-through;
}

h2{
  text-decoration: overline;
}

h3{
  text-decoration: underline;
}
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## text-transform
* A propriedade text-transform controla o tipo de "caixa" (maiúscula ou minúscula) do texto.

    * `capitalize` - Capitaliza a primeira letra de cada palavra.
    * `uppercase` - Converte todas as letras para maiúscula.
    * `lowercase` - Converte todas as letras para minúscula.
    * `none`- Sem transformações.

_Exemplo:_

```html
p {
  text-transform: uppercase;
}
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## text-shadow
* Essa propriedade adiciona sombras ao texto.
* Os seguintes parâmetros são passados:

* Posição horizontal
* Posição vertical
* Nível de ofuscação
* Cor da sombra.

_Exemplo:_

```html
h1 {
    text-shadow: 2px 2px 5px #FF0000;
}
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## letter-spacing
* A função do letter-spacing é aplicar um espaço entre as letras do texto do elemento.

_Exemplo:_

```html
p{
  letter-spacing: 2px;
}
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## word-spacing
* Define um espaçamento entre as palavras do texto.

_Exemplo:_

```html
p{
  word-spacing: 10px;
}
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## line-height
* Aplica a altura da linha em porcentagem.

_Exemplo:_

```html
p{
    line-height: 200%;
}
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## White Space
* Esta propriedade aceita os seguintes valores:

* `normal` - Os espaços (e tabs) em branco são ignorados pelo browser;
* `pre` - Os espaços (e tabs) em branco são preservados pelo browser e não há quebra de linha. Novas linhas são preservadas;
* `pre-wrap` - Os espaços (e tabs) em branco são preservados pelo browser e há quebra de linha. Novas linhas são preservadas;
* `nowrap` - O texto é apresentado em uma única linha na tela. Não há quebra de linha até ser encontrada uma tag <br/>. Novas linhas não são preservadas, não há quebra de linha;
* `pre-line` – Sequências de quebra de linha são preservadas.

_Exemplo:_

```html
write-space: nowrap
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

[![Voltar](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Voltar.png)](./#css-3---desenvolvimento-web-b%C3%A1sico)