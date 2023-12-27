
## AS

vai NOMEAR

`SELECT ID_Cliente AS 'ID do cliente', Nome AS 'Nome de cliente ' , Data_Nascimento AS 'Data de nascimento ' , Email AS 'E-mail de clientes', FROM clientes;`


## FROM
 SELECT * FROM pedido ;

Este comando vai apontar qual a tabela a se referir

## LIMITE

<p> selecionar as cinco primeiras linhas  </p>

<b>SELECT FROM </b> cliente <br>
<b>LIMITE</b>  5;

## ORDER BY 

<P> Selecionar todas as linhas de tabela produtos ,mas ordenado pela coluna preco_unit </p>

<b> SELECT </B> * <B> FROM </b> PRODUTOS <BR>
<B> ORDER BY </B> Preco_unit <b> DESC</B>;

## SELECT 

1.  <p>  Este comando vai selecionar toda a tabela , ou seja todas as colunas  e linhas. </p>

       `SELECT * FROM tabela;`
 

2. <p>Irá Selecionar apenas algumas colunas da tabela cliente </p>

      `SELECT ID_Cliente, Nome , 
      Data_Nascimento , Email FROM 
       clientes;`

3. <p> Desta forma fica visualmente melhor     </p>

        SELECT ID_Cliente, <br>
        Nome , <br>
        Data_Nascimento ,<br>
        Email<br>
        FROM clientes;

## WHERE 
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

  ## Nomenclaturas em gerais
 
   **DDL**

  <p> Linguagem de definição , criar tabela alterar tabela, estrutura de banco de dados </p>

  **DML**

  <p> excluir dados , manipular dados </P>

   **DQL**

  <p> Solicitaçôes select </p>

   **DCL** 

  <p> Controle que tipo de comando ele vai utilizar </P>

   **DCL**

  <p> controle que ousuario vai ter controle </p>

 **DTL**

  <P> durabilidade consistencia isolamento atomicidade </p>

## Comandos para o terminal 

  **describle pessoas**
   <p> serve para mostrar as informaçôes do tipo e os nomes da tabela </p>

  **show database**
   <p> mostra todos os bancos de dados </p>

  **use cadastro**
   <p> vai selecionar o banco de dados cadastro  que </p>

  **status**
  <p> mmostra qual e o banco de dados que  esta sendo formatado </p>
   
  **show table**
  <p> mostra a tabela </p>
