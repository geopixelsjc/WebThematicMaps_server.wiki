# Configuração do Java

Você precisa fazer o download do Java JDK para poder rodar o Tomcat, para isso selecione [aqui](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html?ssSourceSiteId=otnpt) e faça o download do mesmo para o seu ambiente operacional. Como estamos com Windows 7 64 bits, escolhemos a versão *Java SE Development Kit 8u60* com o arquivo **jdk-8u60-windows-x64.exe**.

Faça o download e instale o mesmo.

Você precisa certificar-se de que o **JAVA_HOME**

Precisamos do kit de desenvolvimento do Java JDK por que nós queremos experimentar e fazer modificações nos servlets que iremos instalar, o que permitirá você a criar o seu próprio servlet personalizado. Para fazer isso precisamos compilar o código Java e servlets e produzir arquivos de classes e o JDK como JRI possui o compilador Java que nos permitirá isso.

Entre em uma janela de DOS e digite o seguinte comando para verificar se o JAVA_HOME está configurado:

    echo %JAVA_HOME%

Você deverá receber como retorno *C:\Program Files\Java\jdk1.8.0_60* ou algo parecido.

Caso não tenha configurado o seu JAVA_HOME siga os seguintes passos:

1. No Iniciar do Windows selecione *Iniciar Windows-Computador* e com o botão da direita sobre o Computador, selecione *Propriedades*.
2. Selecione *Configurações avançadas do sistema*
3. Selecione o botão *Variáveis de ambiente*
4. Selecione "Novo"
5. Em *Nome da variável* entre *JAVA_HOME*
6. Em *Valor da variável* *entre C:\Program Files\Java\jdk1.8.0_60*, ou o nome do diretório onde o Java JDK foi instalado.
7. Selecione o botão *OK*

Agora está configurado. Você pode chegar com o comando *echo* apresentado acima, para ver se está tudo correto.

# Instalação do Eclipse

