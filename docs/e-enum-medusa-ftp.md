## [Enumeração de Rede com a Ferramenta Medusa no serviço FTP](../README.md)

Vamos analisar então o cenário com os dois arquivos que criamos anteriormente, o arquivo users.txt que será para o login, e o arquivo pass.txt que será para a senha.

A ferramenta Medusa vai fazer tentativas com todas as probabilidades de login e senha possíveis dentro dos arquivos em questão.

Quanto mais logins e senhas tiverem nos arquivos, mais tentativas de Brute Force a Medusa fará.

![Nova máquina virtual](../imagens/j-enum-medusa-ftp.png)
<strong>medusa -h 192.168.56.101 -U users.txt -P pass.txt -M ftp -t 6</strong>

<p style="text-align: justify;"><em>Comando: A ferramenta medusa para fazer o Brute Force, o parâmetro -h que será o IP alvo do ataque, parâmetro -U para colocar o campo de usuários, no caso o arquivo texto users.txt que contém alguns nomes comuns de login, parâmetro -P  para colocar o campo de senha, no caso o arquivo texto pass.txt que contém algumas senhas comuns, o parâmetro -M é o Método ou serviço que será observado, no caso o serviço FTP e o parâmetro -t é os threads que são os processos ao mesmo tempo que executarão essa tarefa. Assim dando velocidade a pesquisa.</em></p>

<br>Agora, vamos ver o resultado desse comando.

![Nova máquina virtual](../imagens/j-enum-medusa-ftp-resultado.png)

<p style="text-align: justify;"><em>Observe que na tentativa de teste quando a Medusa, não encontra nada no início da frase é citado</em> <strong>ACCOUNT CHECK</strong><em>, quando o login e senha funciona e a combinação é aceita, a Medusa declara </em><strong>ACCOUNT FOUND (ENCONTRADO)</strong><em> e no final da frase a palavra </em><strong>[SUCCESS]</strong> <em>aparece</em><em>. Portanto, o login é msfadmin e senha é msfadmin do alvo IP 192.168.56.101.</em></p> 

<br>Bom, o teste final é verificar se podemos acessar o FTP com esse usuário e senha encontrados no computador alvo.

![Nova máquina virtual](../imagens/j-enum-medusa-ftp-teste-final.png)

<em>Pronto confirmado com o acesso ao serviço FTP.<strong> Login Successful</strong></em>
