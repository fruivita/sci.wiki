# Table of Contents

1. [Notes](#notes)
2. [Pages](#pages)

## Notes

A aplicação disponibiliza atualmente quatro relatórios de impressão:

- Relatório geral de impressão
- Relatório por impressora
- Relatório por lotação
- Relatório por servidor

Em todos os casos, os relatórios podem ser visualizados no próprio navegador ou podem ser baixados em formato PDF.

⬆️ [Voltar](#table-of-contents)

## Pages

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

⬆️ [Voltar](#table-of-contents)

### Relatório por impressora

Esse relatório traz o volume de impressão do órgão agrupado por impressora, ordenados de maneira decrescente pelo volume de impressão e, subsidiariamente, pela nome da impressora em ordem alfabética [A-Z].

Para restringir ou trazer resultados mais específicos, os seguintes filtros estão disponíveis:

- Data inicial (Obrigatório): A data inicial da pesquisa no formato dd-mm-aaaa.
- Data final (Obrigatório): A data final da pesquisa no formato dd-mm-aaaa.
- Impressora (Opcional): O nome (ou parte dele) da impressora.

Caso não seja informado nenhum valor específico para eles, a aplicação utilizará os seguintes:

- Data inicial: Primeiro dia do ano atual.
- Data final: Hoje.
- Impressora: Não será utilizado.

Os dados que compõem o relatório são os seguintes:

- Impressoras: Nome da impressora.
- Vol. de impressão: Volume de impressão de acordo com os filtros informados.
- Impressoras usadas: Data da última impressão da impressora.

⚠️ Impressoras com volume de impressão igual a zero não são exibidas no relatório 

⬆️ [Voltar](#table-of-contents)