# Índice

[1. Unidades de Medida](#unidades-de-medida)

[2. Medidas Absolutas](#medidas-absolutas) 

[3. Medidas Relativas](#medidas-relativas) 

[4. Outras Unidades de Medidas](#outras-unidades-de-medidas)

[5. Função CALC](#fun%C3%A7%C3%A3o-calc)

[![Voltar](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Voltar.png)](./#css-3---desenvolvimento-web-b%C3%A1sico)

***

## Unidades de Medida
* São utilizadas para valores como altura, largura, tamanho de margens, posicionamento, tamanho de bordas, etc.
* As unidades sempre são colocadas após um número.
* Não deve haver espaço entre o número e a unidade de medida.

_Exemplo:_

```html
15px, 25cm, 53%
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## Medidas Absolutas
* As medidas absolutas são fixas, ou seja, serão apresentadas exatamente da mesma maneira em todos os lugares.
* O mais usado é o “px”. 
    * `cm` - centímetros ( 96px / 2.54 )
    * `mm` - milímetros ( 1/10cm )
    * `q` - 1/4 de milímetro ( 1/40cm )
    * `in` - polegadas ( 2,54cm = 96px )
    * `pc` - pica ( 12pt ou 1/6in )
    * `px` - pixels ( 1/96in )
    * `pt` - pontos ( 1/71in )

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## Medidas Relativas
* As medidas relativas tem seu valor em relação ao valor de uma outra propriedade.
* Em uma tela de 200px de largura e uma div com 50% de largura, a div terá 100px de largura.
* As mais usadas são %, em e rem.

    * `%` - porcentagem (tecnicamente % não é uma unidade, e sim, um tipo de dado);
    * `em` - relativo ao tamanho da fonte do elemento. Se o tamanho da fonte for 16px e você colocar 0.5em, o valor será igual a 8px;
    * `rem` - igual ao em, mas em relação ao tamanho da fonte do elemento raiz;
    * `ex` - altura da letra x da fonte do elemento;
    * `ch` - largura mais espaçamento em volta do número 0 da fonte do elemento.

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## Outras Unidades de Medidas
* Outras propriedades que pedem outros tipos de unidades:
    * `Ângulos`: deg, grad, rad, turn
    * `Duração`: s, ms
    * `Frequência`: Hz, kHz
    * `Resolução`: dpi, dpcm, dppx
    * `degv` - grau ( um círculo possui 360deg );
    * `grad` - grado ( um círculo possui 400grad );
    * `radv` - radiano ( um círculo possui 2PIrad );
    * `turn` - volta ( um círculo possui 1turn ).

    * `s` - segundos;
    * `ms` - milissegundos ( 1/1000s ).

    * `Hz` - Hertz ( número de ciclos por segundo );
    * `kHz` - KiloHertz ( 1000Hz ).

    * `dpi` - dots per inch ( pontos por polegada );
    * `dpcm` - dots per centimeter ( pontos por centímetro );
    * `dppx` - dots per pixel ( pontos por pixel ).

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## Função CALC
* Para criar três colunas iguais que ocupem toda a largura da tela, e que esse tamanho não importe em relação ao tamanho da tela. Elas devem ficar uma ao lado da outra.
* O próprio navegador irá cuidar do cálculo em tempo real.
* É possível misturar várias unidades diferentes no cálculo.

_Exemplo:_

```html
width: calc( (100% / 3) - 2px )
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

[![Voltar](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Voltar.png)](./#css-3---desenvolvimento-web-b%C3%A1sico)
