# Conteúdo

1. [Notas iniciais](#notas-iniciais)
2. [Lista de perfis](#lista-de-perfis)
3. [Páginas](#páginas)

   1. [Perfis e permissões](#perfis-e-permissões)
   2. [Visualizar perfil](#visualizar-perfil)
   3. [Editar perfil](#editar-perfil)

## Notas iniciais

Cada usuário da aplicação possui um determinado perfil. O perfil, por sua vez, tem o propósito de agrupar um conjunto de permissões. Portanto, cada usuário estará autorizado à executar o conjunto de permissões que o perfil a ele vinculado permitir.

Ex.: O usuário Fulano possui o perfil Administrador. O perfil Administrador, por sua vez, possui a permissão ABC. Portanto, Fulano pode executar a ação ABC.

Deve-se notar que as permissões de cada perfil não são estáticas, mas apenas iniciais. Por meio da [Edição dos Perfis](#editar-perfil) ou da [Edição das Permissões](permissão#editar-permissão) é possível atribuir/remover permissões de qualquer um dos perfis.

⬆️ [Voltar](#conteúdo)

## Lista de perfis

Os perfis existentes são os seguintes, ordenados do que possui o maior conjunto de permissões para o menor:

| Perfil | Descrição |
| --- | --- |
| Administrador | Perfil com acesso a todas as operações da aplicação |
| Gerente de Negócio | Perfil com acesso a todas as funções de negócio da aplicação, a visualizar algumas configurações administrativas e atualizar os perfis dos usuários |
| Gestor institucional | Perfil com acesso a todas as funções de negócio da aplicação. Não possui acesso às funções de administração |
| Gestor da lotação | Perfil com acesso às funções de negócio da aplicação restritas à própria lotação. Não possui acesso às funções de administração |
| Ordinário | Perfil com acesso apenas às funções mínimas |

**Super Administrador** - determinado usuário que possui todas as permissões da aplicação e não está sujeito às regras de perfil/permissão, ou seja, não se trata de um perfil, mas sim de um determinado usuário. Para maiores informações, veja na [Página de configuração](configuração).

⬆️ [Voltar](#conteúdo)

## Páginas

### Perfis e permissões

Nesta página são listados todos os perfis e as permissões que cada um deles está vinculado, ou seja, quais permissões que possuem determinado perfil.

Além disso, são apresentados botões para visualizar em detalhes ou editar um perfil específico.

⬆️ [Voltar](#conteúdo)

### Visualizar perfil

Nesta página pode-se visualizar, com maior nível de detalhes, um perfil individualmente.

⬆️ [Voltar](#conteúdo)

### Editar perfil

O processo de atualização do perfil é disparado a partir desta página com os seguintes campos:

- Nome (Obrigatório): Nome do perfil
- Descrição (Opcional): Descrição do perfil
- Permissão (Opcional): Permissões que passarão a possuir (ou não) a perfil em edição

⬆️ [Voltar](#conteúdo)
