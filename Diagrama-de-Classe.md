Primeira Tentativa (foram colocados os métodos que pareciam fazer sentido, antes do estudo do diagrama de sequência)<br/>
![](https://www.imagemhost.com.br/images/2020/10/18/classfinal.png)<br/>
Nova tentativa, após olhar o diagrama de sequência (Os métodos serão adicionados somente no diagrama de classes de projeto)
![](https://drive.google.com/uc?export=view&id=1lqQF5D1XtM2RSkMu1YYW3fNpCZ1bv7Uk)

<table>
<tbody>
<tr>
<td width="189">
<p>Classe: Cliente</p>
</td>
<td colspan="2" width="378">
<p>&nbsp;</p>
</td>
</tr>
<tr>
<td width="189">
<p>Atributo</p>
</td>
<td width="76">
<p>Tipo</p>
</td>
<td width="302">
<p>Descri&ccedil;&atilde;o</p>
</td>
</tr>
<tr>
<td width="189">
<p>ID</p>
</td>
<td width="76">
<p>Inteiro</p>
</td>
<td width="302">
<p>C&oacute;digo de identifica&ccedil;&atilde;o do usu&aacute;rio</p>
</td>
</tr>
<tr>
<td width="189">
<p>Nome</p>
</td>
<td width="76">
<p>Texto</p>
</td>
<td width="302">
<p>Nome da conta sendo utilizada pelo usu&aacute;rio</p>
</td>
</tr>
<tr>
<td width="189">
<p>Senha</p>
</td>
<td width="76">
<p>Texto</p>
</td>
<td width="302">
<p>Senha da conta</p>
</td>
</tr>
<tr>
<td width="189">
<p>Permiss&atilde;o</p>
</td>
<td width="76">
<p>Booleano</p>
</td>
<td width="302">
<p>Determina se o usu&aacute;rio possui permiss&atilde;o, do administrador, para ser um prestador</p>
</td>
</tr>
<tr>
<td width="189">
<p>NotaPlataforma</p>
</td>
<td width="76">
<p>Real</p>
</td>
<td width="302">
<p>Nota do usu&aacute;rio, determinada pela avalia&ccedil;&atilde;o de outros usu&aacute;rios</p>
</td>
</tr>
</tbody>
</table>



<br/><br/>
<table>
<tbody>
<tr>
<td width="189">
<p>Classe: Prestador</p>
</td>
<td colspan="2" width="378">
<p>&nbsp;</p>
</td>
</tr>
<tr>
<td width="189">
<p>Atributo</p>
</td>
<td width="76">
<p>Tipo</p>
</td>
<td width="302">
<p>Descri&ccedil;&atilde;o</p>
</td>
</tr>
<tr>
<td width="189">
<p>Lista Servi&ccedil;os</p>
</td>
<td width="76">
<p>Lista</p>
</td>
<td width="302">
<p>Cont&eacute;m a lista de todos os servi&ccedil;os sendo prestados pelo usu&aacute;rio</p>
</td>
</tr>
</tbody>
</table>

<br/><br/>




<table>
<tbody>
<tr>
<td width="189">
<p>Classe: Servi&ccedil;os</p>
</td>
<td colspan="2" width="378">
<p>&nbsp;</p>
</td>
</tr>
<tr>
<td width="189">
<p>Atributo</p>
</td>
<td width="76">
<p>Tipo</p>
</td>
<td width="302">
<p>Descri&ccedil;&atilde;o</p>
</td>
</tr>
<tr>
<td width="189">
<p>ID</p>
</td>
<td width="76">
<p>Inteiro</p>
</td>
<td width="302">
<p>C&oacute;digo de identifica&ccedil;&atilde;o do servi&ccedil;o</p>
</td>
</tr>
<tr>
<td width="189">
<p>Nome</p>
</td>
<td width="76">
<p>Texto</p>
</td>
<td width="302">
<p>Nome do servi&ccedil;o</p>
</td>
</tr>
<tr>
<td width="189">
<p>Categoria</p>
</td>
<td width="76">
<p>Texto</p>
</td>
<td width="302">
<p>Categoria que o servi&ccedil;o pertence</p>
</td>
</tr>
<tr>
<td width="189">
<p>Nota</p>
</td>
<td width="76">
<p>Real</p>
</td>
<td width="302">
<p>Avalia&ccedil;&atilde;o do servi&ccedil;o, feito pelos usu&aacute;rios</p>
</td>
</tr>
<tr>
<td width="189">
<p>imagens</p>
</td>
<td width="76">
<p>Lista</p>
</td>
<td width="302">
<p>Lista de imagens do servi&ccedil;o</p>
</td>
</tr>
</tbody>
</table>
<br/><br/>

<table>
<tbody>
<tr>
<td width="189">
<p>Classe: Negocio</p>
</td>
<td colspan="2" width="378">
<p>&nbsp;</p>
</td>
</tr>
<tr>
<td width="189">
<p>Atributo</p>
</td>
<td width="76">
<p>Tipo</p>
</td>
<td width="302">
<p>Descri&ccedil;&atilde;o</p>
</td>
</tr>
<tr>
<td width="189">
<p>ID</p>
</td>
<td width="76">
<p>Inteiro</p>
</td>
<td width="302">
<p>C&oacute;digo de identifica&ccedil;&atilde;o do neg&oacute;cio</p>
</td>
</tr>
<tr>
<td width="189">
<p>Descri&ccedil;&atilde;o</p>
</td>
<td width="76">
<p>Texto</p>
</td>
<td width="302">
<p>Descri&ccedil;&atilde;o do pedido do usu&aacute;rio cliente, contendo as informa&ccedil;&otilde;es relevantes sobre o trabalho que ser&aacute; prestado pelo usu&aacute;rio prestador</p>
</td>
</tr>
<tr>
<td width="189">
<p>Urg&ecirc;ncia</p>
</td>
<td width="76">
<p>inteiro</p>
</td>
<td width="302">
<p>Mostra a escala de urg&ecirc;ncia do servi&ccedil;o solicitado</p>
</td>
</tr>
<tr>
<td width="189">
<p>Data</p>
</td>
<td width="76">
<p>Date</p>
</td>
<td width="302">
<p>Data de abertura do neg&oacute;cio</p>
</td>
</tr>
<tr>
<td width="189">
<p>Status</p>
</td>
<td width="76">
<p>Texto</p>
</td>
<td width="302">
<p>Informa a situa&ccedil;&atilde;o do neg&oacute;cio atual (aprovado, rejeitado, pendente de avalia&ccedil;&atilde;o, em andamento)</p>
</td>
</tr>
<tr>
<td width="189">
<p>Pre&ccedil;o</p>
</td>
<td width="76">
<p>Real</p>
</td>
<td width="302">
<p>Pre&ccedil;o discutido entre os envolvidos no neg&oacute;cio.</p>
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