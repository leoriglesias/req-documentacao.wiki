# CdU002 - Especificação do Caso de Uso

**Resumo**: Cadastrar Veículo  
**Tipo**: Concreto   
**Atores**:  
 - *Primário*: Cliente  
 - *Secundário*: Atendente  

## Fluxo Principal de Eventos:
P1. Cliente solicita vaga para estacionar. (o cliente solicita vaga direto com o funcionário do estacionamento)     
P2. Atendente informa os dados do veículo no sistema. ([UC - Cadastrar Veículo](./prototipos#cdu004---cadastro-do-ve%C3%ADculo), [UC - Confirmar Cadastro Veículo](./prototipos#cdu005---confirma%C3%A7%C3%A3o-do-cadastro-do-ve%C3%ADculo))   
P3. Caso o haja alguma irregularidade nos dados passados pelo cliente o sistema apresenta uma mensagem de erro. ([E1 - Erro ao cadastrar veículo](#e1-erro-ao-cadastrar-ve%C3%ADculo))    
P4. Atendente informa os dados do cliente, caso não tenha cadastro, no sistema. ([UC - Cadastrar Cliente](./prototipos#cdu006---cadastro-do-cliente), [UC - Confirmar Cadastro Cliente](./prototipos#cdu007---confirma%C3%A7%C3%A3o-do-cadastro-do-cliente))   
P5. Sistema apresenta opções de consulta de dados, alteração de documentos, remoção de veículo e vincular outro cliente ao veículo. ([UC - Login](./prototipos#cdu001---tela-de-login), [UC -
 Menu Inicial](./prototipos#cdu002---menu-inicial))   
P6. Cliente escolhe consultar os dados do veículo. ([A1 - Consulta de dados do veículo](#a1-consulta-de-dados-do-ve%C3%ADculo))   
P7. Sistema informa os dados registrados pelo cliente.    
P8. Cliente escolhe alterar os dados da documentação. ([A2 - Alterar dados do veículo](#a2-alterar-dados-do-ve%C3%ADculo))  
P9. Sistema atualiza as informações alteradas pelo cliente.  
P10. Cliente escolhe vincular seu veículo a outro cliente. ([A3 - Vincular dois clientes a um veículo](#a3-vincular-dois-clientes-a-um-ve%C3%ADculo))  
P11. Sistema vincula os dados do veículo a outro cliente.  
P12. Cliente deseja remover um veículo cadastrado. ([E2 - Remoção de veículo cadastrado](#e2-remo%C3%A7%C3%A3o-de-ve%C3%ADculo-cadastrado))    
P13. Sistema apaga o registro do veículo que o cliente deseja remover.

## Fluxos Alternativos:  

<a name="a1"/>    

### A1 Consulta de dados do veículo     
A1.1. Cliente solicita vaga para estacionar.   
A1.2. Cliente informa os dados do documento do veículo.     
A1.3. Atendente informa os dados ao sistema.  
A1.4. Sistema informa que o veículo possuí cadastro.  
A1.5. Sistema apresenta as opções de consulta e alteração.

<a name="a2"/>
 
### A2 Alterar dados do veículo
A2.1. Cliente solicita a alteração dos dados do veículo.  
A2.2. Cliente informa os dados do documento do veículo.  
A2.3. Atendente informa as alterações dos dados ao sistema.  
A2.4  Sistema atualiza as informações do veículo.

<a name="a3"/>

### A3. Vincular dois clientes a um veículo
A3.1. Cliente solicita vincular o veículo cadastrado a outra pessoa.  
A3.2. Cliente informa os dados do documento do veículo.  
A3.3. Cliente informa os dados do cliente que deseja vincular ao veículo.  
A2.4. Atendente atualiza as informações do veículo cadastrado.


## Fluxos de Exceção:  

<a name="e1"/>

### E1. Erro ao cadastrar veículo
E1.1. Cliente solicita uma vaga para estacionar.  
E1.2. Cliente informa os dados do documento do veículo.     
E1.3. Atendente informa os dados ao sistema.  
E1.4. Sistema apresenta uma mensagem de erro.  
E1.5. Atendente informa que os dados passados pelo clientes são inválidos.

<a name="e2"/>

### E2. Remoção de veículo cadastrado
E2.1. Cliente solicita a remoção de um veículo cadastrado.  
E2.2. Cliente informa os dados do documento do veículo.    
E2.3. Atendente informa os dados ao sistema.  
E2.4. Sistema remove o veículo dos cadastros.

