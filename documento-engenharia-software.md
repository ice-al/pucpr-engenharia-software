**Aplicação prática de métodos e de técnicas de Engenharia de Software**

Para

**Academia Esportiva**

Preparado por:

Alice Fernanda Soldi Nardelli e equipe

Versão: 01

Data de criação: 20/06/2026

# 1. Contexto e modelo de desenvolvimento

## 1.1 Contexto

A área de negócio escolhida para esse projeto é uma academia esportiva, focada na gestão de treinos de musculação e cardio. Uma característica bem marcante desse ambiente é a mudança constante de regras, já que toda hora surge um plano novo de assinatura ou a venda de produtos extras no balcão, como suplementos e whey protein.

Outra característica é a necessidade de o aluno interagir muito com o sistema, seja para agendar um treino específico pelo celular ou para liberar a catraca na hora de entrar.

Por conta dessa rotina bem dinâmica, o sistema precisa ser validado diretamente com quem está usando para garantir que as informações novas entrem no ar de forma rápida e sem quebrar o que já funciona no dia a dia da unidade.

## 1.2 Modelo de desenvolvimento

O modelo de desenvolvimento escolhido para o desenvolvimento desse sistema é o ágil, usando principalmente o framework Scrum. A grande vantagem de usar o Scrum é que ele divide todo o trabalho em ciclos curtos, chamados de sprints, o que ajuda muito a lidar com as mudanças de regras dos planos da academia e das promoções que aparecem de uma hora para outra.

Como o planejamento é feito nesses ciclos curtos, fica muito mais fácil adaptar o sistema a essas novidades comerciais sem desorganizar o que já estava sendo desenvolvido.

Outro ponto forte é que o time não espera meses para ver o software pronto de uma vez só — a entrega é dividida em partes já funcionando. Isso é ideal para testar as partes mais críticas logo de cara, como a integração com o hardware da catraca física ou o aplicativo de agendamento de aulas com um grupo menor de alunos. Entregando e testando por partes, é possível identificar e corrigir qualquer falha com rapidez, garantindo que o sistema esteja estável antes de cada atualização ser liberada para todos os clientes da academia.

# 2. Diagrama de Casos de Uso

O sistema de gestão da academia foi modelado com 8 casos de uso no total. Desse total, 4 representam operações de manutenção de cadastro (CRUD) e 4 representam funcionalidades de negócio específicas da rotina da academia:

**Atores do sistema:**

- Aluno: utiliza o aplicativo para agendar aulas e a catraca para registrar entradas.

- Recepcionista: realiza matrículas, gerencia planos e registra vendas de produtos.

- Personal Trainer: gerencia treinos e exercícios dos alunos.

- Sistema de Catraca (ator externo): hardware integrado via API para controle de acesso.

**Casos de uso:**

- UC01 – Manter Aluno (CRUD)

- UC02 – Manter Plano (CRUD)

- UC03 – Manter Treino (CRUD)

- UC04 – Manter Produto (CRUD)

- UC05 – Registrar Matrícula

- UC06 – Registrar Entrada via Catraca

- UC07 – Agendar Aula

- UC08 – Registrar Venda de Produto

Nota: O diagrama UML de casos de uso deverá ser inserido nesta seção conforme elaborado na ferramenta de modelagem utilizada (ex: Astah, Lucidchart, draw.io).

# 3. Modelo de Dados

O modelo de dados foi elaborado com 7 entidades distintas, aderentes aos casos de uso representados no Diagrama de Casos de Uso:

- Aluno (id_aluno, nome, cpf, data_nascimento, telefone, email, data_cadastro)

- Plano (id_plano, nome_plano, valor_mensal, duracao_dias, descricao)

- Matrícula (id_matricula, id_aluno, id_plano, data_inicio, data_fim, status)

- Treino (id_treino, id_aluno, id_personal, nome_treino, objetivo, data_criacao)

- Exercício (id_exercicio, id_treino, nome_exercicio, series, repeticoes, carga_kg, observacao)

- Produto (id_produto, nome_produto, categoria, preco_unitario, estoque_atual)

- Venda (id_venda, id_aluno, id_produto, quantidade, valor_total, data_venda)

