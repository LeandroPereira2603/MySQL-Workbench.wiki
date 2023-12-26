# Comando WHERE 
<p> Serve para filtrar dados  </p>

1. Mostra apenas os produtos com preços iguais ou maiores que R$:1,000

 <b> SELECT <b/> * <br>
 <b> FROM <b/> produtos <br>
 <b> WHERE <b/> Preco_Unit = 3100;

2. Mostra apenas os produtos da marca DELL

 <b> SELECT <b/> * <br>
 <b> FROM <b/> produtos <br>
 <b> WHERE <b/> Marca_Produto = 'DELL';

3. Mostra apenas OS PEDIDOS FEITOS NO DIA 03/01/2019,colocar no formato americano 

 <b> SELECT <b/> * <br>
 <b> FROM <b/> pedidos <br>
 <b> WHERE <b/> Data_Vendas = '2019-01-03';


4. Mostra apenas OS clientess Solteiroa do sexo masculino  


 <b> SELECT <b/> * <br>
 <b> FROM <b/> clientes <br>
 <b> WHERE <b/> Estado_Civil = 's' AND sexo = 'M' ;

5. Mostra apenas OS produtos da marca Dell ou Samsung 


 <b> SELECT <b/> * <br>
 <b> FROM <b/> produtos <br>
 <b> WHERE <b/> Marca_Produto = 'DELL' OR Marca_Produto = 'Samsung' ;

