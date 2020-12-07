# Índice

[1. Cores](#documento-html-5-b%C3%A1sico)

[2. Comentários](#coment%C3%A1rios) 

[3. Negrito](#negrito) 

[4. Itálico](#it%C3%A1lico)

[5. Sublinhado](#sublinhado)

[6. Riscado](#riscado)

[7. Pequeno](#pequeno)

[8. Acima](#acima)

[9. Abaixo](#abaixo)

[10. Citação](#cita%C3%A7%C3%A3o)

[11. Parágrafo](#par%C3%A1grafo)

[12. Quebra de Linha](#quebra-de-linha)

[13. Títulos](#t%C3%ADtulos)

[13. Span](#span)

[14. Bdo](#bdo)

[![Voltar](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Voltar.png)](./#html-5---desenvolvimento-web-b%C3%A1sico)

***

## Cores
* Existem quatro maneiras de se passar cores como valores de propriedades.

### Nomes

* As cores podem ser passadas por nomes.
* É possível usar valores como: red, blue, lightgreen, darkorange, chocolate, gold, lavender, coral, etc.
* Agora o CSS também aceita “transparent” como valor, deixando a propriedade sem nenhuma cor.

_Exemplo:_

```html
div1 { background-color: yellow; }
div2 {color: blue;}
```

### RGB
* Todas as cores são basicamente criadas a partir de três cores básicas: vermelho, verde e azul. Com isso, temos o padrão RGB (Red, Green, Blue).
* Para se obter uma cor, passamos a quantidade de vermelho, verde e azul que queremos. O menor valor é 0 e o maior é 255.
* Também é possível utilizar valores percentuais de 0 até 100%

_Exemplo:_

```html
// Cor Vermelha
div3 { background-color: rgb(125, 89, 65); }
div4 { background-color: rgb(100%, 0%, 0%); }
```

### RGBA

* Também há o padrão RGBA, onde A (alpha) indica a transparência da cor. O valor máximo é 1 e o menor é 0.
    * 0 deixará a cor totalmente transparente, e 1 deixará a cor totalmente opaca. Se quisermos uma cor 50% transparente, passaríamos 0.5.

_Exemplo:_

```html
div4 { background-color: rgba(125, 89, 65, 0.5); }
```

### HEXADECIMAL
* Eles seguem a mesma ideia do RGB: passamos os valores de vermelho, verde e azul. A diferença é que as cores em hexadecimal começam com um “#”, e os números de 0 a 255 seguem o formato hexadecimal.
* No nosso dia a dia utilizamos o sistema decimal, com números de 0 a 9. No hexadecimal, essa contagem vai de 0 a F.
Exemplo: 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, A, B, C, D, E, F, 10, 11,...

_Exemplo:_

```html
div2 { background-color: #ABABAB; }
```
[![Escopo](https://raw.githubusercontent.com/cristianoargoud/CSS-3/main/imagens/Topo.png)](#)

## HSL e HSLA
* O HSL serve para declarar cores de acordo com três parâmetros:

    * H - Hue (tom);
    * S - Saturation (saturação);
    * L - Lightness (iluminação).

* Para esse tipo de declaração, passamos um valor numérico (de 0 a 360) e duas porcentagens.
* Assim como o RGB, o HSL também aceita transparência:

_Exemplo:_

```html
div5 { background-color: hsl(120, 100%, 50%); }
div6 { background-color: hsla(120, 50%, 50%, 0.5);}
```

## Color
* A propriedade color serve para alterar a cor da fonte.

_Exemplo:_

```html
div{ color: red; }
```

## Background
* A propriedade background muda o fundo dos elementos.

_Exemplo:_

```html
div{ background-color: #00FF00; }
```

## Opacity
* A opacidade não é uma propriedade de cor, mas como influencia na visibilidade do elemento.
* A opacidade é um número entre 0 e 1, onde 0 é transparente e 1 é opaco.

_Exemplo:_

```html
div{ opacity: 0.5; }
```

## Borders
* Alterando as bordas de um elemento

_Exemplo:_

```html
div{
  border-width: 5px;
  border-style: solid;
  border-color: #00FF00;
}
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)
