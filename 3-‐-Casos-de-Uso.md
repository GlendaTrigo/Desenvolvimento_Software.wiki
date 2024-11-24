**Caso de Uso 1:** Registrar Atividades Diárias

**Ator Principal:** Usuário

**Ator Secundário:** Não tem.

**Descrição: **Permite que o usuário registre suas atividades diárias que contribuem para as emissões de carbono.

**Fluxo Normal:**

1. O usuário informa o seu código de identificação.
2. O usuário informa a sua senha de acesso.
3. O usuário seleciona a opção de login.
4. O sistema confere os dados.
5. O sistema valida os dados e libera o acesso.
6. O usuário navega até a seção de registro de atividades.
7. O usuário insere dados sobre consumo de energia, transporte, etc.
8. O sistema salva as informações e confirma o registro.

**Fluxo Alternativo:**

1. Após a confirmação dos dados informados, se o usuário não estiver cadastrado, o sistema redireciona para a página de cadastro.
2. Após a confirmação dos dados informados, se o código de identificação estiver incorreto, o sistema redireciona para a página de login novamente e informará que existe algum dado incorreto.
3. Após a confirmação dos dados informados, se a senha estiver incorreta, o sistema redireciona para a página de login novamente e informará que existe algum dado incorreto.

**Fluxo de Exceção:**

Se ocorrer um erro ao salvar os dados, o sistema exibe uma mensagem de erro e solicita que o usuário tente novamente.

**Caso de Uso 2:** Gerar Relatórios de Emissões

**Ator Principal:** Usuário

**Ator Secundário:** Não existe.

**Descrição:** Permite ao usuário gerar relatórios personalizados sobre suas emissões de carbono.

**Fluxo Normal:**

1. O usuário faz login no sistema.
1. O sistema mostra as opções disponíveis a serem feitas.
1. O usuário seleciona a opção de gerar relatório.
1. O sistema realiza a extração dos dados necessários.
1. O sistema compila os dados de registro de atividades.
1. O sistema gera e exibe o relatório.
1. O usuário baixa o relatório.

**Fluxo Alternativo:**

1. O usuário pode optar por um período específico para o relatório.
1. O usuário pode selecionar quais dados específicos serão impressos no relatório.

**Fluxo de Exceção:**

Se não houver dados suficientes para gerar o relatório, o sistema avisa o usuário e sugere que ele registre mais atividades.

**Caso de Uso 3:** Sugerir Ações de Redução de Emissões

**Ator Principal:** Usuário

**Ator Secundário:** Não existe.

**Descrição:** O sistema sugere ações personalizadas para o usuário reduzir suas emissões de carbono.

**Fluxo Normal:**

1. O usuário deve continuar logado.
1. O sistema mostra as opções disponíveis a serem feitas.
1. O usuário seleciona a opção de Sugestões para a Redução de Emissões de Carbono.
1. O sistema analisa os dados de atividades registradas.
1. O sistema cruza os dados registrados com as medidas disponíveis e possíveis.
1. O sistema obtém as sugestões de acordo com os dados do usuário.
1. O sistema compila essas sugestões.
1. O sistema exibe uma lista de ações personalizadas.

**Fluxo Alternativo:**

1. O usuário pode filtrar sugestões por categoria (energia, transporte, etc.).
1. O usuário pode solicitar uma nova avaliação.

**Fluxo de Exceção:**

Se o sistema não conseguir gerar sugestões, ele informa o usuário e pede para que ele registre mais informações.

**Caso de Uso 4:** Conectar a Projetos de Compensação de Carbono

**Ator Principal:** Usuário

**Ator Secundário:** Não existe.

**Descrição:** Permite ao usuário visualizar e se conectar a iniciativas de compensação de carbono.

**Fluxo Normal:**

1. O sistema mostra as opções disponíveis a serem feitas.
1. O usuário seleciona a opção de Projeto de Compensação de Carbono.
1. O usuário acessa a seção de Projetos.
1. O sistema lista os títulos dos projetos disponíveis.
1. O usuário seleciona um projeto que se interessa.
1. O sistema registra o interesse do usuário.
1. O sistema confirma a conexão.
1. O sistema fornece mais informações.

**Fluxo Alternativo:**

1. O usuário pode buscar projetos por localização.
1. O usuário pode buscar projetos por tipo.
1. O usuário pode encontrar projetos que ainda não foram iniciados.

**Fluxo de Exceção:**

Se não houver projetos disponíveis, o sistema informa o usuário e sugere que ele volte mais tarde.
