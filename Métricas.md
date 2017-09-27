## Histórico de Versões 

| Data | Versão | Descrição | Autor |
|:----:|:------:|:---------:|:-----:|
|19/09/2017|0.1|Adição da estrutura do documento|Ronyell Henrique|
|19/09/2017|1.0|Adição do documento|Ronyell Henrique|


### **Métricas Objetivo 01 (Equipe do Projeto Receituário Médico (GPP/MDS))**


 * Métrica 01 _- Burndown_

| **Métrica** | _Burndown_ |
| --- | --- |
| **Objetivo de Medição** | Verificar se a equipe está trabalhando continuamente durante a _sprint_. |
| **Descrição** | O _burndown_ indica a frequência de trabalho da equipe durante a _sprint._ Analisando o _burndown_ é possível rastrear quanto trabalho resta em uma lista de pendências de sprint, entender a rapidez com que a equipe concluiu as tarefas e prever quando a equipe atingirá as metas do sprint. [81] |
| **Fórmula** | O _burndown_ é um gráfico que em sua base apresenta o tempo da _sprint_ (normalmente dias) e na vertical os pontos planejado para a _sprint._ Existe uma reta representado a quantidade de pontos até o momento. |
| **Escala** | Racional |
| **Coleta** | Responsável: Ronyell Henrique <br> Periodicidade ou Evento: A cada iteração (Semanal ou Quinzenal) |
| **Procedimento** | Utilizar gráfico _burndown_ do próprio github, através do _plugin_ zenhub. |
| **Análise** | Caso todas as histórias sejam entregues muito **antecipadamente** , isso significa que os integrantes foram subestimados e ou o esforço necessário para cada história foi estimado de forma equivocada.<br> Caso as histórias sejam entregues apenas **ao final** da _sprint_, isso significa que o esforço não foi constante durante a _sprint._ <br>Caso algumas histórias **não** sejam **entregues** até o final da _sprint_, isso significa que a estimativa foi equivocada ou não houve a aplicação dos membros para o término da tarefa.<br>É esperado que as entregas sejam **constantes** , mesmo durante uma _sprint_, portanto quanto mais coeso o gráfico mais corretamente a metodologia está sendo usada. |
| **Providência** | Se as entregas forem antecipadas se faz necessário o início de uma nova _sprint_ com um melhor planejamento do esforço necessário. Se forem entregues apenas ao final ou não entregues recomenda-se a utilização de uma agenda de pareamento para que a metodologia seja aplicada de forma mais coerente. |

 * Métrica 02 _- Velocity_

| **Métrica** | _Velocity_ |
| --- | --- |
| **Objetivo de Medição** | Verificar se a equipe tem um bom desempenho|
| **Descrição** | O _velocity_ é responsável por definir a quantidade de pontos que uma equipe consegue completar durante uma _sprint._ |
| **Fórmula** | Dado uma _sprint n_ o _velocity_ da equipe é calculado com base no histórico das _sprints_ passadas logo `velocity=1n−1∑i=0n−1PCSi`<br> Onde PCS representa a quantidade de Pontos Completos na _Sprint._ |
| **Escala** | Racional |
| **Coleta** | Responsável: Ronyell Henrique <br>Periodicidade ou Evento: A cada iteração (Semanal ou Quinzenal) |
| **Procedimento** | Verificar a quantidade de pontos entregues ao fim da sprint |
| **Análise** | O _velocity_ é apenas calculado no término da primeira _sprint,_ dessa forma, o _velocity_ inicial é a pontuação da primeira _sprint._ A partir da primeira iteração é esperado que a equipe mantenha ou aumente o _velocity._ Planejando a _sprint_ considerando o histórico do que já foi feito.<br> **Observações** :<br> Um ponto de função é representado por [A definir com a equipe]A pontuação das histórias é dada pela sequência de fibonacci (1, 2, 3, 5, 8, 13, 21, ...), esta pontuação é estimada utilizando o _planning poker_. |
| **Providência** | Diminuições abruptas do _velocity_ (-10) são consideradas erros no planejamento da _sprint_ ou erro na pontuação das histórias de usuário. Portanto, um planejamento mais adequado das _sprints_ e a tentativa de maior precisão na pontuação das histórias. |

