**tab_indicadores**

Esta tabela possui a lista dos indicadores disponíveis para consulta no mapa


| Coluna | Tipo | Descricão |
| :---: |:---:| :--- |
|id |serial NOT NULL |identificação única do indicador | 
|nome |character varying(100) | nome do indicador |
|descricao |character varying(250) | descrição do indicador |
|arquivo |character varying(200) | link para um arquivo com informações sobre o indicador |
|indicador |character(20) | código do indicador |
|unidade |character varying(10)|unidade do indicador |

**tab_municipios**


| Coluna | Tipo | Descricão |
| :---: |:---:| :--- |
|id | integer NOT NULL DEFAULT com incremento automático | identificação única do município |
|municipio| character varying(60)| nome do município|
|cod_ibge| character varying(7)| código do município|
|geom| geometry(MultiPolygon)| geometria do polígono do município|
  
**tab_valores**

Esta tabela contem os valores dos indicadores


| Coluna | Tipo | Descricão |
| :---: |:---:| :--- |
|id| serial NOT NULL| identificação do indicador|
|cod_ibge| integer| código do IBGE do município|
|nome_municipio| character varying(100)| nome do município|
|ano| integer| ano em que o dado se refere|
|nome| character varying(100)| nome do indicador que está associado ao *nome* da tabela *tab_indicadores*|
|valor| double precision| valor do dado|