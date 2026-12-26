<h2>Digital Innovation: Expert class - Desenvolvimento de testes unitários para validar uma API REST de gerenciamento de estoques de cerveja.</h2>

Nesta live coding, vamos aprender a testar, unitariamente, uma API REST para o gerenciamento de estoques de cerveja. Vamos desenvolver testes unitários para validar o nosso sistema de gerenciamento de estoques de cerveja, e também apresentar os principais conceitos e vantagens de criar testes unitários com JUnit e Mockito. Além disso, vamos também mostrar como desenvolver funcionalidades da nossa API através da prática do TDD.

Durante a sessão, serão abordados os seguintes tópicos:

* Baixar um projeto através do Git para desenolver nossos testes unitários. 
* Apresentação conceitual sobre testes: a pirâmide dos tipos de testes, e também a importância de cada tipo de teste durante o ciclo de desenvolvimento.
* Foco nos testes unitários: mostrar o porque é importante o desenvolvimento destes tipos de testes como parte do ciclo de desenvolvimento de software.
* Principais frameworks para testes unitários em Java: JUnit, Mockito e Hamcrest. 
* Desenvolvimento de testes unitários para validação de funcionalides básicas: criação, listagem, consulta por nome e exclusão de cervejas.
* TDD: apresentação e exemplo prático em 2 funcionaliades importantes: incremento e decremento do número de cervejas no estoque.

Para executar o projeto no terminal, digite o seguinte comando:

```shell script
mvn spring-boot:run 
```

Para executar a suíte de testes desenvolvida durante a live coding, basta executar o seguinte comando:

```shell script
mvn clean test
```

Após executar o comando acima, basta apenas abrir o seguinte endereço e visualizar a execução do projeto:

```
http://localhost:8080/api/v1/beers
```

São necessários os seguintes pré-requisitos para a execução do projeto desenvolvido durante a aula:

* Java 14 ou versões superiores.
* Maven 3.6.3 ou versões superiores.
* Intellj IDEA Community Edition ou sua IDE favorita.
* Controle de versão GIT instalado na sua máquina.
* Muita vontade de aprender e compartilhar conhecimento :)

Abaixo, seguem links bem bacanas, sobre tópicos mencionados durante a aula:

