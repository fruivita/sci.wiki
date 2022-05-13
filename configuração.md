# Conteúdo

1. [Notas iniciais](#notas-iniciais)
2. [Páginas](#páginas)

   1. [Visualizar configurações da aplicação](#visualizar-configurações-da-aplicação)
   2. [Editar configurações da aplicação](#editar-configurações-da-aplicação)

## Notas iniciais

O SCI possui configurações permanentes e configurações persistidas em banco.

As configurações permanentes são definidas na implantação da aplicação e alterá-las requer acesso ao código fonte.

Por sua vez, as configurações persistidas em banco podem ser alteradas por meio de páginas destinadas a esse fim.

⬆️ [Voltar](#conteúdo)

## Páginas

### Visualizar configurações da aplicação

1. Super administrador

O Super Administrador é o nome convencionado nesta aplicação ao usuário que possui permissões ilimitadas, irrevogáveis e indelegáveis. São as duas últimas que o diferenciam do [Perfil Administrador](perfil#lista-de-perfis) comum.

Esse usuário pode ser alterado, contudo, nunca suprimido, ou seja, não é possível remover o Super Administrador. Essa regra evita que a aplicação fique sem nenhum administrador ativo, o que limitaria as suas funcionalidades.

Por fim, só é possível a existência de um único Super Administrador, razão essa da irrevogabilidade e indelegabilidade de suas permissões.

⬆️ [Voltar](#conteúdo)

### Editar configurações da aplicação

A alteração das configurações persistidas é feita por meio desta página.

As configurações possíveis de alteração estão representadas abaixo.

- Super administrador (Obrigatório)

⬆️ [Voltar](#conteúdo)
