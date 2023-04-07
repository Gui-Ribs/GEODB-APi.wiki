Link de acesso: https://wft-geo-db.p.rapidapi.com/v1/geo/cities

> Descrição: Encontre cidades, filtrando de maneira opcional. Se nenhum parâmetro for passado, irá receber todos os dado.

## Parâmetros para consulta

<table>
<tr>
    <td>Parâmetros</td>
    <td>Funcionalidades</td>
    <td>Tipagem</td>
</tr>
<tr>
    <td>location</td>
    <td>Somente lugares com essa localização, Latitude/longitude</td>
    <td>String</td>
</tr>
<tr>
    <td>radius</td>
    <td>O raio de localização dentro do qual encontrar lugares</td>
    <td>Int</td>
</tr>
<tr>
    <td>distanceUnit</td>
    <td>A unidade de distância: MI | km</td>
    <td>String</td>
</tr>
<tr>
    <td>countryIds</td>
    <td>Apenas locais nestes países</td>
    <td>String</td>
</tr>
<tr>
    <td>excludedCountryIds</td>
    <td>Apenas lugares NÃO nestes países</td>
    <td>String</td>
</tr>
<tr>
    <td>minPopulation</td>
    <td>Apenas locais com pelo menos esta população</td>
    <td>Int</td>
</tr>
<tr>
    <td>maxPopulation</td>
    <td>Apenas lugares que não tenham mais do que esta população</td>
    <td>Int</td>
</tr>
<tr>
    <td>namePrefix</td>
    <td>Apenas entidades cujos nomes começam com este prefixo</td>
    <td>String</td>
</tr>
<tr>
    <td>namePrefixDefaultLangResults</td>
    <td>Quando a correspondência de prefixo de nome, deve ou não corresponder a nomes no idioma padrão se um languageCode não padrão for definido.</td>
    <td>Boolean</td>
</tr>
<tr>
    <td>timeZoneIds</td>
    <td>Apenas lugares nestes fusos horários (delimitados por vírgula)</td>
    <td>String</td>
</tr>
<tr>
    <td>asciiMode</td>
    <td>Exibir resultados usando caracteres ASCII</td>
    <td>Boolean</td>
</tr>
<tr>
    <td>hateoasMode</td>
    <td>ncluir links no estilo HATEOAS nos resultados</td>
    <td>Boolean</td>
</tr>
<tr>
    <td>languageCode</td>
    <td>Exibir resultados neste idioma</td>
    <td>String</td>
</tr>
<tr>
    <td>limit</td>
    <td>O número máximo de resultados a serem recuperados</td>
    <td>Int</td>
</tr>
<tr>
    <td>offset</td>
    <td>O índice de deslocamento zero-ário nos resultados</td>
    <td>Int</td>
</tr>
<tr>
    <td>sort</td>
    <td>Como classificar lugares</td>
    <td>String</td>
</tr>
<tr>
    <td>includeDeleted</td>
    <td>Se deve incluir quaisquer divisões marcadas como excluídas</td>
    <td>String</td>
</tr>
</table>

**Resposta e tipos de dados**

<div align="center">

![resposta](https://imgur.com/Pq6LOoB.png)

</div>

## Dicionário de Dados


<div align="center">

<table width="100%">

<tr>
    <td>Dados</td>
    <td>Descrição</td>
    <td>Tipagem</td>
</tr>
<tr>
    <td>id</td>
    <td>Identificador da cidade</td>
    <td>Int</td>
</tr>
<tr>
    <td>wikiDataId</td>
    <td>Identificador da Wiki</td>
    <td>String</td>
</tr>
<tr>
    <td>type</td>
    <td>Tipo de região (Cidade)</td>
    <td>String</td>
</tr>
<tr>
    <td>name</td>
    <td>Nome</td>
    <td>String</td>
</tr>
<tr>
    <td>country</td>
    <td>Nome do país</td>
    <td>String</td>
</tr>
<tr>
    <td>countryCode</td>
    <td>Identificador do País (Sigla) em que a cidade se encontra</td>
    <td>String</td>
</tr>
<tr>
    <td>regionCode</td>
    <td>Identificador da Região</td>
    <td>Int</td>
</tr>
<tr>
    <td>Latitude</td>
    <td>Retórico</td>
    <td>Double</td>
</tr>
<tr>
    <td>Longitude</td>
    <td>Retórico</td>
    <td>Double</td>
</tr>
<tr>
</table>

</div>

## Outros métodos adjacentes do endpoint

**Find cities near city**: Encontre cidades próximas à cidade em questão. Senão, retornará os dados padrão.

`cityId` String Obrigatório

**Parâmetros de Consulta (Pesquisa)**

Citados Anteriormente.

**Find admin divisions near city**: Encontre divisões administrativas perto da cidade dada. Senão, retornará os dados padrão.

`cityId` String Obrigatório

**Parâmetros de Consulta (Pesquisa)**

Citados Anteriormente.

**Find admin divisions near city** && **Find places near city**

Ambos utilizam como base o `cityId`. De tal modo, um porcura pela divisões na cidade e outro pelas regiões.