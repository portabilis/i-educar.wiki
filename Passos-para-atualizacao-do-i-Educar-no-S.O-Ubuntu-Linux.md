Nesta página é apresentado um passo a passo, sobre como atualizar o i-Educar no Sistema Operacional Ubuntu Linux:  

* <b>Duvidas</b> sobre a atualização devem ser enviadas para o [Fórum de suporte i-Educar](http://www.softwarepublico.gov.br/dotlrn/clubs/ieducar/forums/forum-view?forum_id=6900707)

* <b>Bugs / sugestões</b> devem ser enviadas para o [Fórum de desenvolvimento i-Educar](http://www.softwarepublico.gov.br/dotlrn/clubs/ieducar/forums/forum-view?forum_id=6900706)

--  
  
* caso você tenha clonado o i-Educar diretamente deste repositório, no terminal, execute:  
  ```$ cd ~/ieducar```  
  ```$ git pull origin master```    

* ou, caso você tenha clonado o i-Educar da versão de desenvolvimento original ([github.com/ieducar/ieducar](github.com/ieducar/ieducar)), no terminal, execute:  
  ```$ cd ~/ieducar```  
    
  (é necessário adicionar um repositório remoto apenas uma vez)  
  ```$ git remote add portabilis git://github.com/portabilis/ieducar.git```  
    
  ```$ git pull portabilis master```    

Este procedimento puxará as ultimas alterações da branch master, note que poderá ser necessário corrigir conflitos, caso você tenha alterado algum arquivo que também foi alterado recentemente.

Obs: Após atualizar o i-Educar, pode ser necessário atualizar o banco de dados, conforme migrações em /ieducar/misc/database (este procedimento ainda não foi automatizado).

--
  
[Portabilis Tecnologia](http://www.portabilis.com.br/)