# Prompt para Geração de Dashboard Web

Crie um template web completo para um dashboard administrativo com 3 páginas interconectadas. O projeto deve ser desenvolvido como arquivos HTML estáticos que podem ser abertos diretamente no navegador.

## Especificações Técnicas
- **CSS Framework**: Bootstrap 5 (via CDN)
- **JavaScript**: HTMX (via CDN) para interatividade
- **Armazenamento**: LocalStorage para persistência de dados
- **Temas**: Suporte para tema claro e escuro
- **Responsividade**: Design mobile-first e totalmente responsivo

## Estrutura das Páginas

### 1. Página de Login (login.html)
- Formulário centralizado com:
  - Campo de email com validação
  - Campo de senha com toggle de visibilidade
  - Checkbox "Lembrar-me"
  - Botão de login com feedback visual
- Validação de campos em tempo real
- Credenciais de teste: email `admin@dashboard.com` / senha `admin123`
- Mensagens de erro amigáveis
- Redirecionamento automático para home após login bem-sucedido

### 2. Página Home (index.html)
- **Header/Navbar**:
  - Logo/nome do sistema à esquerda
  - Menu de navegação (Home, Usuários)
  - Nome do usuário logado e botão de logout à direita
  
- **Cards de Estatísticas** (grid responsivo):
  - Total de Usuários (com ícone de pessoas)
  - Usuários Ativos (badge verde)
  - Usuários Inativos (badge amarelo)
  - Usuários Bloqueados (badge vermelho)
  - Cada card deve ter: ícone, número grande, label e cor distintiva

- **Gráfico/Visualização Adicional** (opcional):
  - Seção com últimas atividades ou usuários recentes

### 3. Página CRUD de Usuários (usuarios.html)
- **Header consistente** com a página home

- **Seção de Controles**:
  - Botão "Adicionar Novo Usuário" (primary, com ícone)
  - Campo de busca/filtro em tempo real
  - Filtro por status (dropdown: Todos, Ativos, Inativos, Bloqueados)

- **Tabela de Usuários**:
  - Colunas: Nome, Telefone, Email, Status, Ações
  - Status com badges coloridos
  - Ações: Editar (botão azul), Excluir (botão vermelho)
  - Paginação (se mais de 10 usuários)
  - Mensagem quando não há usuários

- **Modal de Adicionar/Editar**:
  - Formulário com campos:
    - Nome (obrigatório, mínimo 3 caracteres)
    - Telefone (máscara (XX) XXXXX-XXXX)
    - Email (validação de formato)
    - Status (select: Ativo, Inativo, Bloqueado)
  - Validação em tempo real
  - Botões: Salvar e Cancelar

- **Modal de Confirmação de Exclusão**:
  - Mensagem clara com nome do usuário
  - Botões: Confirmar (danger) e Cancelar

## Requisitos Funcionais

### Autenticação
- Verificar se usuário está logado ao acessar páginas protegidas
- Redirecionar para login se não autenticado
- Manter sessão no localStorage

### CRUD Completo
- **Create**: Adicionar novos usuários com validação
- **Read**: Listar todos os usuários com filtros e busca
- **Update**: Editar informações existentes
- **Delete**: Remover usuários com confirmação

### Interatividade com HTMX
- Submissão de formulários sem reload
- Atualização dinâmica de tabelas
- Feedback visual (toasts/alertas) para ações
- Transições suaves

### Dados Simulados
- Gerar 8-10 usuários de exemplo no primeiro acesso
- Persistir todos os dados no localStorage
- Atualizar estatísticas automaticamente

## Requisitos de Design

### Paleta de Cores
- Primary: Azul moderno (#4F46E5 ou similar)
- Success: Verde (#10B981)
- Warning: Amarelo/Laranja (#F59E0B)
- Danger: Vermelho (#EF4444)
- Fundo: Cinza claro (#F9FAFB)

### Estilos Consistentes
- Navbar fixa no topo com sombra sutil
- Cards com sombra e hover effect
- Botões com hover e transições
- Inputs com focus estilizado
- Modais centralizados com backdrop

### Ícones
- Usar Bootstrap Icons (via CDN)
- Ícones consistentes em todo o sistema

### Responsividade
- Mobile: Menu hambúrguer, cards empilhados
- Tablet: Grid 2 colunas
- Desktop: Grid 4 colunas para cards

## Estrutura de Arquivos Esperada
```
dashboard/
├── login.html
├── index.html (home)
├── usuarios.html
└── README.md (instruções de uso)
```

## Funcionalidades Extras (Desejáveis)
- Animações suaves ao carregar páginas
- Toasts do Bootstrap para feedback de ações
- Dark mode toggle (opcional)
- Exportar lista de usuários para CSV
- Ordenação de colunas na tabela

## Observações Importantes
- Código limpo, comentado e bem organizado
- Utilizar componentes nativos do Bootstrap 5
- Aproveitar atributos do HTMX (hx-get, hx-post, hx-target, etc.)
- Simular requisições AJAX com delays para demonstração
- Incluir tratamento de erros e validações
- Garantir acessibilidade (labels, aria-labels, contraste)

O resultado deve ser um sistema funcional, profissional e pronto para demonstração ou uso como base para projetos reais.
