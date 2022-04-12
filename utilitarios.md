# Pacote estrutarq.utilitarios

Rotinas utilitárias para dispositivos de armazenamento secundário.

<!-- Licença: GNU GENERAL PUBLIC LICENSE V.3, 2007
Jander Moreira, 2021, 2022 -->

### comprimento_de_bloco(diretorio=None)
Determina o comprimento de um bloco de um dispositivo, tendo como referência
o armazenamento onde está o diretório temporário do sistema; para outro
dispositivo externo, é preciso informar um diretório em que se tenha direito
de criação de arquivos.

Efeitos colaterais: é criado um arquivo temporário que, em seguida, é
removido.


* **Parâmetros**

    **diretorio** ([`Optional`](https://docs.python.org/3/library/typing.html#typing.Optional)[[`str`](https://docs.python.org/3/library/stdtypes.html#str)]) – um nome diretório no dispositivo a ser usado como base
    para a verificação (padrão: None)



* **Tipo de retorno**

    [`int`](https://docs.python.org/3/library/functions.html#int)



* **Retorna**

    o comprimento do bloco de armazenamento em bytes



### _exception_ ErroVersao()
Base: [`Exception`](https://docs.python.org/3/library/exceptions.html#Exception)

Exceção para o caso de versões do Python incompatíveis com esta
implementação.
Veja `verifique_versao()`.


### verifique_versao()
Verificação de versão do Python em uso. Há recursos que podem não funcionar
em versões anteriores à 3.6.


* **Levanta**

    **ErroVersao** – se a versão for inferior a 3.6
