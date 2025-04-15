# 📌 Funcionalidades (Frontend)

O frontend do IF-Eventos é a interface web utilizada por **organizadores e administradores** para gerenciar o sistema. A aplicação consome dados da API e fornece uma experiência administrativa completa para configuração de eventos e controle de participantes.

#### 👤 Gestão de usuários
- Login via Google com a OAuth 
- Diferenciação de permissões por tipo de usuário (SUPER_ADMIN, ACTIVITIES_ADMIN)

#### 🗓️ Gerenciamento de eventos e atividades
- Criação, edição e exclusão de eventos institucionais
- Cadastro e edição de atividades vinculadas a cada evento
- Atribuição de responsáveis por atividades

#### 📝 Controle de inscrições
- Visualização das inscrições por evento ou atividade
- Acompanhamento da quantidade de participantes por atividade
- Acesso às listas de presença por atividade

#### 📈 Painel estatístico
- Exibição de gráficos com:
  - Total de participantes por evento ou atividade
  - Comparação de presença e ausência
  - Gênero dos participantes
  - Proporção de check-ins validados

#### 🏅 Certificados
- Emissão de certificados de participação
- Geração de certificados personalizados por atividade

#### 🧭 Interface e experiência
- Layout responsivo com Tailwind CSS
- Navegação fluida com componentes modernos
- Design otimizado para administradores em desktop
