O projeto utiliza Arquitetura em Camadas, dividida em cinco camadas principais:
View, Controller, Service, Domain e Repository.
Cada camada possui responsabilidades bem definidas, garantindo separação de preocupações, manutenção facilitada e baixo acoplamento.

• View (Camada de Apresentação)
TelaCliente, TelaReserva, TelaPagamento
Responsável pela interação com o usuário.

• Controller (Camada de Aplicação/API)
ReservaController
Recebe as ações da View e chama os serviços.

• Service (Camada de Negócio)
ReservaService, ClienteService, VeiculoService, PagamentoService
Contém a lógica de negócio e regras do sistema.

• Domain (Camada de Entidades)
Cliente, Reserva, Veiculo, Pagamento
Representa os objetos centrais do sistema.

• Repository (Camada de Persistência)
DB_Clientes, DB_Reservas, DB_Veiculos, DB_Pagamentos
Responsável pelo acesso aos dados.
-------------------------------------------------------------------------------------------------------------------------------------------------------
DIAGRAMA:
![WhatsApp Image 2025-11-19 at 17 18 46](https://github.com/user-attachments/assets/c7776681-eb0e-4419-84df-30469c93b53d)
O diagrama de pacotes representa visualmente a estrutura da Arquitetura em Camadas.

O pacote view depende do controller

O controller depende de service

A camada service acessa o domínio e os repositórios

O domínio permanece independente

O repository é a camada mais baixa da hierarquia

- CAMADA VIEW: 

Responsável pela interface com o usuário.

TelaCliente

TelaReserva

TelaPagamento

- CAMADA CONTROLLER:

Controla o fluxo entre a interface e a regra de negócio.

ReservaController

- CAMADA SERVICE:

Contém a lógica do sistema.

ReservaService

ClienteService

VeiculoService

PagamentoService

- CAMADA DOMAIN:

Modela os objetos centrais do domínio.

Cliente

Reserva

Veiculo

Pagamento

- CAMADA REPOSITORIO:

Manipula dados e acesso ao banco.

DB_Clientes

DB_Reservas

DB_Veiculos

DB_Pagamentos

- DEPENDÊNCIAS ENTRE AS CAMADAS:

view → chama → controller

controller → usa → service

service → manipula → domain

service → acessa → repository

domain → não depende de ninguém
