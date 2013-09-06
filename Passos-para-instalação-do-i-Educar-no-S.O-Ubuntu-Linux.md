Nesta página é apresentado um passo a passo, sobre como instalar o i-Educar no Sistema Operacional Ubuntu Linux:  

* <b>Duvidas</b> sobre a instalação devem ser enviadas para o [Fórum de suporte i-Educar](http://www.softwarepublico.gov.br/dotlrn/clubs/ieducar/forums/forum-view?forum_id=6900707)

* <b>Bugs / sugestões</b> devem ser enviadas para o [Fórum de desenvolvimento i-Educar](http://www.softwarepublico.gov.br/dotlrn/clubs/ieducar/forums/forum-view?forum_id=6900706)

--

### Antes de começar

Todos os passos para instalação abaixo devem ser executados logado com um usuário <b>diferente do root</b>, caso você execute os comandos logado como root o banco de dados não poderá ser iniciado.

* Caso você ainda não tenha criado um usuário, crie um executando:
```sudo useradd --create-home --groups sudo --shell /bin/bash ieducar```

  E então defina a senha do usuário (não esqueça esta senha, ela será usada para logar como este usuário):  
  ```sudo passwd ieducar```

  Após isto conecte-se como o novo usuário:  
  ```sudo su ieducar```

### Primeiros passos

Com um usuário <b>diferente do root</b>, execute os comandos abaixo:  
```cd ~```  
```sudo apt-get install curl```  

### Instalação e configuração do ambiente de desenvolvimento
  
* Instalação apache, php e pgvm  
  ```curl -L https://raw.github.com/gist/4711321/1_ambiente_desenvolvimento.sh | bash```  
  ```source ~/.bashrc```  

* Instalação banco de dados postgresql 8.2 via pgvm  
  ```curl -L https://raw.github.com/gist/4711321/2_db.sh | bash```  

* Clone do código fonte  
  ```git clone git://github.com/portabilis/ieducar.git```    

* Instalação dos pacotes pear (dependências i-Educar)  
  ```bash ~/ieducar/ieducar/scripts/install_pear_packages.sh```  

* Configuração do apache  
  ```curl -L https://raw.github.com/gist/4711321/3_vhost.sh | bash```  

* Configuração git  
  ```git config --global user.name "Seu Nome Completo"```    
  ```git config --global user.email seu_email@dominio.com```  

### Configurações finais do i-Educar  
Após instalar as dependências necessárias, restaurar o banco de dados, clonar código fonte e configurar o apache, é necessário finalizar as configurações do i-Educar, para isto, basta editar o arquivo de configurações:

```nano ~/ieducar/ieducar/configuration/ieducar.ini```

<b>Configuração dos arquivos: hosts e httpd.conf</b>

* Inserir em \etc\hosts

127.0.0.1       localhost
127.0.1.1       portabilis-Vost
ro-3550
127.0.0.1       localhost.localdomain portabilis.local
127.0.0.1       comunidade.local
127.0.0.1       site.local
192.168.0.253   postgresql-8.2

# The following lines are desirable for IPv6 capable hosts
::1     ip6-localhost ip6-loopback
fe00::0 ip6-localnet
ff00::0 ip6-mcastprefix
ff02::1 ip6-allnodes
ff02::2 ip6-allrouters


* Inserir em \etc\apache2\httpd.conf

<Directory />
	Options FollowSymLinks
        AllowOverride All
</Directory>

NameVirtualHost *:80

SetEnv CORE_EXT_CONFIGURATION_ENV development

<VirtualHost *:80>
       ServerName portabilis.local
       ServerAlias portabilis.local
       DocumentRoot /home/portabilis/projects/ieducar/portabilis/ieducar
</VirtualHost>

<VirtualHost *:80>
       ServerName comunidade.local
       ServerAlias comunidade.local
       DocumentRoot /home/portabilis/projects/ieducar/comunidade/ieducar
</VirtualHost>

#<Directory /home/portabilis/public_www/ieducar/ieducar/module>
#        AllowOverride All
#</Directory>

#<Directory /home/portabilis/public_www/test/ieducar/module>
#        AllowOverride All
#</Directory>
<Directory /home/portabilis/projects/ieducar/site/www>
        AllowOverride All
</Directory>


* <b>Recaptcha</b>  
O recaptcha é exibido na redefinição de senha e após várias tentativas de logins sem sucesso.
  * Crie uma conta para o recaptcha em http://google.com/recaptcha/admin/create  
  <b>marcando a opção para usar a chave em todos domínios</b>.   
  
  * Após criar a conta, definir no arquivo de configuração as chaves recaptcha (sem aspas)
  <pre><code>app.recaptcha.public_key  = ...
  app.recaptcha.private_key = ...</code></pre>

* <b>Mailer</b>  
Definir as configurações mailer, necessário para habilitar o envio de emails.   

### Login
Após salvar as configurações, o login pode ser feito na aplicação acessando http://ieducar.local/ com usuário e senha <b>admin</b>.

### Inicialização cluster postgresql
A cada inicialização do sistema operacional, o cluster do postgres precisará ser inicializado executando:  
```bash ~/ieducar/ieducar/scripts/db.sh start```  

Da mesma maneira, o cluster pode ser parado executando:  
```bash ~/ieducar/ieducar/scripts/db.sh stop```  

Caso o cluster não seja inicializado, o banco de dados estará offline, impedindo que a aplicação seja acessada.

* Para inicializar o cluster do banco de dados junto com o sistema operacional, basta adicionar um job, ex:

  * Primeiro abra o crontab:  
  ```crontab -e```  
    
  * Em seguida adicione ao final do arquivo esta linha:  
  ```@reboot ~/ieducar/ieducar/scripts/db.sh start```

  * Após salvar o crontab, o cluster do banco de dados deve ser automaticamente iniciado junto com sistema operacional.

--

### Pré-requisitos para o servidor de instalação
* PHP versão 5.3.x
* Conexão a internet, necessário para funcionamento do recaptcha, uma vez que este é um serviço [provido pelo Google](http://www.google.com/recaptcha).

### Pré-requisitos para acessar o i-Educar
* Conexão a internet (mesmo que o i-Educar esteja instalado em servidores na rede local), uma vez que algumas bibliotecas utilizadas pelo i-Educar, como o jQuery são obtidas do [Google CDN](https://developers.google.com/speed/libraries/) para aumentar a velocidade no carregamento de tais bibliotecas.

--
  
[Portabilis Tecnologia](http://www.portabilis.com.br/)