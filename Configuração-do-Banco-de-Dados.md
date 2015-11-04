Banco de dados utilizado: PostgreSQL 9.4

Criar o banco de dados selecionando o banco de dados postgres e abrindo o executor de queries do Postgres. Execute o seguinte comando:

    CREATE DATABASE observatoiro
      WITH OWNER = postgres
       ENCODING = 'UTF8'
       TABLESPACE = pg_default
       LC_COLLATE = 'Portuguese_Brazil.1252'
       LC_CTYPE = 'Portuguese_Brazil.1252'
       CONNECTION LIMIT = -1;

Sempre verifique os scripts atualizados em **observatorio/bancoDados**

Agora que você criou o banco de dados, selecione o mesmo no **pgAdmin** e abra o executor de queries SQL. Selecionando antes o banco, as queries irão rodar neste banco. Caso não faça isso poderá criar a extensão PostGIS, o schema ou tabelas em outro banco de dados, o que não desejamos.

Agora é necessário ativar a extensão do PostGIS que permitirá salvar os dados dos polígonos dos municípios, com o comando:

    create extension postgis

Para verificar se a extensão funcionou rode o comando:

    SELECT postgis_full_version();

Você deve receber como retorno algo do tipo:

    "POSTGIS="2.1.8 r13780" GEOS="3.4.2-CAPI-1.8.2 r3924" PROJ="Rel. 4.8.0, 6 March 2012" GDAL="GDAL 1.11.1, released 2014/09/24 GDAL_DATA not found" LIBXML="2.7.8" LIBJSON="UNKNOWN" RASTER"

Crie o schema com o comando:

    CREATE SCHEMA dados AUTHORIZATION postgres;

Agora vamos criar as tabelas. Primeiro a tabela de indicadores. Esta é a tabela que possui as informações dos indicadores que serão apresentados no mapa. É uma tabela de metadados.

    CREATE TABLE dados.tab_indicadores
    (
        id serial NOT NULL,
        nome character varying(100),
        descricao character varying(250),
        arquivo character varying(200),
        indicador character(20),
        unidade character varying(10)
    )
    WITH (
        OIDS=FALSE
    );
    ALTER TABLE dados.tab_indicadores
        OWNER TO postgres;

Agora crie a tabela de municípios. Ela possui os municípios que serão coloridos com o código (IBGE) do município e o polígono do município.

    CREATE SEQUENCE dados.sp_color_gid_seq;
    
    CREATE TABLE dados.tab_municipios
    (
        id integer NOT NULL DEFAULT nextval('dados.sp_color_gid_seq'::regclass),
        municipio character varying(60),
        cod_ibge character varying(7),
        value double precision,
        colour character varying(6),
        geom geometry(MultiPolygon),
        CONSTRAINT sp_color_pkey PRIMARY KEY (id)
    )
    WITH (
        OIDS=FALSE
    );
    
    ALTER TABLE dados.tab_municipios
        OWNER TO postgres;
    
    CREATE INDEX sp_color_geom_idx
        ON dados.tab_municipios
        USING gist
        (geom);

Agora crie a tabela com os valores dos indicadores. Esta tabela contem os dados que serão consultados para que sejam postados no mapa.

    CREATE TABLE dados.tab_valores
    (
        id serial NOT NULL,
        cod_ibge integer,
        nome_municipio character varying(100),
        ano integer,
        nome character varying(100),
        valor double precision
    )
    WITH (
        OIDS=FALSE
    );
    
    ALTER TABLE dados.tab_valores
        OWNER TO postgres;

***Sempre lembrar de consultar os scripts na pasta mencionada acima, pois eles poderão estar mais atualizados do que esta documentação.***


