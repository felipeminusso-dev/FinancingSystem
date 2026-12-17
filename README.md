# Sistema de Financiamento Imobiliário

Aplicação de console em Java que simula financiamentos imobiliários para três tipos de imóvel — casa, apartamento e terreno — aplicando os conceitos fundamentais de Programação Orientada a Objetos.

## Conceitos aplicados

- **Herança**: classe base abstrata `Financiamento` estendida por `Casa`, `Apartamento` e `Terreno`
- **Polimorfismo**: cada tipo de imóvel sobrescreve o cálculo da parcela mensal com sua própria regra
- **Encapsulamento**: atributos protegidos com acesso controlado via getters e construtores
- **Validação de entrada**: leitura segura do usuário com tratamento de exceções (`InputMismatchException`) e faixas de valor
- **Formatação**: exibição dos resultados com `DecimalFormat` e `NumberFormat` em moeda brasileira (R$)

## Regras de cálculo por tipo

| Tipo | Regra da parcela mensal |
|------|------------------------|
| Casa | `(valor / (prazo × 12)) + R$ 80` de seguro obrigatório, com validação que impede a parcela de ultrapassar o dobro do valor sem seguro |
| Apartamento | Juros anuais distribuídos mensalmente: `((valor × taxa) / 12 + valor / prazo) / 12` |
| Terreno | Parcela padrão acrescida de 2% |

## Estrutura do projeto

```
main/
└── Main.java               # Ponto de entrada, lista de financiamentos
modelo/
├── Financiamento.java      # Classe base com cálculo padrão
├── Casa.java               # Sobrescreve parcela com seguro obrigatório
├── Apartamento.java        # Cálculo alternativo de total e parcela
└── Terreno.java            # Sobrescreve parcela com acréscimo de 2%
util/
└── InterfaceUsuario.java   # Leitura e validação de entrada do usuário
```

## Como executar

Requer **JDK 17** ou superior.

```bash
git clone https://github.com/felipeminusso-dev/FinancingSystem.git
cd FinancingSystem
javac main/Main.java modelo/*.java util/*.java
java main.Main
```

O programa solicita, para cada um dos 5 financiamentos pré-configurados, o valor do imóvel, o prazo em anos e a taxa de juros anual, e ao final exibe o total de cada financiamento e a soma geral.

## Exemplo de saída

```
O valor total do financiamento 1 é de R$ 312.400,00 com parcela mensal de R$ 1.301,67.
O valor total do financiamento 2 é de R$ 287.650,00 com parcela mensal de R$ 1.198,54.
...
O valor total de todos os imóveis é de R$ 1.845.230,00
O valor total de todos os financiamentos é de R$ 2.391.480,00
```

## Tecnologias

- Java 17+
- Programação Orientada a Objetos

---

Projeto acadêmico do 1º semestre de Análise e Desenvolvimento de Sistemas — PUCPR.
