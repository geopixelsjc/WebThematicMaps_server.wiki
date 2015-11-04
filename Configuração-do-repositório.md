A seguir são apresentadas as instruções para você instalar e configurar o repositório Git em sua máquina, bem como clonar o código fonte do GitHub.

# Configuração do servidor Git em sua máquina

O primeiro passo é fazer o seu computador ser um servidor Git, para isso selecione [aqui](https://git-for-windows.github.io/) e faça o download do Git Bash, caso esteja utilizando uma máquina Windows.

Em nosso caso estamos utilizando a versão **Git-2.6.0-64-bit.exe**.

Execute o mesmo e veja que ele irá perguntar o diretório em que os arquivos para transformar sua máquina em um servidor Git, serão instalados. Em nosso caso utilizamos o diretório *C:\PortableGit*

Selecione Executar e instale.

# Configuração do Git visual para Windows

Se você gosta da interface visual para operar o Git, você pode selecionar [aqui](https://tortoisegit.org/download/) para fazer o download do TortoiseGit. A linha de comando é mais poderosa, mas pela interface visual conseguirá realizar todas as operações.

Na instalação habilite para instalar o **Register-github-windows**

# Criação da chave SSH


# Clonagem do repositório

No seu diretório de projeto do Eclipse, em nosso caso o *workspace*, crie depois do mesmo outra pasta com o nome **Observatorio**.

Selecione a mesma com o botão direito do mouse e selecione **Git Clone**, isto irá permitir você baixar todo o projeto do GitHub para sua máquina.

> Se for a primeira veza aparecerá que o TortoiseGit, não sabe onde está o Git para Windows, se for o caso, selecione **Set Git path** e em seguida na caixa de diálogo em *Git.exe Path* selecione o diretório **C:\PortableGit\bin** (nosso caso), em seguida o botão **Check now** para verificar se está correto. Se estiver aparecerá uma mensagem com a versão do Git instalada em seu computador. Selecione **OK** então para finalizar e repita o procedimento do parágrafo anterior.

Aparecerá uma caixa de diálogo pedindo para você informar onde está o repositório do observatório no GitHub.

Na URL entre **https://github.com/nexusbr/observatorio.git** e no diretório, o que representa para onde ele vai copiar para sua máquina o projeto, entre com algo do tipo **D:\Desenv\workspace\observatorio**

> Ative *Load Putty Key* caso você esteja autorizado a contribuir com este repositório e selecione a sua chave. Esta opção não é obrigatória.

Pronto, o projeto já está em sua máquina.

# Acesso ao projeto

Entre no Eclipse.

> Caso seja a primeira vez ele irá perguntar onde ficarão seus projetos. Geralmente no diretório *Workspace*. 

Na área do *Project Explorer*, selecione com o botão direito do mouse **Import-Import** então, **General-Existing Projects into Workspace**, **Next**, então em *Select root directory*, selecione **Browse** e selecione a pasta onde está o projeto que você acabou de clonar do GitHub, em nosso caso **D:\Desenv\workspace\observatorio**. Selecione então o botão **Finish**. 

> Veja que existe uma mensagem de erro Project 'observatorio' is missing required source folder: 'src/main/resources' 

Para fazer download das componentes que faltam selecione o projeto *observatório* e com o botão direito selecione **Maven-download sources**, veja que ele vai demorar um pouco e abaixo a direita vai aparecer uma barra com a porcentagem de download. Aguarde.

> Aparecerá outra mensagem de erro: The superclass "javax.servlet.http.HttpServlet" was not found on the Java Build Path
