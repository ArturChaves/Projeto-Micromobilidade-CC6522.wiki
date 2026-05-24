Descrição detalhada dos casos de uso do projeto.

---

## UC-01 — Cadastrar-se no Sistema

| Identificação | UC-01 - Cadastrar-se no Sistema |
|---|---|
| **Função** | Permitir que o usuário crie uma conta no sistema informando seus dados pessoais |
| **Atores** | Usuário |
| **Pré-condição** | O sistema deve estar disponível para cadastro |
| **Pós-condição** | O usuário passa a possuir uma conta registrada no sistema |
| **Fluxo principal** | 1. O usuário acessa a funcionalidade de cadastro.<br>2. O sistema apresenta o formulário de cadastro.<br>3. O usuário preenche os dados solicitados.<br>4. O usuário confirma o envio das informações.<br>5. O sistema valida os dados informados.<br>6. O sistema confirma a criação da conta. |
| **Fluxo Alternativo** | — |
| **Fluxo Exceção** | 5a. Caso campos obrigatórios não sejam preenchidos, o sistema informa os campos faltantes e solicita correção.<br>6a. Caso o usuário já possua cadastro, o sistema informa que já existe uma conta com os dados informados. |

---

## UC-02 — Realizar Login

| Identificação | UC-02 - Realizar Login |
|---|---|
| **Função** | Permitir que o usuário se autentique no sistema utilizando suas credenciais |
| **Atores** | Usuário, Administrador |
| **Pré-condição** | O usuário deve possuir uma conta cadastrada |
| **Pós-condição** | O usuário é autenticado e obtém acesso às funcionalidades do sistema |
| **Fluxo principal** | 1. O usuário acessa a funcionalidade de login.<br>2. O sistema solicita e-mail e senha.<br>3. O usuário informa suas credenciais.<br>4. O usuário confirma o acesso.<br>5. O sistema valida as credenciais.<br>6. O sistema libera o acesso às funcionalidades. |
| **Fluxo Alternativo** | — |
| **Fluxo Exceção** | 5a. Caso as credenciais sejam inválidas, o sistema informa erro de autenticação e solicita nova tentativa. |

---

## UC-03 — Consultar Veículos

| Identificação | UC-03 - Consultar Veículos |
|---|---|
| **Função** | Permitir que o usuário visualize a localização e o nível de bateria dos veículos disponíveis no mapa |
| **Atores** | Usuário |
| **Pré-condição** | O usuário deve estar autenticado no sistema |
| **Pós-condição** | O usuário visualiza os veículos disponíveis e suas informações no mapa |
| **Fluxo principal** | 1. O usuário acessa a funcionalidade de consulta de veículos.<br>2. O sistema obtém a posição e o nível de bateria dos veículos disponíveis.<br>3. O sistema exibe os veículos no mapa.<br>4. O usuário visualiza as informações dos veículos. |
| **Fluxo Alternativo** | — |
| **Fluxo Exceção** | 2a. Caso não existam veículos disponíveis na região, o sistema informa a indisponibilidade. |

---

## UC-04 — Reservar Veículo

| Identificação | UC-04 - Reservar Veículo |
|---|---|
| **Função** | Permitir que o usuário reserve um veículo disponível por até 5 minutos |
| **Atores** | Usuário |
| **Pré-condição** | O usuário deve estar autenticado e o veículo deve estar disponível |
| **Pós-condição** | O veículo é reservado para o usuário pelo período definido |
| **Fluxo principal** | 1. O usuário seleciona um veículo disponível.<br>2. O sistema verifica a disponibilidade do veículo.<br>3. O usuário confirma a reserva.<br>4. O sistema cria a reserva com validade de 5 minutos.<br>5. O sistema altera o status do veículo para Reservado.<br>6. O sistema confirma a reserva ao usuário. |
| **Fluxo Alternativo** | — |
| **Fluxo Exceção** | 2a. Caso o veículo já esteja reservado ou indisponível, o sistema solicita a seleção de outro veículo.<br>4a. Caso o tempo de reserva expire sem desbloqueio, o sistema cancela a reserva e libera o veículo. |

---

## UC-05 — Desbloquear QR Code

