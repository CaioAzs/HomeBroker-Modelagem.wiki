### UC-01: Login no sistema

| **Aspecto**        | **Descrição**                                                                                                                                                               |
|--------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Função**         | Permite que um usuário autenticado acesse o sistema fornecendo suas credenciais (e-mail e senha).                                                                            |
| **Atores**         | Usuário                                                                                                                                                                     |
| **Pré-condições**  | - O usuário deve possuir cadastrado no sistema.<br>- O servidor deve estar disponível para login.                                                          |
| **Pós-Condição**   | - O usuário é autenticado e ganha acesso às funcionalidades do sistema.<br>                    |
| **Fluxo Principal**| 1. O usuário acessa a página de login do sistema.<br>2. O sistema apresenta os campos para inserção de e-mail e senha.<br>3. O sistema valida as credenciais fornecidas.<br>4. Se as credenciais estiverem corretas, o sistema autentica o usuário e redireciona para a página inicial ou dashboard. |
| **Fluxo Alternativo** | 1. O usuário opta por fazer login utilizando suas credenciais de uma conta de terceiros (ex.: Google, Facebook).<br>1.1. O sistema redireciona o usuário para a página de autenticação da plataforma escolhida.<br>1.2. Após a autenticação bem-sucedida na plataforma externa, o sistema autentica o usuário e redireciona para a página inicial |
| **Fluxo de Exceção** | 1. Se as credenciais fornecidas estiverem incorretas, o sistema exibe uma mensagem de erro indicando que o e-mail ou a senha estão inválidos.<br>1.1. O sistema oferece ao usuário a opção de tentar novamente ou de recuperar a senha.<br>2. Se o usuário esquecer a senha, ele pode clicar em "Esqueci minha senha" e seguir o fluxo de recuperação. |

---

### UC-02: Cadastrar no sistema

| **Aspecto**        | **Descrição**                                                                                                                                                               |
|--------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Função**         | Permite que um novo usuário se cadastre no sistema fornecendo suas informações.                                                                                     |
| **Atores**         | Usuário                                                                                                                                                                     |
| **Pré-condições**  | O sistema está disponível para cadastro.                                                                                                                                         |
| **Pós-Condição**   | O usuário é cadastrado no sistema e pode logar.                                                                                                      |
| **Fluxo Principal**| 1. O usuário acessa a página de cadastro do sistema.<br>2. O sistema apresenta os campos para o usuário inserir suas informações (nome, e-mail, senha, documento).<br>3. O sistema valida as informações inseridas.<br>4. Se as informações estiverem corretas, o sistema cria uma nova conta de usuário e exibe uma mensagem de sucesso.<br>5. O usuário é redirecionado para a página de login. |
| **Fluxo Alternativo** | 1. O usuário opta por fazer cadastro usando suas credenciais da conta do Google ou outra plataforma.<br>2. Após o cadastro bem-sucedido, o sistema redireciona o usuário de volta para o aplicativo. |
| **Fluxo de Exceção** | 1. Se as informações fornecidas estiverem incorretas ou incompletas, o sistema exibe uma mensagem de erro indicando os campos que precisam ser corrigidos.<br>1.1. O sistema oferece ao usuário a opção de tentar novamente ou de redefinir as informações. |

---

### UC-03: Consultar OC

| **Aspecto**        | **Descrição**                                                                                                                                                               |
|--------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Função**         | Permite que o usuário consulte as ordens de compra registradas no sistema.                                                                                                   |
| **Atores**         | Usuário                                                                                                                                                                     |
| **Pré-condições**  | O usuário deve estar autenticado no sistema e ter realizado ordens de compra previamente.                                                                                                                                |
| **Pós-Condição**   | O usuário visualiza a lista de ordens de compra (OC) registradas.                                                                                                           |
| **Fluxo Principal**| 1. O usuário acessa a página de consulta de OC.<br>2. O sistema exibe as OC registradas.<br>3. O usuário pode selecionar uma OC específica para ver detalhes adicionais. |
| **Fluxo Alternativo** | Não há |
| **Fluxo de Exceção** | 1. Se não houver OC registrada no sistema, o sistema exibe uma mensagem informando que não há registros disponíveis. |

