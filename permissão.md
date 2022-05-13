# Conteúdo

1. [Notas iniciais](#notas-iniciais)
2. [Lista de permissões](#lista-de-permissões)
3. [Páginas](#páginas)

   1. [Permissões e perfis](#permissões-e-perfis)
   2. [Visualizar permissão](#visualizar-permissão)
   3. [Editar permissão](#editar-permissão)

## Notas iniciais

As permissões são, em última análise, o que autoriza determinado usuário a acessar e/ou executar determinada ação na aplicação.

Elas não estão ligadas diretamente a um usuário, mas sim a um perfil. O perfil, por sua vez, é que possui vínculo com um usuário.

Ex.: O usuário Fulano possui o perfil Administrador. O perfil Administrador, por sua vez, possui a permissão ABC. Portanto, Fulano pode executar a ação ABC.

**Super Administrador** - determinado usuário que possui todas as permissões da aplicação e não está sujeito às regras de perfil/permissão, ou seja, não se trata de um perfil, mas sim de um determinado usuário. Para maiores informações, veja na [Página de configuração](configuração).

⬆️ [Voltar](#conteúdo)

## Lista de permissões

As permissões existentes são as seguintes, agrupadas pela funcionalidade em nível macro, que elas estão vinculadas:

| Funcionalidade | Permissão | Descrição |
| --- | --- | --- |
| Permissão | Visualizar todas | Permissão para visualizar todas as permissões |
| Permissão | Visualizar uma | Permissão para visualizar as permissões individualmente |
| Permissão | Atualizar uma | Permissão para atualizar as permissões individualmente |
| Perfil | Visualizar todos | Permissão para visualizar todos os perfis |
| Perfil | Visualizar um | Permissão para visualizar os perfis individualmente |
| Perfil | Atualizar um | Permissão para atualizar os perfis individualmente |
| Usuário | Visualizar todos | Permissão para visualizar todos os usuários |
| Usuário | Atualizar um | Permissão para atualizar os usuários individualmente |
| Simulação | Criar | Permissão para simular o uso da aplicação como se fosse outro usuário |
| Importação | Criar | Permissão para solicitar a importação forçada de dados |
| Delegação | Visualizar todas | Permissão para visualizar todas as delegações da lotação |
| Delegação | Criar | Permissão para delegar o perfil (e suas permissões) para outro usuário de mesma lotação |
| Relatório por impressora | Gerar | Permissão para gerar o relatório de impressão por impressora |
| Relatório geral de impressão | Gerar | Permissão para gerar o relatório geral de impressão. |
| Servidor | Visualizar todos | Permissão para visualizar todos os servidores |
| Servidor | Visualizar um | Permissão para visualizar os servidores individualmente |
| Servidor | Atualizar um | Permissão para atualizar os servidores individualmente |
| Relatório por servidor | Gerar | Permissão para gerar o relatório de impressão por servidor |
| Relatório por lotação | Gerar | Permissão para gerar o relatório de impressão por lotação. Restrito à lotação do usuário autenticado |
| Relatório por lotação (Gerencial) | Gerar | Permissão para gerar o relatório de impressão por lotação (incluídas as lotações filhas). Restrito à lotação do usuário autenticado |
| Relatório por lotação (Institucional) | Gerar | Permissão para gerar o relatório de impressão de todas as lotações |
| Localidade | Visualizar todas | Permissão para visualizar todas as localidades |
| Localidade | Visualizar uma | Permissão para visualizar as localidades individualmente |
| Localidade | Criar uma | Permissão para criar localidades individualmente |
| Localidade | Atualizar uma | Permissão para atualizar as localidades individualmente |
| Localidade | Excluir uma | Permissão para excluir localidades individualmente |
| Configuração da aplicação | Visualizar | Permissão para visualizar as configurações da aplicação |
| Configuração da aplicação | Atualizar | Permissão para atualizar as configurações da aplicação |
| Log | Visualizar todos | Permissão para visualizar todos os arquivos de log da aplicação |
| Log | Excluir um | Permissão para excluir os arquivos de log da aplicação individualmente |
| Log | Download de um | Permissão para fazer o download dos arquivos de log da aplicação individualmente |
| Documentação | Visualizar todas | Permissão para visualizar todos os registros de documentação da aplicação |
| Documentação | Criar uma | Permissão para criar registros de documentação da aplicação individualmente |
| Documentação | Atualizar uma | Permissão para atualizar registros de documentação da aplicação individualmente |
| Documentação | Excluir uma | Permissão para excluir registros de documentação da aplicação individualmente |

⬆️ [Voltar](#conteúdo)

## Páginas

### Permissões e perfis

Nesta página, são listadas todas as permissões e os perfis que cada uma delas está vinculada, ou seja, quais perfis que possuem determinada permissão.

Além disso, são apresentados botões para visualizar em detalhes ou editar uma permissão específica.

⬆️ [Voltar](#conteúdo)

### Visualizar permissão

Nesta página, pode-se visualizar, com maior nível de detalhes, uma permissão individualmente.

⬆️ [Voltar](#conteúdo)

### Editar permissão

O processo de atualização da permissão é disparado a partir desta página com os seguintes campos:

- Nome (Obrigatório): Nome da permissão
- Descrição (Opcional): Descrição da permissão
- Perfil (Opcional): Perfis que passarão a possuir (ou não) a permissão em edição

⬆️ [Voltar](#conteúdo)
