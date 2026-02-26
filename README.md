# Modelagem de Bancos de Dados Orientados a Grafos
1. Visão Geral
Este repositório contém o projeto de modelagem lógica e estrutural para dois cenários distintos utilizando Bancos de Dados em Grafo: um Serviço de Streaming e uma Rede Social. O objetivo é demonstrar como as conexões entre entidades podem gerar insights e recomendações eficientes.

2. Cenário A: Serviço de Streaming (Knowledge Graph)
Neste modelo, o foco é a relação entre usuários, conteúdos e profissionais da indústria cinematográfica.
Entidades (Nós):
User: Consumidor do serviço.
Movie / Series: Títulos disponíveis.
Genre: Categorias (Terror, Comédia, Sci-Fi).
Actor / Director: Elenco e equipe técnica.
Relacionamentos (Arestas):
(User)-[:WATCHED {rating: 5}]->(Movie)
(Actor)-[:ACTED_IN]->(Movie)
(Director)-[:DIRECTED]->(Movie)
(Movie)-[:IN_GENRE]->(Genre)

3. Cenário B: Rede Social
Este modelo foca na interação e influência entre usuários e o compartilhamento de informações.
Entidades (Nós):
User: Perfis na rede social.
Post / Content: Publicações feitas pelos usuários.
Hashtag: Temas de interesse.
Relacionamentos (Arestas):
(User)-[:FOLLOWS]->(User): Conexão de amizade ou interesse.
(User)-[:POSTED]->(Content): Autoria de publicação.
(User)-[:LIKED]->(Content): Engajamento com conteúdo.
(Content)-[:TAGGED_WITH]->(Hashtag): Categorização de posts.

4. Implementação Técnica (Exemplos em Cypher)
Abaixo, os comandos para criação da estrutura base:

// Criando rede social base
CREATE (u1:User {name: "Ana", city: "SP"})
CREATE (u2:User {name: "Beto", city: "RJ"})
CREATE (p1:Post {text: "Aprendendo Grafos na DIO!"})

CREATE (u1)-[:FOLLOWS]->(u2)
CREATE (u1)-[:POSTED]->(p1)
CREATE (u2)-[:LIKED]->(p1)

5. Justificativa de Entrega
Devido à ausência de ambiente local para instalação de servidores de grafos (como Neo4j), este projeto documenta a Engenharia de Dados e o Design de Esquema NoSQL. A entrega foca na definição precisa de nós, propriedades e relacionamentos, comprovando a capacidade técnica de projetar sistemas de alta complexidade.
