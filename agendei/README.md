App de Agendamentos de Serviços


Nome da equipe:
Tech Schedulers


Integrantes:
Fernanda Lemos;
Dailane Santos.


Descrição do projeto:
Aplicativo mobile desenvolvido em React Native com o objetivo de permitir que usuários encontrem clínicas e profissionais e realizem agendamentos de serviços de forma rápida e intuitiva.


O app simula o fluxo completo de um usuário:
1. Abertura do aplicativo;
2. Login;
3. Escolha de categoria;
4. Seleção de clínica;
5. Escolha do serviço;
6. Agendamento de data e horário;
7. Visualização das reservas.


O foco do projeto foi criar uma experiência moderna com animações, navegação fluida e interface amigável.


Tecnologias utilizadas:
React Native;
Expo;
React Navigation (Stack Navigator);
JavaScript (ES6+);
Animated API.


Estrutura de navegação:
O app utiliza Stack Navigation com as seguintes telas:
Splash → Login → Home → Médico → Clínica → Agendar → Reservas → Perfil


Telas do aplicativo:
1. Splash Screen
Arquivo: splashScreen.js
Tela inicial exibida ao abrir o app.
Mostra a logo do aplicativo;
Exibe indicador de carregamento;
Redireciona automaticamente para a tela de login após 3 segundos.


2. Login Screen
Arquivo: loginScreen.js
Tela de autenticação com animações.
Funcionalidades:
Logo animada descendo ao abrir;
Inputs com efeito fade e slide;
Botão com animação de escala e cor ao interagir;
Animação de shake quando login falha;
Validação simples de e-mail e senha.


Credenciais de teste:
Email: [lemmosfernanda3@gmail.com](mailto:lemmosfernanda3@gmail.com)
Senha: 1234


3. Home Screen
Arquivo: homeScreen.js
Tela principal do aplicativo.
Funções:
Campo para informar cidade;
Grid de categorias de serviços;
Barra inferior de navegação;
Acesso à categoria Médico.


Categorias exibidas:
Médico;
Dentista;
Cabeleireiro;
Personal;
Petshop;
Pilates;
Manicure;
Nutricionista;
Lava Car.


4. Médico Screen
Arquivo: medicoScreen.js
Tela de busca de clínicas médicas.


Recursos:
Campo de pesquisa;
Lista filtrável de clínicas;
Navegação para detalhes da clínica;
Tab bar inferior.


5. Clínica Screen
Arquivo: clinicaScreen.js
Exibe detalhes da clínica selecionada.


Informações exibidas:
Nome da clínica;
Endereço;
Bairro;
Telefone;
Lista de serviços disponíveis.


Cada serviço possui botão Agendar.


6. Agendar Screen
Arquivo: agendarScreen.js
Tela principal de agendamento.


Funcionalidades:
Calendário interativo;
Seleção de data;
Seleção de horário disponível;
Validação de campos obrigatórios;
Confirmação da reserva.


Ao confirmar, a reserva é enviada para a tela de reservas.


7. Reservas Screen
Arquivo: reservasScreen.js
Tela responsável por mostrar os agendamentos realizados pelo usuário.


Informações exibidas:
Serviço agendado;
Clínica;
Data e horário;
Endereço;
Valor.


8. Profile Screen
Arquivo: profileScreen.js
Tela de perfil do usuário.


Funções:
Área destinada a informações pessoais;
Espaço preparado para funcionalidades futuras (edição de perfil, logout, etc.)


Como executar o projeto
1. Instale as dependências:
   npm install


2. Inicie o projeto:
   npx expo start


3. Execute no celular:
Instale o aplicativo Expo Go;
Escaneie o QR Code exibido no terminal




Observações
Este projeto é um protótipo funcional focado no front-end.
Pode ser expandido futuramente com:
Backend;
Banco de dados;
Autenticação real;
Pagamentos online.


Projeto desenvolvido para fins acadêmicos.



