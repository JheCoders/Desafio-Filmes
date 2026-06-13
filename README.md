# Sistema de Recomendação de Filmes 🎬

## Descrição

O Sistema de Recomendação de Filmes é uma aplicação desenvolvida em Python que sugere filmes de acordo com a idade do usuário e o gênero cinematográfico escolhido. O programa considera a classificação indicativa das obras para oferecer recomendações adequadas a cada faixa etária.

## Funcionalidades

- Solicita a idade do usuário.
- Exibe um menu com diferentes gêneros de filmes.
- Permite escolher entre quatro categorias:
  - Ação
  - Comédia
  - Terror
  - Drama
- Recomenda filmes com base na faixa etária.
- Valida a opção escolhida pelo usuário.
- Encerra a execução caso uma opção inválida seja informada.

## Tecnologias Utilizadas

- Python 3

## Como Executar

### 1. Salve o código em um arquivo chamado:

```bash
sistema_recomendacao_filmes.py
```

### 2. Execute o programa:

```bash
python sistema_recomendacao_filmes.py
```

## Funcionamento

Ao iniciar o programa, o usuário deverá informar sua idade e escolher um dos gêneros disponíveis:

```text
1 - Ação
2 - Comédia
3 - Terror
4 - Drama
```

Com base na idade e no gênero selecionado, o sistema exibirá uma recomendação de filme apropriada.

## Exemplo de Execução

### Entrada

```text
Digite sua idade: 16

Escolha um gênero de filme:
1 - Ação
2 - Comédia
3 - Terror
4 - Drama

Digite o número correspondente ao gênero desejado: 2
```

### Saída

```text
Recomendação: "Escola de Rock" (Comédia - Classificação: 12 anos)
```

## Filmes Recomendados

| Gênero | Menores de 12 anos | Entre 12 e 17 anos | 18 anos ou mais |
|----------|-------------------|-------------------|----------------|
| Ação | Os Incríveis | Homem-Aranha: De Volta ao Lar | John Wick |
| Comédia | Toy Story | Escola de Rock | Se Beber, Não Case |
| Terror | Coraline e o Mundo Secreto | A Bruxa de Blair | Invocação do Mal |
| Drama | Divertida Mente | Extraordinário | Clube da Luta |

## Estrutura do Programa

| Etapa | Descrição |
|---------|-----------|
| Entrada da idade | Solicita a idade do usuário. |
| Escolha do gênero | Exibe o menu de gêneros disponíveis. |
| Validação da opção | Verifica se a opção escolhida é válida. |
| Recomendação | Seleciona um filme de acordo com a idade e o gênero. |
| Exibição | Mostra a recomendação final ao usuário. |

## Tratamento de Erros

- O sistema verifica se a opção escolhida está entre 1 e 4.
- Caso seja informada uma opção inválida, o programa é encerrado e uma mensagem de erro é exibida.

## Autor

Desenvolvido por **James Kawen Guedes de Sousa**.

## Licença

Este projeto foi desenvolvido para fins educacionais e pode ser utilizado e modificado livremente.
