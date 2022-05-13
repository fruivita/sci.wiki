# Conteúdo

1. [Notas iniciais](#notas-iniciais)
2. [Páginas](#páginas)

   1. [Relatório geral de impressão](#relatório-geral-de-impressão)
   2. [Relatório por impressora](#relatório-por-impressora)
   3. [Relatório por lotação](#relatório-por-lotação)
   4. [Relatório por servidor](#relatório-por-servidor)

## Notas iniciais

A aplicação disponibiliza atualmente quatro relatórios de impressão:

- Relatório geral de impressão
- Relatório por impressora
- Relatório por lotação
- Relatório por servidor

Em todos os casos, os relatórios podem ser visualizados no próprio navegador ou podem ser baixados em formato ```PDF```.

Na visualização pelo navegador, é possível alterar a quantidade de resultados exibidos por página. Os valores disponíveis são: 10 (padrão), 25, 50 e 100.

A data da última atualização das informações de impressão está disponível no rapapé da página. 

⬆️ [Voltar](#conteúdo)

## Páginas

### Relatório geral de impressão

Esse relatório traz o volume total de impressão do órgão agrupado por mês, bimestre, trimestre, quadrimestre, semestre ou por ano, ordenados pelo ano e, subsidiariamente, pelo período.

Para restringir ou trazer resultados mais específicos, os seguintes filtros estão disponíveis:

- Ano inicial (Obrigatório): O ano inicial da pesquisa.
- Ano final (Obrigatório): O ano final da pesquisa.
- Agrupar por (Obrigatório): O tipo de agrupamento que será utilizado para agrupar o resultado, isto é, mês, bimestre, trimestre, quadrimestre, semestre ou ano.

Caso não seja informado nenhum valor específico para eles, a aplicação utilizará os seguintes:

- Ano inicial: Ano atual.
- Ano final: Ano atual.
- Agrupar por: Ano.

Os dados que compõem o relatório são os seguintes:

- Agrupamento: O período de agrupamento utilizado.
- Vol. de impressão: Volume de impressão de acordo com os filtros informados.
- Impressoras usadas: Quantidade de impressoras utilizadas em cada período do agrupamento para atingir o volume de impressão do relatório.

⬆️ [Voltar](#conteúdo)

### Relatório por impressora

Esse relatório traz o volume de impressão do órgão agrupado por impressora, ordenados de maneira decrescente pelo volume de impressão e, subsidiariamente, pela nome da impressora em ordem alfabética [A-Z].

Para restringir ou trazer resultados mais específicos, os seguintes filtros estão disponíveis:

- Data inicial (Obrigatório): A data inicial da pesquisa no formato ```dd-mm-aaaa```.
- Data final (Obrigatório): A data final da pesquisa no formato ```dd-mm-aaaa```.
- Impressora (Opcional): O nome (ou parte dele) da impressora.

Caso não seja informado nenhum valor específico para eles, a aplicação utilizará os seguintes:

- Data inicial: Primeiro dia do ano atual.
- Data final: Hoje.
- Impressora: Não será utilizado.

Os dados que compõem o relatório são os seguintes:

- Impressoras: Nome da impressora.
- Vol. de impressão: Volume de impressão de acordo com os filtros informados.
- Última impressão: Data da última impressão da impressora.

⚠️ Impressoras com volume de impressão igual a zero não são exibidas no relatório .

⬆️ [Voltar](#conteúdo)

### Relatório por lotação

Esse relatório traz o volume de impressão do órgão agrupado pela lotação, ordenados de maneira decrescente pelo volume de impressão e, subsidiariamente, pelo nome da lotação em ordem alfabética [A-Z].

Para restringir ou trazer resultados mais específicos, os seguintes filtros estão disponíveis:

- Data inicial (Obrigatório): A data inicial da pesquisa no formato ```dd-mm-aaaa```.
- Data final (Obrigatório): A data final da pesquisa no formato ```dd-mm-aaaa```.
- Tipo de Relatório (Obrigatório): Profundidade do relatório, isto é, lotação, gerencial ou institucional.

Caso não seja informado nenhum valor específico para eles, a aplicação utilizará os seguintes:

- Data inicial: Primeiro dia do ano atual.
- Data final: Hoje.
- Tipo de Relatório: Lotação.

Os dados que compõem o relatório são os seguintes:

- Lotação: Nome da lotação.
- Sigla: Sigla da lotação.
- Vol. de impressão: Volume de impressão de acordo com os filtros informados.
- Impressoras usadas: Quantidade de impressoras utilizadas para atingir o volume de impressão do relatório.
- Lotação pai: Sigla da lotação pai.

Os tipos de relatórios são exibidos de acordo com as permissões do usuário autenticado. De qualquer maneira, eles funcionam da seguinte maneira:

- Lotação: Apenas a lotação da pessoa autenticada.
- Gerencial: Lotação da pessoa autenticada, bem como, caso existam, as lotações filhas.
- Institucional: Todas as lotações do órgão.

⚠️ As lotações são exibidas no relatório mesmo que o volume de impressão seja igual a zero. 

⬆️ [Voltar](#conteúdo)

### Relatório por servidor

Esse relatório traz o volume de impressão do órgão agrupado por servidor de impressão, ordenados de maneira decrescente pelo volume de impressão e, subsidiariamente, pelo nome da localidade que o servidor está vinculado em ordem alfabética [A-Z].

Para restringir ou trazer resultados mais específicos, os seguintes filtros estão disponíveis:

- Data inicial (Obrigatório): A data inicial da pesquisa no formato ```dd-mm-aaaa```.
- Data final (Obrigatório): A data final da pesquisa no formato ```dd-mm-aaaa```.

Caso não seja informado nenhum valor específico para eles, a aplicação utilizará os seguintes:

- Data inicial: Primeiro dia do ano atual.
- Data final: Hoje.

Os dados que compõem o relatório são os seguintes:

- Localidades: Localidades vinculadas ao servidor de impressão.
- Servidores: Nome da servidor de impressão.
- Vol. de impressão: Volume de impressão de acordo com os filtros informados.
- Impressoras usadas: Quantidade de impressoras utilizadas para atingir o volume de impressão do relatório.
- Percentual: Percentual do Vol. de impressão do servidor.

⬆️ [Voltar](#conteúdo)