Nota: O diagrama de classes ou modelo lógico/físico deverá ser inserido nesta seção conforme elaborado na ferramenta de modelagem utilizada.

# 4. Estimativas por Ponto de Função

A técnica de Análise de Pontos de Função (APF) foi aplicada com base no Diagrama de Casos de Uso (Seção 2) e no Modelo de Dados (Seção 3). As entidades do modelo foram classificadas como Arquivos Lógicos Internos (ILF) e os casos de uso foram analisados como Funções de Transação (Entradas Externas – EE e Consultas Externas – CE).

**Funções de Dados:**

|                            |          |              |                  |                  |          |
|----------------------------|----------|--------------|------------------|------------------|----------|
| **Função de Dados**        | **Tipo** | **Nº Dados** | **Nº Registros** | **Complexidade** | **PFNA** |
| Aluno                      | ILF      | 10           | 1                | Baixa            | 7        |
| Plano                      | ILF      | 6            | 1                | Baixa            | 7        |
| Matrícula                  | ILF      | 5            | 2                | Baixa            | 7        |
| Treino                     | ILF      | 7            | 2                | Média            | 10       |
| Exercício                  | ILF      | 8            | 2                | Média            | 10       |
| Produto                    | ILF      | 6            | 1                | Baixa            | 7        |
| Venda                      | ILF      | 5            | 2                | Baixa            | 7        |
| **TOTAL Funções de Dados** |          |              |                  |                  | **55**   |

**Funções de Transação:**

|                                |          |              |                 |                  |          |
|--------------------------------|----------|--------------|-----------------|------------------|----------|
| **Função de Transação**        | **Tipo** | **Nº Dados** | **Nº Arquivos** | **Complexidade** | **PFNA** |
| Manter Aluno                   | EE       | 10           | 2               | Média            | 4        |
| Manter Aluno (Consulta)        | CE       | 10           | 1               | Baixa            | 3        |
| Manter Plano                   | EE       | 6            | 1               | Baixa            | 3        |
| Manter Plano (Consulta)        | CE       | 6            | 1               | Baixa            | 3        |
| Manter Treino                  | EE       | 7            | 2               | Média            | 4        |
| Manter Produto                 | EE       | 6            | 1               | Baixa            | 3        |
| Registrar Matrícula            | EE       | 8            | 3               | Alta             | 6        |
| Registrar Entrada (Catraca)    | EE       | 4            | 2               | Baixa            | 3        |
| Agendar Aula                   | EE       | 6            | 2               | Média            | 4        |
| Registrar Venda de Produto     | EE       | 7            | 2               | Média            | 4        |
| **TOTAL Funções de Transação** |          |              |                 |                  | **37**   |

|                                                    |        |
|----------------------------------------------------|--------|
| **TOTAL DE PONTOS DE FUNÇÃO NÃO AJUSTADOS (PFNA)** | **92** |

O total de 92 Pontos de Função Não Ajustados (PFNA) indica um projeto de porte médio. Considerando uma produtividade média de 8 horas por ponto de função, estima-se um esforço de aproximadamente 736 horas efetivas de desenvolvimento, sujeito a ajuste pelos fatores técnicos e ambientais do projeto.

# 5. Estimativa por Pontos de Caso de Uso

A técnica de Pontos de Caso de Uso (PCU) foi aplicada com base nos atores e casos de uso do Diagrama da Seção 2. Os atores foram classificados segundo sua complexidade de interação com o sistema, e os casos de uso foram classificados de acordo com o número de transações envolvidas.

**Classificação dos Atores:**

|                                                 |          |          |               |
|-------------------------------------------------|----------|----------|---------------|
| **Atores**                                      | **Peso** | **Qtde** | **Resultado** |
| Simples (sistema externo via API – ex: catraca) | 1        | 1        | 1             |
| Médio (usuário via interface gráfica web/app)   | 2        | 2        | 4             |
| Complexo                                        | 3        | 0        | 0             |
| **Pontos de Atores Não Ajustados (PANA)**       |          |          | **5**         |

**Classificação dos Casos de Uso:**

