# Miniguia de Estudos: Funções na Linguagem C com NotebookLM

## 📚 Contexto e Objetivos

Este projeto foi desenvolvido como parte do desafio da DIO utilizando o NotebookLM como ferramenta de apoio ao aprendizado.

O tema escolhido foi **Funções e Subprogramas na Linguagem C**, um dos conceitos fundamentais da programação estruturada.

### Objetivos de Estudo

* Compreender o conceito de função em C.
* Aprender a declarar e implementar funções.
* Entender parâmetros e retorno de valores.
* Organizar programas em módulos.
* Aplicar funções em exercícios práticos.

---

## 🔎 Curadoria de Fontes

### Fontes utilizadas no NotebookLM

1. https://gcc.gnu.org/onlinedocs/

2. https://en.cppreference.com/w/c

3. https://www.programiz.com/c-programming

4. https://www.w3schools.com/c/

5. https://www.geeksforgeeks.org/c-programming-language/

---

## 🤖 Engenharia de Prompts

### Prompt 1

**Pergunta:**

> Explique o conceito de função em linguagem C para um estudante iniciante.

**Resultado:**

A IA explicou que funções são blocos de código reutilizáveis que executam tarefas específicas.

**Aprendizado:**

Compreensão dos conceitos de modularização e reutilização de código.

---

### Prompt 2

**Pergunta:**

> Crie um programa em C que calcule a média de duas notas utilizando uma função.

**Resultado:**

Foi gerada a função:

```c
float cal_media(float n1, float n2)
{
    return (n1 + n2) / 2;
}
```

**Aprendizado:**

Entendimento da passagem de parâmetros e retorno de valores.

---

### Prompt 3

**Pergunta:**

> Qual a diferença entre variáveis locais e globais?

**Resultado:**

A IA explicou o conceito de escopo das variáveis.

**Aprendizado:**

Melhor organização do código e prevenção de erros.

---

### Dificuldades Encontradas

* Algumas respostas eram muito genéricas.
* Foi necessário solicitar exemplos mais práticos.
* Em alguns casos foi preciso reformular os prompts para obter respostas mais detalhadas.

---

## 📝 Miniguia de Estudos

### O que são Funções?

Funções são blocos de código responsáveis por executar tarefas específicas dentro de um programa.

### Vantagens

* Reutilização de código.
* Organização do programa.
* Facilidade de manutenção.
* Melhor legibilidade.

### Estrutura Básica

```c
tipo_retorno nome_funcao(parametros)
{
    // comandos
    return valor;
}
```

### Exemplo Prático

```c
float cal_media(float n1, float n2)
{
    float med;
    med = (n1 + n2) / 2;
    return med;
}
```

### Chamada da Função

```c
media = cal_media(nota1, nota2);
```

---

## 📖 Glossário

| Termo          | Definição                                         |
| -------------- | ------------------------------------------------- |
| Função         | Bloco de código que executa uma tarefa específica |
| Parâmetro      | Valor recebido pela função                        |
| Retorno        | Valor devolvido pela função                       |
| Variável Local | Existe apenas dentro da função                    |
| Protótipo      | Declaração antecipada da função                   |
| Modularização  | Divisão do programa em partes menores             |

---

## 🚀 Prompts Reutilizáveis

* Explique o conceito de [tema] para iniciantes.
* Crie um exemplo prático utilizando [conceito].
* Quais são os erros mais comuns relacionados a [tema]?
* Monte um resumo dos principais tópicos sobre [tema].
* Crie um quiz com 10 perguntas sobre [tema].
* Compare [conceito A] e [conceito B].

---

## 🎯 Conclusão

O NotebookLM mostrou-se uma ferramenta eficiente para organizar materiais de estudo, gerar resumos e aprofundar conhecimentos em programação.

O estudo sobre Funções na Linguagem C permitiu compreender melhor a modularização, a reutilização de código e a organização de programas, habilidades essenciais para o desenvolvimento de software.

---

## 👨‍💻 Autor

Projeto desenvolvido por Kaique como parte dos desafios de aprendizagem da DIO.
