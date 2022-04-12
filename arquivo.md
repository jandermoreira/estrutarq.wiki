# Pacote `estrutarq.arquivo`

Implementação de organizações de arquivos.

<!-- Licença: GNU GENERAL PUBLIC LICENSE V.3, 2007
Jander Moreira, 2021, 2022 -->
Arquivos para o armazenamento de registros.

Uma classe básica `ArquivoBasico`
define uma classe abstrata (ABC) com as propriedades e métodos gerais. Dela
são derivados arquivos:


* Simples (sem considerar blocos\*)


* Estruturados (considerando o blocos\*)

(\*) O termo *blocos* é usado no contexto do acesso aos dispositivos de
arqmazenamento em memória secundária.

<!-- Licença: GNU GENERAL PUBLIC LICENSE V.3, 2007
Jander Moreira, 2021, 2022 -->

### _class_ ArquivoBasico(tipo, nome_arquivo, novo=False)
Base: [`object`](https://docs.python.org/3/library/functions.html#object)

Classe básica para um gerenciador de dedicado a um único arquivo.

Se o arquivo não existir, ele é criado. Se já existir, ele é aberto para
acesso.


* **Parâmetros**

    
    * **tipo** ([`str`](https://docs.python.org/3/library/stdtypes.html#str)) – nome do tipo (passado pela subclasse)


    * **nome_arquivo** ([`str`](https://docs.python.org/3/library/stdtypes.html#str)) – nome do arquivo binário


    * **novo** ([`bool`](https://docs.python.org/3/library/functions.html#bool)) – se True, o arquivo é tornado vazio, mesmo que já preexistente
    (padrão: False)



#### _abstract_ leia()
Leitura de um registro do arquivo a partir da posição corrente. Ao
final da leitura, a posição corrente é o próximo byte depois do último
escrito.


* **Tipo de retorno**

    [`RegistroBasico`](registro#estrutarq.registro.registro_comum.RegistroBasico)



* **Retorna**

    o registro lido



#### _abstract_ escreva(registro)
Gravação de um registro no arquivo.


* **Parâmetros**

    **registro** ([`RegistroBasico`](registro#estrutarq.registro.registro_comum.RegistroBasico)) – um registro para ser gravado



#### feche()
Fechamento do arquivo associado.


#### reabra()
O arquivo associado é aberto novamente, preservando o conteúdo.


* **Levanta**

    [**FileNotFoundError**](https://docs.python.org/3/library/exceptions.html#FileNotFoundError) – se o arquivo não existir



#### posicao_atual()
Posição atual do arquivo.


* **Tipo de retorno**

    [`int`](https://docs.python.org/3/library/functions.html#int)



### _class_ ArquivoSimples(nome_arquivo, esquema_registro, \*\*kwargs)
Base: `ArquivoBasico`

Gerenciador de arquivo simples (como fluxo de dados) com registros de
comprimento fixo ou variável. Nenhuma consideração sobre blocos ou
outro aspecto de acesso ao dispositivo de armazenamento secundário é feita.


* **Parâmetros**

    
    * **nome_arquivo** ([`str`](https://docs.python.org/3/library/stdtypes.html#str)) – nome do arquivo


    * **esquema_registro** ([`RegistroBasico`](registro#estrutarq.registro.registro_comum.RegistroBasico)) – registro usado como referência para as leituras e
    escritas


    * **kwargs** – lista de parâmetros opcionais passados para
    `ArquivoBasico`



#### leia_fixo(posicao_relativa=None)
Leitura de um registro de comprimento usando a posição corrente do
arquivo. A leitura é feita a partir da posição corrente, a menos que
especificada outra posição. Ao final da leitura, a posição corrente é o
próximo byte depois do último escrito.

As posições são relativas aos registros (e não ao deslocamento
de bytes), sendo que o primeiro registro o de posição 0, o segundo de
posição 1 e assim sucessivamente.


* **Parâmetros**

    **posicao_relativa** ([`Optional`](https://docs.python.org/3/library/typing.html#typing.Optional)[[`int`](https://docs.python.org/3/library/functions.html#int)]) – modifica a leitura para a posição relativa do
    registro no arquivo



* **Tipo de retorno**

    [`RegistroBasico`](registro#estrutarq.registro.registro_comum.RegistroBasico)



* **Retorna**

    o registro lido



* **Levanta**

    [**EOFError**](https://docs.python.org/3/library/exceptions.html#EOFError) – se houver uma tentativa de leitura além do fim do
    arquivo



#### escreva_fixo(registro, posicao_relativa=None)
Gravação de um registro de comprimento fixo no arquivo. A gravação é
feita a partir da posição corrente, a menos que especificada outra
posição. Ao final da escrita, a posição corrente é a do próximo byte
depois do último byte escrito.

As posições são relativas aos registros (e não ao deslocamento
de bytes), sendo que o primeiro registro o de posição 0, o segundo de
posição 1 e assim sucessivamente.


* **Parâmetros**

    
    * **registro** ([`RegistroBasico`](registro#estrutarq.registro.registro_comum.RegistroBasico)) – o registro a ser escrito


    * **posicao_relativa** ([`Optional`](https://docs.python.org/3/library/typing.html#typing.Optional)[[`int`](https://docs.python.org/3/library/functions.html#int)]) – modifica a escrita para a posição relativa do
    registro no arquivo



#### leia_variavel(posicao_relativa=None)
Leitura de um registro de comprimento variavel. A leitura é feita a
partir da posição corrente, a menos que seja especificada outra posição.
Ao final, a posição corrente é a do próximo byte depois do último byte
lido.

As posições são relativas aos registros (e não ao deslocamento
de bytes), sendo que o primeiro registro o de posição 0, o segundo de
posição 1 e assim sucessivamente.
A determinação da posição relativa é feita por busca sequencial a
partir do início do arquivo.


* **Parâmetros**

    **posicao_relativa** ([`Optional`](https://docs.python.org/3/library/typing.html#typing.Optional)[[`int`](https://docs.python.org/3/library/functions.html#int)]) – posição relativa do registro
    no arquivo



* **Tipo de retorno**

    [`RegistroBasico`](registro#estrutarq.registro.registro_comum.RegistroBasico)



* **Retorna**

    o registro lido



* **Levanta**

    [**EOFError**](https://docs.python.org/3/library/exceptions.html#EOFError) – se houver uma tentativa de leitura além do fim do
    arquivo



#### escreva_variavel(registro, deslocamento=None)
Gravação de um registro no arquivo.


* **Parâmetros**

    
    * **registro** ([`RegistroBasico`](registro#estrutarq.registro.registro_comum.RegistroBasico)) – o registro a ser escrito


    * **deslocamento** ([`Optional`](https://docs.python.org/3/library/typing.html#typing.Optional)[[`int`](https://docs.python.org/3/library/functions.html#int)]) – posição absoluta (byte offset) da posição
    de escrita



#### leia(\*\*kwargs)
Método de interface para chamar a leitura de registros de comprimento
fixo ou de comprimento variável. Durante a instanciação do objeto é
feita a associação a
`leia_fixo` ou a
`leia_variavel`.


* **Parâmetros**

    **kwargs** – lista de parâmetros opcionais para o método de leitura
    real



* **Tipo de retorno**

    [`RegistroBasico`](registro#estrutarq.registro.registro_comum.RegistroBasico)



* **Retorna**

    o registro lido



#### escreva(registro, \*\*kwargs)
Método de interface para chamar a escrita de registros de comprimento
fixo ou de comprimento variável. Durante a instanciação do objeto é
feita a associação a
`escreva_fixo`
ou a
`escreva_variavel`.


* **Parâmetros**

    **kwargs** – lista de parâmetros opcionais para o método de escrita
    real
