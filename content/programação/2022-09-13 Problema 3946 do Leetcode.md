+++
title = "Problema 3946 do Leetcode"
date = 2022-09-13
difficulty = "Médio"

[taxonomies]
tags = ["Leetcode","programação"]
categories = ["Geral"]
+++

No [problema 3946 do Leetcode - _Maximum Number of Items from Sale I_](https://leetcode.com/problems/maximum-number-of-items-from-sale-i), o enunciado diz que cada item $i$ tem `items[i] = [factor_i, price_i]` e temos um `budget` (orçamento) para comprar quantas cópias quisermos de qualquer item, até o valor do _budget_. Além disso, para cada item $i$ do qual comprarmos pelo menos uma cópia, ganhamos uma cópia de cada item $j \neq i$ tal que $factor_i$ divide $factor_j$, podendo receber a mesma cópia grátis de $j$ mais de uma vez se comprarmos diferentes divisores válidos. Claro que isso só faz sentido em um problema de programação mesmo, né?

- Comprar 1 cópia de item $i$ já ativa todas as cópias grátis que $i$ pode gerar, já que $factor_j$ é múltiplo de $factor_i$, com $j \neq i$. 
  - Comprar $n$ cópias de $i$ não gera cópias grátis extras a partir de $i$.
- Por outro lado, se um item $j$ recebe cópias grátis de múltiplos itens $i$ comprados, cada item $i$ comprado com pelo menos uma cópia concede uma cópia de $j$, grátis.
- Logo, se definirmos para cadas item $j$ quantos itens $i \neq j$ com $factor_i | factor_j$ foram comprados pelo menos uma vez, digamos `free_per_unit[j]`, então, se comprarmos $c_j \geq 0$ cópias pagas de $j$, o total de cópias de $j$ que obtemos é:
  - Se $c_j > 0$: $c_j + \text{free_per_unit[j]}$,
  - Se $c_j = 0$ `free_per_unit[j]`,
  - Em ambos os casso, o total de cópias de $j$ é simplesmente $c_j + \text{free_per_unit[j]}$!

Agora pensando no gasto do orçamento:

- Cada cópia paga de um item $k$ custa `price_k` e adiciona exatamente 1 cópia comprada ao total,
- Além disso, a primeira cópia paga de um item, $i$ pode desbloquear cópías grátis extras para outros itens $j$ que sejam múltiplos de `factor_i` (pagando apenas `price_i` em vez de pagar `price_j`),
- Como o número de itens $n$ em problemas desse tipo costuma ser moderado (ou podemos explorar a estrutura de divisibilidade e custo unitário), vale observar o custo efetivo:
  - Comprar 1 cópia de $i$ custa `price_i`, dá 1 cópia de $i$ e $+1$ cópia grátis para cada $j \neq i$, com `factor_i | factor_j`
  - Cópias adicionais de qualquer item $k$ custam `price_k` e dão $+1$ cópia cada.

Note que podemos modelar o problema como uma escolha de quais itens recebem pelo menos uma compra, ou uma busca sobre o subconjunto de itens com $c_i \geq 1$ quanto $n$ é pequeno, ou ordenando por custo/ganho marginal. Para garantir precisão em qualquer caso de divisores múltiplos e preços variados, uma abordagem de busca exata com poda ([Depth-first branch-and-bound](https://artint.info/html1e/ArtInt_63.html)) sobre os itens que recebem compra, e, para o restante do orçamento, comprar sempre o item mais barato disponível, resolve o problema sem deixar de considerar combinações onde pagar um item mais caro com muitos múltiplos vale a pena.

### Complexidade

- *Tempo*: depende do $n$ e de `budget`, no pior caso $O(2^n)$ na escolha de quais itens têm compra $\geq 1$ e o restante do orçamento é alocado em $O(1)$ por passo após ordenar por menor preço.
- *Espaço*: $O(n^2)$ para pré-calcular os múltiplos/divisores de cada item e $O(n)$ na pilha.

## Aplicação no exemplo 1

Com `items = [[6,2], [2,6], [3,4]]` e `budget = 9`: comprar duas cópias do item 0 ($2*2=4$) e uma cópia do item 2 ($4$), gastando $8 \leq 9$, dá 3 cópias pagas + 1 cópia grátis do item 0, já que `factor_2 = 3` divide `factor_0 = 6`, totalizando 4 itens. Se tivéssemos escolhido comprar o item 1, finalizaríamos com menor itens, já que nem 6 nem 3 são divisores de 2.

# Código

```python
from typing import List


class Solution:
    def maximumSaleItems(self, items: List[List[int]], budget: int) -> int:
        n = len(items)
        if n == 0 or budget <= 0:
            return 0

        # free_from[i] = lista de índices j != i tais que items[i][0] divide items[j][0]
        free_from: List[List[int]] = [[] for _ in range(n)]
        for i in range(n):
            fi = items[i][0]
            if fi == 0:
                continue
            for j in range(n):
                if i != j and items[j][0] % fi == 0:
                    free_from[i].append(j)

        min_price = min(price for _, price in items)
        best = 0

        # bought_at_least_one[i]: True se compramos >= 1 cópia do item i
        bought_any = [False] * n
        free_counts = [0] * n

        def total_with_remaining_budget(rem_budget: int, current_free_sum: int) -> int:
            extra_bought = rem_budget // min_price if min_price > 0 else 0
            return current_free_sum + extra_bought

        def dfs(idx: int, rem_budget: int, paid_copies: int, free_sum: int) -> None:
            nonlocal best

            # Atualiza resposta comprando o máximo possível com o orçamento restante
            total_now = paid_copies + free_sum + (rem_budget // min_price)
            if total_now > best:
                best = total_now

            if idx == n or rem_budget < min_price:
                return

            # Poda: mesmo se todo o orçamento restante virasse cópias extras e ganhasse
            # todos os itens restantes grátis, ainda alcançaria best?
            max_possible_free = free_sum + sum(len(free_from[k]) for k in range(idx, n))
            upper_bound = paid_copies + max_possible_free + (rem_budget // min_price)
            if upper_bound <= best:
                return

            # Opção 1: não forçar compra >= 1 no item idx (poderá ganhar grátis ou comprar depois)
            dfs(idx + 1, rem_budget, paid_copies, free_sum)

            # Opção 2: comprar pelo menos 1 cópia do item idx (desbloqueia grátis nos múltiplos)
            price_i = items[idx][1]
            if rem_budget >= price_i:
                bought_any[idx] = True
                added_free = 0
                for j in free_from[idx]:
                    free_counts[j] += 1
                    added_free += 1

                dfs(
                    idx + 1,
                    rem_budget - price_i,
                    paid_copies + 1,
                    free_sum + added_free,
                )

                for j in free_from[idx]:
                    free_counts[j] -= 1
                bought_any[idx] = False

        dfs(0, budget, 0, 0)
        return best
```

```rust
impl Solution {
    pub fn maximum_sale_items(items: Vec<Vec<i32>>, budget: i32) -> i32 {
        let n = items.len();
        if n == 0 || budget <= 0 {
            return 0;
        }

        let budget_i64 = budget as i64;

        // free_from[i] = índices j != i tais que items[i][0] divide items[j][0]
        let mut free_from: Vec<Vec<usize>> = vec![Vec::new(); n];
        let mut min_price: i64 = i64::MAX;

        for i in 0..n {
            let fi = items[i][0] as i64;
            let pi = items[i][1] as i64;
            if pi < min_price {
                min_price = pi;
            }
            if fi == 0 {
                continue;
            }
            for j in 0..n {
                if i != j && (items[j][0] as i64) % fi == 0 {
                    free_from[i].push(j);
                }
            }
        }

        if min_price <= 0 || budget_i64 < min_price {
            return 0;
        }

        let mut best: i64 = 0;

        fn dfs(
            idx: usize,
            rem_budget: i64,
            paid_copies: i64,
            free_sum: i64,
            n: usize,
            min_price: i64,
            items: &Vec<Vec<i32>>,
            free_from: &Vec<Vec<usize>>,
            best: &mut i64,
        ) {
            let candidate = paid_copies + free_sum + (rem_budget / min_price);
            if candidate > *best {
                *best = candidate;
            }

            if idx == n || rem_budget < min_price {
                return;
            }

            let future_free: i64 = free_from[idx..]
                .iter()
                .map(|v| v.len() as i64)
                .sum();
            let upper_bound = paid_copies + free_sum + future_free + (rem_budget / min_price);
            if upper_bound <= *best {
                return;
            }

            // Opção 1: não comprar o item idx neste passo
            dfs(
                idx + 1,
                rem_budget,
                paid_copies,
                free_sum,
                n,
                min_price,
                items,
                free_from,
                best,
            );

            // Opção 2: comprar >= 1 cópia do item idx e coletar cópias grátis dos múltiplos
            let price_i = items[idx][1] as i64;
            if rem_budget >= price_i {
                let added_free = free_from[idx].len() as i64;
                dfs(
                    idx + 1,
                    rem_budget - price_i,
                    paid_copies + 1,
                    free_sum + added_free,
                    n,
                    min_price,
                    items,
                    free_from,
                    best,
                );
            }
        }

        dfs(0, budget_i64, 0, 0, n, min_price, &items, &free_from, &mut best);
        best as i32
    }
}
```

Se você executar qualquer um dos dois códigos, vai receber uma mensagem de _Time Limit Exceeded_. Isso porque, como em qualquer desafio de programação competitiva, você tem que ler as condições/limitações/_constraints_ do problema. Para esse caso em particular, `items.length <= 1000`, `factor_i, price_i <=1500`, `budget <= 1500`, então a busca com ramificação $O(2^n)$ vai estourar tanto no Python quanto no Rust.

Para cada item $i$ com custo `cost = price_i` e quantidade `free` de outros itens `j != i` tais que `factor_i` divide `factor_j`:

- Primeira compra do item `i`: custa `cost` e ganha `1 + free` cópias(1 comprada + `free` grátis). Percorremos o orçamento de trás pra frente, para aplicar esse bônus de primeira compra *no máximo uma vez por item*. 
- Cópias adicionais do item `i`: cada cópia extra gasta `cost` e ganha apenas `1` cópia. Percorremos o orçamento de frente para trás para permitir várias cópias.

```python
from typing import List


class Solution:
    def maximumSaleItems(self, items: List[List[int]], budget: int) -> int:
        n = len(items)
        free_counts = [0] * n

        for i in range(n):
            fi = items[i][0]
            cnt = 0
            for j in range(n):
                if i != j and items[j][0] % fi == 0:
                    cnt += 1
            free_counts[i] = cnt

        dp = [0] * (budget + 1)

        for i in range(n):
            cost = items[i][1]
            free = free_counts[i]
            if cost > budget:
                continue

            # 1. Primeira compra do item i (0/1): ganha 1 + free cópias
            for b in range(budget, cost - 1, -1):
                val = dp[b - cost] + 1 + free
                if val > dp[b]:
                    dp[b] = val

            # 2. Cópias extras do item i (ilimitada): ganha 1 cópia por compra
            for b in range(cost, budget + 1):
                val = dp[b - cost] + 1
                if val > dp[b]:
                    dp[b] = val

        return dp[budget]
```

```rust
impl Solution {
    pub fn maximum_sale_items(items: Vec<Vec<i32>>, budget: i32) -> i32 {
        let n = items.len();
        let b_max = budget as usize;
        let mut free_counts = vec![0usize; n];

        for i in 0..n {
            let fi = items[i][0];
            let mut cnt = 0usize;
            for j in 0..n {
                if i != j && items[j][0] % fi == 0 {
                    cnt += 1;
                }
            }
            free_counts[i] = cnt;
        }

        let mut dp = vec![0usize; b_max + 1];

        for i in 0..n {
            let cost = items[i][1] as usize;
            let free = free_counts[i];
            if cost > b_max {
                continue;
            }

            // 1. Primeira compra do item i (0/1)
            for b in (cost..=b_max).rev() {
                let candidate = dp[b - cost] + 1 + free;
                if candidate > dp[b] {
                    dp[b] = candidate;
                }
            }

            // 2. Cópias extras do item i (ilimitada)
            for b in cost..=b_max {
                let candidate = dp[b - cost] + 1;
                if candidate > dp[b] {
                    dp[b] = candidate;
                }
            }
        }

        dp[b_max] as i32
    }
}
```

A transição de uma busca combinatória para uma dp de orçamento ilustra bem como os limites do enunciado são importantes na escolha da estratégia.
