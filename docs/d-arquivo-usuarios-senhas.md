## [Arquivo de Usuários e Senhas Comuns para a ferramenta Medusa](../README.md)

Bom, primeiramente vamos popular os arquivos com alguns usuários comuns.

Utilize o comando no Linux chamado echo para criar e escrever em um arquivo de texto diretamente na linha de comando.

![Nova máquina virtual](../imagens/h-criacao-arquivo-usuario.png)

<strong>echo -e "user\nmsfadmin\nadmin\nroot" > users.txt</strong>

<em>Comando: echo - exibe um texto, o parâmetro -e vai interpretar as barras, a barra \n cria uma linha (Quebra de linha),
o símbolo > cria um arquivo, e users.txt é o nome do arquivo que será criado.</em>

<br>Agora, faça o mesmo procedimento para criar um arquivo de senhas comuns.

![Nova máquina virtual](../imagens/i-criacao-arquivo-senhas.png)

<strong>echo -e "123456\npassword\nqwerty\nmsfadmin" > pass.txt</strong>

<em>Comando: echo - exibe um texto, o parâmetro -e vai interpretar as barras, a barra \n cria uma linha (Quebra de linha),
o símbolo > cria um arquivo, e pass.txt é o nome do arquivo que será criado.</em>

A partir do arquivo de usuários comuns e do arquivo de senhas comuns podemos utilizar a ferramenta Medusa para enumeração da rede.
