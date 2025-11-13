# Dashboard Administrativo Web

Um dashboard administrativo completo e responsivo desenvolvido com HTML, Bootstrap 5 e HTMX. Sistema funcional para gerenciamento de usuários com autenticação, CRUD completo e interface moderna.

## 📋 Características

- ✅ **3 Páginas Interconectadas**: Login, Home (Dashboard) e Gerenciamento de Usuários
- ✅ **Autenticação**: Sistema de login com validação e persistência de sessão
- ✅ **CRUD Completo**: Criar, Ler, Atualizar e Excluir usuários
- ✅ **Armazenamento Local**: Dados persistidos no localStorage do navegador
- ✅ **Design Responsivo**: Interface adaptável para mobile, tablet e desktop
- ✅ **Interface Moderna**: UI limpa e profissional com animações suaves
- ✅ **Validação em Tempo Real**: Feedback instantâneo nos formulários
- ✅ **Busca e Filtros**: Pesquisa dinâmica e filtros por status

## 🚀 Como Usar

### Instalação

Não é necessária nenhuma instalação! Este é um projeto 100% frontend que pode ser executado diretamente no navegador.

1. **Clone ou baixe os arquivos** para uma pasta no seu computador
2. **Abra o arquivo `login.html`** em seu navegador preferido

### Estrutura de Arquivos

```
dashboard/
├── login.html          # Página de login
├── index.html          # Página home (dashboard)
├── usuarios.html       # Página de gerenciamento de usuários
└── README.md          # Este arquivo
```

### Acesso ao Sistema

**Credenciais de teste:**
- **Email**: `admin@dashboard.com`
- **Senha**: `admin123`

## 📱 Funcionalidades Detalhadas

### 1. Página de Login (`login.html`)

- ✅ Formulário de login centralizado
- ✅ Validação de email e senha em tempo real
- ✅ Toggle para mostrar/ocultar senha
- ✅ Checkbox "Lembrar-me"
- ✅ Mensagens de erro amigáveis
- ✅ Animações suaves de entrada
- ✅ Redirecionamento automático após login bem-sucedido

### 2. Dashboard Home (`index.html`)

**Header/Navbar:**
- Logo e nome do sistema
- Menu de navegação (Home, Usuários)
- Nome do usuário logado
- Botão de logout

**Cards de Estatísticas:**
- 📊 Total de Usuários
- ✅ Usuários Ativos (badge verde)
- ⚠️ Usuários Inativos (badge amarelo)
- 🚫 Usuários Bloqueados (badge vermelho)

**Seção de Usuários Recentes:**
- Lista dos 5 usuários mais recentes
- Avatar com iniciais
- Badge colorido por status

### 3. Gerenciamento de Usuários (`usuarios.html`)

**Controles:**
- Botão "Adicionar Novo Usuário"
- Campo de busca em tempo real
- Filtro por status (Todos, Ativos, Inativos, Bloqueados)

**Tabela de Usuários:**
- Listagem completa com Nome, Telefone, Email, Status e Ações
- Botões de Editar e Excluir para cada usuário
- Status com badges coloridos
- Hover effects

**Modal de Adicionar/Editar:**
- Campos: Nome (mínimo 3 caracteres)
- Telefone com máscara automática: (XX) XXXXX-XXXX
- Email com validação de formato
- Status (Ativo, Inativo, Bloqueado)
- Validação em tempo real
- Feedback visual

**Modal de Confirmação de Exclusão:**
- Confirmação com nome do usuário
- Botões Confirmar e Cancelar
- Feedback após exclusão

## 🎨 Tecnologias Utilizadas

- **HTML5**: Estrutura semântica
- **CSS3**: Estilos customizados e animações
- **Bootstrap 5.3.0**: Framework CSS via CDN
- **Bootstrap Icons**: Ícones consistentes via CDN
- **HTMX 1.9.10**: Interatividade e AJAX via CDN
- **JavaScript ES6+**: Lógica de negócio
- **LocalStorage API**: Persistência de dados

