# Título do Projeto

Projeto de Certificação 2 – Dados dos Atletas

Este projeto foi desenvolvido como parte da certificação em Lógica de Programação com JavaScript.

O objetivo é criar uma aplicação capaz de receber informações de um atleta, realizar cálculos importantes como IMC, média válida e categoria, e exibir os resultados de forma organizada no console.

## Estrutura da Classe

A aplicação foi construída com uma única classe chamada Atleta, responsável por concentrar todos os atributos e métodos relacionados.

Atributos:

- nome

- idade

- peso

- altura

- notas (array com cinco valores numéricos)

Métodos:

- calculaCategoria(): determina a categoria do atleta com base na idade.

- calculaIMC(): calcula o Índice de Massa Corporal (IMC).

- calculaMediaValida(): calcula a média das notas válidas (descartando a maior e a menor).

- obtemNomeAtleta(), obtemIdadeAtleta(), obtemPesoAtleta(), obtemNotasAtleta(): retornam os dados do atleta.

- obtemCategoria(), obtemIMC(), obtemMediaValida(): retornam os cálculos já realizados.

- exibirResultado(): exibe todas as informações formatadas no console.

## Código de Exemplo

```
class Atleta {
    constructor(nome, idade, peso, altura, notas) {
        this.nome = nome;
        this.idade = idade;
        this.peso = peso;
        this.altura = altura;
        this.notas = notas;
    }

    calculaCategoria() {
        if(this.idade >=9 && this.idade <= 11) {
            return "Infantil";
        }
        if(this.idade >=12 && this.idade <= 13) {
            return "Juvenil";
        }
        if(this.idade >=14 && this.idade <= 15) {
            return "Intermediário";
        }
        if(this.idade >=16 && this.idade <= 30) {
            return "Adulto";
        }
        return "Sem categoria";
    }

    calculaIMC() {
        let imc = this.peso / (this.altura * this.altura);
        return imc;
    }

    calculaMediaValida() {
        let notasOrdenadas = this.obtemNotasAtleta().sort((a, b) => a - b);
        let notasComputadas = notasOrdenadas.slice(1, 4);
        
        let soma = 0;
        notasComputadas.forEach(nota => soma += nota);

        let media = soma / notasComputadas.length;
        return media;
    }

    obtemNomeAtleta() {
        return this.nome;
    }

    obtemIdadeAtleta() {
        return this.idade;
    }

    obtemPesoAtleta() {
        return this.peso;
    }

    obtemNotasAtleta() {
        return this.notas;
    }

    obtemCategoria() {
        return this.calculaCategoria();
    }

    obtemIMC() {
        return this.calculaIMC();
    }

    obtemMediaValida() {
        return this.calculaMediaValida();
    }

    exibirResultado() {
        console.log(`Nome: ${this.obtemNomeAtleta()}`);
        console.log(`Idade: ${this.obtemIdadeAtleta()}`);
        console.log(`Peso: ${this.obtemPesoAtleta()}`);
        console.log(`Altura: ${this.altura}`);
        console.log(`Notas: ${this.obtemNotasAtleta().join(", ")}`);
        console.log(`Categoria: ${this.obtemCategoria()}`);
        console.log(`IMC: ${this.obtemIMC()}`);
        console.log(`Média válida ${this.obtemMediaValida().toFixed(8)}`)
    }

}


// Declara o atleta
const atleta = new Atleta("Cesar Abascal", 30, 80, 1.70, [10, 9.34, 8.42, 10, 7.88]);

atleta.exibirResultado()

```

## Exemplo de Saída

```javascript
Nome: Cesar Abascal
Idade: 30
Peso: 80
Altura: 1.7
Notas: 10, 9.34, 8.42, 10, 7.88
Categoria: Adulto
IMC: 27.68166089965398
Média válida: 9,25333333
```

## Instalação

Instale my-project com npm

```bash
  npm install my-project
  cd my-project
```
1. Crie um arquivo chamado `dados-atletas.js`.
2. Copie e cole o código acima dentro do arquivo.
3. Abra o terminal na pasta onde o arquivo foi salvo.
4. Execute o comando:

   node dados-atletas.js

5. Veja os resultados no console.
   ## Conceitos Praticados

- Classes e construtores em JavaScript
- Métodos de arrays: .sort(), .slice(), .forEach()
- Manipulação de objetos e matrizes
- Cálculo de médias com exclusão de valores extremos
- Cálculos matemáticos (IMC e média)
- Estruturas de decisão (if / else)
- Organização de código com boas práticas de programação
- Exibição de dados formatados no console
## Aprendizados

Durante o desenvolvimento deste projeto, pude consolidar diversos conceitos fundamentais de JavaScript e lógica de programação, entre eles:

A importância de organizar o código em classes e métodos, tornando-o mais limpo e reutilizável.

Como manipular arrays utilizando métodos como .sort(), .slice(), .forEach() e .join().

A criação de funções que realizam cálculos específicos, como o IMC e a média válida.

O uso de estruturas condicionais (if/else) para categorizar informações com base em faixas etárias.

A prática de formatar números com .toFixed() para exibir resultados mais legíveis.

A experiência de versionar o código no GitHub e documentar o projeto com um README profissional.

Esse projeto foi essencial para fortalecer meu raciocínio lógico e me deu mais confiança para seguir estudando desenvolvimento em JavaScript e aplicar boas práticas de programação em novos desafios.


## Conclusão

O projeto “Dados dos Atletas” consolida o aprendizado em lógica de programação, métodos de classe e tratamento de dados no JavaScript.

Com ele, é possível compreender melhor como estruturar um código limpo, reutilizável e de fácil manutenção — fundamentos essenciais para o desenvolvimento de aplicações mais complexas.

## Autores

- [@CarvalhoJones](https://github.com/CarvalhoJones)

Nome: [Jones de Brito]  
Data: Novembro de 2025  
Projeto de certificação 2 – Dados dos atletas - DEVstart


