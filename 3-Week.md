26/3-30/3  
Criado programa para transferir os valores das bases de dados locais para a base de dados central. O programa não aparenta ter falhas mas pode ser otimizado. Otimizar a eliminação dos valores nas bases de dados locais que vão criar warnings na transferência dos valores (não é crítico mas também não é boa política). De momento o programa tem uma pausa para evitar o spam de queries repetidas, esta situação pode também ser otimizada.  
Bug:  
* Os valores criados pelo simulador por vezes falham, não é crítico mas é importante os valores serem conhecidos para testar a eficácia do programa de transferência de valores e das análises realizadas  

Minor Bugs: 1