| Identificação | UC-05 - Desbloquear QR Code |
|---|---|
| **Função** | Permitir que o usuário desbloqueie um veículo por meio da leitura do QR Code |
| **Atores** | Usuário |
| **Pré-condição** | O usuário deve estar autenticado e próximo a um veículo disponível ou reservado |
| **Pós-condição** | O veículo é desbloqueado e fica em estado de uso |
| **Fluxo principal** | 1. O usuário escaneia o QR Code do veículo.<br>2. O sistema valida o código lido.<br>3. O sistema executa o desbloqueio do veículo.<br>4. O sistema altera o status do veículo para Em Uso.<br>5. O sistema confirma o desbloqueio e a viagem é iniciada. |
| **Fluxo Alternativo** | — |
| **Fluxo Exceção** | 2a. Caso o QR Code seja inválido, o sistema informa o erro e solicita nova leitura. |

---

## UC-06 — Realizar Viagem

| Identificação | UC-06 - Realizar Viagem |
|---|---|
| **Função** | Permitir que o usuário utilize o veículo, com monitoramento da posição em tempo real |
| **Atores** | Usuário |
| **Pré-condição** | O veículo deve estar desbloqueado e em uso |
| **Pós-condição** | A viagem é registrada com a posição do veículo atualizada periodicamente |
| **Fluxo principal** | 1. O usuário inicia a viagem.<br>2. O sistema registra a posição GPS do veículo a cada minuto.<br>3. O sistema mantém a viagem em andamento durante o uso.<br>4. O sistema acompanha o nível de bateria do veículo. |
| **Fluxo Alternativo** | — |
| **Fluxo Exceção** | 4a. Caso o nível de bateria fique abaixo de 10%, o sistema alerta o usuário e registra a necessidade de manutenção. |

---

## UC-07 — Encerrar Viagem

| Identificação | UC-07 - Encerrar Viagem |
|---|---|
| **Função** | Permitir que o usuário encerre a viagem, validando o local de estacionamento e finalizando a cobrança |
| **Atores** | Usuário |
| **Pré-condição** | Deve existir uma viagem em andamento |
| **Pós-condição** | A viagem é encerrada, o veículo é bloqueado e o valor da viagem é calculado |
| **Fluxo principal** | 1. O usuário solicita o encerramento da viagem.<br>2. O sistema obtém a posição GPS atual do veículo.<br>3. O sistema valida se o veículo está em uma zona de estacionamento permitida.<br>4. O sistema bloqueia o veículo.<br>5. O sistema calcula o valor da viagem.<br>6. O sistema exibe o resumo da viagem ao usuário. |
| **Fluxo Alternativo** | 6a. Caso o usuário devolva o veículo em uma estação de alta demanda, o sistema concede créditos para a próxima viagem. |
| **Fluxo Exceção** | 3a. Caso o veículo esteja em uma zona proibida, o sistema alerta o usuário e solicita que o veículo seja movido para uma zona permitida antes de encerrar. |

---

## UC-08 — Processar Pagamento

| Identificação | UC-08 - Processar Pagamento |
|---|---|
| **Função** | Calcular o valor da viagem aplicando descontos e processar a cobrança junto ao gateway de pagamento |
| **Atores** | Usuário, API de Pagamentos |
| **Pré-condição** | A viagem deve estar encerrada e com o valor calculado |
| **Pós-condição** | O pagamento é processado e o comprovante é emitido |
| **Fluxo principal** | 1. O usuário confirma o pagamento.<br>2. O sistema verifica o tipo de pacote do usuário (Bronze, Prata ou Ouro).<br>3. O sistema aplica os descontos do pacote sobre o valor.<br>4. O sistema verifica vínculo acadêmico e aplica desconto adicional quando aplicável.<br>5. O sistema envia a solicitação ao gateway de pagamento.<br>6. O gateway processa a transação.<br>7. O sistema confirma o pagamento e emite o comprovante. |
| **Fluxo Alternativo** | 4a. Caso o usuário possua vínculo acadêmico (estudante ou professor), o sistema aplica 20% de desconto no valor do minuto rodado. |
| **Fluxo Exceção** | 6a. Caso o pagamento seja recusado, o sistema informa a falha e solicita um novo método de pagamento. |

---

## UC-09 — Gerenciar Frota

