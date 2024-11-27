*Requisitos Funcionais*

*Registro de Atividades*

1.1 O sistema deve permitir que o usuário registre atividades relacionadas a:

* Consumo de energia elétrica (residencial, comercial ou industrial).
* Uso de transporte (tipo de veículo, distância percorrida, combustível utilizado).
* Uso de materiais (quantidade de papel, plástico ou outros materiais descartáveis).

1.2 Deve haver campos específicos para detalhar cada atividade, como:

* Data e hora da atividade.
* Unidade de medida (kWh para energia, km para transporte, kg para materiais).

1.3 O sistema deve calcular automaticamente a estimativa de emissões de CO2 associadas a cada atividade registrada.

*Geração de Relatórios*

2.1 O sistema deve permitir a geração de relatórios personalizados contendo:

* Emissões totais por período selecionado (diário, semanal, mensal, anual).
* Detalhamento por categoria (energia, transporte, materiais).
* Gráficos comparativos de emissões ao longo do tempo.

2.2 Os relatórios devem estar disponíveis nos formatos PDF e CSV.

2.3 O sistema deve permitir a personalização do período e a escolha dos dados exibidos no relatório.

*Sugestões de Ações de Redução de Emissões*

3.1 O sistema deve sugerir ações personalizadas com base nas atividades registradas, por exemplo:

* Substituir veículos a combustão por elétricos ou optar por transporte público.
* Reduzir o uso de aparelhos eletrônicos no horário de pico.
* Adotar materiais reciclados ou reutilizáveis.

3.2 Cada sugestão deve incluir:

* Descrição da ação.
* Impacto estimado na redução de CO2 (em kg ou toneladas).
* Links para recursos adicionais, como guias de implementação.
* Conexão a Projetos de Compensação de Carbono

4.1 O sistema deve listar projetos de compensação, organizados por:

* Localização geográfica.
* Tipo de projeto (plantio de árvores, energia renovável, recuperação de florestas).

4.2 Cada projeto listado deve incluir:

* Nome do projeto.
* Descrição e objetivos.
* Quantidade de CO2 que será compensada.
* Link para contribuir ou se inscrever.

4.3 O sistema deve permitir que o usuário acompanhe os projetos nos quais está participando.

*Autenticação de Usuário*

5.1 O sistema deve implementar autenticação com:

* Cadastro de e-mail e senha.
* Recuperação de senha através de e-mail validado.
* Opção de autenticação multifator (MFA).

5.2 Os dados do usuário devem ser salvos em um banco de dados seguro, com controle de permissões.

*Requisitos Não-Funcionais*

*Usabilidade*

1.1 O sistema deve ter uma interface de usuário com:
Menu principal acessível com opções claras (Registrar Atividades, Gerar Relatórios, Sugestões, Projetos).
Campos com validação em tempo real (ex.: alertas para dados inválidos, como valores fora da faixa esperada).
Feedback visual (ex.: mensagens de sucesso/erro após cada ação).

1.2 O sistema deve ser acessível em diferentes dispositivos:
Versão responsiva para smartphones e tablets.
Testado em navegadores modernos (Chrome, Firefox, Edge).

*Desempenho*

2.1 A geração de relatórios para até 10 mil registros deve ser concluída em no máximo 3 segundos.

2.2 O sistema deve suportar até 10 mil usuários simultâneos, com tempo de resposta inferior a 1 segundo para operações comuns.

2.3 Atualizações de dados no banco devem ser refletidas na interface do usuário em tempo real.

*Segurança*

3.1 O sistema deve usar criptografia de dados em trânsito (HTTPS) e em repouso.

3.2 Backups automáticos dos dados devem ser realizados diariamente às 02h e armazenados por 30 dias.

3.3 Deve haver proteção contra:
Ataques de injeção SQL.
Quebra de autenticação.
Cross-Site Scripting (XSS) e Cross-Site Request Forgery (CSRF).

