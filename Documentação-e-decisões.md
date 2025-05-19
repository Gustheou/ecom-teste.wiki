# Biblioteca externa utilizada
[json-simple](https://code.google.com/archive/p/json-simple/downloads) -> Serve para codificar e decodificar arquivos JSON no java. 
[Fonte](https://www.tutorialspoint.com/json_simple/json_simple_quick_guide.htm)

# Linguagem de programação escolhida
A linguagem de programação java é a que mais possuo familiaridade por conta da Universidade, visto que a maioria das disciplinas de programação que estão presentes são utilizados java, também fiz uso em projetos além das disciplinas. E como o projeto permitia a livre escolha da linguagem e de tecnologias e a documentação da API mostrava um exemplo de requisição utilizando a linguagem java, assim ela foi escolhida.
## Projetos com participação que foram publicados:
Projeto de extensão - Laboratório OPSS (Otimização Programação e Simulação de Sistemas): Desenvolvimento android: [AcheiUesb](https://play.google.com/store/apps/details?id=org.opss.acheiuesb&hl=en-US)

Grupo de pesquisa - Grupo Fortec: Desenvolvimento com javafx [NeuroEdu](https://www.even3.com.br/anais/vii-seminario-internacional-do-fortec-447679/905900-neuroedu--um-software-educativo-para-criancas-neurodivergentes/).

# Estrutura do projeto
```
.
├── API
│   ├── GenreIds.java
│   ├── TopRatedMovies.java
│   └── TrendingMovies.java
├── Controller
│   └── MovieController.java
├── Main.java
└── Model
    └── Movie.java
```

- No pacote `API` consta as API's utilizadas e métodos básicos como status code, requisição e o próprio cache;
- No pacote `Controller`consta das funções fundamentais do aplicativo, em outras palavras, as questões são respondidas nesse pacote;
- No pacote `Model` consta a modelagem do objeto `Movie` que guarda as informações necessárias que são o título, genêro do filme, data de lançamento, média de votação e o identificador do filme;

# As decisões a seguir serão tratadas pelas questões

## 01 - Média de Nota por Gênero
- Percorrer a api de gênero, salvando o id com o nome respectivo ao gênero, pois cada requisição do top-rated retornava ids de gênero. Esses ids com os nomes foram salvo em Hash pois é o modo mais eficiente de fazer uma consulta. A sua estrutura é basicamente composta por <chave>,<valor>, usando o id e o nome respectivamente.
- Após isso, verifica se o genero do filme era o mesmo do genero a ser analisado, se for, adicionar a lista a média do filme e incrementa um contador de quantos filmes constam do genero, assim a média final será a soma das médias, dividido pela quantidade.

## 02 - Quantidade de filme por Gênero
- Percorrer a api de gênero, salvando o id com o nome respectivo ao gênero, pois cada requisição do top-rated retornava ids de gênero. Esses ids com os nomes foram salvo em Hash pois é o modo mais eficiente de fazer uma consulta. A sua estrutura é basicamente composta por <chave>,<valor>, usando o id e o nome respectivamente.
- Após isso, verifica se o genero do filme era o mesmo do genero a ser analisado, se for, um contador era incrementado de quantos filmes constam do genero, assim, ao final terá a quantidade de filmes para cada gênero.

## 03 - Quantidade de filme por Ano
- A classe `Movie`armazena a data de lançamento do filme, então com isso foi feito um hash com a estrutura de <String>,<Integer> no qual era comportado do ano e quantidade, respectivamente. 
- Para obter somente o ano, a estrutura da api retornava `"yyyy-mm-dd"` então foi feito uma quebra para que fosse possível pegar somente o ano.
- A verificação foi feita de modo que se o ano não estivesse inserido no hash, ele seria inserido com o valor 1, caso contrário pegaria a chave e alteraria o valor para um valor+1.
- Para fazer a ordenação cronológica atribuiu as chaves do hash para uma `List` de String, essa lista foi ordenada pela classe `Collections`. Com a lista ordenada, agora era só requisitar o valor do hash pela chave.

## 04 - Quantos e quais desses filmes estão entre os Trendings nas 20 primeiras páginas
- Para o trendings é percorrido as 20 páginas e os filmes são salvos em uma lista e para o toprated é percorrido os 250 filmes e são salvos em outra lista. Após isso utiliza-se laços de repetições que verificará se um id de filme de uma lista aparece na outra, caso sim armazena esse filme em uma outra lista. Para fazer a contagem, apenas verifica o tamanho da lista. 


# Cache e otimização
- Notando que cada requisição levava cerca de 1 segundo, consultar várias páginas demandava um tempo, então a maneira de diminuir o tempo seria já guardando em cache algumas páginas. E para que o armazenamento em cache fosse eficiente, foi feito o uso de threads para otimizar o processo, assim o tempo que levaria para fazer ** uma ** requisição, seria o mesmo tempo para fazer todas necessárias.
-  Para saber quantas páginas deveriam ser guardadas, ao verificar quantas páginas estavam sendo requisitadas pelos testes enquanto se desenvolvia, notou-se que eram necessária 13 páginas para o toprated. Já para o trendingmovies seriam 20, pois é o que foi solicitado na questão. No entanto, como uma boa prática carregar um pouco mais, foram carregadas 18 e 25 páginas respectivamente.
- Mesmo que o cache seja apagado durante a execução do aplicativo, um novo é gerado ao selecionar qualquer opção, então se o cache já existir com a quantidade de páginas que deve existir, não é gerado um cache, caso contrário, é gerado um novo cache que sobrescreve o atual incompleto.

# Código extra
Nas classes `Movie Controller` e `TopRatedMovies` possui trechos de códigos que não são usados pelo programa, mas fica como um extra caso necessário. Na primeira classe há um método `getMoviesTopRatedUntilPage(long page)` que invés de percorrer a api pela quantidade de filmes, ele percorre por quantidade de páginas. Na segunda classe, possui o método `getTotalPages()` que retorna a quantidade total de páginas da api `TopRated` para que a busca por todas as páginas seja realizada ou com um número específico.

# Referências

[ecom-test](https://github.com/lcsflrs/ecom-teste?tab=readme-ov-file)

[json-simple-download](https://code.google.com/archive/p/json-simple/downloads)

[JSON.simple - Quick Guide](https://www.tutorialspoint.com/json_simple/json_simple_quick_guide.htm)

[Top Rated API](https://developer.themoviedb.org/reference/movie-top-rated-list)

[Trending Movies API](https://developer.themoviedb.org/reference/trending-movies)

[Genre id list API](https://developer.themoviedb.org/reference/genre-movie-list)

[Getting Started TMDB-API](https://developer.themoviedb.org/docs/getting-started)

[Youtube-How to perform API calls in Java - Weather Forecast API Example](https://www.youtube.com/watch?v=WS_H44tvZMI)

[How api's work](https://www.freecodecamp.org/news/how-apis-work/)

[Using java httpclient to response](https://codingtechroom.com/tutorial/java-java-httpclient-map-json-response)

[How to add spacing to console output](https://stackoverflow.com/questions/53842078/how-to-add-spacing-to-console-output)

[How to decimal format](https://mkyong.com/java/java-display-double-in-2-decimal-points/)

