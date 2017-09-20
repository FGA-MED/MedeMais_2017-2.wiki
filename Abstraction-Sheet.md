## Histórico de Versões 

| Data | Versão | Descrição | Autor |
|:----:|:------:|:---------:|:-----:|
|16/09/2017|0.1|_Estrutura para a tabela de Abstraction Sheet_|Iasmin Mendes|
|16/09/2017|0.1| _Abstraction Sheets_| Ronyell Henrique|

# _Abstracion Sheet_

<p>O abstraction sheet, ou folha de abstração, é usada para documentar entrevistas com o objetivo de estruturar o conhecimento por meio do entendimento individual sobre o projeto e o objetivo da avaliação [78]. É um  documento  de  uma  página  com  quatro  quadrantes, são eles: fatores de qualidade, fatores de variação, hipóteses de BaseLine e Impacto na hipótese de BaseLine.  No  cabeçalho,  é  especificado  o objetivo GQM [77].</p>

<table>

<tr>
  <td colspan="2">
  <b>Objeto</b><br>
  <i>O que pode ser analisado?</i>
</td>
  <td>
  <b>Propósito</b><br>
<i>O porquê ocorrerá a análise?</i>
</td>
  <td>
    <b>Foco de Qualidade</b><br>
    </i>Qual propriedade do objeto será analisada?</i>
</td>
  <td>
   <b>Ponto de Vista </b><br>
<i>Quem usará os dados coletados?</i>
</td>
  <td>
<b>Ambiente</b><br>
<i>Em qual contexto será analisado?</i>
</td>
</tr>

<tr>
  <td colspan="3">
  <b>Fatores de Qualidade </b>
</td>
  <td colspan="3">
  <b> Fatores de Variação </b>
  </td>
</tr>

<tr>
  <td colspan="3"><i>Descreve o foco de qualidade. </i></td>
  <td colspan="3"><i> Indica quais fatores têm impacto no foco de qualidade. </i></td>
</tr>

<tr>
  <td colspan="3">
  <b>Hipóteses de BaseLine </b>
</td>
  <td colspan="3">
  <b> Impacto na Hipótese de BaseLine  </b>
  </td>
</tr>

<tr>
  <td colspan="3"><i>Descreve o que se acredita ser o estado atual em relação ao foco de qualidade.</i></td>
  <td colspan="3"><i>Determina como os fatores de variação influenciam o foco de qualidade.</i></td>
</tr>
</table>

## Objetivo 01 (Equipe do Projeto Receituário Médico (GPP/MDS))

<table>

<tr>
  <td colspan="2">
  <b>Objeto</b><br>
  Equipe do Projeto Receituário Médico (GPP/MDS)
</td>
  <td>
  <b>Propósito</b><br>
Melhorar
</td>
  <td>
    <b>Foco de Qualidade</b><br>
    Produtividade da Equipe
</td>
  <td>
   <b>Ponto de Vista </b><br>
Gerentes de Projeto
</td>
  <td>
<b>Ambiente</b><br>
Projeto Receituário Médico (GPP/MDS)
</td>
</tr>

<tr>
  <td colspan="3">
  <b>Fatores de Qualidade </b>
</td>
  <td colspan="3">
  <b> Fatores de Variação </b>
  </td>
</tr>

<tr>
  <td colspan="3">
<ol>
<li>Produtividade da equipe durante uma iteração</li>
<li>Rendimento médio da equipe por iteração</li>
<li>Conhecimento individual declarado das tecnologia</li>

<ol>
</td>
  <td colspan="3">
<ol>
<li>Fatores pessoais</li>
<li>Problemas no planejamento e organização</li>
<li>Sobrecarga em outras disciplinas</li>

</ol>
</td>
</tr>

<tr>
  <td colspan="3">
  <b>Hipóteses de BaseLine </b>
</td>
  <td colspan="3">
  <b> Impacto na Hipótese de BaseLine  </b>
  </td>
</tr>

<tr>
  <td colspan="3">
<ol>
<li>Não seja constante</li>
<li>Esteja em torno de 18 pontos de função</li>
<li>Conhecimento esteja heterogêneo</li>

</ol>
</td>
  <td colspan="3">
<ol>
<li>Excesso de trabalho em um curto período de tempo ocasionando um trabalho mais propenso a falhas</li>
<li>Atraso da entrega das funcionalidades planejadas</li>
<li>Sobrecarga de determinados membros</li>

</ol>
</td>
</tr>
</table>



## Objetivo 02 (Código Fonte)

<table>

<tr>
  <td colspan="2">
  <b>Objeto</b><br>
 Código Fonte
</td>
  <td>
  <b>Propósito</b><br>
Melhorar
</td>
  <td>
    <b>Foco de Qualidade</b><br>
    Qualidade do <i>Software</i>
</td>
  <td>
   <b>Ponto de Vista </b><br>
Gerentes de Projeto
</td>
  <td>
<b>Ambiente</b><br>
Projeto Receituário Médico (GPP/MDS)
</td>
</tr>

<tr>
  <td colspan="3">
  <b>Fatores de Qualidade </b>
</td>
  <td colspan="3">
  <b> Fatores de Variação </b>
  </td>
</tr>

<tr>
  <td colspan="3">
<ol>
<li>Porcentagem de Cobertura de Testes</li>
<li>Complexidade Ciclomática por Método (CC)</li>
<li>Duplicação de código</li>

<ol>
</td>
  <td colspan="3">
<ol>
<li>Experiência com a tecnologia</li>
<li>Padronização de código</li>
<li>Complexidade do Software</li>
<li>Dificuldade com testes</li>

</ol>
</td>
</tr>

<tr>
  <td colspan="3">
  <b>Hipóteses de BaseLine </b>
</td>
  <td colspan="3">
  <b> Impacto na Hipótese de BaseLine  </b>
  </td>
</tr>

<tr>
  <td colspan="3">
<ol>
<li>30% <= Cobertura de Testes < 50%</li>
<li>CC < 4</li>
<li>Duplicação de código em nível regular</li>

</ol>
</td>
  <td colspan="3">
<ol>
<li>Código com nível de testes aceitável para a entrega</li>
<li>Fator de complexidade CC relativamente bom.</li>
<li>Necessidade de retrabalho</li>

</ol>
</td>
</tr>
</table>
