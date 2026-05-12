A modelagem dimensional, também chamada de multidimensional, é uma técnica que visa organizar os dados de forma adequada, para facilitar a leitura destes e a montagem das consultas analíticas. Ela difere da modelagem de dados para sistemas de apoio operacional, que não possuem o objetivo de gerar consultas analíticas, pois são voltados aos processos transacionais. A principal diferença entre eles é que o modelo dos sistemas transacionais é normalizado, com restrições de integridade e sem redundância de dados, enquanto o modelo dimensional não é rígido nesse aspecto, e pode se apresentar desnormalizado, composto por tabelas dimensão e tabelas fato, com redundância de dados


O objetivo é diminuir problemas durante a inserção, exclusão e alteração dos registros nas tabelas e facilitar a manutenção dos dados. Já um modelo dimensional não tem essas preocupações, pois seu foco principal é responder as consultas analíticas de forma rápida e com eficiência.

No modelo desnormalizado, os dados nas tabelas de dimensões podem se repetir, porque não são sujeitos a mudanças frequentes. Essa abordagem ocupa mais espaço de armazenamento, mas responde de forma mais rápida às consultas, por evitar as operações de junção das tabelas de dimensões com a tabela de fato.

A imagem a seguir ilustra um exemplo de dimensão Produto com tabelas normalizadas e tabela desnormalizada.

![alt text](image.png)


A tabela Categoria do Produto é composta pelos campos de identificação da categoria e descrição da categoria. O campo SK Categoria é o campo de identificação das categorias e ele é o campo de ligação com a tabela Produto.

No exemplo de tabela desnormalizada, a descrição da categoria está contida na tabela Produto, dispensando a tabela Categoria do Produto e gerando, em consequência, redundância dos dados de descrição da categoria (e outros dados próprios da categoria) para todo produto pertencente à mesma categoria.


![alt text](image-1.png)



Note que as soluções de tabela Produto desnormalizada ou de normalização em tabelas Categoria e Produto não são as únicas modelagens possíveis para a dimensão Produto. Dependendo das análises requeridas pelo negócio, a melhor alternativa talvez seja considerar Categoria e Produto como dimensões separadas que não se relacionam diretamente, mas através de suas ligações com os fatos registrados na tabela de fatos, como se verá ao longo deste conteúdo.