# Semana 04: Respostas

**(a) O laço aninhado completo é necessário?**

Não. Na diagonal principal, linha e coluna são iguais, então um índice basta para acessar `matriz[i][i]`. O laço aninhado visita os n² elementos e descarta a maioria com o `if` (9 visitas para somar 3). O laço único faz só n acessos, passando de O(n²) para O(n).

**(b) Por que inicializar `maior` com `valores[0]`?**

Porque `maior` começa com um valor que realmente existe no array. Se começasse com `0` e todos os números fossem negativos, nenhum seria maior que 0, e o programa mostraria 0, que nem foi digitado. `Integer.MIN_VALUE` daria o resultado correto em um array não vazio de inteiros, mas depende de um valor artificial ligado ao tipo. Com `valores[0]`, a lógica vale para qualquer conjunto de valores, desde que o array tenha ao menos um elemento.

**(c) Apoio de IA**

Alteração temporária: acessar `matriz[i][j+1]` dentro do `if`.

Mensagem de erro (o número da linha depende de como o seu arquivo está formatado):

```text
Exception in thread "main" java.lang.ArrayIndexOutOfBoundsException: Index 3 out of bounds for length 3
	at SomaDiagonalMatriz.main(SomaDiagonalMatriz.java:LINHA)
```

*Prompt utilizado:*

> Executei um programa Java que percorre uma matriz 3x3 e acessa matriz[i][j+1] quando i == j. Recebi o erro "java.lang.ArrayIndexOutOfBoundsException: Index 3 out of bounds for length 3". Explique o que essa exceção significa e por que ela ocorre nesse contexto. Não corrija o código.

*Resposta da IA (Claude):*

> A exceção `ArrayIndexOutOfBoundsException` indica que o programa tentou acessar uma posição que não existe no array. Cada linha da matriz tem comprimento 3, então os índices válidos são 0, 1 e 2. Quando i e j valem 2, a expressão j+1 resulta em 3, que está fora desse intervalo. Os acessos anteriores, matriz[0][1] e matriz[1][2], são válidos, mas pegam elementos fora da diagonal principal. O Java verifica os limites durante a execução e interrompe o programa ao encontrar o acesso inválido. O código compila porque o compilador não faz essa verificação de índice neste caso.

*A explicação relaciona a exceção com os limites de um array?*

Sim. Ela mostra que um array de tamanho `length` aceita índices de `0` a `length - 1`, e que o índice 3 ultrapassa esse limite.

Depois do teste, volte para `matriz[i][j]`.
