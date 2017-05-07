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

 1. Nome: Alfredo  
   - Descrição: Proprietário e atendente do estacionamento EasyPark.  
   - Responsabilidades: _Descrição das responsabilidades das partes interessadas com relação ao sistema como, por exemplo, garantir que o sistema será mantido, garantir que terá demanda de mercado, aprovação de fundos, etc._   

 
### Time de Desenvolvimento

 1. Nome: G3 Soluções em Software  
   - Descrição: Time recém formado, contratado para desenvolver o software do estacionamento EasyPark.  
   - Responsabilidades: _Descrição das responsabilidades das partes interessadas com relação ao sistema como, por exemplo, quem será responsável pelo gerenciamento do projeto, análise, desenvolvimento, etc_   


## 4. Descrição do Produto  
<sub> _Fornece uma declaração de alto nível resumindo a posição que o produto pretende atingir no mercado. Utilize o modelo abaixo:_ </sub>

   Alfredo, proprietário do estacionamento EasyPark, atualmente faz o gerenciamento de seu estabelecimento manualmente. 
 Mas para melhorar seu atendimento e o gerenciamento do local ele precisa de um sistema que agilize os processos, como 
 controle de veículos, controle de caixa, cadastro de clientes fixos, emissão de nota, etc.  
   O "Garag3m" é um software de gerenciamento de estacionamento que foi desenvolvido especificamente para esse 
 estabelecimento. Sendo assim uma solução que se adéqua as necessidades impostas pelo cliente e não é uma solução pronta 
 em que o cliente deve se adequar ao sistema.  
   Ao contrário do "safepark.com.br" que oferece apenas informações sobre preços e de localização dos estabelecimentos da 
 rede, nosso produto oferece um serviço diferenciado pois nele é possível fazer cadastro e reservar a vaga online, 
 garantindo que nosso cliente fique próximo ao seu destino.


## 5. Necessidades e Funcionalidades do Produto  

### 1. Descrição da necessidade do usuário 1  
 - **Benefício**: Critico  
 - **Funcionalidades**:  
    1. Registrar entrada de veículo 1.1
       - Descrição: Atendente registra a hora de entrada do veículo no sistema, junto com sua placa.  
       - Atores Envolvidos: Atendente
    2. Registrar saída de veículo 1.2 
       - Descrição: Atendente registra a hora de saída do veículo no sistema, o sistema calcula o preço a ser pago. 
       - Atores Envolvidos:  Atendente

### 2. Descrição da necessidade do usuário 2   
 - **Benefício**: Interessante  
 - **Funcionalidades**:  
    1. Reservar vaga 2.1
       - Descrição: Cliente reserva uma vaga, podendo ser através do sistema web ou agendamento prévio.  
       - Atores Envolvidos: Cliente  
    2. Emitir ticket de controle 2.2
       - Descrição: Atendente emite o ticket na hora em que o veículo entra no estacionamento e entrega ao cliente.  
       - Atores Envolvidos:  Atendente e cliente

### 3. Descrição da necessidade do usuário 3   
 - **Benefício**: Critico  
 - **Funcionalidades**:  
    1. Listagem dos veículos 3.1 
       - Descrição: Todos os veículos ficam listados para consulta, com registro de entrada e saída.
       - Atores Envolvidos: Atendente
    2. listagem com histórico 3.2
       - Descrição: Histórico de todos os veículos que entraram e saíram do estacionamento em determinado período de tempo.
       - Atores Envolvidos: Atendente
    3. Relatório de fechamento de caixa 3.2 
       - Descrição: Apresenta a receita e o número de veículos total do dia e também a receita e número de veículos por categoria. 
       - Atores Envolvidos: Atendente 

### 4. Descrição da necessidade do usuário 4 
 - **Benefício**: Importante
 - **Funcionalidades**:  
    1. Preço por tipo de veículo 4.1 
       - Descrição: Opção de configuração de preço, de acordo com a categoria do veículo.
       - Atores Envolvidos: Proprietário  
    2. Categoria de veículos 4.2
       - Descrição: Definir as categorias de veículos e quais pertencem a cada uma.
       - Atores Envolvidos: Proprietário
    3. Cadastro de veículos 4.2 
       - Descrição: Cadastrar veículos mantendo os seguintes dados: placa, categoria, modelo e cor predominante.
       - Atores Envolvidos: Atendente


## 6. Proposta de Solução Tecnológica Escolhida  
  Sistema será desenvolvido utilizando a linguagem PHP, visando possuir um sistema web que poderá ser acessado de qualquer navegador sendo em computadores ou smartphones.

## 7. Restrições  
- O sistema não deve permitir a visualização de dados cadastrais pessoais do cliente.
- O sistema rodará em plataforma web, podendo ser acessado através de computadores e/ou smartphones.
- Somente o atendente terá permissão para criação de novos cadastros mediante a senha de controle.
- Somente o dono do estabelecimento terá autonomia para alterar os valores das tabelas de preço mediante senha de controle e também ver registros de movimentação de carros. 
 