| Identificação | UC-09 - Gerenciar Frota |
|---|---|
| **Função** | Permitir que o administrador cadastre, edite e acompanhe os veículos da frota |
| **Atores** | Administrador |
| **Pré-condição** | O administrador deve estar autenticado no sistema |
| **Pós-condição** | A frota é atualizada com as alterações realizadas |
| **Fluxo principal** | 1. O administrador acessa a funcionalidade de gerenciamento de frota.<br>2. O sistema apresenta os veículos cadastrados.<br>3. O administrador cadastra um novo veículo ou edita um existente.<br>4. O administrador define o modelo do veículo (bicicleta ou patinete).<br>5. O sistema valida as informações.<br>6. O sistema confirma a atualização da frota. |
| **Fluxo Alternativo** | 3a. O administrador seleciona um veículo existente para editar seus dados. |
| **Fluxo Exceção** | 5a. Caso as informações sejam inválidas, o sistema informa o erro e solicita correção. |

---

## UC-10 — Monitorar Frota

| Identificação | UC-10 - Monitorar Frota |
|---|---|
| **Função** | Permitir que o administrador acompanhe a frota em tempo real, identificando status e nível de bateria dos veículos |
| **Atores** | Administrador |
| **Pré-condição** | O administrador deve estar autenticado no sistema |
| **Pós-condição** | O administrador visualiza o estado atual da frota em tempo real |
| **Fluxo principal** | 1. O administrador acessa a funcionalidade de monitoramento.<br>2. O sistema lista os veículos da frota.<br>3. O sistema obtém o status e o nível de bateria de cada veículo.<br>4. O sistema exibe o painel com os dados em tempo real. |
| **Fluxo Alternativo** | — |
| **Fluxo Exceção** | 3a. Caso algum veículo esteja sem comunicação, o sistema sinaliza o veículo como indisponível no painel. |

---

## UC-11 — Gerar Ordem de Serviço

| Identificação | UC-11 - Gerar Ordem de Serviço |
|---|---|
| **Função** | Gerar ordens de serviço automáticas para recolhimento ou manutenção de veículos com defeito ou bateria crítica |
| **Atores** | Administrador |
| **Pré-condição** | Deve existir um veículo com bateria abaixo de 10% ou reportado com defeito |
| **Pós-condição** | Uma ordem de serviço é criada e atribuída à equipe de campo |
| **Fluxo principal** | 1. O sistema verifica a condição do veículo (bateria ou defeito).<br>2. O sistema gera a ordem de serviço.<br>3. O sistema atribui a ordem de serviço à equipe responsável.<br>4. O sistema confirma a criação da ordem de serviço. |
| **Fluxo Alternativo** | — |
| **Fluxo Exceção** | 1a. Caso não haja equipe disponível, a ordem de serviço permanece em aberto aguardando atribuição. |

---

## UC-12 — Gerar Relatórios

| Identificação | UC-12 - Gerar Relatórios |
|---|---|
| **Função** | Permitir que o administrador gere relatórios operacionais de utilização, faturamento e alertas |
| **Atores** | Administrador |
| **Pré-condição** | O administrador deve estar autenticado no sistema |
| **Pós-condição** | O relatório é gerado e disponibilizado ao administrador |
| **Fluxo principal** | 1. O administrador acessa a funcionalidade de relatórios.<br>2. O administrador seleciona o tipo de relatório e o período.<br>3. O sistema coleta e consolida os dados solicitados.<br>4. O sistema gera o relatório.<br>5. O sistema exibe o relatório ao administrador. |
| **Fluxo Alternativo** | — |
| **Fluxo Exceção** | 4a. Caso ocorra falha na geração, o sistema informa o erro ao administrador. |

---

## UC-13 — Gerenciar Estacionamento

| Identificação | UC-13 - Gerenciar Estacionamento |
|---|---|
| **Função** | Permitir que o administrador cadastre e gerencie as zonas de estacionamento permitidas, proibidas e silenciosas |
| **Atores** | Administrador |
| **Pré-condição** | O administrador deve estar autenticado no sistema |
| **Pós-condição** | As zonas de estacionamento são atualizadas no mapa administrativo |
| **Fluxo principal** | 1. O administrador acessa a funcionalidade de gerenciamento de zonas.<br>2. O administrador cadastra ou edita uma zona de estacionamento.<br>3. O administrador define o tipo da zona (permitida, proibida, alta demanda ou silenciosa).<br>4. O sistema aplica os limites de velocidade quando aplicável.<br>5. O sistema confirma a atualização das zonas. |
| **Fluxo Alternativo** | 2a. O administrador seleciona uma zona existente para editar seus dados. |
| **Fluxo Exceção** | 5a. Caso os dados da zona sejam inválidos, o sistema informa o erro e solicita correção. |



<img width="722" height="646" alt="image" src="https://github.com/user-attachments/assets/d0703c4c-c330-4700-a4a7-e8ee567e326a" />
