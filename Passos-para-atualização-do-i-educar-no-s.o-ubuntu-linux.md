Nesta página é apresentado um passo a passo, sobre como atualizar o i-Educar no Sistema Operacional Ubuntu Linux:  

### Requisitos para atualização
* Conhecimento da ferramenta de versionamento [git](http://git-scm.com/)
* Instalação do i-Educar conforme [instruções de instalação](http://goo.gl/thhmv).

### Passos para atualização
Logado no terminal com o usuário criado (<b>diferente do root</b>), execute:  
```cd ~/ieducar```  
```git pull origin master```    

* Este procedimento puxará as ultimas alterações da branch master.
* Note que <b>poderá ser necessário corrigir eventuais conflitos</b>, caso você tenha alterado algum arquivo, que tambem tenha sido alterado pelos últimos commits.
* Note que <b>poderá ser necessário atualizar o banco de dados</b>, caso novas migrações tenham sido adicionadas em /ieducar/misc/database/deltas/portabilis (este procedimento ainda não foi automatizado).

--
  
[Portabilis Tecnologia](http://www.portabilis.com.br/)