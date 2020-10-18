![](https://www.imagemhost.com.br/images/2020/10/18/classfinal.png)<br/>
<table width="637">
<tbody>
<tr>
<td colspan="3" width="637">
<p><strong>Classe: Cliente</strong></p>
</td>
</tr>
<tr>
<td width="189">
<p><strong>Atributo</strong></p>
</td>
<td width="123">
<p><strong>Tipo</strong></p>
</td>
<td width="325">
<p><strong>Descri&ccedil;&atilde;o</strong></p>
</td>
</tr>
<tr>
<td width="189">
<p>ID</p>
</td>
<td width="123">
<p>inteiro</p>
</td>
<td width="325">
<p>C&oacute;digo de identifica&ccedil;&atilde;o do usu&aacute;rio</p>
</td>
</tr>
<tr>
<td width="189">
<p>NomeUsuario</p>
</td>
<td width="123">
<p>Texto</p>
</td>
<td width="325">
<p>Nome da conta sendo utilizada pelo usu&aacute;rio</p>
</td>
</tr>
<tr>
<td width="189">
<p>Permissao</p>
</td>
<td width="123">
<p>booleano</p>
</td>
<td width="325">
<p>Determina se o usu&aacute;rio possui permiss&atilde;o, do administrador, para ser um Prestador</p>
</td>
</tr>
<tr>
<td width="189">
<p>NotaPlataforma</p>
</td>
<td width="123">
<p>Real</p>
</td>
<td width="325">
<p>Nota do usu&aacute;rio, determinada pela avalia&ccedil;&atilde;o de outros usu&aacute;rios</p>
</td>
</tr>
</tbody>
</table>
<br/><br/>
<table width="637">
<tbody>
<tr>
<td colspan="3" width="637">
<p><strong>Classe: Prestador</strong></p>
</td>
</tr>
<tr>
<td width="189">
<p><strong>Atributo</strong></p>
</td>
<td width="123">
<p><strong>Tipo</strong></p>
</td>
<td width="325">
<p><strong>Descri&ccedil;&atilde;o</strong></p>
</td>
</tr>
<tr>
<td width="189">
<p>ID</p>
</td>
<td width="123">
<p>inteiro</p>
</td>
<td width="325">
<p>C&oacute;digo de identifica&ccedil;&atilde;o do usu&aacute;rio</p>
</td>
</tr>
<tr>
<td width="189">
<p>NomeUsuario</p>
</td>
<td width="123">
<p>Texto</p>
</td>
<td width="325">
<p>Nome da conta sendo utilizada pelo usu&aacute;rio</p>
</td>
</tr>
<tr>
<td width="189">
<p>Permissao</p>
</td>
<td width="123">
<p>booleano</p>
</td>
<td width="325">
<p>Determina se o usu&aacute;rio possui permiss&atilde;o, do administrador, para ser um Prestador</p>
</td>
</tr>
<tr>
<td width="189">
<p>NotaPlataforma</p>
</td>
<td width="123">
<p>Real</p>
</td>
<td width="325">
<p>Nota do usu&aacute;rio, determinada pela avalia&ccedil;&atilde;o de outros usu&aacute;rios</p>
</td>
</tr>
<tr>
<td width="189">
<p>Servi&ccedil;oPrestado</p>
</td>
<td width="123">
<p>Lista</p>
</td>
<td width="325">
<p>Cont&eacute;m todos os servi&ccedil;os que o usu&aacute;rio prestador possui no momento</p>
</td>
</tr>
</tbody>
</table>
<br/><br/>
<table width="637">
<tbody>
<tr>
<td colspan="3" width="637">
<p><strong>Classe: Neg&oacute;cio</strong></p>
</td>
</tr>
<tr>
<td width="189">
<p><strong>Atributo</strong></p>
</td>
<td width="123">
<p><strong>Tipo</strong></p>
</td>
<td width="325">
<p><strong>Descri&ccedil;&atilde;o</strong></p>
</td>
</tr>
<tr>
<td width="189">
<p>ID</p>
</td>
<td width="123">
<p>inteiro</p>
</td>
<td width="325">
<p>C&oacute;digo de identifica&ccedil;&atilde;o do neg&oacute;cio</p>
</td>
</tr>
<tr>
<td width="189">
<p>Descricao</p>
</td>
<td width="123">
<p>Texto</p>
</td>
<td width="325">
<p>Descri&ccedil;&atilde;o do pedido do usu&aacute;rio cliente, contendo as informa&ccedil;&otilde;es relevantes sobre o trabalho que ser&aacute; prestado pelo usu&aacute;rio prestador</p>
</td>
</tr>
<tr>
<td width="189">
<p>Urg&ecirc;ncia</p>
</td>
<td width="123">
<p>inteiro</p>
</td>
<td width="325">
<p>N&uacute;mero entre 1 e 10 que mostra a escala de urg&ecirc;ncia do servi&ccedil;o solicitado</p>
</td>
</tr>
<tr>
<td width="189">
<p>preco</p>
</td>
<td width="123">
<p>Real</p>
</td>
<td width="325">
<p>Pre&ccedil;o discutido entre os envolvidos no neg&oacute;cio. Simboliza o custo do trabalho a ser prestado</p>
</td>
</tr>
<tr>
<td width="189">
<p>Data</p>
</td>
<td width="123">
<p>Date</p>
</td>
<td width="325">
<p>Data de abertura da solicita&ccedil;&atilde;o do neg&oacute;cio</p>
</td>
</tr>
<tr>
<td width="189">
<p>status</p>
</td>
<td width="123">
<p>inteiro</p>
</td>
<td width="325">
<p>Informa se o neg&oacute;cio est&aacute; pendente de aprova&ccedil;&atilde;o, foi negado, est&aacute; em andamento ou foi finalizado.</p>
</td>
</tr>
</tbody>
</table>
<br/><br/>
<table width="637">
<tbody>
<tr>
<td colspan="3" width="637">
<p><strong>Classe: Adminitrador</strong></p>
</td>
</tr>
<tr>
<td width="189">
<p><strong>Atributo</strong></p>
</td>
<td width="123">
<p><strong>Tipo</strong></p>
</td>
<td width="325">
<p><strong>Descri&ccedil;&atilde;o</strong></p>
</td>
</tr>
<tr>
<td width="189">
<p>ID</p>
</td>
<td width="123">
<p>inteiro</p>
</td>
<td width="325">
<p>C&oacute;digo de identifica&ccedil;&atilde;o do administrador</p>
</td>
</tr>
<tr>
<td width="189">
<p>Nome</p>
</td>
<td width="123">
<p>Texto</p>
</td>
<td width="325">
<p>Nome do usu&aacute;rio administrador</p>
</td>
</tr>
</tbody>
</table>