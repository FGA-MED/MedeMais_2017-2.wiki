### Histórico de Versões 

| Data | Versão | Descrição | Autor |
|:----:|:------:|:---------:|:-----:|
|19/09/2017|0.1| Ferramentas para as métricas de equipe e Cobertura de Código | Iasmin Mendes |
|19/09/2017|0.1| Ferramentas para as métricas de Nível de Contribuição, Complexidade Ciclomática e Duplicação de Código | Iasmin Mendes |

# Ferramentas

<p align='justfy'>Esta sessão abordará a descrição das ferramentas que serão aplicadas durante o processo de medição, avaliando diferentes tecnologias de medição e selecionando a mais indicada para o contexto de análise deste plano. Para tal, categorizou-se as ferramentas relacionando-as a cada métrica.</p>

### Métricas: Burndown e Velocity

<p align='justfy'>A coleta de pontos concluídos em cada sprint será realizada por meio de acompanhamento do desenvolvimento das issues criadas no repositório do projeto. Para tal, acordou-se com a equipe responsável, a utilização da ferramenta ZenHub integrada com o repositório disponível no GitHub para gerar os gráficos de BurnDown e Velocity. Foram avaliadas em contrapartida as ferramentas Walffe e HuBoard, que também dão suporte ao GitHub, fornecendo interface amigável e gerenciamento das issues, mas, a equipe de desenvolvimento apresentou familiaridade com a ferramenta ZenHub, assim, optou-se por utilizar este plugin, uma vez que  necessita-se do auxílio da equipe de desenvolvimento para mapear as entregas feitas.</p>

### Métrica: Quadro de Conhecimentos

<p align='justfy'>Neste ponto, notou-se uma deficiência quanto as tecnologias disponíveis no mercado para coleta dessa métrica. Portanto, foi necessário contornar a situação adotando uma solução construída pela própria equipe visando gerenciar o conhecimento no time de desenvolvimento. Por meio da Planilha Google, criou-se um quadro no qual têm-se disposto na primeira coluna o nome de cada integrante do grupo, e na primeira linha as tecnologias utilizadas pela equipe para construção do software. Cada célula do quadro pode ser classificada de 0 a 5, indicando respectivamente os valores ordinais de Péssimo a Ótimo definidos previamente neste plano de medição. Esta planilha é disponibilizada para todo o grupo durante o processo de desenvolvimento, de forma que sempre que um membro se sinta apto a evoluir em um conhecimento ele possa sinalizar diretamente no quadro.</p>

### Métrica: Nível de Contribuição

<p align='justfy'>De acordo com o processo definido para medir o Nível de Contribuição, o responsável por esta métrica utilizará um quadro/planilha para registro dos dados coletados, o qual deverá conter na primeira coluna um identificador para cada integrante da equipe de desenvolvimento, em contraponto a primeira linha que conterá o eixo com as referentes sprints da coleta. Seguindo essa relação, cada célula deverá registrar o número de pontos realiazados pelo integrante. A coleta dos pontos deverá ser feita com base no acompanhamento da equipe de desenvolvimento.</p>

### Métrica: Cobertura de Testes

<p align='justfy'>O Python, linguagem usada na implementação do projeto em análise, oferece por padrão suporte a medição de cobertura de testes por meio da ferramenta Coverage.py, de maneira que esta funciona de forma integrada com as ferramentas de execução de testes aplicadas pela equipe de desenvolvimento. Assim, optou-se por manter a utilização do Coverage.py, uma vez que a própria linguagem oferece este serviço consolidado.</p>

<p align='justfy'>Visando facilitar a análise dos resultados obtidos sobre a cobertura de testes com a ferramenta adotada, estudou-se a possibilidade de integração do Coverage.py com as ferramentas Codecov, Code Climate e Coveralls, abaixo segue um breve comparativo entres estas:</p>

* **Coverrals:** Ferramenta consolidada no mercado, com alto grau de maturidade e fácil integração com o Travis CI. Apesar da maturidade, a aplicação deixa a desejar na interface e no suporte ao usuário. Para suprir tal necessidade, conta-se com a popularidade da ferramenta, de forma que a comunidade que a utiliza está sempre auxiliando outros usuários na resolução de problemas com o uso.

* **Codecov:** O Codecov oferece o diferencial de calcular para cada commit a relação entre a cobertura de código na branch principal e o próprio commit, fator que facilita para a equipe de desenvolvimento identificar ganhos e perdas na cobertura durante cada alteração realizada no código. Além do mais, a ferramenta oferece um bom suporte, em contrapartida a uma baixa comunidade de usuários.

* **Code Climate:** O Code Climate além de relatar as métricas de cobertura, conta com um sistema de dicas de código, que auxilia o desenvolvedor a mudar pontos estratégicos no programa. Contudo, a interface deixa a desejar, e o mesmo não relata o número de vezes que uma linha de código foi executada durante os testes, perdendo uma informação importante caso em algum momento do processo de medição seja necessário investigar mais a fundo a métrica aplicada. Somado a esta dificuldade, o Code Climate conta com um processo de configuração manual, dificultando a sua implementação.

<p align='justfy'>Com base nestes comparativos, notou-se que o Codecov e o Code Climate são ferramentas mais focadas em auxiliar o próprio desenvolvedor durante cada passo da construção do software. No âmbito dos objetivos definidos neste plano, espera-se identificar os gargalos obtidos na cobertura de código e repassá-los para o Gerente de Equipe tomar as providências necessárias de acordo com o escopo do próprio projeto. Portanto, optou-se pela utilização da ferramenta Coveralls visualização dos relatórios de métricas de cobertura de código gerado pelo Coverage.py, que além de atender o intuito deste plano, também oferece fácil integração com a ferramenta Travis CI, aplicada no projeto como um pré-requisito das disciplinas de Métodos de Desenvolvimento de Software e Gestão de Projetos e Portfólios.</p>

### Métricas: Complexidade ciclomática e Duplicação de Código

<p align='justfy'>Assim como o Coverage.py, a comunidade de desenvolvimento do Python oferece a ferramenta Radon com suporte a coleta de métricas, entre elas a Complexidade Ciclomática que este projeto visa atender. A equipe buscou outras ferramentas para realizar um comparativo de qual se adequaria melhor ao projeto do Receituário Médico, contudo, não obteve-se concorrentes para tal finalidade. Assim, este será o instrumento aplicado durante a coleta dos dados.</p>

<p align='justfy'>Visando identificar as proporções de código duplicado no código desenvolvido, foram estudadas as ferramentas Code Climate e Pylint. Ambas fornecem adequadamente a métrica desejada, com o diferencial de que o Pylint é utilizado por linha de comando e o Code Climate conta com uma interface para facilitar a utilização do usuário.  Além do mais o Code Climate pode ser integrado com a ferramenta Radon, de forma que os relatórios quanto a complexidade ciclomática sejam também exibidos de maneira mais clara e limpa, facilitando o processo de coleta de dados para os responsáveis. Assim, decidiu-se pelo uso do Code Climate integrado com o Radon.</p>

