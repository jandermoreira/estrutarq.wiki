# Pacote `estrutarq.campo`

Implementação de organizações de campos.

<!-- Licença: GNU GENERAL PUBLIC LICENSE V.3, 2007
Jander Moreira, 2021, 2022 -->
Implementação de campos, provendo a classe básica para definição de campos.

Uma classe básica `CampoBasico`
define uma classe abstrata (ABC) com as propriedades e métodos gerais.
Dela são derivados os demais campos.
A classe `CampoBruto`, também
disponibilizada, define um campo sem organização que utiliza
[`str`](https://docs.python.org/3/library/stdtypes.html#str) (UTF-8) como valor.

<!-- Licença: GNU GENERAL PUBLIC LICENSE V.3, 2007
Jander Moreira, 2021, 2022 -->

### terminador_de_campo(_: [bytes](https://docs.python.org/3/library/stdtypes.html#bytes_ _ = b'\\x00_ )
O terminador de campo é um byte único usado como delimitador para o
fim do campo. O valor padrão é `0x00`.


### _class_ CampoBasico(tipo)
Base: [`DadoBasico`](dado#estrutarq.dado.dado_comum.DadoBasico)

Classe básica para campo, a menor unidade de informação.


* **Parâmetros**

    **tipo** ([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – cadeia de caracteres com o nome do tipo; possíveis valores
    são, por exemplo, `"cadeia fixo"`, `"real terminador"` ou
    `"int prefixado"`



#### _property_ tipo()
Nome do tipo do campo. É um valor puramente ornamental (i.e., não
é usado internamente com nenhum fim) e pode ser consultado externamente.


* **Retorna**

    Retorna o tipo do campo



#### _abstract property_ valor()
Valor do campo, usando sua representação interna. Recebe e retorna o
valor armazenado.


#### _abstract_ bytes_para_valor(dado)
Conversão de uma sequência de bytes para armazenamento para valor
do campo, de acordo com a representação de dados.
O `valor` é atualizado.


* **Parâmetros**

    **dado** ([*bytes*](https://docs.python.org/3/library/stdtypes.html#bytes)) – sequência de bytes



#### _abstract_ valor_para_bytes()
Conversão do valor do campo para sequência de bytes de acordo
com a representação de dados.


* **Retorna**

    sequência de bytes



* **Tipo de retorno**

    [bytes](https://docs.python.org/3/library/stdtypes.html#bytes)



#### tem_comprimento_fixo()
Retorna se o comprimento é ou não fixo.


* **Retorna**

    True para comprimento fixo ou False para variável



* **Tipo de retorno**

    [bool](https://docs.python.org/3/library/functions.html#bool)



#### comprimento()
Obtém o comprimento atual do campo após convertido para sequência de
bytes, o que inclui a organização do dado.


* **Retorna**

    o comprimento do campo com a organização



* **Tipo de retorno**

    [int](https://docs.python.org/3/library/functions.html#int)



#### leia(arquivo)
Leitura da sequência de bytes que representa o campo e sua conversão
para o valor do campo, obedecendo à organização e formato de
representação.
O `valor` é atualizado.


* **Parâmetros**

    **arquivo** (*BinaryIO*) – arquivo binário aberto com permissão de leitura



#### escreva(arquivo)
Conversão do valor do campo para sequência de bytes e armazenamento no
arquivo, incluindo a organização de dados.


* **Parâmetros**

    **arquivo** (*BinaryIO*) – arquivo binário aberto com permissão de escrita



#### copia()
Retorna uma cópia “rasa” do objeto.


* **Retorna**

    uma instância copiada de `self`



### _class_ CampoBruto(valor='')
Base: [`DadoBruto`](dado#estrutarq.dado.dado_comum.DadoBruto), `CampoBasico`

Implementação das funções de um campo bruto, ou seja, sem organização
de campo. O valor é sempre armazenado como cadeia de caracteres com
codificação de caracteres UTF-8.


* **Parâmetros**

    **valor** ([*str*](https://docs.python.org/3/library/stdtypes.html#str)*, **opcional*) – valor do campo



#### _property_ valor(_: [str](https://docs.python.org/3/library/stdtypes.html#str_ )
O valor armazenado no campo. Recebe e retorna uma cadeia de caracteres.


* **Recebe**

    Recebe uma cadeia de caracteres



* **Tipo de retorno**

    [`str`](https://docs.python.org/3/library/stdtypes.html#str)



* **Retorna**

    Retorna o valor armazenado no campo



#### bytes_para_valor(dado)
Atualização do valor do campo a partir de uma sequência de bytes
com codificação UTF-8.


* **Parâmetros**

    **dado** ([*bytes*](https://docs.python.org/3/library/stdtypes.html#bytes)) – a sequência de bytes



#### valor_para_bytes()
Retorno do valor do campo (cadeia de caracteres) convertido para uma
sequência de bytes, usando codificação UTF-8.


* **Retorna**

    a sequência de bytes



* **Tipo de retorno**

    [bytes](https://docs.python.org/3/library/stdtypes.html#bytes)


## Cadeias de caracteres

Campos para armazenamento de cadeias de caracteres, provendo classes
para uso de campos cujo conteúdo é uma cadeia de caracteres.
Internamente, o tipo [`str`](https://docs.python.org/3/library/stdtypes.html#str) é usado para armazenamento e a
transformação para sequência de bytes usa a codificação UTF-8.

Uma classe básica `CampoCadeiaBasico`
define uma classe abstrata (ABC) com as propriedades e métodos gerais. Dela
são derivados campos:


* Com terminador


* Prefixado pelo comprimento


* De comprimento fixo predefinido

<!-- Licença: GNU GENERAL PUBLIC LICENSE V.3, 2007
Jander Moreira, 2021, 2022 -->

### _class_ CampoCadeiaBasico(tipo, valor='')
Base: `CampoBasico`

Classe básica para cadeias de caracteres.


* **Parâmetros**

    
    * **tipo** ([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – nome do tipo (definido nas subclasses)


    * **valor** ([*str*](https://docs.python.org/3/library/stdtypes.html#str)*, **opcional*) – o valor a ser armazenado no campo
    (padrão: `""`)



#### _property_ valor(_: [str](https://docs.python.org/3/library/stdtypes.html#str_ )
O valor do campo. Recebe e retorna uma cadeia de caracteres.


* **Recebe**

    Recebe um valor para ser armazenado



* **Tipo de retorno**

    [`str`](https://docs.python.org/3/library/stdtypes.html#str)



* **Retorna**

    Retorna o valor atual do campo



#### bytes_para_valor(dado)
Armazenamento da sequência de bytes de `dado` como valor
do campo.


* **Parâmetros**

    **dado** ([*bytes*](https://docs.python.org/3/library/stdtypes.html#bytes)) – sequência de bytes com codificação UTF-8



#### valor_para_bytes()
Retorno do valor do campo convertido para sequência
de bytes usando codificação UTF-8.


* **Retorna**

    sequência de bytes



* **Tipo de retorno**

    [bytes](https://docs.python.org/3/library/stdtypes.html#bytes)



### _class_ CampoCadeiaTerminador(\*\*kwargs)
Base: [`DadoTerminador`](dado#estrutarq.dado.dado_comum.DadoTerminador), `CampoCadeiaBasico`

Classe para cadeia de caracteres com terminador. O terminador de campo é
definido por `estrutarq.campo.terminador_de_campo`.


* **Parâmetros**

    **kwargs** ([*dict*](https://docs.python.org/3/library/stdtypes.html#dict)*, **opcional*) – lista de parâmetros opcionais passados para
    `CampoCadeiaBasico`



### _class_ CampoCadeiaPrefixado(\*\*kwargs)
Base: [`DadoPrefixado`](dado#estrutarq.dado.dado_comum.DadoPrefixado), `CampoCadeiaBasico`

Classe para cadeia de caracteres prefixada pelo comprimento. O prefixo é
o adotado em
`DadoPrefixado`.


* **Parâmetros**

    **kwargs** ([*dict*](https://docs.python.org/3/library/stdtypes.html#dict)*, **opcional*) – lista de parâmetros opcionais passados para
    `CampoCadeiaBasico`



### _class_ CampoCadeiaFixo(comprimento, \*\*kwargs)
Base: [`DadoFixo`](dado#estrutarq.dado.dado_comum.DadoFixo), `CampoCadeiaBasico`

Classe para cadeia de caracteres com comprimento fixo, com enchimento de
bytes e preenchimento de bytes inválidos. O byte de prenchimento é o
padrão de `DadoFixo`.


* **Parâmetros**

    
    * **comprimento** ([*int*](https://docs.python.org/3/library/functions.html#int)) – o comprimento do campo em bytes


    * **kwargs** ([*dict*](https://docs.python.org/3/library/stdtypes.html#dict)*, **opcional*) – lista de parâmetros opcionais passados para
    `CampoCadeiaBasico`


## Valores inteiros

Campos para armazenamento de valores inteiros, provendo classes para
uso de campos cujo conteúdo é um valor inteiro com sinal. Internamente,
o tipo [`int`](https://docs.python.org/3/library/functions.html#int) é usado para armazenamento e a transformação para
sequência de bytes podem ser textuais ou binária.

Uma classe básica `CampoIntBasico`
define uma classe abstrata (ABC) com as propriedades e métodos gerais.
Dela são derivados campos:


* Com terminador


* Prefixado pelo comprimento


* Binário


* De comprimento fixo predefinido

<!-- Licença: GNU GENERAL PUBLIC LICENSE V.3, 2007
Jander Moreira, 2021, 2022 -->

### _class_ CampoIntBasico(tipo, valor=0)
Base: `CampoBasico`

Classe básica para campo inteiro. O armazenamento interno usa o tipo
[`int`](https://docs.python.org/3/library/functions.html#int). A conversão para sequência de bytes assume, por padrão,
a representação textual do valor inteiro (i.e., conversão para
sequência de dígitos); outras representações devem sobrescrever os
métodos de conversão
`bytes_para_valor()` e
`valor_para_bytes()`.


* **Parâmetros**

    
    * **tipo** ([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – o nome do tipo (definido em subclasses)


    * **valor** ([*int*](https://docs.python.org/3/library/functions.html#int)*, **opcional*) – o valor a ser armazenado no campo
    (padrão: 0)



#### _property_ valor(_: [int](https://docs.python.org/3/library/functions.html#int_ )
Valor inteiro armazenado no campo.


* **Recebe**

    Recebe um valor para ser armazenado



* **Tipo de retorno**

    [`int`](https://docs.python.org/3/library/functions.html#int)



* **Retorna**

    Retorna o valor atual do campo



#### bytes_para_valor(dado)
Conversão de uma sequência de bytes (representação textual) para
inteiro. O atributo `valor` é
atualizado.


* **Parâmetros**

    **dado** ([*bytes*](https://docs.python.org/3/library/stdtypes.html#bytes)) – sequência de bytes



#### valor_para_bytes()
Conversão do valor inteiro para sequência de bytes usando
representação textual e codificação UTF-8.


* **Retorna**

    sequência de bytes



* **Tipo de retorno**

    [bytes](https://docs.python.org/3/library/stdtypes.html#bytes)



### _class_ CampoIntTerminador(terminador=b'\\\\x00', \*\*kwargs)
Base: [`DadoTerminador`](dado#estrutarq.dado.dado_comum.DadoTerminador), `CampoIntBasico`

Classe para campo inteiro textual com uso de terminador para indicar o
término dos dados.


* **Parâmetros**

    
    * **terminador** ([*bytes*](https://docs.python.org/3/library/stdtypes.html#bytes)*, **opcional*) – um byte único com o valor do terminador
    (valor padrão `estrutarq.campo.campo_comum.terminador_de_campo`)


    * **kwargs** ([*dict*](https://docs.python.org/3/library/stdtypes.html#dict)*, **opcional*) – lista de parâmetros opcionais passados para
    `CampoIntBasico`



### _class_ CampoIntPrefixado(\*\*kwargs)
Base: [`DadoPrefixado`](dado#estrutarq.dado.dado_comum.DadoPrefixado), `CampoIntBasico`

Classe para inteiro textual com prefixo de comprimento, conforme definido
em `estrutarq.dado.DadoPrefixado`.


* **Parâmetros**

    **opcional** ([*dict*](https://docs.python.org/3/library/stdtypes.html#dict)*,*) – lista de parâmetros opcionais passados para
    `CampoIntBasico`



### _class_ CampoIntBinario(\*\*kwargs)
Base: [`DadoBinario`](dado#estrutarq.dado.dado_comum.DadoBinario), `CampoIntBasico`

Classe para inteiro em formato binário (com sinal, *big endian*) com
8 bytes de comprimento.


* **Parâmetros**

    **kwargs** ([*dict*](https://docs.python.org/3/library/stdtypes.html#dict)*, **opcional*) – lista de parâmetros opcionais passados para
    `CampoIntBasico`



#### numero_bytes(_ = _ )
Comprimento do valor binário em bytes. O padrão são 8 bytes.


#### bytes_para_valor(dado)
Conversão de uma sequência de bytes (binária big-endian com sinal)
para inteiro com armazenamento interno do valor convertido.


* **Parâmetros**

    **dado** ([*bytes*](https://docs.python.org/3/library/stdtypes.html#bytes)) – sequência de bytes



* **Levanta**

    [**TypeError**](https://docs.python.org/3/library/exceptions.html#TypeError) – se o comprimento não for o especificado em
    `numero_bytes`



#### valor_para_bytes()
Conversão do valor inteiro interno para sequência de bytes usando
representação binária *big-endian* com sinal.


* **Retorna**

    sequência de bytes



* **Tipo de retorno**

    [bytes](https://docs.python.org/3/library/stdtypes.html#bytes)



### _class_ CampoIntFixo(comprimento, \*\*kwargs)
Base: [`DadoFixo`](dado#estrutarq.dado.dado_comum.DadoFixo), `CampoIntBasico`

Classe para inteiro textual com comprimento fixo predefinido. Os bytes
que não correspondem aos dados são preenchidos conforme definido em
`DadoFixo`.


* **Parâmetros**

    
    * **comprimento** ([*int*](https://docs.python.org/3/library/functions.html#int)) – o comprimento em bytes fixado para o campo


    * **kwargs** ([*dict*](https://docs.python.org/3/library/stdtypes.html#dict)*, **opcional*) – lista de parâmetros opcionais passados para
    `CampoIntBasico`


## Valores reais

Campos para armazenamento de valores reais, provendo classes para
uso de campos cujo conteúdo é um valor em ponto flutuante. Internamente,
o tipo [`float`](https://docs.python.org/3/library/functions.html#float) é usado para armazenamento e a transformação para
sequência de bytes podem ser textuais ou binária.

Uma classe básica `CampoRealBasico`
define uma classe abstrata (ABC) com as propriedades e métodos gerais.
Dela são derivados campos:


* Com terminador


* Prefixado pelo comprimento


* Binário


* De comprimento fixo predefinido

<!-- Licença: GNU GENERAL PUBLIC LICENSE V.3, 2007
Jander Moreira, 2021, 2022 -->

### _class_ CampoRealBasico(tipo, valor=0.0)
Base: `CampoBasico`

Classe básica para campo com valor real. O armazenamento interno usa
o tipo [`float`](https://docs.python.org/3/library/functions.html#float). A conversão para sequência de bytes assume, por
padrão, a representação textual do valor real (i.e., conversão para
sequência de dígitos); outras representações devem sobrescrever os
métodos de conversão
`bytes_para_valor()` e
`valor_para_bytes()`.


* **Parâmetros**

    
    * **tipo** ([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – o nome do tipo (definido em subclasses)


    * **valor** ([*float*](https://docs.python.org/3/library/functions.html#float)*, **opcional*) – o valor a ser armazenado no campo
    (padrão: 0.0)



#### _property_ valor(_: [float](https://docs.python.org/3/library/functions.html#float_ )
Valor numérico real armazenado no campo.


* **Recebe**

    Recebe um valor para ser armazenado



* **Tipo de retorno**

    [`float`](https://docs.python.org/3/library/functions.html#float)



* **Retorna**

    Retorna o valor atual do campo



#### bytes_para_valor(dado)
Conversão de sequência de bytes com valor textual (dígitos, sinal e
ponto decimal) para valor real. O valor convertido é armazenado como
valor interno do campo.


* **Parâmetros**

    **dado** ([*bytes*](https://docs.python.org/3/library/stdtypes.html#bytes)) – sequência de bytes com o valor textual do real



#### valor_para_bytes()
Conversão do valor interno do campo para sequência de bytes usando
representação textual. O formato textual é o padrão da linguagem
Python.


* **Tipo de retorno**

    [`bytes`](https://docs.python.org/3/library/stdtypes.html#bytes)



* **Retorna**

    a sequência de bytes que forma o valor real



### _class_ CampoRealTerminador(terminador=b'\\\\x00', \*\*kwargs)
Base: [`DadoTerminador`](dado#estrutarq.dado.dado_comum.DadoTerminador), `CampoRealBasico`

Classe para campo real com representação textual com um byte terminador
que indica o fim da sequência.


* **Parâmetros**

    
    * **terminador** ([*bytes*](https://docs.python.org/3/library/stdtypes.html#bytes)*, **opcional*) – um byte único com o valor do terminador
    (valor padrão `estrutarq.campo.campo_comum.terminador_de_campo`)


    * **kwargs** ([*dict*](https://docs.python.org/3/library/stdtypes.html#dict)*, **opcional*) – lista de parâmetros opcionais passados para
    `CampoRealBasico`



### _class_ CampoRealPrefixado(\*\*kwargs)
Base: [`DadoPrefixado`](dado#estrutarq.dado.dado_comum.DadoPrefixado), `CampoRealBasico`

Classe para campo real com representação textual com prefixo de comprimento,
conforme definido em `estrutarq.dado.DadoPrefixado`.


* **Parâmetros**

    **kwargs** ([*dict*](https://docs.python.org/3/library/stdtypes.html#dict)*, **opcional*) – lista de parâmetros opcionais passados para
    `CampoRealBasico`



### _class_ CampoRealBinario(\*\*kwargs)
Base: [`DadoBinario`](dado#estrutarq.dado.dado_comum.DadoBinario), `CampoRealBasico`

Classe para real em formato binário. A conversão para sequência de bytes
é feita segundo padrão IEEE 754 de precisão dupla.


* **Parâmetros**

    **kwargs** ([*dict*](https://docs.python.org/3/library/stdtypes.html#dict)*, **opcional*) – lista de parâmetros opcionais passados para
    `CampoRealBasico`



#### bytes_para_valor(dado)
Conversão de sequência de bytes com representação IEEE 754 de
precisão dupla para real, com armazenamento do valor convertido como
valor do campo.


* **Parâmetros**

    **dado** ([*bytes*](https://docs.python.org/3/library/stdtypes.html#bytes)) – sequência de 8 bytes com o valor real em binário



#### valor_para_bytes()
Conversão do valor do campo para sequência de bytes no padrão
IEEE 754 de precisão dupla.


* **Retorna**

    a sequência de bytes no padrão especificado



* **Tipo de retorno**

    [bytes](https://docs.python.org/3/library/stdtypes.html#bytes)



### _class_ CampoRealFixo(comprimento, \*\*kwargs)
Base: [`DadoFixo`](dado#estrutarq.dado.dado_comum.DadoFixo), `CampoRealBasico`

Classe para campo real com representação textual com comprimento fixo
predefinido. Os bytes que não correspondem aos dados são preenchidos
conforme definido em `DadoFixo`.


* **Parâmetros**

    
    * **comprimento** ([*int*](https://docs.python.org/3/library/functions.html#int)) – comprimento em bytes fixado para o campo.


    * **kwargs** ([*dict*](https://docs.python.org/3/library/stdtypes.html#dict)*, **opcional*) – lista de parâmetros opcionais passados para
    `CampoRealBasico`


## Valores temporais

Campos para armazenamento de valores temporais, provendo
classes para uso de campos cujo conteúdo representa uma data, uma hora ou
ambos. Internamente, o valor temporal é armazenado em um valor [`int`](https://docs.python.org/3/library/functions.html#int)
que contém o número de segundos desde 1/1/1970, 0h00min00s, momento conhecido
como *época* Unix.

Uma classe básica `CampoTempoBasico`
define uma classe abstrata (ABC) com as propriedades e métodos gerais e
aplicáveis tanto a datas, horários ou ambos.

Para o armazenamento são considerados os formatos binário (usando o número de
segundos) ou textual. Para textos são usadas bytes com caracteres de
comprimento fixo, como `1500-04-22` para datas, `08:22:31` para horários
ou `1500-04-22 08:22:31` para um momento genérico no tempo.

<!-- Licença: GNU GENERAL PUBLIC LICENSE V.3, 2007
Jander Moreira, 2021, 2022 -->

### _class_ CampoTempoBasico(tipo, formato, apenas_data, valor='')
Base: `CampoBasico`

Classe básica para campo de tempo (data + horário, somente data e
somente horário), armazenado internamente como o número de segundos
desde 1/1/1970, 0h00min00s.

Quando apenas a data é armazenada, o horário é ajustado para
12h00min00s, para tentar evitar incompatibilidade do horário interno
frente ao fuso horário.


* **Parâmetros**

    
    * **tipo** ([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – o tipo do campo (passado por subclasses)


    * **formato** ([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – O formato de interpretação e geração textual
    (são esperados, `formato_tempo`, `formato_data` ou `formato_hora`)


    * **apenas_data** ([*bool*](https://docs.python.org/3/library/functions.html#bool)) – se True, o tempo é tratado apenas como
    data; se False a parte do horário é também considerada


    * **valor** ([*str*](https://docs.python.org/3/library/stdtypes.html#str)*, **opcional*) – o valor textual da data ou horário, de acordo
    com o `formato` especificado



#### formato_tempo(_ = '%Y-%m-%d %H:%M:%S_ )
Formato de tempo genérico em modo textual (exemplo:
`1500-04-22 00:00:00`).


#### formato_data(_ = '%Y-%m-%d_ )
Formato de data em modo textual (exemplo: `1500-04-22`).


#### formato_hora(_ = '%H:%M:%S_ )
Formato de horário em modo textual (exemplo: `00:00:00`).


#### _property_ valor(_: [str](https://docs.python.org/3/library/stdtypes.html#str_ )
Interface no modo textual, usando o formato do tempo especificado,
para `segundos`.


* **Recebe**

    Recebe o tempo em uma cadeia formatada



* **Tipo de retorno**

    [`str`](https://docs.python.org/3/library/stdtypes.html#str)



* **Retorna**

    Retorna o tempo em uma cadeia formatada



#### _property_ segundos(_: [int](https://docs.python.org/3/library/functions.html#int_ )
O valor em segundos desde a época.


* **Recebe**

    Recebe o tempo em segundos



* **Tipo de retorno**

    [`int`](https://docs.python.org/3/library/functions.html#int)



* **Retorna**

    Retorna o tempo em segundos



### _class_ CampoTempoBasicoBinario(\*args, \*\*kwargs)
Base: `CampoTempoBasico`

Classe extensão de `CampoTempoBasico`
para incluir as rotinas de conversão de
`segundos`
para binário e vice-versa.

A representação é feita em um valor binário inteiro de 8 bytes,
ordenação *big-endian* e com bit de sinal.


* **Parâmetros**

    
    * **args** (*list\**) – lista de parâmetros posicionais para serem passados para
    `CampoTempoBasico`


    * **kwargs** ([*dict*](https://docs.python.org/3/library/stdtypes.html#dict)*, **opcional*) – lista de parâmetros opcionais passados para
    `CampoTempoBasico`



#### bytes_para_valor(dado)
Conversão da representação binária para valor interno do campo
de segundos.


* **Parâmetros**

    **dado** ([*bytes*](https://docs.python.org/3/library/stdtypes.html#bytes)) – bytes da representação do tempo em binário



#### valor_para_bytes()
Conversão do valor do tempo interno em segundos para representação em
inteiro binário.


* **Retorna**

    a sequência de bytes do tempo em binário



* **Tipo de retorno**

    [bytes](https://docs.python.org/3/library/stdtypes.html#bytes)



### _class_ CampoTempoBasicoFixo(\*args, \*\*kwargs)
Base: `CampoTempoBasico`

Classe extensão de `CampoTempoBasico`
para suporte às conversões de representação interna para valor textual e
vice-versa.


* **Parâmetros**

    
    * **args** (*list\**) – lista de parâmetros posicionais para serem passados para
    `CampoTempoBasico`


    * **kwargs** ([*dict*](https://docs.python.org/3/library/stdtypes.html#dict)*, **opcional*) – lista de parâmetros opcionais passados para
    `CampoTempoBasico`



#### bytes_para_valor(dado)
Conversão da sequência de bytes com a representação textual para o valor
interno de segundos.


* **Parâmetros**

    **dado** ([*bytes*](https://docs.python.org/3/library/stdtypes.html#bytes)) – bytes da representação do tempo em cadeia formatada



#### valor_para_bytes()
Conversão do valor do tempo interno de segundos para representação em
sequência de bytes com caracteres no formato especificado.


* **Retorna**

    a sequência de bytes do tempo formatado



* **Tipo de retorno**

    [bytes](https://docs.python.org/3/library/stdtypes.html#bytes)



### _class_ CampoDataBinario(\*\*kwargs)
Base: [`DadoBinario`](dado#estrutarq.dado.dado_comum.DadoBinario), `CampoTempoBasicoBinario`

Classe para armazenamento de data (dia, mês e ano) em formato binário.


* **Parâmetros**

    **kwargs** ([*dict*](https://docs.python.org/3/library/stdtypes.html#dict)*, **opcional*) – lista de parâmetros opcionais passados para
    `CampoTempoBasicoBinario`



### _class_ CampoDataFixo(\*\*kwargs)
Base: [`DadoFixo`](dado#estrutarq.dado.dado_comum.DadoFixo), `CampoTempoBasicoFixo`

Classe para data com armazenamento em cadeia de caracteres no formato
`formato_data`.


* **Parâmetros**

    **kwargs** ([*dict*](https://docs.python.org/3/library/stdtypes.html#dict)*, **opcional*) – lista de parâmetros opcionais passados para
    `CampoTempoBasicoFixo`



### _class_ CampoHoraBinario(\*\*kwargs)
Base: [`DadoBinario`](dado#estrutarq.dado.dado_comum.DadoBinario), `CampoTempoBasicoBinario`

Classe para horário usando armazenamento em formato binário.


* **Parâmetros**

    **kwargs** ([*dict*](https://docs.python.org/3/library/stdtypes.html#dict)*, **opcional*) – lista de parâmetros opcionais passados para
    `CampoTempoBasicoBinario`



### _class_ CampoHoraFixo(\*\*kwargs)
Base: [`DadoFixo`](dado#estrutarq.dado.dado_comum.DadoFixo), `CampoTempoBasicoFixo`

Classe para horário com armazenamento em cadeia de caracteres no formato
`formato_hora`.


* **Parâmetros**

    **kwargs** ([*dict*](https://docs.python.org/3/library/stdtypes.html#dict)*, **opcional*) – lista de parâmetros opcionais passados para
    `CampoTempoBasicoFixo`



### _class_ CampoTempoBinario(\*\*kwargs)
Base: [`DadoBinario`](dado#estrutarq.dado.dado_comum.DadoBinario), `CampoTempoBasicoBinario`

Classe para tempo (data + horário) em binário.


* **Parâmetros**

    **kwargs** ([*dict*](https://docs.python.org/3/library/stdtypes.html#dict)*, **opcional*) – lista de parâmetros opcionais passados para
    `CampoTempoBasicoBinario`



### _class_ CampoTempoFixo(\*\*kwargs)
Base: [`DadoFixo`](dado#estrutarq.dado.dado_comum.DadoFixo), `CampoTempoBasicoFixo`

Classe para horário com armazenamento em cadeia de caracteres no formato
`formato_tempo`.


* **Parâmetros**

    **kwargs** ([*dict*](https://docs.python.org/3/library/stdtypes.html#dict)*, **opcional*) – lista de parâmetros opcionais passados para
    `CampoTempoBasicoFixo`
