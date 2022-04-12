# Pacote `estrutarq.registro`

Implementação de organizações de registros.

<!-- Licença: GNU GENERAL PUBLIC LICENSE V.3, 2007
Jander Moreira, 2021,2022 -->
Registros como coleção de campos.

Uma classe básica `RegistroBasico`
define uma classe abstrata (ABC) com as propriedades e métodos gerais. Dela
são derivados registros:


* Brutos (i.e., sem organização para o registro_teste)


* Com terminador


* Prefixado pelo comprimento


* De comprimento fixo predefinido

<!-- Licença: GNU GENERAL PUBLIC LICENSE V.3, 2007
Jander Moreira, 2021, 2022 -->

### terminador_de_registro(_ = b'\\x01_ )
Byte terminador de registro_teste. Deve diferir do terminador de campo.
(valor padrão `0x01`)


### preenchimento_de_registro(_ = b'\\xfe_ )
Byte usado no preenchimento de registros de comprimento fixo. Deve diferir
do preenchimento de campo. (valor padrão `0xFE`)


### _class_ RegistroBasico(tipo, \*lista_campos)
Base: [`DadoBasico`](dado#estrutarq.dado.dado_comum.DadoBasico)

Classe básica para registros, o qual é estruturado pela adiçõo de campos.

Os campos ficam acessíveis como atributos da classe e, assim, podem ser
manipulados individualmente.


* **Parâmetros**

    
    * **tipo** ([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – o nome do tipo do parâmetro (definido pelas subclasses)


    * **lista_campos** ([*list*](https://docs.python.org/3/library/stdtypes.html#list)*[*[*tuple*](https://docs.python.org/3/library/stdtypes.html#tuple)*[*[*str*](https://docs.python.org/3/library/stdtypes.html#str)*, *[*CampoBasico*](campo#estrutarq.campo.campo_comum.CampoBasico)*]**]**, **opcional*) – sequência com
    tuplas `("nome_campo", Campo())`.



#### _property_ tipo(_: [str](https://docs.python.org/3/library/stdtypes.html#str_ )
O nome do tipo do registro_teste, usado apenas para consulta. São exemplos
`registro_teste fixo` e `registro_teste terminador`.


* **Tipo de retorno**

    [`str`](https://docs.python.org/3/library/stdtypes.html#str)



* **Retorna**

    o nome do tipo do registro_teste



#### adicione_campos(\*lista_campos)
Inclusão de uma sequência de campos ao registro_teste


* **Parâmetros**

    **lista_campos** ([*list*](https://docs.python.org/3/library/stdtypes.html#list)*[*[*tuple*](https://docs.python.org/3/library/stdtypes.html#tuple)*[*[*str*](https://docs.python.org/3/library/stdtypes.html#str)*, *[*CampoBasico*](campo#estrutarq.campo.campo_comum.CampoBasico)*]*) – uma sequência de um ou
    mais campos, cada um especificado pela tupla (nome_do_campo, campo),
    com nome_arquivo (str) sendo o nome_arquivo do campo e campo sendo
    uma instância de um campo válido



#### de_bytes(dados_registro)
Varredura da sequência de bytes que formam um registro_teste para a obtenção
dos dados de cada campo individual, atualizando cada um deles.


* **Parâmetros**

    **dados_registro** ([*bytes*](https://docs.python.org/3/library/stdtypes.html#bytes)) – sequência de bytes do registro_teste



#### para_bytes()
Criação dos bytes do registro_teste pela concatenação dos bytes dos campos,
sucessivamente.


* **Retorna**

    sequência dos bytes do registro_teste



* **Tipo de retorno**

    [bytes](https://docs.python.org/3/library/stdtypes.html#bytes)



#### tem_comprimento_fixo()
Verifica se o registro_teste tem comprimento fixo.

O registro_teste é considerado de tamanho fixo se qualquer uma das
propriedades foram verdadeiras:
\* o registro_teste tem é marcado com _comprimento_fixo == True
\* todos os campos tiverem comprimento fixo


* **Retorna**

    True se o comprimento for fixo, False caso contrário



* **Tipo de retorno**

    [bool](https://docs.python.org/3/library/functions.html#bool)



#### comprimento()
Retorna o comprimento atual do registro_teste em bytes.


* **Retorna**

    o comprimento do registro_teste em bytes



* **Tipo de retorno**

    [int](https://docs.python.org/3/library/functions.html#int)



#### leia(arquivo)
Obtenção de um registro_teste a partir do arquivo, considerando a organização
de registro_teste em uso.


* **Parâmetros**

    **arquivo** (*BinaryIO*) – arquivo binário aberto com permissão de leitura



#### escreva(arquivo)
Escrita dos bytes do registro_teste no arquivo, usando a organização
definida.


* **Parâmetros**

    **arquivo** (*BinaryIO*) – arquivo binário aberto com permissão de escrita



#### copia()
Cópia “profunda” do registro_teste.


* **Retorna**

    outra instância com os mesmos valores.



### _class_ RegistroBruto(\*lista_campos)
Base: [`DadoBruto`](dado#estrutarq.dado.dado_comum.DadoBruto), `RegistroBasico`

Classe para registros brutos, ou seja, sem organização de dados adiconal e
com controle exclusivamente pelo número de campos definido.


* **Parâmetros**

    **lista_campos** ([*list*](https://docs.python.org/3/library/stdtypes.html#list)*[*[*tuple*](https://docs.python.org/3/library/stdtypes.html#tuple)*[*[*str*](https://docs.python.org/3/library/stdtypes.html#str)*, *[*CampoBasico*](campo#estrutarq.campo.campo_comum.CampoBasico)*]**]**, **opcional*) – sequência com
    tuplas `("nome_campo", Campo())`.



#### leia(arquivo)
Leitura de registro_teste bruto, feita campo a campo.


* **Parâmetros**

    **arquivo** (*BinaryIO*) – arquivo binário aberto com permissão de leitura



### _class_ RegistroTerminador(\*lista_campos)
Base: [`DadoTerminador`](dado#estrutarq.dado.dado_comum.DadoTerminador), `RegistroBasico`

Classe para registros com terminador


* **Parâmetros**

    **lista_campos** ([*list*](https://docs.python.org/3/library/stdtypes.html#list)*[*[*tuple*](https://docs.python.org/3/library/stdtypes.html#tuple)*[*[*str*](https://docs.python.org/3/library/stdtypes.html#str)*, *[*CampoBasico*](campo#estrutarq.campo.campo_comum.CampoBasico)*]**]**, **opcional*) – sequência com
    tuplas `("nome_campo", Campo())`.



### _class_ RegistroPrefixado(\*lista_campos)
Base: [`DadoPrefixado`](dado#estrutarq.dado.dado_comum.DadoPrefixado), `RegistroBasico`

Classe para registros prefixados pelo comprimento, usando a estruturação de
[`DadoPrefixado`](dado#estrutarq.dado.dado_comum.DadoPrefixado).


* **Parâmetros**

    **lista_campos** ([*list*](https://docs.python.org/3/library/stdtypes.html#list)*[*[*tuple*](https://docs.python.org/3/library/stdtypes.html#tuple)*[*[*str*](https://docs.python.org/3/library/stdtypes.html#str)*, *[*CampoBasico*](campo#estrutarq.campo.campo_comum.CampoBasico)*]**]**, **opcional*) – sequência com
    tuplas `("nome_campo", Campo())`.



### _class_ RegistroFixo(comprimento, \*lista_campos)
Base: [`DadoFixo`](dado#estrutarq.dado.dado_comum.DadoFixo), `RegistroBasico`

Classe para registros com comprimento fixo.


* **Parâmetros**

    
    * **comprimento** ([*int*](https://docs.python.org/3/library/functions.html#int)) – o comprimento prefixado para o campo em bytes


    * **lista_campos** ([*list*](https://docs.python.org/3/library/stdtypes.html#list)*[*[*tuple*](https://docs.python.org/3/library/stdtypes.html#tuple)*[*[*str*](https://docs.python.org/3/library/stdtypes.html#str)*, *[*CampoBasico*](campo#estrutarq.campo.campo_comum.CampoBasico)*]**]**, **opcional*) – sequência com
    tuplas `("nome_campo", Campo())`.



#### comprimento()
Retorna o comprimento do registro_teste em bytes.


* **Retorna**

    o comprimento do registro_teste em bytes



* **Tipo de retorno**

    [int](https://docs.python.org/3/library/functions.html#int)
