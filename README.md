# Music Recommendation Engine: Graph-Based Analysis (Last.fm)

## 1. Contexto e Justificativa

Sistemas de recomendação tradicionais, apoiados em bancos de dados relacionais (SQL), frequentemente enfrentam gargalos de performance ao tentar cruzar o histórico de consumo de milhares de usuários com metadados complexos (artistas, gêneros, tags). A necessidade de múltiplos JOINs torna a extração de insights lenta e engessada.

Este projeto propõe uma arquitetura baseada em Grafos utilizando Neo4j, onde o relacionamento entre os dados ("quem escuta o quê", "o que se parece com o quê") é tratado como "cidadão de primeira classe".

Por que Grafos?

Performance: A travessia de relacionamentos ocorre de forma nativa (index-free adjacency), executando consultas complexas em milissegundos.

Semântica: O modelo (Nós e Arestas) espelha exatamente como o domínio funciona no mundo real.

Flexibilidade: Permite combinar facilmente abordagens de Filtro Colaborativo e Recomendação Baseada em Conteúdo.

## 2. Modelo do Grafo (Schema)

O esquema foi projetado para capturar a interação direta do usuário com as músicas e a classificação semântica dos artistas.

Nós (Nodes):

(:User {id}) - O ouvinte.

(:Artist {id, nome, url}) - O artista musical.

(:Tag {id, valor}) - Classificações, gêneros ou "vibes" (ex: "Rock", "90s", "Chill").

Relacionamentos (Edges):

(User)-[:LISTENED {play_count}]->(Artist) - O peso (play_count) indica a intensidade da afinidade.

(Artist)-[:HAS_TAG]->(Tag) - Conecta o artista às suas classificações.

![schema](schema.png)

## 3. Dataset e Scripts de Carga

Os dados utilizados são provenientes do dataset hetrec2011-lastfm-2k (disponível no Kaggle). Os arquivos .dat (separados por tabulação) foram processados diretamente via Cypher.

### 3.1. Índices e Constraints (Otimização Inicial)

Antes da importação, é vital garantir unicidade e acelerar as buscas:

```cypher
CREATE CONSTRAINT FOR (u:User) REQUIRE u.id IS UNIQUE;
CREATE CONSTRAINT FOR (a:Artist) REQUIRE a.id IS UNIQUE;
CREATE CONSTRAINT FOR (t:Tag) REQUIRE t.id IS UNIQUE;
```

### 3.2. Carga de Nós (Exemplo: Artistas)

```cypher
LOAD CSV WITH HEADERS FROM 'file:///artists.dat' AS row 
FIELDTERMINATOR '\t' 
QUOTE '`'
MERGE (a:Artist {id: toInteger(row.id)})
SET a.nome = row.name, a.url = row.url;
```

### 3.3. Carga de Relacionamentos (Exemplo: Interações Usuário-Artista)

```cypher
LOAD CSV WITH HEADERS FROM 'file:///user_artists.dat' AS row FIELDTERMINATOR '\t'
MERGE (u:User {id: toInteger(row.userID)})
WITH u, row
MATCH (a:Artist {id: toInteger(row.artistID)})
MERGE (u)-[r:LISTENED]->(a)
SET r.play_count = toInteger(row.weight);
```

## 4. Troubleshooting: "Cicatrizes" do Projeto

No mundo real, a ingestão de dados raramente é perfeita. Documento aqui as principais dificuldades encontradas com o parsing dos arquivos do Last.fm e como foram solucionadas.

Erro 22NAC: Caracteres Inválidos após Aspas

O Problema: O dataset continha artistas com aspas internas (ex: "Weird Al" Yankovic). O parser do Neo4j (LOAD CSV) tenta usar as aspas como encapsuladores de string e falha quando encontra a tabulação antes de fechar a aspa.

A Solução: Adotei uma estratégia de duas frentes. Primeiro, limpei o arquivo corrompido via CLI utilizando o comando sed -i 's/"//g' artists.dat. Em seguida, tornei o script Cypher à prova de falhas alterando o delimitador de texto esperado com a instrução QUOTE ' '`.

Erro 22N31: Propriedades Nulas no Padrão MERGE

O Problema: Ao tentar criar os relacionamentos de Tags (user_taggedartists.dat), tentei inserir uma propriedade de timestamp diretamente na cláusula MERGE. Como os dados de data estavam fragmentados e por vezes nulos, a operação foi abortada (MERGE cannot be used with a property value that is null).

A Solução: Refatorei o modelo de ingestão separando a criação estrutural da atribuição de propriedades. Utilizei o MERGE para garantir a criação da aresta (u)-[:TAGGED]->(a) e, na linha seguinte, utilizei o SET (que é tolerante a nulos) para atribuir propriedades adicionais caso existissem.

## 5. Queries de Negócio: O Motor de Recomendação

Com o grafo populado, o sistema é capaz de gerar recomendações utilizando duas estratégias distintas.

Estratégia A: Filtro Colaborativo ("Quem tem gosto parecido com o meu, escuta o quê?")

Identifica "vizinhos" musicais (pessoas que escutam os mesmos artistas) e sugere artistas que eles consomem com alta frequência, mas que o usuário alvo ainda desconhece.

* 1. Encontra o usuário alvo (ex: id 2) e seus artistas
```cypher
MATCH (alvo:User {id: 2})-[r1:LISTENED]->(a:Artist)<-[r2:LISTENED]-(vizinho:User)
```
* 2. Encontra o que esses "vizinhos" escutam
```cypher
MATCH (vizinho)-[r3:LISTENED]->(recomendacao:Artist)
```
* 3. Garante que não vamos recomendar algo que o alvo já escuta
```cypher
WHERE NOT (alvo)-[:LISTENED]->(recomendacao)
```

* 4. Agrupa, conta e pontua as recomendações
```cypher
RETURN recomendacao.nome AS Artista_Recomendado, 
       COUNT(DISTINCT vizinho) AS Qtd_Vizinhos_Que_Escutam,
       SUM(r3.play_count) AS Relevancia_Total
ORDER BY Qtd_Vizinhos_Que_Escutam DESC, Relevancia_Total DESC
LIMIT 10;
```

![Filtro Colaborativo](filtroColaborativo.png)

Estratégia B: Recomendação Baseada em Conteúdo ("Quais artistas novos se encaixam na minha vibe?")

Cria um perfil do usuário com base nas Tags (gêneros) mais frequentes no seu histórico e busca novos artistas que possuem forte aderência a essas tags.

* 1. Identifica o usuário e os artistas que ele escuta, extraindo as Tags

```cypher
MATCH (u:User {id: 2})-[r:LISTENED]->(a:Artist)-[:HAS_TAG]->(t:Tag)
```
* 2. Descobre o Top 5 Tags preferidas do usuário
```cypher
WITH u, t, COUNT(a) AS afinidade_com_tag
ORDER BY afinidade_com_tag DESC
LIMIT 5
```
* 3. Busca novos artistas que possuem essas mesmas tags
```cypher
MATCH (novo_artista:Artist)-[:HAS_TAG]->(t)
WHERE NOT (u)-[:LISTENED]->(novo_artista)
```
* 4. Agrupa e exibe o resultado
```cypher
RETURN novo_artista.nome AS Recomendacao,
       COLLECT(DISTINCT t.valor) AS Tags_Em_Comum,
       COUNT(t) AS Score_De_Relevancia
ORDER BY Score_De_Relevancia DESC
LIMIT 10;
```

![Artistas Recomendados](recommendedArtists.png)