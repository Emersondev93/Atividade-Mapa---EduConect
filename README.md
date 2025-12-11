📘 EduConect – Sistema de Gerenciamento Escolar

Programa desenvolvido como atividade MAPA do curso de Análise e Desenvolvimento de Sistemas.
O EduConect é um sistema orientado a objetos para gerenciamento acadêmico, permitindo o controle de alunos, cursos, professores, turmas e avaliações de forma simples e organizada.

🚀 Tecnologias Utilizadas

Java 21

Eclipse IDE

Programação Orientada a Objetos (POO)

Arquitetura baseada em camadas (model, repository, service, ui, interfaces)

📂 Estrutura do Projeto

A estrutura principal do sistema é organizada em pacotes separados por responsabilidades:

✔ interfaces/

Contém contrato que define comportamento essencial do sistema (autenticação).

✔ model/

Classes que representam as entidades do domínio: aluno, professor, curso, turma, avaliações etc.

✔ repository/

Simula o acesso a “banco de dados” em memória, permitindo CRUD das entidades.

✔ service/

Contém regras de negócio e validações (camada intermediária entre UI e repositórios).

✔ ui/

Interface do usuário em modo console, ponto inicial da aplicação.

🧠 Funcionalidades

Cadastro de alunos, professores, cursos e turmas

Associação de alunos a turmas

Registro de notas e avaliações

Sistema básico de autenticação

Listagens e consultas

Regras de negócio encapsuladas na camada service

▶️ Como Executar o Projeto

Abra o Eclipse.

Vá em File → Import → Existing Projects into Workspace.

Selecione a pasta do projeto.

Abra a classe:
➜ ui/MainUI.java

Clique com o botão direito → Run As → Java Application.

📘 Conceitos Aplicados

Orientação a Objetos (POO)

Herança (Curso, CursoEAD, CursoPresencial)

Polimorfismo

Encapsulamento

Interfaces

Collections (listas de entidades)

Camadas de software

Boas práticas de modelagem e responsabilidades

📄 Licença

Este projeto foi criado para fins acadêmicos.
Uso livre para estudos, melhorias e aprendizado.
