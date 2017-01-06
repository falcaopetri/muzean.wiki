# Gramática Muzean

> Essa gramática será atualizada ao longo do projeto.



```
<programa> ::= <cabecalho> /n/n <compassos>

<cabecalho> ::= <definicoes> /n/n <flags>+

<definicoes> ::= # ALIAS : <compassos>

<flags> ::= ‘tom’ : NOTA  /n  ‘escala’ : ESCALA  /n ‘compasso’ : NUMERO /n <flag>

<flag> ::=   ‘deslocamento’ : NUMERO  /n <flag> | ‘transposicao’ : NOTA /n <flag> | vazio

<compassos> ::= <estruturas> /n <compassos>*

<estruturas> ::= <loop> | <compasso> | ALIAS

<loop> ::= NUMERO { <compassos> }

<compassos> :: = [ <sons> ]

<sons> ::= <som> (, <som>)*

<som> ::= <nota> | <acorde> | - | *

<nota> ::= NOTA OCTAVE

<acorde> ::= ( <nota> )

ALIAS: [A-Z]+

OCTAVE: ([0-9])

NOTA: C | C# | D | D# | E | F | F# | G | G# | A | A# | B

COMMENT: \/\/.*\/n

NUMERO: [1-9][0-9]*

ESCALA: m | M
```