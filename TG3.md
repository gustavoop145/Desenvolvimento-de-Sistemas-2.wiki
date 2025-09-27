1. Contexto:
O sistema de aluguel de carros visa automatizar o processo de locação, permitindo 
que clientes façam reservas online e que a locadora gerencie veículos, contratos e 
pagamentos. Ele resolve problemas de controle manual, reduz erros e aumenta a 
eficiência. 

2. Stakeholders 

● Clientes: Pessoas físicas ou jurídicas que realizam a reserva e locação. 

● Funcionários: Operadores do sistema, responsáveis por cadastros, reservas 
e controle de frota. 

● Administradores: Gestores que monitoram indicadores, relatórios 
financeiros e permissões de acesso. 

● Envolvidos Indiretos: Seguradoras, equipe de manutenção e setor 
financeiro. 

3. Requisitos Funcionais (RF) 
O sistema deve permitir: 

● RF01 – Cadastro, edição, consulta e exclusão de clientes. 

● RF02 – Cadastro, edição, consulta e exclusão de veículos (placa, modelo, 
categoria, quilometragem, status). 

● RF03 – Criar, alterar, cancelar e consultar reservas de veículos. 

● RF04 – Consulta de disponibilidade da frota em tempo real.
 
● RF05 – Registro e controle de pagamentos (forma, valor e status). 

● RF06 – Emissão e armazenamento de contratos de locação. 

● RF07 – Cadastro e controle de funcionários com login e permissões. 

● RF08 – Cadastro e gerenciamento de administradores, relatórios e 
indicadores financeiros. 

● RF09 – Registro de manutenções e inspeções que afetam a disponibilidade 
dos veículos. 

● RF10 – Inclusão opcional de acessórios e seguros nas reservas. 

● RF11 – Consulta de histórico de locações e contratos pelos clientes. 

● RF12 – Geração de relatórios de reservas, pagamentos e utilização da frota. 

4. Requisitos Não Funcionais (RNF) 

● RNF01 – Usabilidade: Interface intuitiva e responsiva, funcionando bem em 
computadores e celulares. 

● RNF02 – Disponibilidade: Acesso 24 horas, 7 dias por semana, para 
reservas a qualquer momento. 

● RNF03 – Segurança: Criptografia de dados pessoais, contratos e 
informações financeiras. 

● RNF04 – Desempenho: Resposta de consultas, reservas e pagamentos em 
até 3 segundos. 

● RNF05 – Escalabilidade: Capacidade de crescer conforme aumenta a 
quantidade de usuários e veículos. 

● RNF06 – Portabilidade: Compatível com os principais navegadores 
(Chrome, Edge, Firefox). 

● RNF07 – Manutenibilidade: Estrutura modular para facilitar atualizações.

-------------------------------------------------------------------------------------------------------------------------------------------------------

REGRAS DE NEGÓCIO:

Disponibilidade para Reserva: Um veículo só pode ser reservado ou alugado se o seu status (parte do RF02 ) for "Disponível" e se não houver registros de manutenção ou inspeção pendentes que o afetem (RF09 ).

Idade Mínima do Cliente: O sistema deve verificar a idade do cliente no cadastro (RF01 ) e em toda nova reserva (RF03 ). Apenas clientes com 


idade mínima legal (a ser definida pela locadora) podem realizar reservas.

Duração Mínima/Máxima de Locação: Deve haver um limite mínimo (ex: 1 dia) e um limite máximo (ex: 30 dias) para a duração de uma locação. O sistema deve validar esses limites ao criar ou alterar reservas (RF03 ).

Cálculo do Valor da Reserva/Locação:

O valor total deve ser calculado com base na 

tarifa diária do veículo (RF02 ) multiplicada pelo número de dias.


Acessórios e Seguros opcionais (RF10 ) devem ser adicionados ao valor total.

Taxas de cancelamento (se aplicável) devem ser calculadas e aplicadas em casos de cancelamento de reservas (RF03 ).


Status de Pagamento: Uma reserva só pode ser confirmada ou um contrato emitido (RF06 ) se o 

status do pagamento (RF05 ) for "Confirmado" ou "Parcialmente Pago" (conforme a política da empresa).


Controle de Quilometragem: No cadastro de veículos (RF02 ), é obrigatório o registro da 

quilometragem atual. A quilometragem deve ser atualizada no início e no fim de cada locação para fins de controle de manutenção e cobrança (se houver limite de KM).


Permissões de Funcionários: As permissões de acesso e as funcionalidades disponíveis para um funcionário (RF07 ) devem ser restritas com base no seu 

nível de acesso definido pelo administrador (RF08 ). Por exemplo, apenas certos funcionários podem emitir relatórios financeiros (RF08 , RF12 ).