# Welcome to the prolog wiki!

Conceitos básicos de Prolog

## Tipos básicos de dados:
<table>
  <thead>
    <tr>
      <th>Tipos</th>
      <th>Conceitos</th>
      <th>Exemplos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Variáveis</td>
      <td>Iniciadas com maiúsculas ou underscore (_). Somente underscore indica uma variável anônima.</td>
      <td>X, X1, _Variavel, _ (variável anônima)</td>
    </tr>
    <tr>
      <td>Átomos</td>
      <td>Constantes, devem ser iniciadas com minúsuclas ou qualquer sequência entre aspas simples.</td>
      <td>atomo, 'Atomo', '30'</td>
    </tr>
    <tr>
      <td>Inteiros</td>
      <td>Qualquer sequência numérica que não contenha ponto (.). Caracteres ASCII entre aspas duplas (" ") são tratados como listas de inteiros.</td>
      <td>1, 2, -3, "a" (lista de inteiros)</td>
    </tr>
    <tr>
      <td>Floats</td>
      <td>Números com um ponto (.) e seguido por pelo menos uma casa decimal.</td>
      <td>3.1, 2.0, 3. (incorreto)</td>
    </tr>
    <tr>
      <td>Listas</td>
      <td>Sequência de elementos entre [] e separados por vírgulas.</td>
      <td>[1, 2, 3, 4], [1, a, 1] (lista não homogênea)</td>
    </tr>
  </tbody>
</table>

## Fatos e Regras
Um programa em Prolog é formado por uma coleção de fatos e regras.
Em que os fatos são sempre verdadeiros, mas a regras precisam ser avaliadas.

Regras facilitam a execução de consultas e tornam o programa mais expressivo.
Regras são dividas em 'cabeça', 'pescoço' e 'corpo'.
```
cabeça(+arg) pescoço(:-) corpo(condição(+arg) conectivo(, ou ;) condição(+arg))
```
### Conectivos
Analogia à lógica de 1º ordem
```
:-  (se) implicação;
,   (e)  conjunção;
;   (;)  disjunção.
```
Craindo fatos em Prolog.
<ul>
  <li>homem(x). - x é um átomo que é um homem.</li>
  <li>genitor(x, y). - x é um átomo genitor do átomo y ou que y é gerado a partir de x.</li>
</ul>

<strong>predicados</strong> são variáveis que devem ser verdadeiras ou falsas, dependendo de seu valor.

## Conectivo AND (,)
Pode-se encadear fatos para avaliar uma regra. Por exemplo, segue os seguintes fatos:

homem(andy).
homem(drew).
genitor(andy, drew).

<ul>
<li>homem() e genitor() são chamados de <strong>funtor</strong>.</li>
<li>E a quantidade de átomos do funtor são chamados de <strong>aridade</strong>.</li>
<li>homem(andy). : functor homem de aridade um.</li>
<li>genitor(andy, drew). : funtor genitor de aridade dois.</li>
</ul>

Para perguntar se o filho de andy é um homem:
<br>
```
?- genitor(andy, X),homem(X).
true.
```

Porque os fatos diz que 'andy' é genitor de 'drew' que é homem.

## Consultas
<strong>Memória de trabalho</strong>: representa o estado do problema em um dado instante, existe enquanto uma regra estiver sendo interpretada.
<br>
<strong>Máquina de inferências</strong>: responsável pela execução das regras, por determinar quais são relevantes e escolher quais regras utilizar.
<table>
  <tbody>
    <tr>
      <td>matching</td>
      <td>Casamento das regras com os dados da Memória de Trabalho. </td>
    </tr>
    <tr>
      <td>unificação</td>
      <td>Substitui o valor de variáveis para determinar se a consulta é satisfeito pelos fatos ou regras da base.</td>
    </tr>
    <tr>
      <td>resolução</td>
      <td>Verifica se uma colsulta é consequência lógica lógica dos fatos e regras da base.</td>
    </tr>
    <tr>
      <td>recursão</td>
      <td>Regras que chamam a si mesmas para realizar demonstrações.</td>
    </tr>
    <tr>
      <td>backtracking</td>
      <td>Para checar todas as possibilidades de respostas.</td>
    </tr>
  </tbody>
</table>