## 🎯 Paleta de Cores

- **Primary**: `#4F46E5` (Azul Índigo)
- **Success**: `#10B981` (Verde)
- **Warning**: `#F59E0B` (Amarelo/Laranja)
- **Danger**: `#EF4444` (Vermelho)
- **Background**: `#F9FAFB` (Cinza Claro)

## 📊 Dados de Exemplo

O sistema gera automaticamente 10 usuários de exemplo no primeiro acesso:

1. João Silva - Ativo
2. Maria Santos - Ativo
3. Pedro Oliveira - Inativo
4. Ana Costa - Ativo
5. Carlos Souza - Bloqueado
6. Juliana Lima - Ativo
7. Roberto Alves - Inativo
8. Fernanda Rocha - Ativo
9. Lucas Martins - Bloqueado
10. Patricia Dias - Ativo

Todos os dados são armazenados localmente no navegador e persistem entre sessões.

## 🔒 Segurança e Autenticação

- Verificação de sessão em todas as páginas protegidas
- Redirecionamento automático para login se não autenticado
- Sessão salva no localStorage
- Logout limpa completamente a sessão

## 📱 Responsividade

**Mobile (< 768px):**
- Menu hambúrguer
- Cards empilhados verticalmente
- Tabela com scroll horizontal
- Formulários em coluna única

**Tablet (768px - 1024px):**
- Grid de 2 colunas para cards
- Layout intermediário

**Desktop (> 1024px):**
- Grid de 4 colunas para cards estatísticos
- Layout completo e espaçado

## ✨ Recursos Extras Implementados

- ✅ Animações suaves ao carregar páginas
- ✅ Toasts do Bootstrap para feedback de ações
- ✅ Máscaras de entrada (telefone)
- ✅ Validação completa de formulários
- ✅ Busca em tempo real
- ✅ Filtros dinâmicos
- ✅ Hover effects em cards e tabelas
- ✅ Ícones consistentes em todo o sistema
- ✅ Tratamento de estados vazios

## 🛠️ Personalização

### Alterar Cores

Edite as variáveis CSS no início de cada arquivo HTML:

```css
:root {
    --primary-color: #4F46E5;
    --success-color: #10B981;
    --warning-color: #F59E0B;
    --danger-color: #EF4444;
    --bg-light: #F9FAFB;
}
```

### Adicionar Novos Campos

Edite a estrutura de dados no array `sampleUsers` em `index.html` e ajuste os formulários e tabelas em `usuarios.html`.

### Modificar Credenciais de Login

Em `login.html`, altere as variáveis:

```javascript
const validEmail = 'admin@dashboard.com';
const validPassword = 'admin123';
```

## 📝 Notas Importantes

- Os dados são armazenados apenas no navegador (localStorage)
- Limpar o cache do navegador apagará todos os dados
- Este é um projeto de demonstração - não usar em produção sem backend real
- Para uso em produção, implemente autenticação e banco de dados adequados

## 🌐 Compatibilidade de Navegadores

- ✅ Chrome (versão 90+)
- ✅ Firefox (versão 88+)
- ✅ Safari (versão 14+)
- ✅ Edge (versão 90+)
- ✅ Opera (versão 76+)

## 🚀 Próximos Passos (Sugestões de Melhorias)

- [ ] Implementar tema escuro (dark mode)
- [ ] Adicionar paginação para muitos usuários
- [ ] Exportar dados para CSV/Excel
- [ ] Ordenação de colunas na tabela
- [ ] Gráficos com Chart.js
- [ ] Upload de avatar de usuário
- [ ] Histórico de atividades
- [ ] Integração com backend real (API REST)

## 📄 Licença

Este projeto é de código aberto e pode ser usado livremente para fins educacionais e comerciais.

## 👨‍💻 Suporte

Para dúvidas ou sugestões, este é um projeto de demonstração desenvolvido seguindo as especificações do prompt fornecido.

---

**Desenvolvido com ❤️ usando Bootstrap 5, HTMX e JavaScript vanilla**