---

### UC-04: Permitir o envio de OC

| **Aspecto**        | **Descrição**                                                                                                                                                               |
|--------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Função**         | Permite que o usuário envie uma nova ordem de compra (OC) no sistema.                                                                                                       |
| **Atores**         | Usuário                                                                                                                                                                     |
| **Pré-condições**  | O usuário deve estar autenticado no sistema.                                                                                                                                |
| **Pós-Condição**   | A nova OC é registrada no sistema e fica pronta para execução.                                                                                                          |
| **Fluxo Principal**| 1. O usuário acessa a página de envio de OC.<br>2. O sistema exibe um formulário para o envio de OC.<br>3. O usuário preenche os campos obrigatórios.<br>4. O sistema registra a OC e exibe uma confirmação de sucesso. |
| **Fluxo Alternativo** | Não há |
| **Fluxo de Exceção** | 1. Se houver erros nas informações fornecidas, o sistema exibe uma mensagem de erro e permite que o usuário corrija os dados. |

---

### UC-05: Modificar OC

| **Aspecto**        | **Descrição**                                                                                                                                                               |
|--------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Função**         | Permite que o usuário modifique uma ordem de compra existente.                                                                                                              |
| **Atores**         | Usuário                                                                                                                                                                     |
| **Pré-condições**  | O usuário deve estar autenticado e autorizado a modificar OC. A OC deve estar em um estado que permita modificações (não executada).                                       |
| **Pós-Condição**   | A OC é atualizada com as novas informações fornecidas pelo usuário.                                                                                                        |
| **Fluxo Principal**| 1. O usuário acessa a página de consulta de OC.<br>2. O sistema exibe as OC disponíveis.<br>3. O usuário seleciona a OC que deseja modificar.<br>4. O sistema exibe um formulário com as informações atuais da OC.<br>5. O usuário edita os campos desejados<br>6. O sistema atualiza a OC e exibe uma mensagem de confirmação. |
| **Fluxo Alternativo** | Não há |
| **Fluxo de Exceção** | 1. Se a OC não puder ser modificada (por erro do sistema ou qualquer motivo que seja), o sistema exibe uma mensagem informando que a modificação não é permitida. |

---

### UC-06: Permitir o envio de OC por gatilho

| **Aspecto**        | **Descrição**                                                                                                                                                               |
|--------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Função**         | Permite que o usuário envie uma ordem de compra que será enviada automaticamente quando os gatilhos forem atendidos.                             |
| **Atores**         | Usuário                                                                                                                                                                     |
| **Pré-condições**  | O usuário deve estar logado.                                                                                                      |
| **Pós-Condição**   | A OC por gatilho é configurada e aguarda os gatilhos para ser enviada.                                                                                 |
| **Fluxo Principal**| 1. O usuário acessa a página de envio de OC por gatilho.<br>2. O sistema exibe um formulário para o envio de OC com campos adicionais para a definição dos gatilhos.<br>3. O usuário preenche os campos necessários e define condições do gatilho. <br>6. O sistema registra a OC por gatilho e exibe uma confirmação.<br>6. A OC fica pendente no sistema, aguardando as condições definidas. |
| **Fluxo Alternativo** | Não há |
| **Fluxo de Exceção** | 1. Se houver erros nas condições de gatilho, o sistema exibe uma mensagem de erro e permite que o usuário corrija os dados. |

---

### UC-07: Cancelar a OC

