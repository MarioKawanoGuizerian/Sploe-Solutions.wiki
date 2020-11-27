## Caso de Uso - Solicitar Serviço (Visão do Cliente)<br/>
Especificação da solicitação de um serviço, pelo cliente. Este caso possui alta relevância no sistema.

<table>
<tbody>
<tr>
<td width="113">
<p><strong>Identificador:</strong></p>
</td>
<td width="453">
<p>UC01</p>
</td>
</tr>
<tr>
<td width="113">
<p><strong>Nome</strong></p>
</td>
<td width="453">
<p>Solicitar Servi&ccedil;o</p>
</td>
</tr>
<tr>
<td width="113">
<p><strong>Atores:</strong></p>
</td>
<td width="453">
<p>Cliente</p>
</td>
</tr>
<tr>
<td width="113">
<p><strong>Objetivo:</strong></p>
</td>
<td width="453">
<p>Cliente solicita um servi&ccedil;o ao Prestador</p>
</td>
</tr>
<tr>
<td width="113">
<p><strong>Complexidade:</strong></p>
</td>
<td width="453">
<p>Alta</p>
</td>
</tr>
<tr>
<td width="113">
<p><strong>Pr&eacute;-Condi&ccedil;&atilde;o:</strong></p>
</td>
<td width="453">
<p>Cliente precisa ter uma conta na plataforma, com e-mail verificado</p>
</td>
</tr>
<tr>
<td width="113">
<p><strong>P&oacute;s-Condi&ccedil;&atilde;o:</strong></p>
</td>
<td width="453">
<p>Solicita&ccedil;&atilde;o enviada ao Prestador, Solicita&ccedil;&atilde;o armazenada no hist&oacute;rico do usu&aacute;rio</p>
</td>
</tr>
</tbody>
</table>

### Fluxo Principal
<table>
<tbody>
<tr>
<td width="283">
<p>1.&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Cliente busca por um servi&ccedil;o de seu interesse</p>
</td>
<td width="283">
<p>2.&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Todos os servi&ccedil;os que ser encaixam, na busca do cliente, s&atilde;o exibidos para o mesmo</p>
</td>
</tr>
<tr>
<td width="283">
<p>3.&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Cliente seleciona o servi&ccedil;o de seu interesse</p>
</td>
<td width="283">
<p>4.&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Cliente recebe as informa&ccedil;&otilde;es do servi&ccedil;o selecionado</p>
</td>
</tr>
<tr>
<td width="283">
<p>5.&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Cliente abre uma solicita&ccedil;&atilde;o de servi&ccedil;o, informando o que precisa ser feito pelo prestador, bem como a urg&ecirc;ncia do servi&ccedil;o</p>
</td>
<td width="283">
<p>6.&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; A solicita&ccedil;&atilde;o &eacute; enviada ao Prestador</p>
<p>7.&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Solicita&ccedil;&atilde;o &eacute; armazenada para consultas futuras</p>
<p>8.&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; O cliente recebe uma mensagem de sucesso na abertura da solicita&ccedil;&atilde;o</p>
</td>
</tr>
</tbody>
</table>

### Fluxo Alternativo
<table>
<tbody>
<tr>
<td width="283">
<p>&nbsp;</p>
</td>
<td width="283">
<p>2.&nbsp; Sistema informa ao cliente que n&atilde;o existem resultados para a busca apresentada</p>
</td>
</tr>
<tr>
<td width="283">
<p>&nbsp;</p>
</td>
<td width="283">
<p>8.&nbsp;&nbsp; Em caso de erro, o cliente receber&aacute; uma mensagem de falha na abertura da solicita&ccedil;&atilde;o</p>
</td>
</tr>
</tbody>
</table>