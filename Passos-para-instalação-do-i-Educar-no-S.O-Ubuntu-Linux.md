Nesta página é apresentado um passo a passo, sobre como instalar o i-Educar no Sistema Operacional Ubuntu Linux:  

* <b>Dúvidas</b> sobre a instalação devem ser enviadas para o [Fórum de suporte i-Educar](http://www.softwarepublico.gov.br/dotlrn/clubs/ieducar/forums/forum-view?forum_id=6900707)

* <b>Bugs / sugestões</b> devem ser enviadas para o [Fórum de desenvolvimento i-Educar](http://www.softwarepublico.gov.br/dotlrn/clubs/ieducar/forums/forum-view?forum_id=6900706)

--

### Antes de começar

Todos os passos para instalação abaixo devem ser executados logado com um usuário <b>diferente do root</b>, caso você execute os comandos logado como root o banco de dados não poderá ser iniciado.

* Caso você ainda não tenha criado um usuário, crie um executando:
```console
sudo useradd --create-home --groups sudo --shell /bin/bash ieducar
```

  E então defina a senha do usuário (não esqueça esta senha, ela será usada para logar como este usuário):  
  ```console
sudo passwd ieducar
```

  Após isto conecte-se como o novo usuário:  
  ```console
sudo su ieducar
```

### Primeiros passos

Com um usuário <b>diferente do root</b>, execute os comandos abaixo:  
```console
cd ~
```  
```console
sudo apt-get install curl
sudo apt-get install php5-curl
```  

### Instalação e configuração do ambiente de desenvolvimento
  
* Instalação apache, php e pgvm  
  ```console
curl -L https://gist.githubusercontent.com/portabilisgist/fc64c83eea6618e66b42/raw | bash
```  
  ```console
source ~/.bashrc
```  

* Instalação banco de dados postgresql 8.2 via pgvm  
  ```console
 curl -L https://gist.githubusercontent.com/portabilisgist/1f57aef6beca23cd5290/raw | bash
```  

* Clone do código fonte  
  ```console
git clone git://github.com/portabilis/ieducar.git
```    

* Instalação dos pacotes pear (dependências i-Educar)  
  ```console
bash ~/ieducar/ieducar/scripts/install_pear_packages.sh
```  

* Configuração do apache  
  ```console
curl -L https://gist.githubusercontent.com/portabilisgist/49c0c1530bdb1e273333/raw/ | bash
```  

* Configuração git  
  ```console
git config --global user.name "Seu Nome Completo"
```    
  ```console
git config --global user.email seu_email@dominio.com
```  

### Configurações finais do i-Educar  
Após instalar as dependências necessárias, restaurar o banco de dados, clonar código fonte e configurar o apache, é necessário finalizar as configurações do i-Educar, para isto, basta editar o arquivo de configurações:

```console
nano ~/ieducar/ieducar/configuration/ieducar.ini
```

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

### Migrações

Devem ser executados todos sqls dos arquivos de migrações encontrados em ~/ieducar/ieducar/misc/database/deltas/portabilis/ a partir do número 53. Isso pode ser feito através da execução do seguinte script:

```console
curl -L https://gist.githubusercontent.com/portabilisgist/640cf3311ef47947f628/raw/293dd096bd791db526a55ad5aa27d009d0c4de3c/ieducar_migracoes_apartir_53.sh | bash
```

### Inicialização cluster postgresql
A cada inicialização do sistema operacional, o cluster do postgres precisará ser inicializado executando:  
```console
bash ~/ieducar/ieducar/scripts/db.sh start
```  

Da mesma maneira, o cluster pode ser parado executando:  
```console
bash ~/ieducar/ieducar/scripts/db.sh stop
```  

Caso o cluster não seja inicializado, o banco de dados estará offline, impedindo que a aplicação seja acessada.

* Para inicializar o cluster do banco de dados junto com o sistema operacional, basta adicionar um job, ex:

  * Primeiro abra o crontab:  
  ```console
crontab -e
```  
    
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