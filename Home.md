# 📝 Wiki do Projeto

## 🏷️ CAMAAR

**Integrantes**:  
- 👨‍💻 **Integrante 1**: _André Filipe _ - Matrícula: _211020992_ 
- 👨‍💻 **Integrante 2**: _Arthur Neves_ - Matrícula: _202014403_  
- 👨‍💻 **Integrante 3**: _Cauã Lima_ - Matrícula: _221018890_  
- 👨‍💻 **Integrante 4**: _Gustavo Freitas_ - Matrícula: _202037669_  
- 👨‍💻 **Integrante 5**: _Mateus Lucas_ - Matrícula: _221000080_  

## 🛠️ Escopo do Projeto

O projeto visa a criação de um Sistema para avaliação de atividades acadêmicas remotas do CIC, utlizando os conceitos e principios vistos na materia de Engenharia de Software da Universidade de Brasília

---

## 🔍 Respostas às Perguntas da Página Inicial

### 1️⃣ **Quem fez o papel de Scrum Master? E de Product Owner?**

- **Scrum Master**: _[Nome do Scrum Master]_
- **Product Owner**: _[Nome do Product Owner]_

### 2️⃣ **Quais funcionalidades serão desenvolvidas? Quais serão as regras de negócio para cada funcionalidade?**

- **Funcionalidade 1: Redefinição de senha- André Filipe**  
  **Regras de Negócio**:
  - 🔑 1-Solicitação de redefinição de senha com email válido:
        O usuário deve inserir um email válido na página de redefinição de senha.
	O sistema deve verificar se o email está presente no banco de dados.
	Se o email for válido, o sistema envia um link para a página de troca de senha.
	O usuário é redirecionado para a página de troca de senha, onde ele pode definir uma nova senha.
  
  - 🔑 2-Redefinição de senha com nova senha:
        O usuário deve inserir uma nova senha na página de troca de senha.
	O sistema atualiza a senha do usuário.
 
  - 🔑 3-Solicitação de redefinição de senha com email inválido:
        Caso o usuário insira um email inválido na página de redefinição de senha.
	O sistema verifica se o email está presente no banco de dados.
	Se o email não for encontrado, o sistema deve exibir uma mensagem de erro 
 
  - 🔑 4-Segurança e privacidade:
        O sistema não exibe nenhuma informação confidencial sobre a conta do usuário, como a senha atual.
	O processo de redefinição de senha deve ser transparente, garantindo que apenas o usuário autorizado tenha acesso à funcionalidade de alteração 
        de senha.


- **Funcionalidade 2: Sistema de Login- André Filipe**  
  **Regras de Negócio**:
  - 🔑 1-Login bem-sucedido com e-mail:
	O usuário deve estar na página de login.
	O sistema valida o e-mail e a senha inseridos.
	Se o e-mail e a senha forem válidos e correspondem ao cadastro, o usuário é redirecionado para a página inicial.
  
   - 🔑 2-Login bem-sucedido com matrícula:
	O usuário deve estar na página de login.
	O sistema valida tambem a matrícula e a senha inseridas.
	Se a matrícula e a senha forem válidas, o usuário é redirecionado para a página inicial.

    - 🔑 3-Usuário professor e admin acessa o sistema:
	Se o usuário é um professor com o atributo "administrador" marcado como verdadeiro.
	Após o login bem-sucedido, o sistema valida as permissões de administrador.
	O sistema exibe a opção "Gerenciamento" no menu lateral do professor administrador.
     
    - 🔑 4-Usuário professor não admin acessa o sistema:
	Se o usuário é um professor com o atributo "administrador" marcado como falso.
	Após o login bem-sucedido, o sistema valida as permissões de administrador.
        O sistema não exibe a opção "Gerenciamento" no menu lateral do professor não administrador.

    - 🔑 5-Login com credenciais inválidas:
	O usuário deve estar na página de login.
	O sistema valida o e-mail ou matrícula e a senha inseridos.
	Se as credenciais não forem válidas (não correspondem a nenhum usuario cadastrado no banco de dados), o sistema mantém o usuário na página de 
        login.
	O sistema exibe uma mensagem de erro para Email ou senha inválidos.