| **Aspecto**        | **Descrição**                                                                                                                                                               |
|--------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Função**         | Permite que o usuário cancele uma ordem de compra.                                                                                                                          |
| **Atores**         | Usuário                                                                                                                                                                     |
| **Pré-condições**  | O usuário deve estar autenticado e autorizado a cancelar OC. A OC deve estar em um estado que permita o cancelamento.                                      |
| **Pós-Condição**   | A OC é cancelada e removida da lista de OC ativas.                                                                                                                          |
| **Fluxo Principal**| 1. O usuário acessa a página de consulta de OC.<br>2. O sistema exibe as OCs.<br>3. O usuário seleciona a OC que deseja cancelar.<br>4. O sistema cancela a OC e exibe uma mensagem de confirmação. |
| **Fluxo Alternativo** | 1. O usuário pode optar por não cancelar a OC após visualizar a confirmação.<br>1.1. O sistema mantém a OC original e retorna para a lista de OC. |
| **Fluxo de Exceção** | 1. Se a OC não puder ser cancelada (por exemplo, já foi executada), o sistema exibe uma mensagem informando que o cancelamento não é permitido. |

---

### UC-08: Permitir consulta de status da OC
Aspecto | Descrição
-- | --
Função | Permite que o usuário consulte o status de uma ordem de compra.
Atores | Usuário
Pré-condições | O usuário deve estar autenticado no sistema.
Pós-Condição | O usuário visualiza o status atual da OC consultada.
Fluxo Principal | 1. O usuário acessa a página de consulta de OC.<br>2. O sistema exibe as OC registradas.<br>3. O sistema exibe o status atual da OC (ex.: pendente, executada, cancelada).
Fluxo Alternativo | Não há
Fluxo de Exceção | 1. Se não houver OC registrada no sistema, o sistema mostra uma mensagem informando que não há registros.

---

### UC-09: Consultar histórico de OC

| **Aspecto**        | **Descrição**                                                                                                                                                               |
|--------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Função**         | Permite que o usuário consulte o histórico de OC registradas no sistema.                                                                                       |
| **Atores**         | Usuário                                                                                                                                                                     |
| **Pré-condições**  | O usuário deve estar autenticado no sistema e ter realizado OCs previamente.                                                                                                                                |
| **Pós-Condição**   | O usuário visualiza o histórico de OC registradas.                                                                                                                          |
| **Fluxo Principal**| 1. O sistema exibe o histórico das OC registradas.<br>2. O sistema exibe os detalhes da OC selecionada. |
| **Fluxo Alternativo** | Não há. |
| **Fluxo de Exceção** | 1. Se não houver OC no histórico, o sistema exibe uma mensagem informando que não há registros. |

---

### UC-10: Gerenciar acessos e usuários da plataforma

| Aspecto            | Descrição                                                                                                                                                                   |
|--------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Função**         | Permite que a equipe de suporte gerencie os acessos e usuários da plataforma.                                                                                                 |
| **Atores**         | Usuário e Suporte                                                                                                                                                             |
| **Pré-condições**  | O usuário deve estar autenticado como administrador do sistema.                                                                                                              |
| **Pós-condições**  | As mudanças nos acessos e usuários são aplicadas conforme as ações do administrador.                                                                                          |
| **Fluxo Principal**| 1. O administrador acessa a página de gerenciamento de usuários.<br>2. O sistema exibe a lista de usuários cadastrados e suas permissões.<br>3. O administrador seleciona a ação desejada (criar, modificar, remover).<br>4. O sistema exibe um formulário ou confirmação, dependendo da ação escolhida.<br>5. O administrador preenche os campos necessários ou confirma a ação.<br>6. O sistema aplica as mudanças e exibe uma mensagem de confirmação. |
| **Fluxo Alternativo** | 1. O administrador pode optar por não realizar a ação.<br>2. O sistema não aplica as mudanças.<br>3. O administrador é retornado para a visão de lista de usuários.         |
| **Fluxo de Exceção** | 1. Se ocorrer um erro durante a ação (por exemplo, o usuário já existe ou não pode ser removido), o sistema exibe uma mensagem de erro e permite que o administrador altere as informações ou cancele a ação. |

---

### UC-11: Consultar métricas de abertura, fechamento, máxima e mínima diária

