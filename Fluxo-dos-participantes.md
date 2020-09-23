
![](https://www.imagemhost.com.br/images/2020/09/10/fluxo.png)<br/>
**Fluxo mais importante (Solicitação de Serviço)**<br/>
![](https://www.imagemhost.com.br/images/2020/09/23/FluxoClienteSolicita.png)
###  Atores:
- Usuário cliente
- Usuário Prestador
- Administrador do sistema
- Serviço de pagamento

### Descrição das ações do cliente
 - Cria uma conta no sistema (Caso não possua)
 - Faz login no sistema
 - Cliente informa ao sistema qual serviço ele procura 
 - Sistema devolve ao cliente as opções do serviço desejado 
 - Cliente entra na página do serviço escolhido
 - Cliente abre um serviço com o usuário prestador
 - Cliente explica os detalhes do serviço que deseja encomendar (pode mandar texto e imagens)
 - Usuário prestador devolve uma mensagem aceitando, ou não, o serviço
 - O Cliente pode alterar o pedido de serviço, sob confirmação de alteração pelo prestador.
 - Em caso de negócio, o cliente negocia com o prestador a quantia a ser paga, por meio de um serviço de pagamento online (PayPal ou outro serviço de carteira virtual) 
 - O sistema de pagamento autoriza a transação 
 - Caso o serviço não tenha sido iniciado, o cliente pode cancelar o pedido, recebendo um reembolso da quantia paga (em caso de cancelamento).
 - Após o serviço o cliente pode escolher dar uma quantia extra ao prestador (também precisa ser autorizada pelo sistema de pagamento externo)
 - Ao final, fica salvo para o usuário as informações do serviço que foi prestado (histórico);
 - O usuário poderá avaliar no sistema a experiência com o prestador
 - Em caso de problemas/complicações, o cliente pode denunciar, ao administrador, o serviço/usuário prestador (envia descrição do problema + provas do ocorrido)
 

### Descrição das ações adicionais do usuário prestador
 - O usuário prestador pode realizar as mesmas ações do usuário cliente
 - Para se tornar um usuário prestador é necessária a permissão do administrador
 - Usuário interessado envia pedido ao administrador comprovando que ele pode prestar o serviço
 - Após espera, o administrador pode ou não aceitar o pedido do usuário
 - Caso seja aceito, o usuário (agora prestador) pode fornecer o serviço autorizado (cria uma página detalhando o serviço)
 - Usuário prestador pode parar de fornecer o serviço momentaneamente ou permanentemente, caso deseje.
 - Usuário prestador recebe mensagem com a requisição de serviço e seus detalhes
 - Usuário aceita ou não o trabalho
 - Caso aceite, o usuário prestador deve negociar com o cliente a quantia que será paga pelo serviço
 - O prestador pode cancelar o serviço caso não o tenha iniciado
 - O sistema de pagamento autoriza a transação 
 - Ao final, o sistema salva as informações do serviço prestado
 - Prestador também pode avaliar os clientes

### Descrição das ações adicionais do Administrador do sistema
 - O objetivo do administrador é regular as ações dos outros usuário. Visto isso, a conta de administrador não possui o intuito de requisitar/fornecer serviços 
 - Administrador pode fazer a manutenção das contas dos usuários (Deletar contas, dar permissões)
 - Administrador pode receber mensagens com denúncias de serviços
 - Administrador pode receber mensagens com pedidos de admissão para a posição de prestador de serviço
 - Administrador deve tomar as decisões adequadas aos pedidos, conforme sua natureza (aceitar admissão caso o pedido seja valido | tomar ações para serviços denunciados)

### Casos especiais
  - Caso nenhum usuário preste o serviço desejado o sistema não retornará nenhuma página ao cliente
  - Caso o sistema não aceite o pagamento, ambos os usuários do negócio serão informado, via mensagem
  - Caso algo impeça o serviço de ser concluído, os usuários envolvidos deverão negociar entre si o caminho a ser tomado (o serviço foi iniciado, mas acaba sendo inviável).
