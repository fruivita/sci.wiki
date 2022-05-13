# Conteúdo

1. [Notas iniciais](#notas-iniciais)
2. [Pré-requisitos](#pré-requisitos)
3. [Páginas](#páginas)

   1. [Importação forçada de dados](#importação-forçada-de-dados)

4. [Templates](#templates)

## Notas iniciais

O SCI é, de maneira geral, uma aplicação para geração de relatórios. Portanto, ela não produz dados, mas sim importa e interpreta os dados produzidos por outras fontes, transformando-os em informação.

Os dados são importados de duas fontes:

- Arquivo em formato ```XML``` com a estrutura corporativo do órgão
- Arquivo ```TXT``` com o log de impressão

A aplicação, portanto, não acessa diretamente os dados em sua fonte geradora. Cabe ao órgão fornecê-los no no formato apropriado.

O arquivo com a estrutura corporativa é utilizado para que os relatórios possam ser agrupados de alguma forma. A sua importação é feita diariamente para que, dentre outros motivos, o histórico de movimentação das pessoas dentro órgão seja mantido, viabilizando-se, por exemplo, a emissão do relatório por lotação.

O log de impressão também é importado diariamente, contudo ao final do processo, o arquivo de log é excluído, visto não ser mais necessário.

Para propósitos bem específicos, por meio da importação forçada de dados, é possível forçar a importação do arquivo com a estrutura corporativa e/ou dos arquivos de log de impressão.

⬆️ [Voltar](#conteúdo)

## Pré-requisitos

1. Estrutura Corporativa

    Para o pleno funcionamento deste processo, cabe ao órgão as seguintes atividades:

    - Informar o caminho do arquivo corporativo
    - Dar à aplicação permissão de **leitura** no caminho informado
    - Gerar, diariamente, o arquivo no formado exigido para que as alterações sofridas na estrutura sejam persistidas

2. Log de impressão

    Para o pleno funcionamento deste processo, cabe ao órgão as seguintes atividades:

    - Informar o caminho da pasta que armazenará os arquivos de log de impressão
    - Dar à aplicação permissão de **escrita** no caminho informado
    - Gerar o arquivo no formato exigido e agrupados por dia

⬆️ [Voltar](#conteúdo)

## Páginas

### Importação forçada de dados

Inicialmente cumpre destacar que a importação forçada de dados é desnecessária na maioria esmagadora dos casos, visto que os dados são importados diariamente. Contudo, para atender necessidades específicas, a funcionalidade está disponível para ser utilizada com prudência.

Na importação na importação forçada, o usuário deve escolher se deseja importar a Estrutura Corporativa e/ou o Log de Impressão e clicar no botão ***Executar***. Mensagem indicativa informará se a solicitação foi bem sucedida.

Tendo em vista que a importação é uma operação custosa, ela será é escalonada para execução futura. Portanto, os dados podem levar alguns minutos para serem atualizados.

Na página de log da aplicação é possível verificar o status da solicitação.

⬆️ [Voltar](#conteúdo)

## Templates

1. Estrutura Corporativa

    O arquivo com a estrutura corporativa deve ser em formato ```XML``` e estruturado da seguinte forma:

    ```xml
    <?xml version='1.0' encoding='UTF-8'?>
    <base>
        <cargos>
            <!-- Cargos:
                id: integer, obrigatório e maior que 1
                nome: string, obrigatório e tamanho entre 1 e 255
                -->
            <cargo id="1" nome="Cargo 1"/>
            <cargo id="2" nome="Cargo 2"/>
        </cargos>
        <funcoes>
            <!-- Funções comissionadas:
                id: integer, obrigatório e maior que 1
                nome: string, obrigatório e tamanho entre 1 e 255
                -->
            <funcao id="1" nome="Função 1"/>
            <funcao id="2" nome="Função 2"/>
        </funcoes>
        <lotacoes>
            <!-- Lotações:
                id: integer, obrigatório e maior que 1
                nome: string, obrigatório e tamanho entre 1 e 255
                sigla: string, obrigatório e tamanho entre 1 e 50
                idPai: integer, opcional, id de uma lotação existente
                -->
            <lotacao id="1" nome="Lotação 1" sigla="Sigla 1"/>
            <lotacao id="2" nome="Lotação 2" sigla="Sigla 2" idPai=""/>
            <lotacao id="3" nome="Lotação 3" sigla="Sigla 3" idPai="1"/>
        </lotacoes>
        <pessoas>
            <!-- Pessoas:
                nome: string, obrigatório e tamanho entre 1 e 255
                sigla: string, obrigatório, usuário do LDAP Server e tamanho máximo de 20
                cargo: integer, obrigatório, id de um dos cargos informados
                lotacao: integer, obrigatório, id de uma das lotações informadas
                funcaoConfianca: integer, opcional, id de uma das funções confiança informadas
                -->
            <pessoa id="1" nome="Pessoa 1" sigla="Sigla 1" cargo="1" lotacao="2" funcaoConfianca=""/>
            <pessoa id="2" nome="Pessoa 2" sigla="Sigla 2" cargo="1" lotacao="2" funcaoConfianca="2"/>
        </pessoas>
    </base>
    ```

2. Log de impressão

    O arquivo com o log de impressão deve registrar uma impressão por linha. Os dados devem ser separados pelo caractere ```╡``` e o arquivo deve ser no formato ```TXT```. Os dados de cada impressão devem ser registrados na seguinte sequência

    - Campo 1: nome do servidor - Obrigatório
    - Campo 2: data no formato ```dd/mm/aaaa``` - Obrigatório
    - Campo 3: hora no formato ```hh/mm/ss``` - Obrigatório
    - Campo 4: nome do arquivo - Facultativo
    - Campo 5: sigla do usuário - Obrigatório e Único
    - Campo 6: nome da impressora - Obrigatório
    - Campo 7: tamanho do arquivo em bytes - Facultativo
    - Campo 8: quantidade de páginas - Obrigatório
    - Campo 9: quantidade de cópias - Obrigatório

⬆️ [Voltar](#conteúdo)
