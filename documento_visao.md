# Documento de Visão  
  
## 1. Objetivo  
_O propósito deste documento é coletar, analisar e definir as necessidades e
características do sistema de estacionamento, focando nas potencialidades requeridas pelos
desenvolvedores e usuários-alvo, e como estes requisitos foram abordados no sistema._

## 2. Descrição do Problema  

   O problema de ter um controle manual de estacionamento é a dificuldade
em manter o registro do fluxo de veículos e também de caixa, assim o sistema manual
afeta de forma financeira o estabelecimento, pois acarreta na perda de clientes pela
demora no atendimento, não emissão de notas, falta de registro de veículos.
  A melhor solução seria a implantação de um sistema de gerenciamento específico
para o estabelecimento, assim o proprietário poderia manter um registro dos clientes
fixos, fluxo de veículos, fluxo de caixa, maior precisão na hora da cobrança e 
emissão de nota.

## 3. Definição das Partes Interessadas  

### Cliente  

 1. **Nome**: _Alfredo_  
   - **Descrição**: _Proprietário e atendente do estacionamento easypark_  
   - **Responsabilidades**: _Descrição das responsabilidades das partes interessadas com relação ao sistema como, por exemplo, garantir que o sistema será mantido, garantir que terá demanda de mercado, aprovação de fundos, etc._   

 
### Time de Desenvolvimento

 1. **Nome**: _G3 Soluções em Software_  
   - **Descrição**: _Time recém formado, contratado para desenvolver o software do estacionamento_  
   - **Responsabilidades**: _Descrição das responsabilidades das partes interessadas com relação ao sistema como, por exemplo, quem será responsável pelo gerenciamento do projeto, análise, desenvolvimento, etc_   


## 4. Descrição do Produto  
<sub> _Fornece uma declaração de alto nível resumindo a posição que o produto pretende atingir no mercado. Utilize o modelo abaixo:_ </sub>

```
 Para **Alfredo**  
 Que **DECLARAÇÃO DA NECESSIDADE E OPORTUNIDADE**  
 O "Garag3m" é um software de gerenciamento de estacionamento que foi desenvolvido especificamente para esse 
 estabelecimento. Sendo assim uma solução que se adéqua as necessidades impostas pelo cliente e não é uma solução pronta em que o cliente deve se adequar ao sistema.  
 Ao contrário do "safepark.com.br" que oferece apenas informações sobre preços e de localização dos estabelecimentos da rede, nosso produto oferece um serviço diferenciado pois nele é possível fazer cadastro e reservar a vaga online, garantindo que nosso cliente fique próximo ao seu destino.
```

## 5. Necessidades e Funcionalidades do Produto  

### 1. Descrição da necessidade do usuário 1  
 - **Benefício**: Critico  
 - **Funcionalidades**:  
    1. Registrar entrada de veículo 1.1  
       - Atores Envolvidos: Atendente
    2. Registrar saída de veículo 1.2  
       - Atores Envolvidos:  Atendente

### 2. Descrição da necessidade do usuário 2   
 - **Benefício**: Interessante  
 - **Funcionalidades**:  
    1. Reservar vaga 2.1  
       - Atores Envolvidos: Cliente  
    2. Emitir ticket de controle 2.2  
       - Atores Envolvidos:  Atendente e cliente

### 3. Descrição da necessidade do usuário 3   
 - **Benefício**: Critico  
 - **Funcionalidades**:  
    1. Listagem dos veículos 3.1 
       todos os veículos com registro de entrada ficaram listados para consulta
       - Atores Envolvidos: Atendente
    2. listagem com histórico 3.2
      histórico de todos os veículos que entraram e saíram do estacionamento.
       - Atores Envolvidos: Atendente
    3. Relatório de fechamento de caixa 3.2 
      Apresenta	receita do dia dividida pela categoria dos veículos com quantidade em cada categoria. 
       - Atores Envolvidos: Atendente 

### 4. Descrição da necessidade do usuário 4 
 - **Benefício**: Importante
 - **Funcionalidades**:  
    1. Preço por tipo de veículo 4.1 
       Ter opção de configuração de preços para o usuário determinar quais os tipos de entradas de veículos, assim para cada categoria poder definir uma tabela de preços.
       - Atores Envolvidos: Proprietário  
    2. Categoria de veículos 4.2
      	Definir os tipos de veículos e a categoria de entrada de cada um.
       - Atores Envolvidos: Proprietário
    3. Cadastro de veículos 4.2 
      Cadastrar veículos a partir da placa e tendo categoria, modelo e cor 
       - Atores Envolvidos: Atendente


## 6. Proposta de Solução Tecnológica Escolhida  
_Fornece uma declaração de alto nível sobre as tecnologias envolvidas no projeto, incluindo Hardware, Software, Rede, etc._ 

## 7. Restrições  
<sub>- O sistema não deve permitir a visualização de dados cadastrais pessoais do cliente.<\sub>
<sub>- O sistema rodará somente em windows e android<\sub>
<sub>- Somente o atendente terá permissão para criação de novos cadastros mediante a senha de controle<\sub>
<sub>- Somente o dono do estabelecimento terá autonomia para alterar os valores das tabelas de preço mediante senha de controle e também ver registros de movimentação de carros. <\sub>
 
