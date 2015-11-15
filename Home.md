Executor de regras foi criado com o propósito de facilitar a escrita de código para regras de negócios mais complexas.

A ideia principal é ter conjuntos de regras definidos. A criação das regras pode ser integrada com alguma DSL ou até mesmo alguma tela para que o usuário possa criar e editar suas regras.

![Classes que representam as regras e suas condições](https://raw.githubusercontent.com/McLuck/executor-regras/master/modelagem/Regras-Classes.png)

Uma vez definido as regras, o desenvolvedor pode chamá-las dentro do sistema para determinar o comportamento da aplicação.
O foco é permitir que as regras de negócios sejam validadas e criadas mais facilmente e dinamicamente, separando um pouco a implementação da aplicação com comportamentos mais comuns de regras de negócio, que podem ser definidas e alteradas sem a necessidade de recompilar a aplicação.

Caso seja mais interessante definir as regras programaticamente, o Builder de regras e condições permite suas definições de forma mais "natural" para facilitar o desenvolvimento e manutenção das regras.

Exemplo:
`
		Condicao condicao = Condicao.iniciarCriacaoParaAtributo("nome")
				.igual("Lucas Israel").ou("idade").maiorIgual(18).voltar()
				.e("qtdFilhos").igual(1).e("mulher").diferente("Maria")
				.e("mulher").igual("Karen").concluir();

`

A linguagem mais natural facilita a leitura e elimina a necessidade do programador pensar em lógicas da sintaxe possibilitando o foco na regra que está sendo validada na condição.

A saída da condição criada acima:
`
		String expectativaNarrativa = "atributo nome deve ser IGUAL a [Lucas Israel] "
				+ "AND ( atributo qtdFilhos deve ser IGUAL a [1] "
				+ "AND ( atributo mulher deve ser DIFERENTE a [Maria] "
				+ "AND ( atributo mulher deve ser IGUAL a [Karen] ) ) ) "
				+ "OR ( atributo idade deve ser MAIORIGUAL a [18] )";
`

As regras, por si só não se validam. Apenas possuem seus conjuntos de condições que precisam ser atendidas.

A validação das condições definidas para as regras é realizada utilizando o pattern Specification:
![Classe do pattern Specification](https://raw.githubusercontent.com/McLuck/executor-regras/master/modelagem/Specification-Class.png)

E o desenvolvedor utiliza de forma muito simples o pattern para validar se a regra é satisfeita:
`

		Condicao condicao = Condicao.iniciarCriacaoParaAtributo("nome")
				.igual("Lucas Israel").e("idade").maiorIgual(18)
				.e("qtdFilhos").igual(1).e("mulher.idade").igual(25)
				.e("endereco.logradouro").deveSer(OperadorComparacao.IGUAL).nulo()
				.e("mulher.nome").igual("Karen").concluir();
		
		CondicaoSpecification specification = new CondicaoSpecification(condicao);
	
		boolean satisfied = specification.isSatisfiedBy(pessoaFisica);
`

