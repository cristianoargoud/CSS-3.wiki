# Índice

[1. Posicionamento Relativo](#posicionamento-relativo)

[2. Posicionamento Absoluto](#posicionamento-absoluto) 

[3. Posicionamento Estático](#posicionamento-est%C3%A1tico) 

[4. Posicionamento Fixo](#posicionamento-fixo)

[5. Z-Index](#z-index)

[6. Float](#float)

[7. Clear](#clear)

[![Voltar](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Voltar.png)](./#css-3---desenvolvimento-web-b%C3%A1sico)

***

## Posicionamento Relativo
* Ao declararmos `position:relative` sozinho não causa nenhum efeito no posicionamento. Se usarmos em conjunto com as propriedades top, right, bottom e left, movimenta o bloco de sua posição inicial para uma posição conforme declarado nas propriedades citadas.
O bloco sai de sua posição original e o espaço que ela ocupava é preservado.

_Exemplo:_

```html
div#dois {
    background: #009900;
    position: relative;
    left: 60px;
    top: 35px;
    }
```

![Escopo](https://raw.githubusercontent.com/cristianoargoud/HTML-5/main/imagens/relativo.png)

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## Posicionamento Absoluto
* Para declararmos um bloco com posicionamento absoluto usamos a propriedade `position:absolute`. Um bloco com posicionamento absoluto retira o elemento da posição original, fazendo com que o lugar deixado seja ocupado pelo elemento que se segue.

_Exemplo:_

```html
Div#dois {
    background: #009900;
    position: absolute;
    left: 60px;
    top: 35px;
    }
```

![Escopo](https://raw.githubusercontent.com/cristianoargoud/HTML-5/main/imagens/absoluto.png)

* Veja que a DIV 3 ocupou o espaço deixado pela DIV 2.

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## Posicionamento Estático
* O valor `static` usado em `position` é o valor padrão de posicionamento. Os blocos ficam onde estão. O uso dessa declaração é para sobrescrever um posicionamento declarando anteriormente.

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## Posicionamento Fixo
* Quando definimos a propriedade `position` como `fixed`, o elemento será posicionado em relação à tela.
* Não importa se houver conteúdo o suficiente para dar scroll, o elemento sempre estará fixo na tela na mesma posição.

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## Z Index
* Quando posicionamos elementos, eles basicamente se movem no eixo X e Y (horizontal e vertical). Não temos algo que indique profundidade para definir que um elemento esteja mais perto ou mais longe da tela.
* Mesmo assim, podemos observar que conforme alteramos as posições dos elementos, um vai acabar ficando em cima do outro. Os elementos normalmente seguem a ordem em que foram declarados no HTML. Os que foram declarados depois sempre ficarão mais em cima.
* Porém, podemos alterar essa ordem de empilhamento dos elementos com a propriedade z-index. Os elementos que tiverem um valor maior ficarão mais em cima na pilha.

_Exemplo:_

```html
div{
  position: relative;
  z-index: 2;
}
```

![Escopo](https://raw.githubusercontent.com/cristianoargoud/HTML-5/main/imagens/zindex.png)

* É importante lembrar que a propriedade z-index só funciona em elementos que tenha a propriedade `position` declaradas como `fixed`, `relative` ou `absolute`.

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## Float
* A propriedade float define quando um elemento deve flutuar. Isso significa que os textos e elementos ao seu lado o contornem ao invés de levar a sua caixa em consideração.

_Exemplo:_

```html
<div>
  <figure>
  	<img src="img/imagem.jpg" alt="Imagem Xis">
  	<figcaption>Legenda da imagem"</figcaption>
  </figure>
  <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit. Eum, fugit, ipsam reprehenderit porro aperiam esse quibusdam ratione excepturi amet est.</p>
  <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit. Eum, fugit, ipsam reprehenderit porro aperiam esse quibusdam ratione excepturi amet est.</p>
  <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit. Eum, fugit, ipsam reprehenderit porro aperiam esse quibusdam ratione excepturi amet est. Lorem ipsum dolor sit amet, consectetur adipisicing elit. Eum, fugit, ipsam reprehenderit porro aperiam esse quibusdam ratione excepturi amet est</p>
</div>
```

```
figure {
  float: left;
  margin: 0 10px 10px 0;
}
```

![Escopo](https://raw.githubusercontent.com/cristianoargoud/HTML-5/main/imagens/float.png)

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## Clear
* Para parar com o comportamento do float, utilizamos a propriedade clear.
* Ela tem a função de controlar o comportamento de elementos que apareçam no fluxo do documento após determinado elemento que possui a propriedade `float`. Em outras palavras, ela especifica se um elemento deve ser posicionado ao lado de elementos com float ou se devem ser colocados abaixo deles. A propriedade aceita 4 valores:

    * left: Elemento é empurrado para baixo de elementos com float left;
    * right: Elemento é empurrado para baixo de elementos com float right;
    * both: Elemento é empurrado para baixo de elementos com float left ou right;
    * none: Elemento não é empurrado para baixo de elementos com float.

_Exemplo:_

```html
figure {
  float: left;
  margin: 0 10px 10px 0;
}
 
h3 { clear: both; }
/* Pelo fato da tag figure utilizar float left, aqui também poderíamos usar clear: left; */
```

![Escopo](https://raw.githubusercontent.com/cristianoargoud/HTML-5/main/imagens/clear.png)

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

[![Voltar](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Voltar.png)](./#css-3---desenvolvimento-web-b%C3%A1sico)