* Métrica 03 _-_ Quadro de conhecimentos

| **Métrica** | Quadro de conhecimentos |
| --- | --- |
| **Objetivo de Medição** | Melhorar o rendimento individual de cada membro da equipe. |
| **Descrição** | Este quadro é utilizado para poder verificar o conhecimento da equipe. |
| **Fórmula** | - |
| **Escala** | Ordinal |
| **Coleta** | Responsável: João Paulo<br>Periodicidade: Ao fim de cada iteração. |
| **Procedimento** | Verificar a cada iteração se houve melhora no conhecimento de uma determinada tecnologia ou ferramenta em relação, em relação à iteração anterior. |
| **Análise** | ​Analisar a confiança de cada membro na utilização das ferramentas e tecnologias presentes no projeto.O conhecimento do membro será de acordo com um dos níveis a seguir: <br>- **Ótimo** : Tenho muita segurança em usar a tecnologia. <br>-  **Bom** : Consigo usar com facilidade na maior parte das vezes. <br>-  **Regular** : Tenho um pouco de dificuldade, mas sei me virar. <br>-  **Ruim** : Tenho dificuldade e preciso de ajuda nisso várias vezes. <br>-  **Péssimo** : Tenho muita dificuldade e sempre preciso de ajuda nisso.|
| **Providência** | Caso se verifique que o nível de conhecimento dos membros da equipe não está homogêneo em uma determinada ferramenta ou tecnologia, um treinamento sobre o mesmo deverá ser realizado para que o conhecimento seja nivelado. |

 * Métrica 04 _-_ Nível de contribuição

| **Métrica** | Nível de contribuição |
| --- | --- |
| **Objetivo de Medição** | Verificar o nível de contribuição de cada membro da equipe de desenvolvimento durante uma iteração sob o ponto de vista dos outros membros. |
| **Descrição** | O nível de contribuição é responsável por indicar o quanto um membro está contribuindo para o desenvolvimento do projeto. |
| **Fórmula** | - |
| **Escala** | Intervalar |
| **Coleta** | Responsável: Thiago <br>Periodicidade: Ao fim de cada iteração. |
| **Procedimento** | Verificar a cada iteração a quantidade de pontos atribuídas a cada membro pelos outros membros. |
| **Análise** | Analisar a contribuição dos membros para o projeto. |
| **Providência** | Caso se verifique que um membro tenha recebido uma pontuação menor ou igual  20 , deverá se verificar os motivos que levaram a isso e agir de acordo com o planejado pois a baixo deste índice considera-se que o indivíduo se esforçou pouco. |

## Métricas Objetivo 02 (Código Fonte)

* Métrica 01 - Cobertura de Testes do Código

