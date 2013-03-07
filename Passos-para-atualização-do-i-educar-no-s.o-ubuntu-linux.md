Nesta página é apresentado um passo a passo, sobre como atualizar o i-Educar no Sistema Operacional Ubuntu Linux:  

Uma vez que você tenha instalado o i-Educar seguindo as [instruções de instalação](http://goo.gl/thhmv), no terminal, execute:  
```cd ~/ieducar```  
```git pull origin master```    

* Este procedimento puxará as ultimas alterações da branch master.
* Note que <b>poderá ser necessário corrigir eventuais conflitos</b>, caso você tenha alterado algum arquivo, que tambem tenha sido alterado pelos últimos commits.
* Note que <b>poderá ser necessário atualizar o banco de dados</b>, caso novas migrações tenham sido adicionadas em /ieducar/misc/database/deltas/portabilis (este procedimento ainda não foi automatizado).

--
  
[Portabilis Tecnologia](http://www.portabilis.com.br/)