Para instalar o seu ambiente de compilação faça download do Eclipse selecionando [aqui](https://eclipse.org/downloads/). Selecione a opção **Eclipse IDE for Java EE Developers** e em seguida a versão para o seu sistema operacional.

A versão do Eclipse que utilizamos foi a Mars Release (4.5.0). Para fazer download do instalável desta versão, selecione [aqui](http://www.mirrorservice.org/sites/download.eclipse.org/eclipseMirror/oomph/products/).

# Configuração do Jersey

O observatório utiliza serviços REST do framework [Jersey](https://jersey.java.net/). Acessando a área de download desta página, você pode verificar que ele é distribuído pelo [Maven](https://jersey.java.net/download.html) o que torna muito fácil de configurar, pois você não precisará fazer o download de todos os *jars*.

Entre no Eclipse e em uma workspace vazia selecione o botão direito do mouse e então a opção *New-Project*.

Selecione *Maven-Maven Project* para criar um projeto novo com Maven.

Selecione *Next* e *Next* novamente.

Agora selecione o tipo de projeto Maven que você deseja criar, selecionando um Archetype. Archetype é simplismente uma template, um projeto pré-configurado, que você pode utilizar para criar o seu próprio projeto.

Então vamos criar um projeto pré-configurado em Jersey para facilitar a criação do ambiente.

Digite no filtro **Jersey**

Selecione a template **jersey-quickstart-webapp**

    Dica: Se você não ver esta opção é por que esta template (Archetype) não está registrada. Para isso selecione o botão *Add Archetype* e preencha na caixa de diálogo que aparecerá a opção:
    
        Archetype Group Id: org.glassfish.jersey.archetypes
        Archetype Artifact Id: jersey-quickstart-webapp
        Archetype Version: 2.22
    
    2.22 é a versão atual quando foi escrita esta documentação.

    Selecione OK, para registrar esta template. Agora você irá localizar a mesma.

Agora você está pronto para cadastrar os detalhes do seu novo projeto.

Na nova caixa de diálogo que aparece entre:

    Group Id: br.com.geopixel
    Artifact Id: observatorio

Selecione *Finish*. Você vai perceber no canto inferior direito que está sendo realizado o download automático de tudo.

Pronto agora você tem um projeto REST pronto e funcionando. Ainda o mesmo está sem o código que desenvolvemos. O próximo passo é baixar este código e juntar com o projeto.

Selecione [aqui](https://www.youtube.com/watch?v=skltzZH7i4w) para ver o vídeo explicativo de como executar esta operação.

Pronto, viu como é fácil, até eu consegui configurar tudo muito rápido. :)



# Configuração do Servidor Web com Apache Tomcat

A primeira coisa é fazer o download. A versão que utilizamos foi a 8.0.27 e está disponível para download selecionando [aqui](http://tomcat.apache.org/download-80.cgi).

Como estamos utilizando Windows 7 64 bits, selecionamos a versão **64-bit Windows zip**.

Depois que realizar o download, descompacte o arquivo e coloque todos os arquivos no diretório que você deseja. Nós colocamos no diretório **C:\apache-tomcat-8.0.26**. Embaixo deste diretório existem as pastas bin, conf, lib, etc. Verifique se está correto. Depois apague o arquivo zip.

Agora vamos configurar duas coisas no Tomcat, o login do usuário e a porta de acesso:

## Configuração login do usuário

No diretório *C:\apache-tomcat-8.0.26\conf* edite o arquivo *tomcat-users.xml*

Insira ou altere a linha de login com as seguintes informações:

    <user username="nome_login" password="sua_senha" roles="admin-gui,manager-gui"/>

## Configuração da porta de acesso

O Tomcat está configurado para funcionar na porta 8080, alguns roteadores podem já utilizar esta porta, o que pode gerar uma indisponibilidade de acesso a sua página, quando acessado de um computador de fora de sua rede interna.

Para resolver esta questão você pode alterar o número da porta, para isso, no diretório *C:\apache-tomcat-8.0.26\conf* edite o arquivo *server.xml* e altere as linhas da forma abaixo, em nosso caso escolhemos mudar para porta 8081.

        <Connector port="8081" protocol="HTTP/1.1"
               connectionTimeout="20000"
               redirectPort="8443" 
			   address="0.0.0.0" 
			   useIPVHosts="true" />

## Configruação do firewall

Para que as pessoas de fora possam acessar o seu servidor, passando pelo firewall, você precisa realizar um redirecionamento para o servidor virtual.

Para isso, por exemplo, se o meu servidor Tomcat está no endereço interno fixo 192.168.1.27 temos que no firewall dizer que todos os acessos TCP que vierem pela porta 8081 no seu endereço IP fixo da internet ou endereço IP do DynDNS, sejam redirecionados para o servidor 192.168.1.27 para porta 8081. Por exemplo, se meu endereço fixo na Internet é 234.123.032.001 fica da seguinte forma:

    Internet --> (firewall onde chega a fibra-óptica) 234.123.032.001:8081 --> (seu servidor) 192.168.1.27:8081

Liberando para qualquer computador da Internet que acessar o meu IP 234.123.032.001 na porta 8081.

## Inicialização do servidor Tomcat

Para inicializar o servidor Tomcat, abra uma janela de DOS e digite:

    cd C:\apache-tomcat-8.0.26\bin
    
    startup.bat

Pronto ele está inicializado e funcionando. Para parar selecione *CRTL-C* e o mesmo será cancelado.

## Verificação do servidor Tomcat

Agora você pode verificar se o servidor Tomcat está funcionando. Para isso entre no seu navegador e digite:

    localhost:8080
    
    ou 
    
    localhost:8081

A página do Tomcat deve aparecer.

Selecione o botão *Server status* e entre com o seu login e senha configurados anteriormente e irá poder ver o status do servidor.

Selecione *Manager app* e poderá ver o gerenciamento de suas aplicações War. É aqui que iremos colocar a aplicação que iremos compilar.

Selecione *Host manager* para gerenciar o servidor. O login e senha que ele pergunta é o que você acabou de configurar.

## Disponibilizando uma nova aplicação

Depois que você compilar e gerar um *.war* de sua aplicação, poderá disponibilizá-la selecionando o botão *Manager app*.

Para disponibilizá-la, siga os seguintes passos:

O diretório onde fica a aplicação *.war* é o *C:\apache-tomcat-8.0.26\webapps*

Um vídeo explicativo de como realizar esta operação está disponível selecionando [aqui](https://www.youtube.com/watch?v=xIbQ0ONU9uM)

## Vídeo explicativo

Selecione [aqui](https://www.youtube.com/watch?v=bP66y108xAc) para assistir um vídeo explicativo de como instalar e configurar o Tomcat.