## [A técnica de Ataque Password Spraying e como utilizar no serviço SMB](../README.md)

<p style="text-align: justify;">A Password Spraying é uma técnica diferente do Bruce Force, Spraying de espalhar, vamos espalhar uma senha uma única vez, porém pra todos os logins de uma lista de usuários. Por exemplo, você consegue uma lista de uma empresa com 2.000 funcionários a possibilidade de um desses funcionários utilizar uma senha fraca é alta, se a empresa não usar controle de senhas. Então, supondo que a senha comum 123456, seja espalhada para os 2.000 funcionários por Password Spraying, talvez em um desses 2.000 logins ache alguém que criou uma senha assim. E claro, é algo bem silencioso, porque será apenas uma tentativa para cada login.

Nessa didática, o cenário é o seguinte você já conseguiu um acesso externo por meio de phishing, ou interno a uma máquina de uma empresa, e você encontra um servidor SMB vulnerável. Após isso, você deve fazer o processo de enumeração que é descobrir quais logins existem, você não sabe os logins da empresa e com o processo de enumeração, você não vai buscar qualquer login aleatório, será um login certo que já existe.</p>

Portanto, utilize o comando <strong>enum4linux -a 192.168.56.101 | tee enum4_output.txt</strong>

![Nova máquina virtual](../imagens/m-enum-smb.png)