- **Funcionalidade 3: Gerar relatório do administrador- André Filipe**  
  **Regras de Negócio**:
  - 🔑1-Geração de CSV para formulários com respostas:
	Quando o administrador seleciona um formulário que contém perguntas e respostas associadas, e clica para gerar um arquivo csv o sistema deve 
        gerar um arquivo CSV contendo as perguntas e respostas do formulario.
	O nome do arquivo CSV gerado será formatado nesse padrao relatorio_formulario_Turma_X.csv, onde X é o nome da turma associada ao formulário.
  
   - 🔑 2-Mensagem de erro para formulários sem respostas:
	Quando o administrador seleciona um formulário que não possui respostas associadas, o sistema deve exibir uma mensagem de erro informando que 
        "Este formulário não possui resultados para exportar."
	Não deve ser gerado ou baixado nenhum arquivo CSV.
    
   - 🔑 3-Formulário sem perguntas:
	Se o formulário não tiver perguntas cadastradas, ele também não deve gerar um arquivo CSV.
	O sistema deve exibir a mesma mensagem de erro: "Este formulário não possui resultados para exportar."
 
   - 🔑 4-Exportação de dados:
	A exportação de dados em formato CSV deve incluir todas as respostas registradas até o momento.

    - 🔑 5-Autorização do Administrador:
	Apenas administradores devem ter permissão para acessar a funcionalidade de exportação para CSV.
	O sistema deve verificar que o usuário está autenticado como administrador antes de permitir a exportação de resultados.

    - 🔑 6-Formatação do CSV:
	O arquivo CSV gerado deve estar corretamente formatado e com as colunas correspondentes a perguntas e respostas, para garantir a legibilidade e 
        uso adequado dos dados exportados.

- **Funcionalidade 4: Responder formulário- André Filipe**  
  **Regras de Negócio**:
  - 🔑 1-Acesso ao questionário:
	O participante deve estar logado no sistema.
	O participante deve estar na página inicial.
	O sistema exibe a lista de formulários disponíveis para as turmas em que o participante está matriculado.
	Ao clicar no link do questionário correspondente à turma do participante ele é redirecionado para a página de preenchimento do questionário dessa 
        turma.

  - 🔑 2-Preenchimento e envio do questionário com sucesso:
	O participante visualiza todas as perguntas do questionário da sua turma.
	O participante deve preencher todas as perguntas obrigatórias.
	O participante deve enviar suas respostas clicando no botão "Enviar Resposta".
	O sistema valida se todas as perguntas obrigatórias foram preenchidas.
	Se todas as perguntas obrigatórias forem respondidas, o sistema registra as respostas e exibe uma mensagem de sucesso.
 
 - 🔑 3-Tentativa de envio sem preencher todas as perguntas obrigatórias:
	O participante visualiza todas as perguntas do questionário.
	caso o participante tente enviar o questionário sem preencher algumas das perguntas obrigatórias.
	O sistema detecta que algumas perguntas obrigatórias estão em branco.
	O sistema exibe a mensagem de erro solicitando a o participante responder todos os campos obrigatorios.
	O questionário não é enviado caso esses campos estejam vazios e as respostas não são registradas.
 
- 🔑 4-Segurança e integridade dos dados:
	O sistema garante que apenas respostas válidas e completas sejam registradas.
	O sistema impede o envio de questionários incompletos.
	As respostas dos participantes são registradas de forma segura e confidencial no banco de dados.


- **Funcionalidade 5: Criação de formulario- Arthur Neves**  
  **Regras de Negócio**:
  - 🔑 _[Regra 1]_ O campo "Nome do formulário" é obrigatório
  - 🔑 _[Regra 2]_ Só é possível criar um formulário caso tenha alguma materia associada, template e tenha pelo menos um campo

