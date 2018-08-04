# Workshop Linux-Python

## Bem vindos a primeira versão do curso de curta duração sobre Linux e Python

Este curso foi concebido para transmitir conhecimentos basicos acerca desse sistema operacional e dessa linguagem de programação, assim como a utilização dela para análise de dados, para alunos e pesquisadores com pouca ou nenhuma experiência com eles. O curso será condensado e intenso, mas todas as informações e materiais de apoio serão liberados antes do mesmo (E irei sempre atualizar esta página, então fiquem de olho.)

Neste curso nós iremos aprender os seguintes pontos:

### Linux

- História
- Filosofia do software livre
- Vantagens e desvantagens
- Distribuições
- Como utilizar o terminal

### Python

- Introdução ao Python
- Sintaxe
- Variáveis
- Tipos de dados
- Operações numéricas
- Strings
- Operações com strings
- Listas
- Tuples
- Dicionários
- Tomada de decisão
- Loops
- Funções
- Módulos
- Pandas
- Dataframes com Pandas
- Visualização de dados



## Material do workshop Linux-Python


# Preparação para o curso

Para evitar contratempos como quedas de internet ou de servidores, cada estudante deverá trazer um laptop próprio com dois programas específicos instalados. Iremos ocupar 3 Gb de espaço.

# Virtual Box

Iremos criar uma máquina virtual com o linux Ubuntu dentro do windows (Isto se o seu laptop já não tiver o Ubuntu ou outra distribuição linux instalada).

Para instalar o Virtual box e criar a máquina virtual, por favor, siga este ótimo tutorial - https://www.techtudo.com.br/dicas-e-tutoriais/noticia/2016/04/como-instalar-o-ubuntu-com-o-virtualbox.html

Endereço para o download da imagem do linux - https://www.ubuntu.com/download/desktop

# Instalação de Python 3 e pacotes

Passo 1 - Após o término da instalação da máquina virtual, a inicie e termine a instalação do Linux Ubuntu, ele irá requerer a criação de um usuário e uma senha (esta é sua senha de super usuário, não a esqueça).

Passo 2 - Inicie o Ubuntu com seu usuário e senha.

Passo 3 - Clique no símbolo do Ubuntu:

![](https://github.com/brunoand/workshop-Linux-Python/blob/master/Wiki/1.png)

Passo 4 - Digite a palavra 'Terminal'

![](https://github.com/brunoand/workshop-Linux-Python/blob/master/Wiki/2.png)

Passo 5 - Ao abrir o terminal nós seremos capazes de instalar os pacotes necessários para a aula, vamos começar com Python 3. Digite 'sudo apt-get install python3', o linux vai requerer a sua senha de super usuário, a forneça.

![](https://github.com/brunoand/workshop-Linux-Python/blob/master/Wiki/3.png)

### Repita este procedimento para python3-pip ('sudo apt-get install python3 pip')

Passo 6 - Instalar os pacotes de Python usando o gerenciador de pacotes pip (jupyterlab, pandas, numpy, matplotlib, seaborn)

![](https://github.com/brunoand/workshop-Linux-Python/blob/master/Wiki/4.png)

## Repita este procedimento para os outros pacotes!