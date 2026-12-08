# Criptografia em Duas Camadas (C)

**Disciplina:** Algoritmo e Pensamento Computacional
**Professor:** Francisco de Assis Cavallaro
**Atividade:** Atividade Avaliativa 01

## Integrantes do grupo

| Nome | RA |
|------|----|
| _(preencher)_ | _(preencher)_ |
| _(preencher)_ | _(preencher)_ |
| _(preencher)_ | _(preencher)_ |
| _(preencher)_ | _(preencher)_ |

**Repositório GitHub:** _(colar o link aqui)_

---

## O que o programa faz

Recebe uma palavra secreta, um valor de **SHIFT** e a escolha de uma **sequência numérica**, aplica duas camadas de criptografia e grava o resultado em um arquivo de log.

| Camada | Técnica | Fórmula |
|--------|---------|---------|
| 1 | Cifra de César (deslocamento fixo) | `nova = (letra + SHIFT) mod 26` |
| 2 | Deslocamento dinâmico por posição | `nova[i] = (letra[i] + SHIFT + sequencia[i]) mod 26` |

O resultado gravado no log é o da **camada 2**. A camada 1 é exibida na tela para comparação.

## Como compilar e usar

```bash
gcc -Wall -Wextra -std=c99 -o criptografia criptografia.c
./criptografia
```

No Windows (MinGW): `gcc -o criptografia.exe criptografia.c` e depois `criptografia.exe`.

O programa pede, nesta ordem:

1. **Palavra secreta**: de 1 a 15 letras, sem acentos, números ou símbolos. Maiúsculas e minúsculas são aceitas e normalizadas para maiúsculas.
2. **SHIFT**: inteiro de 1 a 25.
3. **Sequência**: `1` PA, `2` PG, `3` Fibonacci, `4` Primos ou `5` comparar todas.

Entradas inválidas são rejeitadas com mensagem clara e o programa pergunta de novo. Ao final, é possível codificar outra palavra.

## Lógica das camadas

### Camada 1: Cifra de César

Cada letra anda o mesmo número de posições (SHIFT) no alfabeto. A volta circular é feita com o operador módulo 26, então `Z` com SHIFT 1 vira `A`. A função `deslocar_letra` trata também deslocamentos negativos.

### Camada 2: sequência numérica

A letra da posição `i` (começando em 0) anda `SHIFT + sequencia[i]`. Assim, cada posição recebe um deslocamento diferente. As sequências usadas:

| Sequência | Regra | Primeiros termos |
|-----------|-------|------------------|
| PA | primeiro termo 1, razão 2 | 1, 3, 5, 7, 9, ... |
| PG | primeiro termo 1, razão 2 | 1, 2, 4, 8, 16, ... |
| Fibonacci | 1, 1, depois soma dos dois anteriores | 1, 1, 2, 3, 5, 8, ... |
| Primos | números primos a partir de 2 | 2, 3, 5, 7, 11, 13, ... |

Os parâmetros da PA e da PG ficam em `#define` no topo do código e podem ser alterados facilmente.

### Estrutura do código

| Função | Responsabilidade |
|--------|------------------|
| `ler_palavra`, `palavra_valida`, `normalizar_palavra` | entrada e validação da palavra |
| `ler_inteiro`, `ler_sim_nao`, `ler_linha` | leitura segura de números e respostas |
| `gerar_sequencia`, `eh_primo` | geração das sequências |
| `deslocar_letra`, `camada1_cesar`, `camada2_sequencia` | criptografia |
| `gravar_log` | escrita no arquivo (modo `"a"`, mantém o histórico) |
| `processar`, `main` | fluxo do programa |

## Formato do log

Arquivo `resultado_criptografia.txt`, uma linha por codificação:

```
Palavra codificada: X | SHIFT: X | Tipo: X | Letras: X
```

## Exemplos de execução

**Palavra `CASA`, SHIFT 3, opção 5 (comparar todas):**

