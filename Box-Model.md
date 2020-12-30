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

[![Voltar](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Voltar.png)](./#css-3---desenvolvimento-web-b%C3%A1sico)

***

## Box Model
* Há basicamente dois tipos básicos de tipo de exibição dessas caixas: block e inline.
    * `Block` (bloco): elementos que ocupam a linha inteira, ou seja, o próximo elemento será jogado para a linha de baixo. Podemos definir a largura e altura desses elementos.
    * `Inline` (linha): elementos que seu tamanho depende do tamanho do conteúdo, então não podemos definir uma largura e altura para eles. Como não ocupam a linha inteira, o elemento seguinte será exibido na mesma linha caso haja espaço
    * `Inline-Block`: esse tipo especial é uma mistura do comportamento de linha e bloco. Tem o mesmo comportamento do Inline, com a diferença que podemos definir largura e altura.

* Podemos alterar esse comportamento com a propriedade `display`. Caso a gente queira que o elemento não seja apresentado, passamos o valor `none`.

_Exemplo:_

```html
h1{
  display: block;
}

h2{
  display: none;
}

h3{
  display; inline-block;
}
```

* Essa caixa, da qual os elementos são compostos, possuem margens internas e externas (`padding` e `margin`), bordas (`border`) e o conteúdo (`content`).

* Para algumas propriedades do CSS também precisaremos trabalhar em apenas um dos lados da caixa. Imagine que a gente queira colocar uma borda apenas na parte de baixo da caixa, ou do lado direito. Para isso temos as direções `top`, `right`, `bottom` e `left` (essa ordem é importante saber. Imagine como a ordem de um ponteiro de relógio saindo do número 12).

* E por fim, temos as dimensões. Podemos alterar a largura (`width`) e altura (`height`) das caixas.


_Exemplo:_

```html
h1{
  color: #ffffff;
  background-color: #264968;
  width: 400px;
  margin: 10px;
  padding: 15px;
  border: 5px solid #cecece;
}
```

    * `width` - Define a largura do elemento. Definimos uma largura de 400px;
    * `margin` - Define a margem externa do elemento. Definimos para 10px;
    * `padding` - Define a margem interna do elemento. Definimos para 15px;
    * `border` - Define uma borda para o elemento. Neste exemplo colocamos uma espessura igual a 5px, estilo de borda sólida (linha contínua) e de cor cinza.


_Exemplo:_

```html
h1{
  color: #ffffff;
  background-color: #264968;
  width: 400px;
  margin-top: 10px;
  margin-right: 20px;
  margin-bottom: 30px;
  margin-left: 40px;
  padding: 15px 30px 45px 60px;
  border: solid 5px #cecece;
}
```

* Ao invés de declararmos todos os valores dos lados da margem usando apenas o seletor `margin`, declaramos individualmente um valor para cada lado.
    * Lado superior (top): 10px;
    * Lado direito (right): 20px;
    * Lado inferior (bottom): 30px;
    * Lado esquerdo (left): 40px.

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## border-radius
* Serve para arredondarmos as bordas do elemento.

_Exemplo:_

```html
div{
  width: 100px;
  height: 100px;
  border: 2px solid black;
  border-radius: 30px;
}
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## Max e Min
* Define um valor máximo e mínimo para um elemento.

_Exemplo:_

```html
div{
  width: 100%;
  max-width: 1200px;
}
```

* As propriedades disponíveis são:
    * max-width
    * max-height
    * min-width
    * min-height

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## box-sizing
* A propriedade CSS box-sizing é utilizada para alterar a propriedade padrão da box model, usada para calcular larguras (widths) e alturas (heights) dos elementos,
* Essa propriedade indica se o navegador deve levar bordas e margens em consideração ao definir uma largura e altura ao elemento.

_Exemplo:_

```html
box-sizing: content-box
box-sizing: border-box
box-sizing: inherit
```

* `content-box`
    * Essa é o estilo padrão, conforme especificado pela norma CSS. As propriedades `width` (largura) e `height` (altura) são medidas incluindo só o conteúdo, mas não o padding, border ou margin. Nota: Padding, border e margin serão fora da box.
* `padding-box`
    * As propriedades de largura (`width`) e de altura (`height`) incluem o tamanho padding size, mas não incluem a propriedade border ou margem.
* `border-box`
    * As propriedades de largura (`width`) e de altura (`height`) incluem o tamanho padding size e a propriedade border, mas não incluem a propriedade margin.

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## box-shadow
* A propriedade box-shadow serve para aplicar sombras ao elemento.

As seguintes propriedades são passadas:
    * horizontal
    * vertical
    * nível de ofuscamento
    * cor da sombra.

_Exemplo:_

```html
div {
  box-shadow: 10px 10px 5px #888888;
}
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## Outline
* A propriedade CSS outline é uma propriedade abreviada para configurar uma ou mais das propriedades de contorno outline-style, outline-width e outline-color em uma única declaração. Na maioria dos casos o uso abreviado é preferível e mais conveniente.

* Contornos se diferenciam de bordas das seguintes maneiras:
    * Contornos não ocupam espaços, eles são desenhados acima do conteúdo.
    * Contornos podem não ser retangulares.

### outline-style
* O outline-style propriedade especifica o estilo do contorno.
* O outline-style propriedade pode ter um dos seguintes valores:

    * dotted - Define uma linha pontilhada
    * dashed - Define um contorno tracejado
    * solid - Define um contorno sólido
    * double - Define um contorno duplo
    * groove - Define um esboço ranhuras 3D. O efeito depende do valor outline-color
    * ridge - Define um esboço ridged 3D. O efeito depende do valor outline-color  
    * inset - Define um esboço de inserção 3D. O efeito depende do valor outline-color
    * outset - Define um esboço início 3D. O efeito depende do valor outline-color
    * none - Define sem contorno
    * hidden - Define um esboço escondido

_Exemplo:_

```html
p {
    border: 1px solid black;
    outline-color: red;
    outline-style: dotted;
}
```

### outline-color
* O outline-color propriedade é usada para definir a cor do contorno.
* A cor pode ser definida por:

    * Nome - especifique um nome de cor, como "red"
    * RGB - especificar um valor RGB, como "rgb(255,0,0)"
    * Hex - especificar um valor hexadecimal, como "#ff0000"
    * invertido - realiza uma inversão de cores (o que garante que o contorno é visível, independentemente da cor de fundo)

_Exemplo:_

```html
p {
    border: 1px solid black;
    outline-style: double;
    outline-color: red;
}
```

### outline-width
* O outline-width propriedade especifica a largura do contorno.
* A largura pode ser definido como um tamanho específico (em px, pt, cm, em , etc.) ou usando uma das três valores pré-definidos: fino, médio, ou espessura.

_Exemplo:_

```html
p {
    outline-style: double;
    outline-color: red;
    outline-width: thick;
}
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## overflow
* A propriedade overflow define quando o conteúdo de um elemento deve ser exibido, escondido ou gerar uma barra de rolagem quando este conteúdo for maior do que o elemento que o contém.
* A propriedade overflow é um atalho para overflow-x e overflow-y, para especificarmos o comportamento apenas para a horizontal e vertical, respectivamente.

As seguintes propriedades podem ser utilizadas:
    * hidden - O valor hidden faz com que o conteúdo do elemento que ultrapasse as dimensões seja escondido.
    * visible - O valor visible faz com que o conteúdo que ultrapasse os limites do elemento continue visível.
    * scroll - O valor scroll faz com que a barra de rolagem fique disponível sempre. Note que apareceu uma horizontal e outra vertical.
    * auto - O valor auto faz com que a barra de rolagem fique disponível automaticamente quando necessário. Note que dessa vez a barra vertical não apareceu, já que não há conteúdo para ser exibido.

```html
div {
    background-color: #eee;
    width: 50px;
    height: 50px;
    border: 1px dotted black;
    overflow: auto;
}
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

[![Voltar](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Voltar.png)](./#css-3---desenvolvimento-web-b%C3%A1sico)