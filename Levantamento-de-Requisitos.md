# [RF001] Cadastro de Usuários
* **Entradas**: Identificação de usuário (nome do usuário, apelido, etc...), endereço de e-mail e senha
* **Comportamento**: O sistema irá armazenar os dados (para que seja possível o usuário entrar no sistema e abusar de suas funcionalidades)
* **Saídas**: Confirmação ou Motivo de Falha

# [RF002] Entrada do Usuário no Sistema
* **Entradas**: E-mail e senha
* **Comportamento**: O sistema irá verificar se o usuário está cadastrado e se as informações estão corretas
* **Saídas**: Confirmação ou Motivo da Falha

# [RF003] Cadastro de Publicações
* **Entradas**: Título, texto e imagem (se o usuário quiser ele pode ou não upar uma imagem no post)
* **Comportamento**: O sistema vai ter campos para preencher com título da publicação, texto e um campo opcional para imagem
* **Saídas**: Confirmação ou Motivo de Falha

# [RF004] Comentar nas Publicações
* **Entradas**: Texto
* **Comportamento**: O sistema irá verificar se o usuário está cadastrado e se ele está logado no sistema
* **Saídas**: Confirmação ou Motivo da Falha

------------------------------------------------------------------------------------------

# [RNF001] Alterações das Informações do Perfil
* **Entradas**: Nome, Foto e Senha
* **Comportamento**: Dados serão armazenados no banco de dados e substituirão os dados antigos
* **Saídas**: Confirmação ou Motivo de Falha

# [RNF002] Alterações das Publicações
* **Entradas**: Título da publicação, texto e imagem
* **Comportamento**: O sistema irá mostrar todas as postagens do usuário e permitirá a alteração da publicação
* **Saídas**: Confirmação ou Motivo de Falha