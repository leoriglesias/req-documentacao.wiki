# CdU001 - Especificação do Caso de Uso

**Resumo**: Controlar Vagas   
**Tipo**: Concreto/Abstrato  
**Atores**:  
 - *Primário*: Cliente  
 - *Secundário*: Atendente  
  

## Fluxo Principal de Eventos: 
## Controle de Vagas
P1. Cliente solicita vaga para estacionar. (o cliente solicita vaga direto com o funcionário do estacionamento)   
P2. Atendente informa placa do veiculo no sistema. (<a href="https://github.com/leoriglesias/req-documentacao/wiki/prototipos#cdu004---cadastro-do-ve%C3%ADculo">UC - Cadastrar veiculo</a>, <a href="./prototipos#cdu005---confirma%C3%A7%C3%A3o-do-cadastro-do-ve%C3%ADculo">UC - Confirmar Cadastro Veículo</a>)   
P3. Atendente informa demais dados do cliente no sistema caso cliente seja novo. (<a href="./prototipos#cdu006---cadastro-do-cliente">UC - Cadastrar Cliente</a>, <a href="./prototipos#cdu007---confirma%C3%A7%C3%A3o-do-cadastro-do-cliente">UC -
 Confirmar Cadastro Cliente</a>)     
P4. O sistema apresenta as opções de vagas disponíveis. (<a href="#a1-listar-vagas-dispon%C3%ADveis">A1 - Listar Vagas disponíveis</a>)    
P5. Sistema apresenta uma mensagem de erro caso não haja vagas disponíveis. (<a href=#e1-vagas-esgotadas">E1 - Vagas esgotadas</a>)   
P6. Cliente escolhe vaga. (<a href="./prototipos#cdu008---vagas-dispon%C3%ADveis-no-estacionamento">UC - Vagas Disponíveis</a>, <a href="./prototipos#cdu0010---cliente-seleciona-vaga">UC - Vaga Selecionada</a>)   
P7. Sistema gera ticket de controle de pagamento. (<a href="./prototipos#cdu0011---imprimindo-ticket">UC - Emitir ticket</a>)   
P8. Sistema altera o valor da vaga de acordo com o tempo de ocupação. (<a href="#a2-controle-do-valor-por-hora-da-vaga">A2 - Controle do valor por hora da vaga</a>)   
P9. Caso o veículo passe do limite de tempo na vaga, o cliente recebe uma multa. (<a href="#e2-ve%C3%ADculo-ultrapassou-o-hor%C3%A1rio-m%C3%A1ximo-permitido-para-vaga">E2 - Veículo ultrapassou o horário máximo permitido para vaga</a>)  
P10. Após retornar ao estacionamento, cliente efetua o pagamento.   
P11. Sistema libera a vaga.  



## Fluxos Alternativos:  

<a name="a1"/>    

### A1. Listar vagas disponíveis
A1.1. Cliente solicita vaga para estacionar.    
A1.2. Atendente informa os dados ao sistema.    
A1.3. Sistema verifica, através dos sensores, se existe vagas ocupadas.  
A1.4. Sistema informa o número de vagas disponíveis.     
A1.5. Cliente escolha a vaga que deseja estacionar.    
A1.6. Sistema atualiza as cores dos sensores de acordo com a quantidade de vagas disponíveis.  

<a name="a2"/>

### A2. Controle do valor por hora da vaga    
A2.1. Sistema informa vagas disponíveis.   
A2.2. Cliente escolhe a vaga que deseja estacionar.   
A2.3. Sistema gera o ticket com o código para controle da vaga, o valor inicial e a hora máxima de ocupação.   
A2.4. Sistema controla o tempo de ocupação da vaga e, a cada 30 minutos, acrescenta juros de 5% ao valor da vaga. 

<a name="a3"/>

### A3. Gerar relatório do fluxo de vagas
A3.1. Dono do estabelecimento solicita o relatório do fluxo de vagas de x dias.     
A3.2. Atendente acessa o histórico de movimentação do estacionamento.    
A3.3. Sistema organiza e compila as informações armazenadas durante os x dias.   
A3.4. Sistema gera um relatório com o fluxo de vagas do período de tempo solicitado.  

## Fluxos de Exceção:  

<a name="e1"/>

### E1. Vagas esgotadas
E1.1. Cliente solicita vaga para estacionar.  
E1.2. Atendente informa os dados ao sistema.  
E1.3. Sistema verifica o número de vagas ocupadas.  
E1.4. Sistema envia uma mensagem de erro, informando que não há vagas disponíveis.

### E2. Veículo ultrapassou o horário máximo permitido para vaga
E2.1. Cliente escolhe a vaga que deseja estacionar.   
E2.2. Sistema gera o ticket para o controle da vaga.    
E2.3. Cliente ultrapassa o horário máximo permitido (24 horas) do uso da vaga.  
E2.4. Sistema informa que o cliente da vaga x foi multado por excesso de tempo e acrescenta o a multa ao valor da vaga.
