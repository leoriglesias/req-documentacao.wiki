# CdU002 - Especificação do Caso de Uso

**Resumo**: Cadastro de Veículo.  
**Tipo**: Concreto / Abstrato  
**Atores**:  
 - *Primário*: Atendente  
 - *Secundário*: Cliente  

## Fluxo Principal de Eventos:
P1. Cliente solicita vaga para estacionar.  
P2. Atendente solicita documento do veículo.  
P3. Atendente informa os dados ao sistema.  
P4. Atendente cadastra veículo.  
P5. Cliente escolhe a vaga para estacionar.


## Fluxos Alternativos:  

<a name="a1"/>    

### A1 Veículo já cadastrado  
A1.1. Atendente solicita o documento do veículo.  
A1.2. Atendente informa os dados ao sistema.  
A1.3. Sistema informa que o veículo possuí cadastro.  
A1.4. Sistema apresenta as opções de consulta e alteração.
 
### A2 Alterar dados do veículo
A2.1. Cliente solicita a alteração dos dados do veículo.  
A2.2. Atendente solicita documento do veículo.  
A2.3. Atendente informa as alterações dos dados ao sistema.  
A2.4  Sistema atualiza as informações do veículo.

### A3. Vincular dois ou mais clientes a um veículo
A3.1. Cliente solicita vincular o veículo cadastrado a outra(s) pessoa(s).  
A3.2. Atendente solicita o documento do veículo.  
A3.3. Atendente solicita os dados do cliente que deseja vincular ao veículo.  
A2.4. Atendente atualiza as informações do veículo cadastrado.


## Fluxos de Exceção:  

<a name="e1"/>

### E1. Erro ao cadastrar veículo
E1.1. Cliente solicita uma vaga para estacionar.  
E1.2. Atendente solicita documento do veículo.  
E1.3. Atendente informa os dados ao sistema.  
E1.4. Sistema informa que os dados informados são inválidos.

### E2. Remoção de veículo cadastrado
E2.1. Cliente solicita a remoção de um veículo cadastrado.  
E2.2. Atendente solicita o documento do veículo.  
E2.3. Atendente informa os dados ao sistema.  
E2.4. Atendente efetua a remoção do cadastro.