| Aspecto        | Descrição                                                                                                                                                               |
|--------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Função         | Permite que o usuário consulte as métricas diárias de ações, como preço de abertura, fechamento, máxima e mínima.                                                            |
| Atores         | Usuário e B3                                                                                                                                                                    |
| Pré-condições  | O usuário deve estar logado no sistema.                                                                                                                                |
| Pós-Condição   | O usuário visualiza as métricas diárias das ações consultadas.                                                                                                             |
| Fluxo Principal| 1. O usuário seleciona a ação e intervalo de data.<br>2. O sistema exibe as métricas diárias da ação selecionada (abertura, fechamento, máxima, mínima) segundo dados fornecidos pela  **B3**. |
| Fluxo Alternativo | Não há. |
| Fluxo de Exceção | 1. Se não houver dados para a ação selecionada, o sistema exibe uma mensagem informando que não há métricas. |

---

### UC-12: Cotar ações em carteira

| Aspecto        | Descrição                                                                                                                                                               |
|--------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Função         | Permite que o usuário obtenha cotações atualizadas das ações em sua carteira.                                                                                                |
| Atores         | Usuário e B3                                                                                                                                                                    |
| Pré-condições  | O usuário deve estar logado no sistema e ter uma carteira de ações cadastrada.                                                                                          |
| Pós-Condição   | O usuário visualiza as cotações atualizadas das ações em sua carteira.                                                                                                      |
| Fluxo Principal| 1. O sistema exibe a lista de ações presentes na carteira.<br>2. O usuário solicita a cotação atualizada das ações.<br>3. O sistema exibe as cotações atualizadas. |
| Fluxo Alternativo | Não há |
| Fluxo de Exceção | 1. Se não houver ações, o sistema exibe uma mensagem informando que a carteira está vazia. |

---

### UC-13: Efetuar OV

| Aspecto        | Descrição                                                                                                                                                               |
|--------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Função         | Permite que o usuário efetue uma ordem de venda (OV) no sistema.                                                                                                            |
| Atores         | Usuário                                                                                                                                                                     |
| Pré-condições  | O usuário deve estar logado no sistema.                                                                                          |
| Pós-Condição   | A OV é registrada no sistema e fica disponível para execução.                                                                                                              |
| Fluxo Principal| 1. O usuário acessa a página de envio de OV.<br>2. O sistema exibe um formulário para o envio de OV.<br>3. O usuário preenche o formulário.<br>4. Se as informações estiverem corretas, o sistema registra a OV e exibe uma confirmação de sucesso. |
| Fluxo Alternativo | Nenhum |
| Fluxo de Exceção | 1. Se houver erros nas informações, o sistema exibe um erro e permite que o usuário corrija os dados. |

---

### UC-14: Permitir o envio de OV por gatilho

| Aspecto        | Descrição                                                                                                                                                               |
|--------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Função         | Permite que o usuário configure uma ordem de venda que será enviada automaticamente quando determinadas condições forem atendidas (gatilhos).                               |
| Atores         | Usuário                                                                                                                                                                     |
| Pré-condições  | O usuário deve estar logado.                                                                                                      |
| Pós-Condição   | A OV por gatilho é configurada e ficará aguardando as condições definidas para ser enviada.                                                                                 |
| Fluxo Principal| 1. O usuário acessa a página de envio de OV por gatilho.<br>2. O sistema exibe um formulário para o envio de OV com campos adicionais para a definição dos gatilhos.<br>3. O usuário define as condições de gatilho.<br>4. O sistema valida as informações.<br>5. Se as informações estiverem corretas, o sistema registra a OV por gatilho e exibe uma confirmação.<br>6. A OV fica pendente no sistema, aguardando as condições definidas. |
| Fluxo Alternativo | Nenhum |
| Fluxo de Exceção | 1. Se possuir erros nas informações fornecidas ou nas condições de gatilho, o sistema exibe uma mensagem de erro e permite que o usuário as corrija. |

