


<img width="1503" height="643" alt="diagrama" src="https://github.com/user-attachments/assets/5fd0e525-7c43-4137-8933-304e8da01647" />

# Classes do Sistema

###  pessoa
Classe base do sistema, com os atributos comuns a qualquer pessoa cadastrada: cpf, nome, data de nascimento e telefone. Todos protegidos por encapsulamento, sendo acessados por meio dos métodos get cpf(), get nome() e set nome(). Não é usada diretamente; serve apenas como origem dos dados herdados por cliente e funcionário.

### endereço
Representa o endereço de uma pessoa, com rua, cidade, bairro, estado e número. Foi separada em uma classe própria e ligada a pessoa por composição, pois um endereço só existe vinculado a alguém.

### cliente
Representa o hóspede do hotel. Herda os dados de pessoa e adiciona código de cliente, associado, senha e email. É a única classe com o método autenticarSenha(), usado no login, além de fazer reserva(), consultar quarto() e editar próprios dados().

### funcionário
Representa o funcionário do hotel, com nível de acesso intermediário. Herda os dados de pessoa e adiciona cargo e código de funcionário. Concentra as ações administrativas do dia a dia: criar cliente(), editar dados cliente(), editar quarto(), criar reserva(), editar reserva(), excluir reserva(), além de consultar quarto(), consultar cliente() e consultar funcionário().

###  gerente
Herda de funcionário, ou seja, acumula todas as ações de um funcionário comum, e adiciona o nível mais alto de permissão do sistema: criar funcionário(), excluir funcionário() e excluir cliente().

### quarto
Representa um quarto do hotel, com descrição, número e status. Pertence a um andar por composição e pode ter seu status atualizado por atualizar status().

### andar
Representa um andar do hotel, identificado por uma letra, com status geral e o método possuir quarto() para vincular novos quartos a ele.

### reserva
Representa a reserva feita por um cliente, com data de entrada, data de saída e valor. É a classe que conecta cliente, funcionário e quarto: guarda quem reservou, quem atendeu (quando houve auxílio de um funcionário) e qual quarto foi reservado.


# Fluxo de Logica do Diagrama

Em pessoa, garante-se que cliente e funcionário compartilhem a mesma identidade estrutural (cpf, nome, data de nascimento, telefone), mesmo tendo permissões diferentes dentro do sistema.

O cliente pode realizar reservas em seu nome, consultar as mesmas e os quartos juntamente do status simples do quarto e andar.

Um funcionário tem acesso a um conjunto mais amplo de ações: pode cadastrar e editar dados de clientes, editar quartos, criar e editar reservas em nome de qualquer cliente, e consultar clientes, quartos e outros funcionários, Refletindo o papel de quem administra a operação do hotel no dia a dia.
O gerente herda todas essas capacidades de funcionário e adiciona o nível mais alto de controle do sistema: é o único que pode criar ou excluir outros funcionários e excluir clientes.

A estrutura física do hotel é organizada separadamente: cada andar reúne seus quartos por composição que possuem uma nomenclatura de identificação composta pela letra referente ao andar que pertence e seu numero (tornando a identificação dos quartos única), e cada quarto tem seu próprio status (livre, reservado ou interditado), atualizado por funcionários ou pelo gerente.

A reserva é o ponto de encontro do sistema, portanto toda vez que um cliente reserva um quarto, com ou sem o auxílio de um funcionário, essa transação fica registrada com as datas de entrada e saída, o valor da estadia e é vinculado ao código o cliente que realizou a reserva.


# Aplicação dos Conceitos de POO

Classes e Objetos

O sistema foi dividido em oito classes (pessoa, endereço, cliente, funcionário, gerente, reserva, andar e quarto), cada uma representando uma entidade real da rotina do hotel.

Encapsulamento

Os atributos de pessoa (cpf, nome, data de nascimento, telefone) são privados e só podem ser lidos ou alterados através dos métodos públicos get cpf(), get nome() e set nome(). O mesmo princípio se estende à senha do cliente, acessada apenas através de autenticarSenha(), nunca diretamente.

Herança

pessoa é a superclasse de cliente e funcionário, que herdam seus atributos e métodos de acesso. funcionário, por sua vez, é superclasse de gerente, formando uma herança em dois níveis: gerente herda tudo de funcionário, que herda tudo de pessoa.


Polimorfismo
As subclasses cliente e funcionário herdam dados de pessoa, possuindo papéis distintos no sistema, com permissões em diferentes níveis. As ações consultar quarto() e criar reserva(), herdadas de pessoa, concretizam o polimorfismo. Na consulta: o cliente tem acesso limitado aos dados do quarto, enquanto o funcionário tem acesso total; Na reserva: o cliente reserva um quarto para si mesmo, enquanto o funcionário realiza a reserva em nome de outro hóspede. Assim, o mesmo método apresenta comportamento diferente conforme a subclasse que o executa