|                                                                           |          |          |               |
|---------------------------------------------------------------------------|----------|----------|---------------|
| **Casos de Uso**                                                          | **Peso** | **Qtde** | **Resultado** |
| Simples (CRUD: Manter Aluno, Manter Plano, Manter Treino, Manter Produto) | 5        | 4        | 20            |
| Médio (Registrar Matrícula, Agendar Aula, Registrar Venda de Produto)     | 10       | 3        | 30            |
| Complexo (Registrar Entrada via Catraca – integração hardware)            | 15       | 1        | 15            |
| **Pontos de Casos de Uso Não Ajustados (PCUNA)**                          |          |          | **65**        |

|                                                            |        |
|------------------------------------------------------------|--------|
| **TOTAL DE PONTOS DE CASOS DE USO NÃO AJUSTADOS (TPCUNA)** | **70** |

O TPCUNA de 70 pontos indica um projeto de complexidade moderada. Aplicando o fator de produtividade padrão de 20 horas por ponto de caso de uso (para equipe com experiência média), estima-se um esforço de aproximadamente 1.400 horas. Esse valor pode ser ajustado com base nos Fatores de Complexidade Técnica (TCF) e nos Fatores Ambientais (EF) após levantamento detalhado junto à equipe.

# 6. Regras de Negócio

Foram especificadas três regras de negócio relacionadas ao sistema de gestão da academia esportiva, que servirão como base para a elaboração dos casos de teste na Seção 7.

**Regra de Negócio 1 – Desconto por Frequência na Renovação de Plano**

Se o aluno registrou presença na academia entre 1 e 15 dias no mês corrente, não haverá desconto na renovação do plano. Caso o aluno tenha frequentado entre 16 e 25 dias, será aplicado desconto de 10% no valor da mensalidade. Se a frequência for superior a 25 dias, o desconto na renovação será de 20%.

**Regra de Negócio 2 – Controle de Vagas no Agendamento de Aulas**

Cada aula coletiva cadastrada no sistema possui uma capacidade máxima de alunos. O agendamento de uma aula só será permitido se a quantidade de inscrições confirmadas for inferior à capacidade máxima definida para aquela turma. Caso a capacidade máxima já tenha sido atingida, o sistema deverá bloquear o agendamento e exibir a mensagem 'Aula sem vagas disponíveis', retornando o aluno para a listagem de aulas.

**Regra de Negócio 3 – Controle de Estoque na Venda de Produtos**

A venda de um produto (suplemento, whey protein etc.) somente poderá ser registrada se a quantidade solicitada for menor ou igual ao estoque disponível daquele produto no momento da venda. Caso a quantidade solicitada seja superior ao estoque atual, o sistema deverá bloquear a operação e exibir a mensagem 'Estoque insuficiente para a quantidade solicitada', impedindo a conclusão da venda até que a quantidade seja ajustada ou o estoque seja reposto.

# 7. Casos de Teste

Os casos de teste foram especificados com base nas regras de negócio definidas na Seção 6 e nos casos de uso representados no Diagrama da Seção 2, utilizando três critérios distintos.

## 7.1 Particionamento de Equivalência

Baseado na Regra de Negócio 1 (Desconto por Frequência na Renovação de Plano). As partições de equivalência foram: dias entre 1 e 15 (sem desconto), entre 16 e 25 (10% de desconto) e acima de 25 (20% de desconto).

|                    |                                |                                  |                                |
|--------------------|--------------------------------|----------------------------------|--------------------------------|
| **Caso**           | **1**                          | **2**                            | **3**                          |
| **Entrada**        | Dias de uso = 5 (entre 1 e 15) | Dias de uso = 20 (entre 16 e 25) | Dias de uso = 30 (acima de 25) |
| **Saída esperada** | Desconto = 0% na renovação     | Desconto = 10% na renovação      | Desconto = 20% na renovação    |

## 7.2 Análise de Valor Limítrofe

Baseado na Regra de Negócio 1 (Desconto por Frequência na Renovação de Plano). Foram testados os valores nos limites das faixas para garantir a correta aplicação das fronteiras.

|                    |                                                |                                                |                                                |
|--------------------|------------------------------------------------|------------------------------------------------|------------------------------------------------|
| **Caso**           | **1**                                          | **2**                                          | **3**                                          |
| **Entrada**        | Dias de uso = 15 (limite superior da 1ª faixa) | Dias de uso = 16 (limite inferior da 2ª faixa) | Dias de uso = 25 (limite superior da 2ª faixa) |
| **Saída esperada** | Desconto = 0%                                  | Desconto = 10%                                 | Desconto = 10%                                 |

