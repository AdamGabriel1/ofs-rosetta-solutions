# ofs-rosetta-solutions

Soluções de exercícios básicos do [Rosetta Code](https://rosettacode.org) em OFS. Cada exercício tem um arquivo `.ofs` com a solução e um `.expected` com a saída exata; `ofs test .` executa todos e compara a saída.

## Exercícios

| Arquivo | Exercício |
| --- | --- |
| `hello_world.ofs` | Hello world/Text |
| `fizzbuzz.ofs` | FizzBuzz (1 a 20) |
| `factorial.ofs` | Factorial (iterativo, 10!) |
| `fibonacci.ofs` | Fibonacci (10 primeiros termos) |
| `digit_sum.ofs` | Sum digits of an integer (12345) |
| `primes_up_to.ofs` | Sieve of Eratosthenes (primos até 30) |
| `gcd.ofs` | Greatest common divisor (Euclides) |
| `collatz.ofs` | Collatz sequence (passos de 27 até 1) |
| `reverse_string.ofs` | Inverter uma string (`Rosetta Code`) |
| `palindrome.ofs` | Verificar palíndromo (`racecar`, `rosetta`) |
| `bubble_sort.ofs` | Ordenação por bolha (array de 6 inteiros) |
| `binary_search.ofs` | Busca binária em array ordenado (índice ou -1) |
| `sum_of_squares.ofs` | Soma dos quadrados de 1 a 10 |
| `leap_year.ofs` | Ano bissexto (1900, 2000, 2023, 2024) |
| `count_vowels.ofs` | Contar vogais em uma string (`programming language`) |
| `max_of_list.ofs` | Maior elemento de uma lista (array de 6 inteiros) |
| `anagram_check.ofs` | Verificar anagramas (`listen`/`silent`, `rat`/`car`, `apple`/`papel`) |
| `roman_numerals.ofs` | Inteiro para numeral romano (1994, 2024, 3999) |
| `pascal_row.ofs` | Linha 5 do triângulo de Pascal |
| `is_prime.ofs` | Teste de primalidade por divisão até a raiz quadrada |

## Como rodar

Na raiz do repositório (o `.` indica a pasta atual; sem argumento, `ofs test` procura uma pasta `tests/`, que não existe aqui):

```sh
ofs test .
```

Para rodar um exercício isolado:

```sh
ofs run fizzbuzz.ofs
```

## Licença e atribuição

O código das soluções (`.ofs` e `.expected`) é distribuído sob Apache-2.0 (texto integral em `LICENSE`). Os enunciados dos exercícios vêm do [Rosetta Code](https://rosettacode.org), cujo conteúdo é distribuído sob a GNU Free Documentation License (a página de copyright do site cita a versão 1.2 na seção de submissões e a 1.3 no rodapé). Consulte essa página antes de reutilizar o material.
