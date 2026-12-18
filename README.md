# Character Sheet Builder

Aplicação para criação, edição e personalização de fichas de personagens de RPG, começando por **Dungeons & Dragons 5ª edição (2024)**.

O objetivo é oferecer uma experiência intuitiva, flexível e agradável, combinando criação guiada com edição livre da ficha.

---

## 1. Objetivo do projeto

O primeiro objetivo é construir uma ferramenta especializada em criação e gerenciamento de fichas de personagens.

A experiência deve permitir:

- Criar personagens por meio de um fluxo guiado.
- Consultar explicações e referências durante a criação.
- Editar livremente os dados do personagem.
- Visualizar uma ficha interativa e dinâmica.
- Personalizar a apresentação visual da ficha.
- Consultar informações de espécies, classes, equipamentos, magias e demais elementos do sistema.

**Escopo inicial:** D&D 5e 2024.

A expansão para uma plataforma completa de RPG poderá ser considerada futuramente, após a validação do MVP.

## 2. Arquitetura

O projeto utiliza uma **Feature-Based Architecture (Feature-First)**, com separação leve de responsabilidades e Repository Pattern.

### Princípios

- Organização por funcionalidades.
- Separação entre domínio, aplicação, infraestrutura e apresentação.
- Baixo acoplamento entre módulos.
- Reutilização de componentes.
- Regras de negócio independentes da interface.
- Abstração do acesso aos dados por meio de repositórios.

### Organização

- `app`: rotas e composição das páginas.
- `features`: funcionalidades e seus respectivos módulos.
- `components`: componentes compartilhados.
- `lib`: utilitários e configurações.
- `providers`: provedores globais.
- `types`: tipos compartilhados, quando necessário.

Cada funcionalidade deve manter seus próprios componentes, regras e responsabilidades sempre que possível.

## 3. Tecnologias

### Aplicação

- Next.js
- React
- TypeScript
- Tailwind CSS

### Formulários e validação

- React Hook Form
- Zod
- @hookform/resolvers

### Estado e requisições

- Zustand: estado compartilhado da aplicação.
- TanStack Query: requisições, cache e gerenciamento de dados externos.

### Interface

- shadcn/ui: base de componentes.
- Tailwind Variants: variantes de componentes.
- clsx e tailwind-merge: composição de classes.
- Lucide React: ícones.
- Motion: animações.
- Sonner: notificações.

### Utilitários

- Day.js: manipulação de datas.
- Biome: lint, formatação e organização de imports.

### Dados e persistência futura

- Drizzle ORM
- SQLite como primeira opção de persistência.

A persistência não faz parte do escopo inicial. Os dados serão mantidos em memória, mas a arquitetura deverá permitir a implementação posterior de armazenamento sem exigir mudanças generalizadas na interface ou nas regras de negócio.

## 4. Responsabilidades do estado

Cada ferramenta possui uma responsabilidade específica:

| Tecnologia      | Responsabilidade                       |
| --------------- | -------------------------------------- |
| React Hook Form | Estado e manipulação dos formulários.  |
| Zod             | Validação e definição de schemas.      |
| Zustand         | Estado compartilhado da aplicação.     |
| TanStack Query  | Requisições e cache de dados externos. |
| Repository      | Abstração do acesso aos dados.         |

Evitar manter a mesma informação simultaneamente em diferentes gerenciadores de estado sem necessidade.

## 5. Repository Pattern

O acesso aos dados deve ser realizado por meio de contratos de repositório.

Exemplo conceitual:

`CharacterRepository`

Responsabilidades:

- `findById`
- `findAll`
- `create`
- `update`
- `delete`

Inicialmente, utilizaremos uma implementação em memória.

Futuramente, uma implementação baseada em Drizzle poderá substituir a implementação atual sem obrigar as funcionalidades a conhecerem a tecnologia de persistência.

## 6. Domínio e apresentação

Os dados mecânicos do personagem devem ser independentes da representação visual da ficha.

O domínio representa o personagem e suas regras.

A apresentação representa como essas informações são exibidas.

Essa separação permitirá futuramente:

- Reorganizar blocos da ficha.
- Alterar cores e tipografia.
- Ocultar seções.
- Adicionar campos personalizados.
- Inserir imagens.
- Criar diferentes layouts.

Personalizações visuais não devem modificar ou comprometer as regras mecânicas do personagem.

## 7. Diretrizes de desenvolvimento

- Preferir componentes pequenos e reutilizáveis.
- Manter apenas uma responsabilidade principal por componente.
- Evitar componentes excessivamente grandes.
- Utilizar TypeScript de forma consistente.
- Centralizar regras de negócio no domínio ou nos serviços apropriados.
- Não misturar requisições externas diretamente com componentes de apresentação.
- Evitar dependências desnecessárias entre funcionalidades.
- Não duplicar estados sem necessidade.
- Priorizar soluções simples e evolutivas.

### Convenção de arquivos

Utilizar nomes descritivos e consistentes, preferencialmente no padrão:

- `character.type.ts`
- `character.schema.ts`
- `character.service.ts`
- `character.repository.ts`
- `character.component.tsx`

Manter um componente principal por arquivo.

Componentes auxiliares específicos podem ficar em uma pasta própria da funcionalidade.

## 8. Qualidade de código

O Biome será a ferramenta padrão para:

- Lint.
- Formatação.
- Organização de imports.

O TypeScript Compiler será utilizado para verificação de tipos.

Evitar introduzir ferramentas redundantes para as mesmas responsabilidades.

## 9. Escopo do MVP

### Incluído

- Criação de personagens D&D 5e 2024.
- Fluxo guiado de criação.
- Edição livre.
- Ficha interativa.
- Consulta de conteúdo do sistema.
- Personalização visual da ficha.

### Fora do escopo inicial

- Campanhas.
- Gerenciamento de mesas.
- Permissões e papéis de usuários.
- Plataforma completa para mestres e jogadores.
- Backend e persistência de dados.

Esses recursos poderão ser avaliados após a validação do MVP.

## 10. Princípio central

Construir primeiro uma excelente experiência de criação e edição de personagens.

A arquitetura deve facilitar a evolução do produto, mas nunca se tornar mais complexa do que o problema que estamos resolvendo.