- **Funcionalidade 6: Edição e deleção de templates- Arthur Neves**
  **Regras de Negócio**:
  - 🔑 _[Regra 1]_ O campo "Nome do template" é obrigatório
  - 🔑 _[Regra 2]_ Toda vez que se edita ou deleta um template é gerado um novo template para que não afete os formulários ja criados, caso não haja nenhum, então o template "antigo" é apagado do banco
  - 🔑 _[Regra 3]_ Não é possível salvar um template que foi editado para que não haja nenhum campo.

- **Funcionalidade 7: Importar dados do SIGAA- Arthur Neves**  
  **Regras de Negócio**:
  - 🔑 _[Regra 1]_ Só será executada a consulta de busca dos dados nas sequintes condições: caso não exista materias ou tenha se passado 1 mês desde a ultima consulta

- **Funcionalidade 8: Visualização dos templates criados- Cauã Lima**  
  **Regras de Negócio**:
  - 🔑 _[Regra 1]_ Apenas administradores autenticados podem acessar a funcionalidade de gerenciamento de templates.
  - 🔑 _[Regra 2]_ A lista de templates deve exibir:
      Nome do template.  
      Ícones de ações: "Editar" e "Excluir".
  - 🔑 _[Regra 3]_ Ao clicar no ícone "Excluir" de um template:
      O sistema deve exibir uma mensagem de confirmação: "Tem certeza de que deseja excluir o template 'Avaliação 1'?"
      Caso confirmado, o template deve ser removido da lista, e a mensagem "Template 'Avaliação 1' excluído com sucesso" deve ser exibida.

- **Funcionalidade 9: Sistema de gerenciamento por departamento- Cauã Lima**  
  **Regras de Negócio**:
  - 🔑 _[Regra 1]_ A página de resultados deve apresentar filtros obrigatórios para:
Código da Turma: Identificador único da turma (e.g., "CIC1024").
Semestre: Período acadêmico correspondente (e.g., "2024.1").
  - 🔑 _[Regra 2]_ O administrador deve ser capaz de aplicar os filtros "Código" e "Semestre" para visualizar os resultados.
Caso os filtros sejam aplicados com sucesso:
Exibir os resultados correspondentes ao código e semestre selecionados.
Caso nenhum dado seja encontrado para os filtros aplicados:
Exibir mensagem: "Nenhum dado encontrado para os filtros aplicados."
Exibir uma tabela de resultados vazia.

- **Funcionalidade 10: Criar formulário de avaliação- Cauã Lima**  
  **Regras de Negócio**:
  - 🔑 _[Regra 1]_ Apenas administradores autenticados podem acessar a funcionalidade de envio de formulários.
  - 🔑 _[Regra 2]_ A página de envio de formulários deve carregar:
Lista de templates disponíveis.
Filtros de seleção, como "Código" (da turma) e "Semestre".
  - 🔑 _[Regra 3]_ A lista de templates deve exibir apenas templates ativos e disponíveis.
  - 🔑 _[Regra 4]_ O administrador deve aplicar filtros para selecionar a turma específica, incluindo:
Código da Turma: Representa a identificação única de cada turma (e.g., "CIC1024").
Semestre: Representa o período acadêmico (e.g., "2024.1").
Se não houver resultados para os filtros aplicados, o sistema deve exibir:
Mensagem: "Nenhuma turma encontrada para os filtros aplicados."
  - 🔑 _[Regra 5]_ Após selecionar um template e aplicar os filtros, o administrador pode clicar em "Enviar Formulário".
Caso o envio seja bem-sucedido:
Exibir a mensagem: "Formulário enviado com sucesso!"
Caso ocorra uma falha no envio:
O formulário não deve ser enviado.

- **Funcionalidade 11: Visualização de formularios para responder- Gustavo Freitas**  
  **Regras de Negócio**:
  - 🔑 _[Regra 1]_ Só será executada a consulta de busca dos dados nas sequintes condições: caso não exista materias ou tenha se passado 1 mês desde a ultima consulta
  - 🔑 _[Regra 2]_

- **Funcionalidade 12: Cadastrar usuários do sistema- Gustavo Freitas**  
  **Regras de Negócio**:
  - 🔑 _[Regra 1]_ Só será executada a consulta de busca dos dados nas sequintes condições: caso não exista materias ou tenha se passado 1 mês desde a ultima consulta
  - 🔑 _[Regra 2]_

