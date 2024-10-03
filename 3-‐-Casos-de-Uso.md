_**Caso de Uso 1:** Registrar Atividades Diárias_

**Ator Principal:** Usuário

**Ator Secundário:** Sistema

**Descrição:** Permite que o usuário registre suas atividades diárias que contribuem para as emissões de carbono.

**Fluxo Normal:**
1. O usuário faz login no sistema.
2. O usuário navega até a seção de registro de atividades.
3. O usuário insere dados sobre consumo de energia, transporte, etc.
4. O sistema salva as informações e confirma o registro.

**Fluxo Alternativo:**
* Se o usuário não estiver autenticado, o sistema redireciona para a página de login.

**Fluxo de Exceção:**
* Se ocorrer um erro ao salvar os dados, o sistema exibe uma mensagem de erro e solicita que o usuário tente novamente.

_**Caso de Uso 2:** Gerar Relatórios de Emissões_

**Ator Principal:** Usuário

**Ator Secundário:** Sistema

**Descrição:** Permite ao usuário gerar relatórios personalizados sobre suas emissões de carbono.

**Fluxo Normal:**
1. O usuário faz login no sistema.
2. O usuário seleciona a opção de gerar relatório.
3. O sistema compila os dados de registro de atividades.
4. O sistema gera e exibe o relatório.

**Fluxo Alternativo:**
* O usuário pode optar por um período específico para o relatório.

**Fluxo de Exceção:**
* Se não houver dados suficientes para gerar o relatório, o sistema avisa o usuário e sugere que ele registre mais atividades.

_**Caso de Uso 3:** Sugerir Ações de Redução de Emissões_

**Ator Principal:** Usuário

**Ator Secundário:** Sistema

**Descrição:** O sistema sugere ações personalizadas para o usuário reduzir suas emissões de carbono.

**Fluxo Normal:**
1. O usuário solicita sugestões de redução de emissões.
2. O sistema analisa os dados de atividades registradas.
3. O sistema exibe uma lista de ações personalizadas.

**Fluxo Alternativo:**
* O usuário pode filtrar sugestões por categoria (energia, transporte, etc.).

**Fluxo de Exceção:**
* Se o sistema não conseguir gerar sugestões, ele informa o usuário e pede para que ele registre mais informações.

_**Caso de Uso 4:** Conectar a Projetos de Compensação de Carbono_

**Ator Principal:** Usuário

**Ator Secundário:** Sistema

**Descrição:** Permite ao usuário visualizar e se conectar a iniciativas de compensação de carbono.

**Fluxo Normal:**
1. O usuário acessa a seção de compensação de carbono.
2. O sistema lista os projetos disponíveis.
3. O usuário seleciona um projeto e expressa interesse.
4. O sistema confirma a conexão e fornece mais informações.

**Fluxo Alternativo:**
* O usuário pode buscar projetos por localização ou tipo.

**Fluxo de Exceção:**
* Se não houver projetos disponíveis, o sistema informa o usuário e sugere que ele volte mais tarde.
