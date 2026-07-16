# Requisitos Funcionais

   **Autenticação e Recuperação de Senha**

* RF01 — O sistema deve permitir que o cliente realize login informando código de usuário e senha.

* RF02 — O sistema deve exibir mensagem informando que o login não foi encontrado, oferecendo a opção de cadastro, caso as credenciais não existam.

* RF03 — O sistema deve permitir que o cliente solicite recuperação de senha informando o e-mail cadastrado.

* RF04 — Após validação do e-mail, o sistema deve permitir que o cliente defina uma nova senha.

     **Cadastro de Cliente**

* RF05 — O sistema deve permitir o cadastro de um novo cliente, coletando nome completo, CPF, data de nascimento, endereço, e-mail e telefone.

* RF06 — O sistema deve aguardar confirmação explícita do usuário (botão "Finalizar Cadastro") antes de gravar os dados do cliente.

* RF07 — O sistema deve gerar automaticamente um código de cliente único e imutável no momento do cadastro.

     **Dados do Cliente**

* RF08 — O sistema deve permitir que o cliente visualize seus dados cadastrais (nome, CPF, data de nascimento, endereço, e-mail, telefone e código do cliente).

* RF09 — O sistema deve permitir a edição dos dados cadastrais do cliente, exceto o código do cliente, que é imutável.

* RF10 — O sistema deve aguardar confirmação explícita do usuário (botão "Finalizar Edição") antes de gravar as alterações.

     **Navegação Principal**

* RF11 — O sistema deve exibir uma página inicial do cliente com acesso às opções: Meus Dados, Fazer Reserva e Minhas Reservas.

     **Reservas de Quartos**

* RF12 — O sistema deve permitir que o cliente selecione um andar (Andar A, B ou C) para localizar quartos disponíveis.

* RF13 — O sistema deve listar os quartos disponíveis em cada andar (ex.: Quarto A1, A2, A3).

* RF14 — O sistema deve exibir os detalhes de cada quarto (capacidade, comodidades como ar-condicionado, wi-fi e frigobar, e quantidade de banheiros).

* RF15 — O sistema deve permitir que o cliente informe uma data e verifique a disponibilidade do quarto para reserva.

* RF16 — Caso o quarto esteja indisponível na data escolhida, o sistema deve informar "Quarto reservado nessa data" e permitir retornar à consulta.

* RF17 — Caso o quarto esteja disponível, o sistema deve exibir o valor da diária e solicitar código do cliente e número do quarto para confirmar a reserva.

* RF18 — O sistema deve permitir que o cliente consulte suas reservas ativas, exibindo data da reserva e quarto reservado.

* RF19 — Caso o cliente não possua reservas, o sistema deve exibir a mensagem "Você não tem reservas" com opção de fazer uma nova reserva.

* RF20 — O sistema deve permitir que o cliente cancele (apague) uma reserva existente.

     **Pagamento e Confirmação**

* RF21 — Ao concluir uma reserva, o sistema deve informar que o cliente possui um prazo de 5 minutos para efetuar o pagamento.

* RF22 — O sistema deve oferecer as opções de pagamento via PIX ou Transferência.

* RF23 — O sistema deve realizar o cancelamento da reserva automaticamente caso o pagamento não seja realizado dentro do prazo estabelecido.

* RF24 — O sistema deve exibir confirmação ao cliente quando uma reserva for cancelada com sucesso, com opção de retornar à visualização dos quartos.



# Requisitos Não Funcionais


* RNF01 — O código do cliente deve ser único no sistema e não pode ser alterado após a geração, sendo vinculado a reservas e pagamentos.

* RNF02 — O sistema deve controlar a expiração automática do prazo de pagamento (5 minutos) por meio de um temporizador, liberando o quarto para nova reserva caso o prazo expire.

* RNF03 — O sistema deve garantir que dois clientes não consigam reservar o mesmo quarto na mesma data simultaneamente (controle de concorrência).

* RNF04 — O sistema deve manter registro (log) de operações críticas: cadastro, edição de dados, criação e cancelamento de reservas e pagamentos.

* RNF05 — O sistema deve seguir princípios de usabilidade, mantendo procedimentos simplificados perante ações de seleção do quarto e a confirmação da reserva.