## 7.3 Especificação de Caso de Uso – Agendar Aula (UC07)

O caso de uso UC07 – Agendar Aula foi selecionado por representar uma funcionalidade de negócio (não CRUD) com interação direta do aluno e múltiplos fluxos possíveis.

**Fluxo Principal:**

- 1\. O aluno acessa o aplicativo e navega até a agenda de aulas.

- 2\. O sistema exibe as aulas disponíveis com data, horário e vagas restantes.

- 3\. O aluno seleciona a aula desejada.

- 4\. O sistema verifica a disponibilidade de vagas.

- 5\. O aluno confirma o agendamento.

- 6\. O sistema registra o agendamento e exibe confirmação.

**Fluxo de Exceção E4a – Aula sem vagas:**

- E4a.1. O sistema identifica que a aula selecionada está com capacidade máxima atingida.

- E4a.2. O sistema exibe a mensagem 'Aula sem vagas disponíveis' e retorna à listagem de aulas.

**Fluxo de Exceção E5a – Aluno não logado:**

- E5a.1. O sistema detecta que o aluno não está autenticado e redireciona para a tela de login.

- E5a.2. O aluno informa e-mail e senha; o sistema confirma a autenticação.

- Retorna ao passo 5 do fluxo principal.

**Casos de Teste – UC07 Agendar Aula:**

|          |                        |                                |                                                                                                                      |                                                                                    |
|----------|------------------------|--------------------------------|----------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------|
| **Caso** | **Fluxo**              | **Caminho**                    | **Como testar**                                                                                                      | **Resultado**                                                                      |
| 1        | Principal              | 1, 2, 3, 4, 5, 6               | Com o aluno logado no app, selecionar uma aula disponível no calendário, confirmar o agendamento.                    | Agendamento registrado; aluno recebe confirmação e aula aparece em sua agenda.     |
| 2        | E4a – Aula sem vagas   | 1, 2, 3, E4a.1, E4a.2, 4, 5, 6 | Com o aluno logado, selecionar uma aula que já está com capacidade máxima atingida e tentar confirmar.               | Sistema exibe mensagem 'Aula sem vagas disponíveis' e retorna à listagem de aulas. |
| 3        | E5a – Aluno não logado | 1, 2, 3, 4, E5a.1, E5a.2, 5, 6 | Sem login ativo, tentar agendar uma aula. O sistema solicita autenticação. Realizar login e finalizar o agendamento. | Sistema exige login, autentica o aluno e confirma o agendamento com sucesso.       |

# 8. Conclusão

Antes de iniciar esta disciplina, meu contato com Engenharia de Software era bastante superficial, restrito ao conceito de que existiam métodos para organizar o desenvolvimento de sistemas, sem, contudo, compreender a profundidade ou a aplicação prática dessas técnicas.

Ao longo do projeto, os conhecimentos mais relevantes que adquiri foram a aplicação das técnicas de estimativa — especialmente os Pontos de Função e os Pontos de Caso de Uso. Perceber que é possível estimar com critério o esforço, o custo e o tempo de um projeto antes mesmo de escrever uma linha de código foi uma mudança significativa na minha forma de enxergar o desenvolvimento de software.

A modelagem de casos de uso e o modelo de dados também foram aprendizados essenciais: aprendi que representar o escopo com clareza é o que permite que toda a equipe — desenvolvedores, testadores e gestores — trabalhe a partir de uma mesma compreensão do sistema.

Por fim, a especificação de casos de teste com critérios formais como Particionamento de Equivalência e Valor Limítrofe me mostrou que a qualidade não é algo que se verifica no final do projeto, mas sim algo que se planeja desde as etapas mais iniciais da concepção do software.

Agora que conheço esses métodos e técnicas, entendo que a sua aplicação é indispensável para reduzir retrabalho, controlar riscos e garantir que o produto entregue atenda de fato às necessidades do cliente. A Engenharia de Software deixou de ser para mim um conjunto de formalidades e passou a ser uma aliada concreta na construção de soluções com mais qualidade e previsibilidade.
