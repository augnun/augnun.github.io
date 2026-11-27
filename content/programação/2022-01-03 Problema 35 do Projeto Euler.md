+++
title = "Problema 35 do Projeto Euler"
date = 2022-01-03
difficulty = "Fácil"

[taxonomies]
tags = ["matemática", "Projeto Euler"]
categories = ["Programação"]
+++

O [Problema 35 do Projeto Euler](https://projecteuler.net/problem=35) traz a definição de primos circulares e pede para calcularmos quantos são menores que 1 milhão.

Um inteiro $n$ é um primo circular se ele e todas as suas $d$ rotações cíclicas de seus dígitos também o são. Antes de sair testando todos os números até $100000$, na força bruta, podemos pensar nas propriedades básicas de divisibilidade:

- Temos 4 primos de um dígito: $2, 3, 5, 7$, que são também primos circulares;
- Para além desses 4, qualquer número com dois ou mais dígitos que termine em $0, 2, 4, 6, 8$ é par, e portanto, composto;
- Qualquer número com dois ou mais dígitos que termine em $5$ é múltiplo de 5, e portanto, composto;
- Como as rotações cíclicas colocam cada dígito na última posição em algum momento, se um número de 2 ou mais dígitos contiver $0, 2, 4, 5, 6, 8$, pelo menos uma rotação representará um número composto, e portanto, esse não é um primo cíclico, ainda que seja primo;
- *Conclusão*: todo primo circular com 2 ou mais dígitos só pode ser formado pelos dígitos $1, 3, 7, 9$.

A abordagem "ingênua" seria gerar todos os primos $< 10^6$ via [Crivo de Erastótenes](https://pt.wikipedia.org/wiki/Crivo_de_Erat%C3%B3stenes), converter para _string_, gerar todas as rotações e verificar se todas estão no conjunto de primos. Funciona _rápido_, mas inclui os números que contém $0, 2, 4, 5, 6, 8$. Vamos melhorar um pouco, a partir dos primos gerados pelo crivo, vamos filtrar candidatos válidos com os dígitos $1,3,7,9$ e somar os 4 com um dígito que já conhecemos.

```python
from __future__ import annotations


def crivo_eratostenes(limite: int) -> list[bool]:
    """Retorna uma lista booleana `primo` de tamanho `limite`, onde `primo[x]`
    indica se `x` é primo para `0 <= x < limite`."""
    if limite <= 2:
        return [False] * max(0, limite)

    primo = [True] * limite
    primo[0] = primo[1] = False

    for i in range(2, int(limite**0.5) + 1):
        if primo[i]:
            # Começa em i*i pois múltiplos menores já foram marcados por primos anteriores
            for multiplo in range(i * i, limite, i):
                primo[multiplo] = False

    return primo


def rotacoes_digitos(s: str) -> list[str]:
    """Retorna todas as rotações cíclicas da string `s`."""
    return [s[i:] + s[:i] for i in range(len(s))]


def eh_primo_circular(n: int, eh_primo: list[bool]) -> bool:
    """Verifica se `n` é um primo circular usando o crivo pré-calculado."""
    if not eh_primo[n]:
        return False

    s = str(n)
    # Para números de 2 ou mais dígitos, nenhum dígito pode ser par ou 5
    if len(s) > 1 and any(ch in "024568" for ch in s):
        return False

    return all(eh_primo[int(rot)] for rot in rotacoes_digitos(s))


def contar_primos_circulares(limite: int = 1_000_000) -> int:
    """Conta quantos primos circulares existem estritamente abaixo de `limite`."""
    eh_primo = crivo_eratostenes(limite)

    # 2, 3, 5 e 7 são primos circulares de um dígito; a partir de 11
    # podemos avançar de 2 em 2 (apenas ímpares)
    total = 0
    for n in range(2, limite):
        if eh_primo_circular(n, eh_primo):
            total += 1

    return total


if __name__ == "__main__":
    limite = 1_000_000
    resposta = contar_primos_circulares(limite)
    print(f"Primos circulares abaixo de {limite:,}: {resposta}")
```

- *Crivo em lista booleana*: ocupa pouca memória e permite verificar `eh_primo[x]` em $O(1)$;
- *_Slicing_ das _strings_*: forma legível e idiomática de gerar rotações para números relativamente pequenos, até 6 dígitos. 

A [The On-Line Encyclopedia of Integer Sequences](https://oeis.org) tem a sequência [A068652](https://oeis.org/A068652): _Numbers such that every cyclic permutation is a prime_. Acima de $10^6$, acredita-se que os únicos primos circulares sejam os [repunits](https://en.wikipedia.org/wiki/Repunit) como $111...1$, que correspondem à sequência A014567/A004022.
