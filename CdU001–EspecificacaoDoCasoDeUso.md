# CdU001 - Especificação do Caso de Uso

**Resumo**: Cadastro de cliente.  
**Tipo**: Concreto / Abstrato  
**Atores**:  
 - *Primário*: Cliente  
 - *Secundário*: Atendente  

## Fluxo Principal de Eventos: Cadastro de Cliente
P1. Cliente solicita vaga para estacionar.  
P2. Atendente solicita documento de identificação.  
P3. Atendente informa dados no sistema.  
P4. Atendente cadastra veiculo.  
P5. Cliente escolhe vaga para estacionar.  

## Fluxos Alternativos:  

<a name="a1"/>    

### A1 Cliente já possui cadastro  
A1.1. Cliente solicita vaga para estacionar.  
A1.2. Atendente solicita documento de identificação.  
A1.3. Atendente informa dados no sistema.  
A1.4. Cliente já tem cadastro.  
A1.5. Atendente cadastra veículo.  
A1.6. Cliente escolhe vaga para estacionar.  

<a name="a2"/>

### A2. Veículo já cadastrado  
A2.1. Cliente solicita vaga para estacionar.  
A2.2. Atendente solicita documento de identificação.  
A2.3. Atendente informa dados no sistema.  
A2.4. Ao informar veículo, atendente verifica que o mesmo já está cadastrado.   

## Fluxos de Exceção:  

<a name="e1"/>

### E1. Vagas esgotadas  
E1.1. Cliente solicita vaga para estacionar.  
E1.2. Atendente solicita documento de identificação.  
E1.3. Atendente informa dados no sistema.  
E1.4. Atendente cadastra veículo.  
E1.5. Sistema diz que não há vagas disponíveis.  