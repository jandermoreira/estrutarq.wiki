# Pacote `estrutarq`

O pacote `estrutarq` reúnde uma série de recursos para o entendimento de
diversas formas de estruturação de dados em arquivos e em várias formas
organizacionais.

Este pacote foi moldado para dar suporte ao livro Estruturas de arquivos: uma
abordagem prática.

A implementação desenhada é simplificada. Em especial:


* o código é voltado à legibilidade e não ao desempenho


* controle e recuperação de erros são mantidos no nível mínimo, restrito ao
âmbito de controle de exceções


* aspectos de acesso simultâneo aos dados são ignorados e, assim, não estão
disponíveis mecanismos de exclusão mútua ou escalonamento de acesso

<!-- Licença: GNU GENERAL PUBLIC LICENSE V.3, 2007
Jander Moreira, 2021-2022 -->

* [Pacote `estrutarq.dado`](estrutarq.dado)


    * [Módulo `dado_comum`](estrutarq.dado#modulo-dado-comum)


        * [Dado básico](estrutarq.dado#dado-basico)


        * [Dado bruto](estrutarq.dado#dado-bruto)


        * [Dado com terminador](estrutarq.dado#dado-com-terminador)


        * [Dado prefixado pelo comprimento](estrutarq.dado#dado-prefixado-pelo-comprimento)


        * [Dado binário](estrutarq.dado#dado-binario)


        * [Dado de comprimento fixo](estrutarq.dado#dado-de-comprimento-fixo)


* [Pacote `estrutarq.campo`](estrutarq.campo)


    * [Organização básica](estrutarq.campo#module-estrutarq.campo.campo_comum)


        * [Campo básico](estrutarq.campo#campo-basico)


        * [Campo bruto](estrutarq.campo#campo-bruto)


    * [Cadeias de caracteres](estrutarq.campo#module-estrutarq.campo.campo_cadeia)


        * [Campo cadeia básico](estrutarq.campo#campo-cadeia-basico)


        * [Campo cadeia com terminador](estrutarq.campo#campo-cadeia-com-terminador)


        * [Campo cadeia prefixado pelo comprimento](estrutarq.campo#campo-cadeia-prefixado-pelo-comprimento)


        * [Campo cadeia de comprimento fixo](estrutarq.campo#campo-cadeia-de-comprimento-fixo)


    * [Valores inteiros](estrutarq.campo#module-estrutarq.campo.campo_inteiro)


        * [Campo inteiro básico](estrutarq.campo#campo-inteiro-basico)


        * [Campo inteiro com terminador](estrutarq.campo#campo-inteiro-com-terminador)


        * [Campo inteiro prefixado pelo comprimento](estrutarq.campo#campo-inteiro-prefixado-pelo-comprimento)


        * [Campo inteiro binário](estrutarq.campo#campo-inteiro-binario)


        * [Campo inteiro de comprimento fixo](estrutarq.campo#campo-inteiro-de-comprimento-fixo)


    * [Valores reais](estrutarq.campo#module-estrutarq.campo.campo_real)


        * [Campo real básico](estrutarq.campo#campo-real-basico)


        * [Campo real com terminador](estrutarq.campo#campo-real-com-terminador)


        * [Campo real prefixado pelo comprimento](estrutarq.campo#campo-real-prefixado-pelo-comprimento)


        * [Campo real binário](estrutarq.campo#campo-real-binario)


        * [Campo real de comprimento fixo](estrutarq.campo#campo-real-de-comprimento-fixo)


* [Pacote `estrutarq.registro`](estrutarq.registro)


    * [Módulo `estrutarq.registro.registro_comum`](estrutarq.registro#modulo-estrutarq-registro-registro-comum)


* [Pacote `estrutarq.arquivo`](estrutarq.arquivo)


* [Pacote estrutarq.utilitarios](estrutarq.utilitarios)