- **Funcionalidade 13: Sistema de definição de senha- Gustavo Freitas**  
  **Regras de Negócio**:
  - 🔑 _[Regra 1]_ Só será executada a consulta de busca dos dados nas sequintes condições: caso não exista materias ou tenha se passado 1 mês desde a ultima consulta
  - 🔑 _[Regra 2]_

- **Funcionalidade 14: Visualização de resultados dos formulários - Mateus Lucas**  

  **Regras de Negócio**:
  - 🔑 **Permissão de Acesso**:  
  Apenas um **Administrador** pode acessar a funcionalidade de visualização dos resultados dos formulários.  
  - 🔑 **Geração de Relatório**:  
  O **Administrador** pode **gerar relatórios** a partir das respostas de um formulário.  
  Ao clicar no botão **"gerar relatório"**, o sistema deve **criar o relatório** com base nas respostas presentes no banco de dados.  
  O relatório gerado deve ser **exibido ao Administrador**.  
  - 🔑 **Tratamento de Erros**:  
  Se não houver **dados suficientes** para gerar um relatório (por exemplo, se as respostas dos formulários não forem suficientes), o sistema deve 
  **exibir uma mensagem de erro** informando a falha.  
  O sistema deve **exibir a página inicial** de visualização dos formulários novamente após a falha na geração do relatório.  

- **Funcionalidade 15: Atualizar base de dados com os dados do SIGAA - Mateus Lucas**  

  **Regras de Negócio**:
  - 🔑 **Autenticação e Permissão**:  
  Apenas um **Administrador** tem permissão para alterar dados no sistema.  
  - 🔑 **Atualização de Dados**:  
  O **Administrador** pode selecionar um dado específico no sistema (exemplo: `rootPassword`) e **atualizá-lo**.  
  O dado deve ser **modificado corretamente** no banco de dados com a nova informação fornecida.  
  Caso a alteração seja bem-sucedida, o sistema deve **informar o Administrador** que a alteração foi realizada com sucesso.  
  - 🔑 **Tratamento de Erros**:  
  Se ocorrer um erro no banco de dados ao tentar realizar a alteração, o sistema deve **notificar o Administrador** com uma mensagem de erro.  

- **Funcionalidade 16: Criar template de formulário - Mateus Lucas**  

  **Regras de Negócio**:
  - 🔑 **Permissão de Acesso**:  
  Apenas um **Administrador** pode criar templates de formulários no sistema.  
  - 🔑 **Criação de Templates**:  
  O **Administrador** deve **fornecer as questões** para o novo template de formulário.  
  O template é criado ao clicar no botão **"criar template"**.  
  Após a criação, o sistema deve **exibir o template de formulário** criado, com as questões fornecidas.  
  - 🔑 **Validação de Dados**:  
  O sistema deve validar se **há questões suficientes** para criar o template.  
  Se o **Administrador** tentar criar um template sem questões suficientes, o sistema deve **exibir uma mensagem de erro** informando que não é possível 
  criar o template.  
  O template deve ser exibido para o **Administrador** com a opção de adicionar mais questões, caso necessário.  

### 3️⃣ **Qual a política de branching utilizada pelo grupo?**

- **Branch principal**: `main`
- **Branches de desenvolvimento**: Cada funcionalidade terá uma branch própria, criada a partir da branch `main`, com o seguinte padrão de nomenclatura: `nome-da-funcionalidade`.
- **Branches de correções (Hotfixes)**: `hotfix/nome-do-hotfix`
- **Merge**: Todo código desenvolvido nas branches de funcionalidades será revisado e, após aprovação, será **mergeado** de volta à branch `main` por meio de pull requests.


## 🔚 Conclusão

Esta página contém uma visão geral do nosso projeto, com detalhes sobre as funcionalidades, responsáveis, políticas de branching e as histórias de usuário com os pontos atribuídos para o cálculo da métrica de velocity.  
Durante o andamento do projeto, as páginas da Wiki serão atualizadas para refletir o progresso e mudanças no desenvolvimento.