---

### UC-15: Modificar OV

| Aspecto            | Descrição                                                                                                         |
|--------------------|-------------------------------------------------------------------------------------------------------------------|
| **Função**      | Permite que o usuário modifique uma OV existente.                                                                 |
| **Atores**         | Usuário                                                                                                           |
| *Pré-condições**  | O usuário deve estar logado e ter uma OV existente para modificar.                                                |
| **Pós-condições**  | A OV é atualizada com as novas informações.                                                                       |
| **Fluxo Principal**| 1. O usuário seleciona a OV a ser modificada.<br>2. O usuário altera as informações necessárias.<br>3. O sistema salva as alterações. |
| Fluxo Alternativo | Não há |
| Fluxo de Exceção | 1. Se possuir erros nas informações ou nas condições de gatilho, o sistema exibe uma mensagem de erro e permite que o usuário as corrija. |


---

### UC-16: Cancelar OV

| Aspecto        | Descrição                                                                                                                                                               |
|--------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Função         | Permite que o usuário cancele uma ordem de venda.                                                                                                                          |
| Atores         | Usuário                                                                                                                                                                     |
| Pré-condições  | O usuário deve estar logado e a OV deve estar em um estado que permita o cancelamento (não executada).                                      |
| Pós-Condição   | A OV é cancelada e removida.                                                                                                                          |
| Fluxo Principal| 1. O usuário acessa a página de consulta de OV.<br>2. O sistema exibe as OV disponíveis.<br>3. O usuário seleciona a OV que deseja cancelar.<br>4. O sistema exibe uma confirmação de cancelamento.<br>5. O usuário confirma o cancelamento.<br>6. O sistema cancela a OV e exibe uma mensagem de confirmação. |
| Fluxo Alternativo | 1. O usuário pode optar por não cancelar a OV após visualizar a confirmação.<br>2. O sistema mantém a OV original e retorna para a lista de OVs. |
| Fluxo de Exceção | 1. Se a OV não puder ser cancelada (por exemplo, já foi executada), o sistema exibe uma mensagem informando que o cancelamento não é permitido. |

---

### UC-17: Permitir consulta de status de OV

| Aspecto            | Descrição                                                                                                         |
|--------------------|-------------------------------------------------------------------------------------------------------------------|
| *Função*      | Permite que o usuário consulte o status atual de uma OV.                                                              |
| *Atores*         | Usuário                                                                                                            |
| *Pré-condições*  | O usuário deve estar logado e ter acesso à OV.                                                                     |
| *Pós-condições*  | O usuário visualiza o status atual da OV.                                                                          |
| *Fluxo Principal*| 1. O usuário seleciona a OV para consulta.<br>2. O sistema exibe o status atual da OV.                             |
| *Fluxos Alternativos/Exceções* | Não há                                                                                               |

---

### UC-18: Consultar histórico de OV

| Aspecto        | Descrição                                                                                                                                                               |
|--------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Função         | Permite que o usuário consulte o histórico de OVs feitas.                                                                                       |
| Atores         | Usuário                                                                                                                                                                     |
| Pré-condições  | O usuário deve estar logado no sistema.                                                                                                                                |
| Pós-Condição   | O usuário visualiza o histórico de OV registradas.                                                                                                                          |
| Fluxo Principal| 1. O usuário acessa a página de consulta do histórico de OV.<br>2. O sistema exibe o histórico das OV registradas.<br>3. O usuário pode selecionar uma OV específica para ver detalhes adicionais.<br>4. O sistema exibe os detalhes da OV selecionada. |
| Fluxo Alternativo | 1. O usuário pode usar filtros de busca para encontrar uma OV específica no histórico.<br>2. O sistema exibe as OV filtradas de acordo com os critérios de busca do usuário. |
| Fluxo de Exceção | 1. Se não houver OV registrada no histórico, o sistema exibe uma mensagem informando que não há registros disponíveis. |

---














