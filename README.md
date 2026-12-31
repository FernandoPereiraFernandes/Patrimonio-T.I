🖥️ PatrimônioTI
Sistema web de controle de estoque e patrimônio para o setor de TI
Cadastre, movimente e acompanhe cada equipamento da empresa em um só lugar. Inspirado no GLPI, com painel em tempo real, controle de acesso por perfil e atualização do sistema pela própria interface.


📌 Sobre o projeto
O PatrimônioTI nasceu de uma necessidade real: o setor de TI de uma construtora precisava saber onde está cada equipamento, com quem está e em que estado. Planilhas não davam conta de histórico, permissões e relatórios.
O sistema resolve isso com cadastro completo de ativos, histórico de movimentações, painel de indicadores e três níveis de acesso. Foi pensado para rodar em rede local, em um servidor Linux simples, e ser atualizado sem precisar de acesso ao terminal.


✨ Funcionalidades
📦 Patrimônio
Cadastro de ativos com especificações técnicas dinâmicas por categoria
Ordenação numérica pelo número do patrimônio (001, 002, 003...), independente do prefixo
Paginação com 10, 20, 30 ou 50 itens por página
Filtros por coluna: categoria, marca/modelo, responsável, localização e status, além da busca geral
Duplicar ativo: copia todos os dados de um equipamento para um novo cadastro, deixando em branco só o que é único (número de patrimônio, série, responsável, nota fiscal e datas)
Controle de status: Em Estoque, Em Uso, Em Manutenção e Descartado
Controle de garantia com alerta de vencimento em 90 dias
🏷️ Categorias personalizadas
10 categorias padrão prontas (Monitor, CPU, Notebook, TV, Rack, Servidor, Impressora, Zebra, Smartphone e Telefone Fixo)
O administrador cria, edita, ativa e desativa categorias pela tela
Ícone escolhido de uma lista com mais de 60 opções, ou digitado manualmente a partir da biblioteca Lucide
Campos técnicos próprios para cada categoria
Categorias novas aparecem automaticamente no painel, nos relatórios, nos filtros e no cadastro
🔄 Movimentações
Histórico completo de cada ativo em linha do tempo
6 tipos: Entrada em Estoque, Atribuição, Devolução, Manutenção, Descarte e Transferência
O status do ativo é atualizado automaticamente a cada movimentação
Registro de quem realizou cada operação
📈 Painel e relatórios
Indicadores em tempo real: total, em estoque, em uso e em manutenção
Gráficos de ativos por categoria, status e valor investido
Distribuição por setor em gráfico de rosca com total no centro e legenda
Ranking de localizações e alerta de garantias vencendo
🔐 Acesso por perfil
Perfil
Visualizar
Criar / Editar
Excluir
Usuários, Categorias e Configuração
ADMIN
✅
✅
✅
✅
TECNICO
✅
✅
❌
❌
USUARIO
✅
❌
❌
❌

O usuário padrão só visualiza Painel, Patrimônio, Movimentações e Relatórios. O bloqueio acontece no servidor (middleware e APIs), e não só escondendo botões na tela.
⚙️ Configuração e atualização (somente ADMIN)
Uma aba pensada para manter o sistema atualizado sem abrir o terminal:
Atualizar via GitHub: compara a versão do servidor com o repositório, lista os commits pendentes e aplica a atualização com log ao vivo
Upload de patch (.zip): envie só os arquivos que mudaram. O sistema valida o zip, aplica os arquivos, recompila e reinicia o serviço sozinho
Pasta monitorada: copie um .zip para updates/incoming/ e um serviço em segundo plano aplica o patch automaticamente
Proteção contra zip-slip: pacotes com caminhos suspeitos são recusados
Os arquivos .env, node_modules, .git e .next nunca são sobrescritos
Cada patch aplicado fica arquivado em updates/applied/, servindo de auditoria


🛠️ Stack
Camada
Tecnologia
Frontend
Next.js 16, React 19, TypeScript, Tailwind CSS 4, shadcn/ui
Gráficos
Recharts
Backend
API Routes do Next.js
Banco de dados
MariaDB 11 (produção) e SQLite (desenvolvimento)
ORM
Prisma 6
Autenticação
NextAuth.js v4 com bcrypt e sessões JWT de 8 horas
Estado
TanStack Query
Validação
Zod
Execução
Node.js 20 gerenciado por systemd



🧱 Arquitetura
src/
├── app/
│   ├── page.tsx                # Shell com menu lateral e navegação por perfil
│   ├── login/                  # Autenticação
│   ├── install/                # Assistente de instalação
│   ├── usuarios/               # Gestão de usuários
│   ├── categorias/             # Gestão de categorias e ícones
│   ├── configuracao/           # Atualização via GitHub e patches
│   └── api/
│       ├── ativos/             # CRUD e estatísticas
│       ├── movimentacoes/      # Histórico
│       ├── categorias/         # CRUD de categorias
│       ├── users/              # CRUD de usuários
│       └── config/             # Status, update, upload e logs de patch
├── components/
│   ├── patrimonio/             # Lista, formulário, painel, relatórios
│   └── ui/                     # Componentes shadcn/ui
├── lib/                        # Auth, Prisma, constantes e hooks
└── proxy.ts                    # Middleware: autenticação e permissão por perfil

scripts/
├── install.sh                  # Instalação automatizada
├── update.sh                   # Atualização via git pull
├── apply-patch.sh              # Aplicação segura de patches .zip
├── watch-updates.js            # Observador da pasta de atualizações
└── patrimonioti.service        # Serviço systemd
Decisões técnicas que valem destacar
Permissão no servidor: o middleware bloqueia escrita para o perfil USUARIO mesmo que alguém chame a API diretamente.
Categorias no banco: em vez de uma lista fixa no código, ficam em tabela, o que permite criar novas sem mexer no sistema.
Ordenação natural: usa só o último grupo de dígitos do número de patrimônio, então NBK-SMS-001 vem antes de NBK-ITBS-002.
Atualização desacoplada: o patch roda em processo separado, que sobrevive ao reinício do próprio servidor.


🔒 Segurança
Senhas com hash bcrypt
Sessões JWT com expiração
Proteção CSRF nativa do NextAuth e cookies HttpOnly
Validação de entrada com Zod
Rotas administrativas restritas ao perfil ADMIN
Validação anti zip-slip nos patches
Recomendações para produção
Gere um segredo forte: openssl rand -hex 32
Nunca versione o arquivo .env
Use um usuário de banco dedicado, e não o root
Faça backups regulares do banco
Use HTTPS com um proxy reverso (Nginx ou Caddy)


🗺️ Roadmap
☑ Paginação e filtros por coluna
☑ Categorias e ícones personalizados
☑ Duplicar ativo
☑ Atualização por GitHub e por patch
☐ Exportação para CSV e Excel
☐ Importação em massa de ativos
☐ Geração de etiquetas de patrimônio em PDF
☐ Notificação por e-mail de garantia vencendo
☐ Auditoria completa (quem alterou o quê)
☐ Integração com Active Directory


👨‍💻 Autor
Fernando Pereira Fernandes, Desenvolvedor FullStack e Analista de TI.
GitHub: https://github.com/FernandoPereiraFernandes


📄 Licença
Distribuído sob a licença MIT.
