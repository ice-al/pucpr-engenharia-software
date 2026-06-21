Preparado por Alice Fernanda Soldi Nardelli e equipe

Versão: 01

Data criação: 20/06/2026

<span id="_Toc344877432" class="anchor"></span>Tabela de Conteúdo

[Tabela de Conteúdo [1](#_Toc344877432)](#_Toc344877432)

[1. Contexto e modelo de desenvolvimento [2](#contexto-e-modelo-de-desenvolvimento)](#contexto-e-modelo-de-desenvolvimento)

[1.1 Contexto [2](#contexto)](#contexto)

[1.2 Modelo de desenvolvimento [2](#modelo-de-desenvolvimento)](#modelo-de-desenvolvimento)

[2. Diagrama de casos de uso [3](#diagrama-de-casos-de-uso)](#diagrama-de-casos-de-uso)

[3. Modelo de dados [4](#_Toc57464247)](#_Toc57464247)

[4. Estimativas por ponto de função [5](#estimativas-por-ponto-de-função)](#estimativas-por-ponto-de-função)

[5. Estimativa por pontos de caso de uso [6](#estimativa-por-pontos-de-caso-de-uso)](#estimativa-por-pontos-de-caso-de-uso)

[6. Regras de negócio [7](#regras-de-negócio)](#regras-de-negócio)

[7. Casos de teste [8](#casos-de-teste)](#casos-de-teste)

[8. Conclusão [11](#conclusão)](#conclusão)

# Contexto e modelo de desenvolvimento

## Contexto

A área de negócio que eu escolhi para esse projeto é uma academia esportiva, focada na gestão de treinos de musculação e cárdio. Uma característica bem marcante desse ambiente é a mudança constante de regras, já que toda hora surge um plano novo de assinatura ou a venda de produtos extras no balcão, como suplementos e whey protein.

Outra característica é a necessidade de o aluno interagir muito com o sistema, seja para agendar um treino específico pelo celular ou pra liberar a catraca na hora de entrar.

Por conta dessa rotina bem dinâmica, o sistema precisa ser validado direto com quem tá usando para garantir que as informações novas entrem no ar de forma rápida e sem quebrar o que já funciona no dia a dia da unidade.

## Modelo de desenvolvimento

O modelo de desenvolvimento escolhido para o desenvolvimento desse sistema é o **ágil**, usando principalmente o framework scrum. A grande vantagem de usar o scrum é que ele divide todo o trabalho em ciclos curtos, que chamamos de sprints, o que ajuda muito a lidar com as mudanças de regras dos planos da academia e das promoções que aparecem de uma hora para outra.

Como o planejamento é feito nesses ciclos curtos, fica muito mais fácil adaptar o sistema a essas novidades comerciais sem bagunçar o planejamento do que já estava sendo feito.

Outro ponto forte é que o time não espera meses para ver o software pronto de uma vez só, a entrega é dividida em pedaços dele já funcionando aos poucos. Isso é perfeito para conseguir testar as partes mais críticas logo de cara, como fazer o sistema conversar com o hardware da catraca física ou testar o aplicativo de agendamento de aulas com um grupo menor de alunos.

Entregando e testando por partes, conseguimos achar e arrumar qualquer bug bem rápido, garantindo que o sistema esteja rodando liso e sem travamentos antes de liberar as atualizações oficialmente para todos os clientes da academia.

# Diagrama de casos de uso

No diagrama a seguir, mostramos o escopo da aplicação com 8 casos de uso no total. Desse total, 4 são operações básicas de manutenção (as de crud) e 4 são lógicas de negócio mais específicas pra rotina do sistema da academia.

<img src="imagens/media/image1.png" style="width:4.43333in;height:4.97292in" />

<span id="_Toc57464247" class="anchor"></span>

# <img src="imagens/media/image2.png" style="width:8.1in;height:7.91042in" />Modelo de dados

# Estimativas por ponto de função

*Texto de orientação: nesta seção obrigatoriamente você deverá inserir:*

*- Tabela com a classificação e a pontuação das Funções de Dados e Funções de Transação.*

*Utilizar o Diagrama de Caso de Uso e o Modelo de Dados construídos nas Seções 2 e 3 da Fase 1 para calcular o Total de Pontos de Função Não Ajustados (PFNA). Utilize as classes para identificar as funções de dados e os Casos de Uso para identificar as funções de transação. Abaixo segue um modelo das informações que deverão ser preenchidas para chegar no cálculo do total de PFNA.*

*Atente-se para que todas as funções de dados e de transação estejam classificadas e pontuadas corretamente de acordo com o Diagrama de Caso de Uso e o Modelo de Dados. Segue tabelas com as informações que devem são preenchidas.*

| ***Função de Dados*** | ***Tipo*** | ***Nr Dados*** | ***Nr Registros*** | ***Complexidade*** | ***PFNA*** |
|-----------------------|------------|----------------|--------------------|--------------------|------------|
|                       |            |                |                    |                    |            |
|                       |            |                |                    |                    |            |
|                       |            |                |                    |                    |            |
|                       |            |                |                    |                    |            |
|                       |            |                |                    |                    |            |

| ***Função de Transação*** | ***Tipo*** | ***Nr Dados*** | ***Nr Arquivos*** | ***Complexidade*** | ***PFNA*** |
|---------------------------|------------|----------------|-------------------|--------------------|------------|
|                           |            |                |                   |                    |            |
|                           |            |                |                   |                    |            |
|                           |            |                |                   |                    |            |
|                           |            |                |                   |                    |            |
|                           |            |                |                   |                    |            |

| ***TOTAL PFNA*** |     |
|------------------|-----|

*<span class="mark">Para a entrega deste documento, é necessário que todos os textos de orientação, sejam excluídos!</span>*

# Estimativa por pontos de caso de uso

*Texto de orientação: nesta seção obrigatoriamente você deverá inserir:*

*- Tabela com a classificação e a pontuação dos Atores e Casos de Uso.*

*Utilizar também o Diagrama de Caso de Uso e o Modelo de Dados construídos nas Seções 2 e 3 da Fase 1, você irá calcular o Total de Pontos de Casos de Uso Não Ajustados (PCUNA). Utilize as classes para identificar a complexidade dos casos de uso. Abaixo segue um modelo das informações que deverão ser preenchidas para chegar no cálculo do total de PCUNA.*

*Atente-se para que as informações de Atores e de Casos de Uso estejam classificadas e pontuadas corretamente de acordo com o Diagrama de Caso de Uso e o Modelo de Dados. Segue tabelas com as informações que devem são preenchidas.*

*<span class="mark">Para a entrega deste documento, é necessário que todos os textos de orientação, sejam excluídos!</span>*

| ***Atores***                                | ***Peso*** | ***Qtde*** | ***Resultado*** |
|---------------------------------------------|------------|------------|-----------------|
| *Simples*                                   | *1*        |            |                 |
| *Médio*                                     | *2*        |            |                 |
| *Complexo*                                  | *3*        |            |                 |
| ***Pontos de Atores Não Ajustados (PANA)*** |            |            |                 |

| ***Casos de Uso***                                 | ***Peso*** | ***Qtde*** | ***Resultado*** |
|----------------------------------------------------|------------|------------|-----------------|
| *Simples*                                          | *5*        |            |                 |
| *Médio*                                            | *10*       |            |                 |
| *Complexo*                                         | *15*       |            |                 |
| ***Pontos de Casos de Uso Não Ajustados (PCUNA)*** |            |            |                 |

| ***TOTAL de Pontos de Casos de Uso Não Ajustados (TPCUNA)*** |     |
|--------------------------------------------------------------|-----|

# Regras de negócio

*Texto de orientação: nesta seção obrigatoriamente você deverá inserir:*

*- Especificação de 3 regras de negócio*

*Especificar pelos menos 3 regras de negócio relacionadas à área de negócio da sua proposta.*

*Estas regras lhe darão subsídios para você elaborar casos de testes utilizando distintos critérios. Uma boa prática para garantir qualidade no desenvolvimento de software é elaborar casos de testes antes de construir o software. Os casos de testes além de serem insumos para a automatização de testes, também guiam a construção do software focando objetivamente na especificação funcional e não funcional do software.*

*Exemplo de uma regra de negócio aplicada na área bancária:*

*Se cliente possuir valor financeiro aplicado em fundos de investimento entre R\$ 10.000,00 e R\$ 20.000,00 (inclusive), aplicar 10% de desconto na tarifa mensal.*

*Caso o valor aplicado esteja entre R\$ 20.000,01 e R\$ 50.000,00 (inclusive), aplicar 50% de desconto, e caso o valor seja superior a R\$ 50.000,00, não cobrar tarifa mensal, ou seja, o cliente tem isenção de tarifa.*

*Obs: esta especificação conta como apenas 1 regra de negócio. É necessário especificar 3 regras de negócio distintas.*

*<span class="mark">Para a entrega deste documento, é necessário que todos os textos de orientação, sejam excluídos!</span>*

# Casos de teste

*Texto de orientação: nesta seção obrigatoriamente você deverá inserir:*

*- Especificação de 3 casos de testes usando critério de Particionamento de Equivalência*

*- Especificação de 3 casos de testes usando critério de Valor Limítrofe*

*- Especificação de 3 casos de testes usando critério de Caso de Uso*

*Especificar casos de testes baseados nas regras de negócios especificadas na Seção 6 e nos casos de uso representados no Diagrama de Casos de Uso da Seção 3. A elaboração dos casos de testes seguirão distintos critérios: Particionamento de Equivalência, Análise de Valor Limítrofe e Especificação de Caso de Uso.*

- *Utilizando o critério de Particionamento de Equivalência especifique 3 casos de testes.*

*Segue um exemplo, utilizado a regra de negócio especificada, como exemplo, na Seção 6.*

| ***Caso***           | ***1***                 | ***2***                 | ***3***                 |
|----------------------|-------------------------|-------------------------|-------------------------|
| ***Entrada***        | *Valor = R\$ 15.000,00* | *Valor = R\$ 45.000,00* | *Valor = R\$ 85.000,00* |
| ***Saída esperada*** | *Desconto = 10%*        | *Desconto = 50%*        | *Desconto = 100%*       |

- *Utilizando o critério de Valor Limítrofe especifique 3 casos de testes.*

*Segue um exemplo, utilizado a regra de negócio especificada, como exemplo, na Seção 6.*

| ***Caso***           | ***1***                 | ***2***                 | ***3***                 |
|----------------------|-------------------------|-------------------------|-------------------------|
| ***Entrada***        | *Valor = R\$ 10.000,00* | *Valor = R\$ 20.000,00* | *Valor = R\$ 50.000,01* |
| ***Saída esperada*** | *Desconto = 10%*        | *Desconto = 10%*        | *Desconto = 100%*       |

- *Já em relação ao critério de Especificação de Caso de Uso, escolha um dos casos de uso do Diagrama de Casos de Uso construído na Etapa 3, este caso de uso não deve representar uma funcionalidade do tipo CRUD (operações CREATE, RECOVERY, UPDATE e DELETE envolvendo apenas uma entidade de dados). Com o caso de uso selecionado, realize a especificação do fluxo principal, exceção e alternativo. Escolha 2 fluxos distintos para elaborar 2 casos de teste.*

*Exemplo de especificação de um caso de uso relacionado à uma livraria virtual: Comprar livros*

> ***Fluxo principal***

1.  *Cliente insere palavras-chave para pesquisa de livros.*

2.  *O sistema aprsenta a lista de livros que atende às palavras-chave.*

3.  *O cliente seleciona um livro e indica a quantidade desejada.*

4.  *O sistema informa a relação de livros no pedido e o valor total do pedido.*

5.  *O cliente finaliza a compra.*

6.  *O sistema confirma a compra.*

> ***Fluxos de exceção***
>
> *E3a: O cliente indica a quantidade acima do estoque.*
>
> *E3a.1. O sistema informa a quantidade em estouqe do livro em questão.*
>
> *E3a.2. O cliente informa uma quantidade menor ou igual ao estoque.*
>
> *Avança ao passo 4 do fluxo principal.*
>
> *E5a: O cliente ainda não fez login.*
>
> *E5a.1. O cliente faz login informando nome de usuário e senha.*
>
> *E5a.2 O sistema confirma o login.*
>
> *Retorna ao passo 5 do fluxo principal.*
>
> ***Fluxos alternativos***
>
> *A5a: O cliente deseja selecionar mais livros na mesma lista.*
>
> *Retorna ao passo 3 do fluxo principal.*
>
> *A5b: O cliente deseja fazer nova pesquisa.*
>
> *Retorna ao passo 1 do fluxo principal.*
>
> *Exemplos de caso de testes que poderiam ser extraídos da especificação deste caso de uso.*

<table>
<colgroup>
<col style="width: 8%" />
<col style="width: 14%" />
<col style="width: 22%" />
<col style="width: 28%" />
<col style="width: 26%" />
</colgroup>
<thead>
<tr class="header">
<th><em><strong>Caso</strong></em></th>
<th><em><strong>Fluxo</strong></em></th>
<th><em><strong>Caminho</strong></em></th>
<th><em><strong>Como testar</strong></em></th>
<th><em><strong>Resultado</strong></em></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><em>1</em></td>
<td><em>Principal</em></td>
<td><em>1, 2, 3, 4, 5, 6</em></td>
<td><em>Com o usuário logado entrar com as palavras-chave, selecionar um livro, indicar uma quantidade disponível no estoque e finalizar a compra</em></td>
<td><em>Compra do livro com a quantidade indicada foi registrada no sistema</em></td>
</tr>
<tr class="even">
<td><em>2</em></td>
<td><em>E3a</em></td>
<td><em>1, 2, 3, E3a.1, E3a.2, 4, 5, 6</em></td>
<td><p><em>Com o usuário logado entrar com as palavras-chave, selecionar um livro, indicar uma quantidade acima do disponível no estoque.</em></p>
<p><em>Em seguida indicar uma quantidade disponível no estoque e finalizar a compra</em></p></td>
<td><p><em>O sistema informa a quantidade em estoque do livro em questão</em></p>
<p><em>Compra do livro com a quantidade indicada foi registrada no sistema</em></p></td>
</tr>
<tr class="odd">
<td><em>3</em></td>
<td><em>E5a</em></td>
<td><em>1, 2, 3, 4, 5, E5a.1, E5a.2, 6</em></td>
<td><p><em>Com um usuário não logado entrar com as palavras-chave, selecionar um livro, indicar uma quantidade disponível no estoque e finalizar a compra</em></p>
<p><em>Realizar login e finalizar a compra</em></p></td>
<td><p><em>O sistema informa que é necessário realizar login</em></p>
<p><em>Compra do livro com a quantidade indicada foi registrada no sistema</em></p></td>
</tr>
<tr class="even">
<td><em>4</em></td>
<td><em>A5a</em></td>
<td><em>1, 2, 3, 4, 5, 3, 4, 5, 6</em></td>
<td><p><em>Com o usuário logado entrar com as palavras-chave, selecionar um livro, indicar uma quantidade disponível no estoque.</em></p>
<p><em>Em seguida selecionar outro livro e indicar uma quantidade disponível no estoque e finalizar a compra</em></p></td>
<td><em>Compra dos livros com as suas respectivas quantidades indicadas foram registradas no sistema</em></td>
</tr>
<tr class="odd">
<td><em>5</em></td>
<td><em>A5b</em></td>
<td><em>1, 2, 3, 4, 5, 1, 2, 3, 4, 5, 6</em></td>
<td><p><em>Com o usuário logado entrar com as palavras-chave, selecionar um livro, indicar uma quantidade disponível no estoque.</em></p>
<p><em>Em seguida realizar nova pesquisa com outras palavras-chave, selecionar outro livro e indicar uma quantidade disponível no estoque e finalizar a compra</em></p></td>
<td><em>Compra dos livros com as suas respectivas quantidades indicadas foram registradas no sistema</em></td>
</tr>
</tbody>
</table>

*<span class="mark">Para a entrega deste documento, é necessário que todos os textos de orientação, sejam excluídos!</span>*

# Conclusão

*Escreva uma reflexão sobre o que você aprendeu com a disciplina. Segue algumas questões norteadoras para elaborar a reflexão.*

- *O que você já conhecia sobre Engenharia de Software?*

- *Quais foram os conhecimentos mais relevantes adquiridos?*

- *Agora que você conheceu um pouco mais sobre a área, qual é a importância que você dá para a aplicação destes métodos e técnicas para a melhoria da qualidade?*