| Sequência | Termos | Camada 1 (César) | Camada 2 (final) |
|-----------|--------|------------------|------------------|
| PA | 1 3 5 7 | FDVD | GGAK |
| PG | 1 2 4 8 | FDVD | GFZL |
| Fibonacci | 1 1 2 3 | FDVD | GEXG |
| Primos | 2 3 5 7 | FDVD | HGAK |

Conferindo a PA à mão: `C`(2) + 3 + 1 = 6 → `G`; `A`(0) + 3 + 3 = 6 → `G`; `S`(18) + 3 + 5 = 26 → 0 → `A`; `A`(0) + 3 + 7 = 10 → `K`. Resultado: **GGAK**.

**Palavra `banana`, SHIFT 13, PA:** César puro → `ONANAN`; camada 2 → `PQFUJY`.

Conteúdo gerado no log:

```
Palavra codificada: GGAK | SHIFT: 3 | Tipo: PA | Letras: 4
Palavra codificada: GFZL | SHIFT: 3 | Tipo: PG | Letras: 4
Palavra codificada: GEXG | SHIFT: 3 | Tipo: Fibonacci | Letras: 4
Palavra codificada: HGAK | SHIFT: 3 | Tipo: Primos | Letras: 4
Palavra codificada: PQFUJY | SHIFT: 13 | Tipo: PA | Letras: 6
```

## Análise e comparação das sequências

### César puro vs. camada 2

No César puro, `BANANA` com SHIFT 13 vira `ONANAN`: letras iguais continuam iguais (`A`→`N`, `N`→`A`), então a **análise de frequência** continua funcionando. Com a camada 2, a mesma palavra vira `PQFUJY`, e as três letras `A` e as duas `N` ganham resultados diferentes. Esse é o principal ganho da camada dinâmica.

Teste com `AAAAAAAAAAAAAAA` (15 letras iguais), SHIFT 3:

| Sequência | Resultado |
|-----------|-----------|
| PA | EGIKMOQSUWYACEG |
| PG | EFHLTJPBZVNXRFH |
| Fibonacci | EEFGILQYLGORCQP |
| Primos | FGIKOQUWAGIOSUY |

### Padrões de cada sequência (deslocamentos mod 26, 15 posições)

| Sequência | Deslocamentos mod 26 | Valores distintos | Observação |
|-----------|----------------------|-------------------|------------|
| PA (razão 2) | 1 3 5 7 9 11 13 15 17 19 21 23 25 1 3 | 13 | repete a cada 13 posições e cresce de forma linear, fácil de reconhecer |
| PG (razão 2) | 1 2 4 8 16 6 12 24 22 18 10 20 14 2 4 | 13 | repete com período 12 a partir da 2ª posição |
| Fibonacci | 1 1 2 3 5 8 13 21 8 3 11 14 25 13 12 | 11 | o período de Fibonacci mod 26 é 84, então não há repetição periódica nas 15 posições |
| Primos | 2 3 5 7 11 13 17 19 23 3 5 11 15 17 21 | 11 | sem padrão periódico, mas os primos (exceto o 2) são sempre ímpares |

### Conclusão sobre segurança

- **Fibonacci e Primos** produzem deslocamentos sem período regular nas 15 posições, o que torna o padrão menos óbvio para quem analisa o texto cifrado.
- **PA e PG** têm repetição periódica e estrutura simples (diferença constante na PA; só valores pares depois do primeiro termo na PG com razão 2), o que facilita descobrir o padrão.
- Mesmo a melhor opção **não é segura de verdade**: o algoritmo é conhecido e a "chave" se resume a SHIFT (25 valores) e tipo de sequência (4 opções), ou seja, cerca de 100 combinações, que podem ser testadas todas em instantes. Pelo princípio de Kerckhoffs, a segurança deveria vir da chave, e não do segredo do método.
- Aumentaria a força: sequência de partida e razão secretas, uma sequência derivada de uma senha maior, ou o uso de cifras modernas (AES) em aplicações reais.

Este projeto tem finalidade didática.
