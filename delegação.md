# Conteúdo

1. [Notas iniciais](#notas-iniciais)
2. [Páginas](#páginas)

   1. [Delegação](#delegação)

## Notas iniciais

A delegação é o ato de conceder as permissões de um usuário para outro. Aquele é chamado delegante e este delegado.

Feita a delegação, ambos possuirão as mesmas permissões.

Tecnicamente, o delegado passará não receberá diretamente as permissões, mas sim terá o mesmo perfil do delegante e, indiretamente, as mesmas permissões.

A delegação, bem como a sua revogação, só é possível entre usuários da mesma lotação (informação proveniente do arquivo corporativo).

Além disso, só é possível delegar para quem possua perfil menor que o delegante, caso contrário ocorreria um 'rebaixamento' das permissões do delegado, o que não é o objetivo da delegação.

Para saber mais:

- [Perfis](perfil)
- [Permissões](permissão)

⬆️ [Voltar](#conteúdo)

## Páginas

### Delegação

Nesta página são listadas os usuários da lotação do usuário autenticado.

Caso a lista de usuários seja grande, é possível filtrar os usuários por meio da pesquisa. Deve-se notar que o filtro será aplicado ao campos ```nome``` e ```usuário```.

Se feita a delegação, os perfis dos usuários envolvidos se igualam. Se revogada, o delegado passará ao [Perfil Ordinário](perfil#lista-de-perfis).

Para todos os efeitos, não há diferença entre delegante e delegado. O delegado, inclusive, pode delegar os poderes recebidos para outro. Contudo, quando a delegação do primeiro revogada, todas as delegações feitas por ele também o serão.

A delegação e a revogação são executadas por meio dos respectivos botões ***Conceder*** e ***Revogar***.

Importante notar que os botões só serão exibidos caso a operação possa ser executada.

1. Conceder

   - Deve ser para outro, isto é, não pode conceder permissões para o si
   - Delegado deve possuir perfil com maiores poderes que o delegante

2. Revogar

   - Pode-se revogar delegação própria ou de outro
   - Deve-se possuir perfil maior ou igual ao delegado

⬆️ [Voltar](#conteúdo)
