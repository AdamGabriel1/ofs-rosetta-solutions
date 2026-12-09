# ofs-rosetta-solutions

Soluções de exercícios básicos do [Rosetta Code](https://rosettacode.org) em OFS. Cada exercício tem um arquivo `.ofs` com a solução e um `.expected` com a saída exata; o `ofs test` executa todos e compara a saída.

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

## Como rodar

Na raiz do repositório:

```sh
ofs test
```

Para rodar um exercício isolado:

```sh
ofs run fizzbuzz.ofs
```
