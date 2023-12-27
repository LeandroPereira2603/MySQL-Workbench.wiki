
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

