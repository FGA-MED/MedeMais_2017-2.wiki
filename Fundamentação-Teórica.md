.
# Índice

[1. Introdução](#1-introdução)  
  
[2. Conceitos de Medição](#2-conceitos-de-medição)

[3. Conceitos GQM](#3-conceitos-gqm)

[4. Referências](#4-referências)   

---

## 1. Introdução

<p align = "justify">Este tópico tem como objetivo a introdução e explanação de conceitos utilizados ao decorrer desse projeto. Assim como será apresentado uma contextualização e a importância da medição em um projeto de software.Inicialmente, precisa-se entender o que é medição, e como ela se relaciona com o desenvolvimento de software.

## 2. Conceitos de Medição

<p align = "justify">Medição é o processo no qual números ou símbolos são designados para atributos de entidades no mundo real de forma que seja possível descrevê-los de acordo com regras definidas (FENTON,95). É indiscutível que a medição é crucial para o progresso de todas as ciências.O progresso científico é feito através de observações e generalizações baseadas em dados e medidas, a derivação de teorias como resultado e, por sua vez, a confirmação ou refutação de teorias através de testes de hipóteses com base em mais dados empíricos.

<p align = "justify">Quando se analisa o conceito de medição e sua importância, nota-se que é um conceito totalmente aplicável a área de produção de software. Por isso medição de software tornou-se um componente essencial para uma aplicação de engenharia de software.Existem quatro razões principais para medir os produtos, processo e os recursos de software:

 * Para caracterizar
 * Para avaliar
 * Para prever
 * Para melhorar

<p align = "justify">A medição em um processo de desenvolvimento de software é feita aplicando algumas “métricas “ de software[GILB]. Os tipos mais comuns de métricas são(SOLINGEN; BERGHOUT; 1999):

 * <p align = "justify">Métricas de produto ou processo: A métrica de produto é uma medição de um produto intermediário ou final de software que leva em consideração as saídas da atividade de desenvolvimento de software, como seus artefatos. A métrica de processo mede as características do processo geral de desenvolvimento.
 * <p align = "justify">Métricas objetivas e subjetivas: Métricas objetivas são medidas absolutas de um produto ou processo, e conta os atributos ou características de forma objetiva. Essas métricas possuem um início fundamental, como um zero. Já as métricas subjetivas são medidas de um processo ou produto que levaram em consideração o julgamento humano, a subjetividade humana.
 * <p align = "justify"> Métricas diretas e indiretas: Métricas diretas são medidas de características de um processo ou produto que não dependem da medição de nenhuma outra característica. Métricas indiretas, em contrapartida, são medidas que envolvem medir uma ou mais características para ser calculada. No mínimo, duas características são necessárias para o cálculo de uma métrica indireta.

<p align = "justify">Roche [Roc94] sugere um processo de medição que pode ser dividido em cinco atividades:

 * Formulação - Criação de medidas e métricas apropriadas para o contexto.
 * Coleção - Mecanismo usado para acumular dados necessários para criar as métricas formuladas.
 * Análise - Computação das métricas e a aplicação de ferramentas matemáticas.
 * Interpretação - Avaliação de métricas que resultam em informações sobre a qualidade da representação.
 * Feedback - Recomendações derivadas da interpretação das métricas.

<p align = "justify">E para medir da melhor maneira possível, antes de se medir, deve se definir as entidades e atributos que serão analisados assim como as regras que usaremos para os relacionar com valores dos atributos.As organizações de desenvolvimento de software muitas vezes encontram problemas ao instituir programas de medição, como coletar dados demais, não reunir dados úteis ou corretos e não ter um mecanismo para analisar os dados de forma a contribuir para decisões estratégicas sólidas. Isso leva a inúmeros problemas, incluindo redução de custo-efetividade do programa de medição e desilusão sobre métricas por parte de desenvolvedores e gerentes. O resultado final é muitas vezes o eventual fracasso do programa de medição como um todo.[BASILI]

## 3. Conceitos GQM

<p align = "justify">Para resolver esse problema os pesquisadores desenvolveram abordagens orientadas para o objetivo - assim chamadas porque use metas, objetivos, estratégias ou outros mecanismos para guiar a escolha dos dados a serem coletados e sistematicamente analisado.Entre essas abordagens, temos a abordagem GQM( Goal Question Metric).

<p align = "justify">A abordagem GQM provê um método para uma organização ou projeto para definir objetivos de medição em diferentes níveis, refinar esses objetivos em especificações dos dados a serem coletados , e analisar e interpretar os resultados sob o ponto de vista dos objetivos iniciais[BASILI].O GQM também segue um modelo top-down, ou seja, parte de conceitos mais abrangentes até que os conceitos mais específicos sejam explorados, no caso do desenvolvimento de software as métricas.

<p align = "justify">Para apoiar o planejamento de medição, a abordagem GQM define três níveis : nível conceitual, nível operacional e nível quantitativo.A seguir será explicado um pouco sobre cada nível:

 * Nível conceitual (GOAL): Compreende o nível em que o objeto alvo da medição é identificado. Pode ser um processo, um produto ou um recurso.Segue três eixos principais: a situação, o ponto de vista e o objeto.
 * Nível operacional (QUESTION): Nessa etapa, são realizadas perguntas que aproximem do contexto do objeto envolvido, que o caracterizem. Depende do ponto de vista identificado para o problema em questão.
 * Nível quantitativo (METRIC): Após as perguntas serem elaboradas e o problema ser melhor compreendido, é possível identificar as medidas a serem realizadas e métricas que deverão ser coletadas.

<p align = "justify"> Segundo Basilis, o processo de aplicação do método GQM pode ser caracterizado nas quatro fases seguintes :

 * Fase de Planejamento: Fase em que um projeto para aplicação da medição é escolhido, definido, caracterizado e planejado, resultando em um plano de projeto.
 * Fase de Definição:  O planejamento de medição é definido (Objetivos, questões,métricas e hipóteses) e documentado.
 * Fase de Coleta de Dados: Os dados são coletados de acordo com o planejamento, gerando um conjunto de dados medidos.
 * Fase de Interpretação: Os dados coletados são processados em respeito às métricas definidas, gerando o resultados da medição. Esses resultados, provêm respostas para as questões definidas, o que depois pode ser usado para verificar se os objetivos foram alcançados.

<p align = "justify">Outro ponto importante de se ressaltar sobre a abordagem GQM, é que nessa abordagem as métricas são definidas sob duas diferentes perspectivas: sob a definição de membros do time do projeto usando técnicas GQM e definição de métricas baseada em modelos do processo e produtos de software.

## 4. Referências

>BASILI, Vitor R., CALDIERA, Gianluigi. Goal Question Metric Paradigm​.

>FENTON, Norman; BIEMAN, James. Software Metrics: A Rigorous and Practical
Approach. ​Chapman & Hall/CRC Innovations in Software Engineering and Software
Development Series, 2015.

>SOMMERVILLE, Ian. Software Engineering. ​Addison Wesley, 2011.

> V. Basili, G. Caldiera, and D. Rombach, “Goal, Question,Metric Paradigm,” Encyclopedia of Software Engineering,vol. 1, J.J. Marciniak, ed., John Wiley & Sons, 1994, p.528-532.

> SOLINGEN, Rini; BERGHOUT, Egon. The Goal/Question/Metric: A Practical Guide for
Quality Improvement and Software Development. ​McGraw-Hill, 1999.