| **Métrica** | Cobertura de Testes do Código |
| --- | --- |
| **Objetivo de Medição** | Garantir a qualidade do _software_ e a manutenibilidade do código fonte. |
| **Descrição** | Determina a porcentagem do código que foi testada. |
| **Fórmula** | Dado o código fonte, a cobertura do código é dado por: `CoberturadoCódigo=LOCQLCT` <br>Onde LOC é a quantidade de linhas de código (_Lines of Code_) e QLCT é a quantidade de linhas de código testadas. |
| **Escala** | Racional |
| **Coleta** | Responsável: Ronyell Henrique<br>Periodicidade ou Evento: A cada iteração (Semanal ou Quinzenal) |
| **Procedimento** | Submeter código fonte ao _Coveralls_ |
| **Análise** | O projeto se divide em dois momentos:<br>Release I : onde ao final da release a cobertura deve ser maior ou igual a 30%<br> - [30, 100[ - Completo <br> - [0, 30[ - Incompleto <br>Release II: onde ao final da release a cobertura deve ser maior ou igual a 90%<br> - [90, 100[ - Completo<br> - [0, 90[ - Incompleto |
| **Providência** | Caso a situação se encontre incompleta o deverá ser feito atividades de refatoração de código para que esse objetivo seja alcançado. No entanto, para o cumprimento desse objetivo é indicado que o código desenvolvido só seja integrado caso o código referente tenha sido testado.   |

 * Métrica 02 - Duplicação de Código

| **Métrica** | Duplicação de Código |
| --- | --- |
| **Objetivo de Medição** | Melhorar o nível de redundância de código em um arquivo e, consequentemente, a possibilidade de reuso do código. |
| **Descrição** | A duplicação de código é a repetição de uma determinada parte de código. |
| **Fórmula** | O _code climate_ utiliza árvore sintática abstrata (AST) para definir se o código está ou não duplicado. Ao procurar duplicação, cada nó em cada AST é comparado a qualquer outro nó nos ASTs analisados. Os nós têm a mesma estrutura se eles tiverem o mesmo tipo um do outro, e se todos os seus sub-nós também tiverem a mesma estrutura.[89] |
| **Escala** | Razão |
| **Coleta** | Responsável: Ronyell Henrique <br>Periodicidade ou Evento: A cada iteração (Semanal ou Quinzenal) |
| **Procedimento** | Submeter código fonte a ferramenta Code Climate |
| **Análise** | Se MC > 32 - Código Duplicado<br>Se MC <= 32 - Código Não Duplicado |
| **Providência** | Caso o código esteja duplicado, deve-se refatorar o código fonte seguindo o princípio  _Do not Repeat Yourself_ (DRY). "Todo conhecimento deve ter uma representação única, inequívoca e autêntica dentro de um sistema"[89] |

 * Métrica 03 - Número de métodos de uma classe (_Number of Local Methods_)

| **Métrica** | Número de métodos de uma classe (NLM) |
| --- | --- |
| **Objetivo de Medição** | Melhorar a manutenibilidade do código fonte, deixando as classes mais atômicas possível |
| **Descrição** |Mede o número de métodos de uma determinada classe. Ela indica o potencial reuso da classe [80]. Uma classe não deve ser composta por um número excessivo de métodos, isso aumenta a complexidade do código. |
| **Fórmula** | O número de métodos de uma classe é feito de forma absoluta, portanto existe apenas uma forma de fazê-lo: contando a quantidade de métodos de uma determinada classe. |
| **Escala** | Absoluta |
| **Coleta** | Responsável: Ronyell Henrique <br>Periodicidade ou Evento: A cada iteração (Semanal ou Quinzenal) |
| **Procedimento** | Submeter código fonte a ferramenta Sonar/SourceMeter |
| **Análise** |  <ul> <li> [0, 10[ - Excelente </li> <li>[10, 17[ - Bom </li><li> [17, 27[ - Regular</li> <li> [27, ∞[ - Preocupante</li> </ul>|
| **Providência** | Caso a classe se encontre nas faixas de regular ou preocupante deve-se tentar diminuir a quantidade de métodos da classe em questão, através do princípio da responsabilidade única. Portanto, como a classe apresenta muitas responsabilidades esta deve ser refatorada, por exemplo, com a criação de outras classes.|

 * Métrica 04 - Linhas de código por classe (_Lines Of Code_)

| **Métrica** | Linhas de código por classe (LOC) |
| --- | --- |
| **Objetivo de Medição** | Melhorar a manutenibilidade do código fonte, deixando as classes com menos responsabilidades. |
| **Descrição** |Quando uma classe cresce demais tende a agregar muitas responsabilidades e, inevitavelmente, torna-se mais difícil de entender e, portanto, de manter.  |
| **Fórmula** | Dada uma classe, a quantidade de linhas de código de um arquivo é feito a partir da contagem de linhas do arquivo. Comentários e linhas em branco são desconsideradas para base de cálculo. |
| **Escala** | Absoluta |
| **Coleta** | Responsável: Ronyell Henrique <br>Periodicidade ou Evento: A cada iteração (Semanal ou Quinzenal) |
| **Procedimento** | Submeter código fonte a ferramenta Sonar/SourceMeter |
| **Análise** | <ul> <li> [0, 100[ - Excelente </li> <li>[100, 150[ - Bom </li><li> [150, 200[ - Regular</li> <li> [200, ∞[ - Preocupante</li> </ul> |
| **Providência** | Acima de um limite específico (150), é aconselhável que o refatore em pequenos fragmentos de código que se concentrem em tarefas bem definidas. Essas classes menores não só serão mais fáceis de entender, mas também serão mais fáceis de testar.|

* Métrica 05 - Densidade de comentários (_Comment Density_)

| **Métrica** | Densidade de comentários (CD) |
| --- | --- |
| **Objetivo de Medição** | Melhorar a manutenibilidade do código fonte, deixando o código mais legível. |
| **Descrição** | O código também é um documento do projeto, portanto, deve ser legível. Considerando que a linguagem é de tipagem dinâmica os comentários são muito importantes para o entendimento do mesmo. |
| **Fórmula** |A densidade de comentários de uma classe é dada pela seguinte fórmula: `CD = QTC/LOC`, Onde QTC é a quantidade  de comentários por classe e o LOC é a quantidade de linhas da classe. A quantidade geral de densidade de linhas de código é feito da seguinte forma: `∑QTC/∑LOC`   |
| **Escala** |Racional |
| **Coleta** | Responsável: Ronyell Henrique <br>Periodicidade ou Evento: A cada iteração (Semanal ou Quinzenal) |
| **Procedimento** | Submeter código fonte a ferramenta Sonar/SourceMeter |
| **Análise** | <ul> <li> [20, 35[ - Excelente </li> <li>[10, 20[ - Regular </li><li> [0, 10[ - Preocupante (Poucos Comentários)</li> <li> [35, 100] - Preocupante (Muitos Comentários)</li> </ul>  |
| **Providência** | Caso os a densidade de código esteja em nível preocupante: <ul> <li>Preocupante (Poucos Comentários) - Refatorar o código e definir a aceitação das funcionalidades apenas se o código estiver bem documentado.</li> <li>Preocupante (Muitos Comentários) - Refatorar o código e retirar do código comentários desnecessários.</li></ul>|

* Métrica 06 - Média de linhas de código por método (_Average Method Lines Of Code_)

| **Métrica** | Média de linhas de código por método (AMLOC) |
| --- | --- |
| **Objetivo de Medição** | Melhorar a manutenibilidade do código fonte, deixando os métodos o mais atômicos possível. |
| **Descrição** | Mede a quantidade de linhas de código por método, indica se o código está bem distribuído em métodos É preferível ter muitas operações pequenas e de fácil entendimento (métodos mais atômicos e entendíveis) que poucas operações grandes e complexas (métodos mais complexos e densos). |
| **Fórmula** |  Dada uma classe, é calculado o AMLOC dessa classe da seguinte forma:                                 `(1/n)∑LOC(métodoi)`, onde n é a quantidade de métodos da classe, LOC é quantidade de linhas do método em questão.|
| **Escala** |Racional |
| **Coleta** | Responsável: Ronyell Henrique <br>Periodicidade ou Evento: A cada iteração (Semanal ou Quinzenal) |
| **Procedimento** | Submeter código fonte a ferramenta Sonar/SourceMeter |
| **Análise** | <ul> <li> [0, 8[ - Excelente </li> <li>[8, 19[ - Bom </li><li> [19, 37[ - Regular</li> <li> [37, ∞[ - Preocupante</li> </ul>  |
| **Providência** | Caso seja indicado um número de linhas de um método seja considerado regular ou acima deste , o mesmo deverá ser dividido em N funções atómicas para que o mesmo alcance o nível Excelente ou Bom.|

* Métrica 07- Média da complexidade ciclomática dos métodos (_Average McCabe’s Cyclomatic Complexity_)

| **Métrica** | Média da complexidade ciclomática dos métodos(AMCC) |
| --- | --- |
| **Objetivo de Medição** |Melhorar a complexidade do código, o tornando mais manutenível.  |
| **Descrição** | Complexidade ciclomática é o número de caminhos independentes que um software pode seguir em sua execução, calculado a partir da representação em grafo das estruturas de controle. O ACCM é dado pela média da complexidade ciclomática dos métodos de uma classe. |
| **Fórmula** |  Dado um grafo de fluxo que representa o método: `MCC = E- N+2`. Onde, MCC é a complexidade ciclomática do método, E é o número de arestas e N é o número de nós do grafo G. Diante disso, a média da complexidade ciclomática dos métodos de uma classe é dada por:  `ACCM = (1/n) ∑CC(Métodoi)`. Onde n é quantidade de métodos da classe e i representa cada um dos métodos.|
| **Escala** |Racional |
| **Coleta** | Responsável: Ronyell Henrique <br>Periodicidade ou Evento: A cada iteração (Semanal ou Quinzenal) |
| **Procedimento** | Submeter código fonte a ferramenta Sonar/SourceMeter |
| **Análise** | <ul> <li>[0, 3[ - Excelente </li> <li>[3, 5[ - Bom </li><li> [5, 7[ - Regular </li> <li> [7, ∞[ - Preocupante</li> </ul>  |
| **Providência** | Caso a classe se encontre nas faixas de regular ou preocupante deve-se refatorar os métodos responsáveis por essa complexidade, na tentativa de o dividir em outros métodos, dando menos responsabilidade e evitando o uso de grandes estruturas de decisão.|

 * Métrica 08 - Linhas de código por classe (_Lines Of Code_)

| **Métrica** | Linhas de código por classe (LOC) |
| --- | --- |
| **Objetivo de Medição** | Melhorar a manutenibilidade do código fonte, deixando as classes com menos responsabilidades. |
| **Descrição** |Quando uma classe cresce demais tende a agregar muitas responsabilidades e, inevitavelmente, torna-se mais difícil de entender e, portanto, de manter.  |
| **Fórmula** | Dada uma classe, a quantidade de linhas de código de um arquivo é feito a partir da contagem de linhas do arquivo. Comentários e linhas em branco são desconsideradas para base de cálculo. |
| **Escala** | Absoluta |
| **Coleta** | Responsável: Ronyell Henrique <br>Periodicidade ou Evento: A cada iteração (Semanal ou Quinzenal) |
| **Procedimento** | Submeter código fonte a ferramenta Sonar/SourceMeter |
| **Análise** | <ul> <li> [0, 100[ - Excelente </li> <li>[100, 150[ - Bom </li><li> [150, 200[ - Regular</li> <li> [200, ∞[ - Preocupante</li> </ul> |
| **Providência** | Acima de um limite específico (150), é aconselhável que o refatore em pequenos fragmentos de código que se concentrem em tarefas bem definidas. Essas classes menores não só serão mais fáceis de entender, mas também serão mais fáceis de testar.|


REFERÊNCIAS

> SARAIVA, A. V. Utilização da abordagem Goal-Question-Metrics (GQM) na elaboração e execução de planos de avaliação de usabilidade de software: Um estudo empírico sobre software agropecuário. 2006. 110 p. Dissertação (Mestrado em Ciência da Computação) – Faculdade de Ciências Exatas e da Natureza, Universidade Metodista de Piracicaba, São Paulo. Páginas 21 - 25.

> Gresse von Wangenheim, Christiane & Hoisl, Barbara & Rombach, Dieter. A Process Model for GQM-Based Measurement. 1995 p 229

> [https://msdn.microsoft.com/pt-br/library/ff731588.aspx](https://msdn.microsoft.com/pt-br/library/ff731588.aspx)

> [https://docs.codeclimate.com/v1.0/docs/cyclomatic-complexity](https://docs.codeclimate.com/v1.0/docs/cyclomatic-complexity)

> [79] http://www.teses.usp.br/teses/disponiveis/45/45134/tde-25092013-142158/pt-br.php