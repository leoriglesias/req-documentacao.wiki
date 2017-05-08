# CdU002 - Especificação do Caso de Uso

**Resumo**: Cadastro de Veículo.  
**Tipo**: Concreto / Abstrato  
**Atores**:  
 - *Primário*: Atendente  
 - *Secundário*: Cliente  

## Fluxo Principal de Eventos:
P1. Atendente solicita documento do veículo.  
P2. Atendente informa ao sistema dados.   
P3. Sistema salva dados.   


## Fluxos Alternativos:  

<a name="a1"/>    

### A1 Veículo já cadastrado  
A1.1. Atendente solicita documento do veículo.  
A1.2. Atendente informa ao sistema dados.  
A1.3. Sistema retorna mensagem de falha pois já está cadastrado.  
A1.4. O sistema apresenta as opções de consulta e alteração.  
 

## Fluxos de Exceção:  

<a name="e1"/>

### E1. Erro ao cadastrar veículo  
E1.1. Atendente solicita documento do veículo.  
E1.2. Atendente informa ao sistema dados.  
E1.3. Sistema mostra mensagem de erro.  