* [SDKMan! para gerenciamento e instalação do Java e Maven](https://sdkman.io/)
* [Referência do Intellij IDEA Community, para download](https://www.jetbrains.com/idea/download)
* [Palheta de atalhos de comandos do Intellij](https://resources.jetbrains.com/storage/products/intellij-idea/docs/IntelliJIDEA_ReferenceCard.pdf)
* [Site oficial do Spring](https://spring.io/)
* [Site oficial JUnit 5](https://junit.org/junit5/docs/current/user-guide/)
* [Site oficial Mockito](https://site.mockito.org/)
* [Site oficial Hamcrest](http://hamcrest.org/JavaHamcrest/)
* [Referências - testes em geral com o Spring Boot](https://www.baeldung.com/spring-boot-testing)
* [Referência para o padrão arquitetural REST](https://restfulapi.net/)
* [Referência pirâmide de testes - Martin Fowler](https://martinfowler.com/articles/practical-test-pyramid.html#TheImportanceOftestAutomation)

[Neste link](https://drive.google.com/file/d/1KPh19mvyKirorOI-UsEYHKkmZpet3Ks6/view?usp=sharing), seguem os slides apresentados como o roteiro utilizado para o desenvolvimento do projeto da nossa sessão.

---

# Testes unitários e TDD — Projeto de gerenciamento de estoques de cerveja

Estudo baseado no projeto `beerstock`, uma API REST em Java com Spring Boot para gerenciar o estoque de cervejas.

## 1. O projeto em resumo

A API expõe o recurso `/api/v1/beers` e trabalha com os dados de uma cerveja: `id`, `name`, `brand`, `max` (capacidade máxima do estoque), `quantity` (quantidade atual) e `type` (tipo, como `LAGER`).

A organização principal é:

- `BeerController`: recebe as requisições HTTP e devolve status e JSON.
- `BeerService`: concentra as regras de negócio.
- `BeerRepository`: acessa o banco por Spring Data JPA e possui a consulta `findByName`.
- `BeerDTO`: objeto recebido e devolvido pela API, com validações como campos obrigatórios e limites.
- `BeerMapper`: converte entre `BeerDTO` e a entidade `Beer`.
- Exceções próprias representam cerveja já cadastrada, cerveja não encontrada e estoque acima da capacidade.

Endpoints existentes:

| Operação | Endpoint | Resultado principal |
| --- | --- | --- |
| Criar | `POST /api/v1/beers` | `201 Created` |
| Consultar por nome | `GET /api/v1/beers/{name}` | `200 OK` ou `404 Not Found` |
| Listar | `GET /api/v1/beers` | `200 OK` com a lista |
| Excluir | `DELETE /api/v1/beers/{id}` | `204 No Content` ou `404 Not Found` |
| Incrementar estoque | `PATCH /api/v1/beers/{id}/increment` | `200 OK` ou erro de regra |
| Decrementar estoque | `PATCH /api/v1/beers/{id}/decrement` | `200 OK` ou erro de regra |

O decremento de estoque foi implementado em 25/12/2026 seguindo TDD, a partir dos testes que estavam comentados em `BeerServiceTest` e `BeerControllerTest`, como mostrado na seção 5.

## 2. O que são testes unitários

Um teste unitário valida uma unidade pequena e isolada do sistema, normalmente um método ou uma classe, sem depender de banco de dados, rede, arquivos ou outros serviços reais.

Neste projeto, o isolamento acontece assim:

- Em `BeerServiceTest`, o `BeerRepository` é substituído por um mock. Assim, o teste valida a regra do `BeerService` sem gravar nada no banco H2.
- Em `BeerControllerTest`, o `BeerService` é substituído por um mock e as chamadas HTTP são simuladas com `MockMvc` em modo standalone. Assim, o teste valida rota, status e JSON sem subir a aplicação inteira.

Na pirâmide de testes, os testes unitários ficam na base: são muitos, rápidos e baratos de executar. Acima deles ficam testes de integração, que combinam componentes reais, e testes de ponta a ponta, que simulam o uso completo do sistema e são mais lentos e frágeis.

Vantagens práticas:

- Encontrar regressões cedo, antes de a funcionalidade chegar ao usuário.
- Documentar o comportamento esperado de cada regra.
- Permitir refatorar com mais segurança.
- Dar retorno rápido durante o desenvolvimento, com `mvn clean test`.

Um bom teste unitário costuma seguir o padrão **given / when / then** (dado / quando / então): prepara o cenário, executa a ação e verifica o resultado. Os testes deste projeto já usam comentários com essas três etapas.

## 3. Principais frameworks de testes unitários usados

O projeto declara apenas a dependência `spring-boot-starter-test` no `pom.xml`, que já traz o conjunto principal de bibliotecas de teste do ecossistema Spring. As usadas diretamente no código são:

| Framework | Papel no projeto | Exemplo de uso |
| --- | --- | --- |
| **JUnit 5 (Jupiter)** | Estrutura e execução dos testes | `@Test`, `@BeforeEach`, `assertThrows` |
| **Mockito** | Criação de mocks e simulação de comportamento | `@Mock`, `@InjectMocks`, `when(...).thenReturn(...)`, `verify(...)` |
| **Hamcrest** | Asserções legíveis, em linguagem próxima do inglês | `assertThat(quantidade, is(equalTo(20)))` |
| **Spring Test / MockMvc** | Simulação de requisições HTTP ao controller | `mockMvc.perform(post(...)).andExpect(status().isCreated())` |

Detalhes importantes:

- `@ExtendWith(MockitoExtension.class)` liga o Mockito ao JUnit 5 e inicializa os mocks.
- `@Mock` cria o objeto falso, por exemplo o `BeerRepository`.
- `@InjectMocks` cria o objeto real testado, por exemplo o `BeerService`, injetando os mocks nele.
- `when(...).thenReturn(...)` programa a resposta do mock para um cenário.
- `verify(...)` confirma que um método do mock foi chamado, por exemplo `deleteById` uma única vez.
- `assertThrows(...)` verifica que uma exceção esperada foi lançada.
- O `BeerDTOBuilder`, na pasta de testes, monta um objeto padrão de teste: Brahma, Ambev, máximo 50, quantidade 10 e tipo `LAGER`. Isso evita repetir a montagem dos dados em cada teste.

Outros frameworks conhecidos no ecossistema Java, mesmo não usados diretamente aqui, são o AssertJ, para asserções fluentes, e o Testcontainers, mais voltado a testes de integração com dependências reais em contêineres.

## 4. Testes das funcionalidades básicas

### 4.1 Criação de cerveja

Regra do `BeerService.createBeer`: antes de salvar, ele consulta `findByName`. Se já existir cerveja com o mesmo nome, lança `BeerAlreadyRegisteredException`. Se não existir, converte o DTO, salva pelo repositório e devolve o DTO salvo.

Testes existentes:

- `whenBeerInformedThenItShouldBeCreated`: o mock de `findByName` retorna vazio e o de `save` retorna a cerveja; o teste confere `id`, `name` e `quantity` do resultado.
- `whenAlreadyRegisteredBeerInformedThenAnExceptionShouldBeThrown`: o mock de `findByName` retorna uma cerveja existente e o teste espera a exceção de duplicidade.
- No controller, `whenPOSTIsCalledThenABeerIsCreated` simula o `POST` e espera `201 Created` e os campos `name`, `brand` e `type` no JSON.
- `whenPOSTIsCalledWithoutRequiredFieldThenAnErrorIsReturned` envia `brand` nula e espera `400 Bad Request`, validando a anotação de obrigatoriedade do DTO.

### 4.2 Listagem de cervejas

Regra do `BeerService.listAll`: busca todas as cervejas com `findAll` e converte cada entidade para DTO.

Testes existentes:

- `whenListBeerIsCalledThenReturnAListOfBeers`: o mock retorna uma lista com uma cerveja; o teste confere que a lista não está vazia e que o primeiro item é o esperado.
- `whenListBeerIsCalledThenReturnAnEmptyListOfBeers`: o mock retorna lista vazia; o teste confere que o resultado também é vazio. Testar o caso vazio é importante porque lista vazia é um resultado válido, não um erro.
- No controller, o `GET /api/v1/beers` espera `200 OK` e confere os campos do primeiro item com `jsonPath("$[0].name", ...)`.

Observação de QA: o teste de controller chamado `whenGETListWithoutBeersIsCalledThenOkStatusIsReturned` hoje simula o serviço retornando uma lista com uma cerveja, igual ao teste anterior. Para ele realmente cobrir a lista vazia no controller, o mock deveria retornar `Collections.emptyList()` e o teste poderia conferir `jsonPath("$", hasSize(0))`. O caso vazio já está coberto na camada de serviço.

### 4.3 Consulta por nome

Regra do `BeerService.findByName`: usa o `Optional` retornado pelo repositório. Se houver cerveja, devolve o DTO; se estiver vazio, lança `BeerNotFoundException`.

Testes existentes:

- `whenValidBeerNameIsGivenThenReturnABeer`: o mock retorna a cerveja e o teste compara o DTO inteiro com o esperado.
- `whenNotRegisteredBeerNameIsGivenThenThrowAnException`: o mock retorna `Optional.empty()` e o teste espera `BeerNotFoundException`.
- No controller, `GET /api/v1/beers/{name}` com nome válido espera `200 OK`; com o serviço lançando `BeerNotFoundException`, espera `404 Not Found`. A exceção carrega a anotação de status correspondente, e é isso que transforma a regra de negócio em resposta HTTP.

### 4.4 Exclusão de cerveja

Regra do `BeerService.deleteById`: primeiro verifica se o `id` existe com `findById`; se não existir, lança `BeerNotFoundException`; se existir, chama `deleteById` do repositório.

Testes existentes:

- `whenExclusionIsCalledWithValidIdThenABeerShouldBeDeleted`: o mock encontra a cerveja e a exclusão é simulada com `doNothing()`. Como o método não retorna valor, a verificação é feita com `verify`, confirmando que `findById` e `deleteById` foram chamados exatamente uma vez.
- No controller, `DELETE` com `id` válido espera `204 No Content`, que é o status correto para exclusão sem corpo de resposta.
- `DELETE` com `id` inválido, com o serviço lançando `BeerNotFoundException`, espera `404 Not Found`.

Observação de QA: falta um teste de serviço para exclusão com `id` inexistente, garantindo que `deleteById` do repositório não é chamado quando a cerveja não existe. O comportamento já está coberto no controller, mas o teste de serviço deixaria a regra completa nas duas camadas.

## 5. TDD: apresentação e exemplo prático

TDD, ou desenvolvimento orientado a testes, é a prática de escrever o teste antes do código de produção, seguindo o ciclo **Red → Green → Refactor**:

1. **Red (vermelho):** escrever um teste para o comportamento desejado e vê-lo falhar, porque a funcionalidade ainda não existe ou está errada.
2. **Green (verde):** escrever o código mínimo necessário para o teste passar.
3. **Refactor (refatorar):** melhorar o código, removendo duplicação e clarificando nomes, mantendo todos os testes verdes.

O valor do TDD não é só ter testes: o teste escrito antes funciona como especificação executável da regra e força um desenho mais simples e testável da funcionalidade.

### 5.1 Funcionalidade 1: incrementar o estoque

Esta funcionalidade já está implementada e testada. Com a cerveja padrão dos testes, quantidade 10 e máximo 50:

- Incrementar 10 resulta em 20, dentro do máximo: teste de sucesso no serviço e `PATCH` com `200 OK` no controller.
- Incrementar 80 estoura a capacidade: o serviço lança `BeerStockExceededException`.
- Incrementar 45 também estoura, porque 10 + 45 = 55, acima do máximo 50. Este teste é importante porque valida a soma com o estoque atual, e não só a quantidade pedida.
- Incrementar com `id` inexistente lança `BeerNotFoundException`.

Em um ciclo TDD, o primeiro teste de incremento teria sido escrito antes do método `increment` existir: ele falharia na compilação ou na execução (Red), o método seria implementado com a verificação de capacidade (Green) e depois o código seria organizado, por exemplo reaproveitando o método `verifyIfExists` (Refactor).

Um caso de fronteira que ainda pode ser acrescentado é incrementar exatamente até o máximo: 10 + 40 = 50 deve ser aceito, porque a regra usa `<=`. Testes de fronteira são clássicos em QA porque é nos limites que os erros de comparação costumam aparecer.

### 5.2 Funcionalidade 2: decrementar o estoque

Esta funcionalidade foi implementada seguindo TDD neste projeto: ela não existia — não havia método `decrement` no `BeerService`, nem endpoint `PATCH /{id}/decrement` no controller, e os testes estavam comentados.

**Passo 1 — Red:** os testes de decremento foram ativados antes da implementação. Nesse estado eles falham porque o método `decrement` não existe. Os cenários são:

- Decrementar 5 de uma quantidade 10 resulta em 5.
- Decrementar 10 resulta em estoque zerado, que é válido.
- Decrementar 80 deixaria o estoque negativo e deve lançar exceção.
- Decrementar com `id` inválido deve lançar `BeerNotFoundException`.

**Passo 2 — Green:** foi implementado o mínimo no serviço, espelhando a lógica do incremento:

```java
public BeerDTO decrement(Long id, int quantityToDecrement)
        throws BeerNotFoundException, BeerStockExceededException {
    Beer beerToDecrementStock = verifyIfExists(id);
    int quantityAfterDecrement = beerToDecrementStock.getQuantity() - quantityToDecrement;
    if (quantityAfterDecrement >= 0) {
        beerToDecrementStock.setQuantity(quantityAfterDecrement);
        Beer decrementedBeerStock = beerRepository.save(beerToDecrementStock);
        return beerMapper.toDTO(decrementedBeerStock);
    }
    throw new BeerStockExceededException(id, quantityToDecrement);
}
```

E o endpoint foi exposto no controller:

```java
@PatchMapping("/{id}/decrement")
public BeerDTO decrement(@PathVariable Long id,
                         @RequestBody @Valid QuantityDTO quantityDTO)
        throws BeerNotFoundException, BeerStockExceededException {
    return beerService.decrement(id, quantityDTO.getQuantity());
}
```

**Passo 3 — Refactor:** nomes e testes foram revisados: a variável dos testes de serviço foi renomeada para `decrementedBeerDTO`, a quantidade esperada no teste do controller foi corrigida para subtrair em vez de somar, e a documentação Swagger de incremento e decremento foi incluída em `BeerControllerDocs`. Como melhoria futura, a exceção `BeerStockExceededException` foi pensada para estouro de capacidade; para estoque negativo, uma exceção própria deixaria a mensagem mais precisa.

Para validar tudo ao final, executar a suíte completa. No Windows, usando o PowerShell na pasta do projeto, o comando é pelo Maven Wrapper que já acompanha o projeto:

```powershell
cd "C:\Arquivos JJ\Projeto gerenciamento de estoques de cerveja"
.\mvnw.cmd clean test
```

Se o comando `mvn clean test` retornar o erro "O termo 'mvn' não é reconhecido como nome de cmdlet, função, arquivo de script ou programa operável", isso significa apenas que o Maven não está instalado ou não está no PATH do Windows — não é um erro do projeto nem dos testes. O Maven Wrapper (`mvnw.cmd`, com a pasta `.mvn/wrapper`) resolve isso: na primeira execução ele baixa o Maven e as dependências do projeto automaticamente, o que pode levar alguns minutos. Ao final, o resultado esperado é `BUILD SUCCESS`, com o resumo `Tests run: ... Failures: 0, Errors: 0`. Se em vez disso o erro for o `java` não reconhecido, é o JDK que falta no PATH.

## 6. Resumo

- Teste unitário valida uma unidade isolada, com mocks substituindo as dependências.
- Neste projeto, JUnit 5 executa, Mockito simula, Hamcrest verifica e MockMvc testa o HTTP sem subir a aplicação.
- Criação, listagem, consulta por nome e exclusão já têm testes nas camadas de serviço e controller, cobrindo caminho feliz e principais erros.
- TDD é o ciclo Red → Green → Refactor. O incremento de estoque mostra a funcionalidade pronta e testada; o decremento foi implementado a partir dos testes comentados, aplicando o ciclo do início ao fim, com 4 testes de serviço e 3 de controller ativados.
