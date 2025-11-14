<img width="1517" height="795" alt="Diagrama de Componentes- Aluguel de Carros (1)" src="https://github.com/user-attachments/assets/fe112752-a1fe-4343-b0db-250ad5b2db4d" />

Descrição Detalhada das Conexões – Diagrama de 
Componentes 
O diagrama de componentes do Sistema de Aluguel de Carros foi elaborado com 
base em uma arquitetura multicamadas, fundamentada nos princípios de baixo 
acoplamento, alta coesão e separação de responsabilidades. As conexões entre os 
componentes representam o fluxo de comunicação necessário para a execução do 
caso de uso principal do sistema – Fazer Reserva de Veículo. 
1. Camada de Apresentação → Camada de Controle 
A Camada de Apresentação, composta pelos componentes TelaReserva, 
TelaCliente e TelaPagamento, é responsável pela interação direta com o usuário. 
Essa camada está conectada ao componente ReservaController, pertencente à 
Camada de Controle, que recebe e interpreta as requisições provenientes da 
interface, validando os dados e direcionando as solicitações para os serviços 
adequados. 
Motivo: Essa conexão segue o padrão Model-View-Controller (MVC), garantindo 
que a lógica de apresentação e a lógica de negócio permaneçam desacopladas, o 
que facilita a manutenção e a escalabilidade do sistema. 
2. Camada de Controle → Camada de Serviços 
O componente ReservaController está ligado aos serviços ReservaService, 
ClienteService, VeiculoService e PagamentoService, que compõem a Camada de 
Serviços. Cada serviço encapsula regras de negócio específicas: o ClienteService 
valida o cadastro do cliente, o VeiculoService verifica a disponibilidade de veículos, 
o ReservaService realiza o registro da reserva e o PagamentoService processa o 
pagamento. 
Motivo: A ligação entre essas camadas segue os princípios GRASP (General 
Responsibility Assignment Software Patterns), nos quais o controlador delega 
tarefas a classes especialistas, promovendo modularidade, reutilização e melhor 
coesão do código. 
3. Camada de Serviços → Camada de Domínio 
Os serviços estão conectados às entidades da Camada de Domínio, representadas 
pelas classes Reserva, Cliente, Veiculo e Pagamento. Essas classes modelam os 
conceitos centrais do negócio e contêm os dados e regras inerentes ao domínio da 
aplicação. 
Motivo: Essa conexão garante que as regras de negócio sejam aplicadas sobre 
entidades do domínio, refletindo de forma fiel a realidade do processo de locação e 
mantendo a consistência entre as operações realizadas e os dados manipulados. 
4. Camada de Domínio → Banco de Dados 
As entidades de domínio estão associadas aos respectivos componentes de 
persistência – DB_Reservas, DB_Clientes, DB_Veiculos e DB_Pagamentos. Cada 
componente de banco de dados representa um repositório responsável pelo 
armazenamento permanente das informações tratadas pelo sistema. 
Motivo: Essa conexão assegura a persistência e integridade dos dados, permitindo 
que as entidades gravem, atualizem e consultem registros sem que a lógica de 
domínio dependa diretamente da tecnologia de banco de dados. 
5. Camada de Serviços → Banco de Dados 
Os serviços também se conectam aos componentes de banco de dados, atuando 
como intermediários entre o controle e a persistência. Por exemplo, o 
ReservaService acessa o DB_Reservas para armazenar ou recuperar informações 
relacionadas às reservas. 
Motivo: Essa estrutura centraliza o acesso ao banco de dados, concentrando 
regras de validação, transações e consistência na camada de serviços, o que 
reforça a segurança e a organização do sistema.