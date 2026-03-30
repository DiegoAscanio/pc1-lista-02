<style>

* {
  font-family: Arial, sans-serif;
  text-align: justify;
}

body {
  margin: 1cm 2cm;
}

  table {
    border-collapse: collapse;
    width: 100%;
    margin: 20px 0;
  }
  th, td {
    border: 1px solid #dddddd;
    padding: 8px 12px;
    text-align: left;
  }
  th {
    background-color: #f4f4f4;
    font-weight: bold;
  }
  tr:nth-child(even) {
    background-color: #f9f9f9;
  }

</style>

---

# Lista de Exercícios: Estrutura Condicional - Valor: 7 pontos

**Sobre esta lista:** Esta lista de exercícios é oriunda do livro *Fundamentos da programação de computadores*, da autora Fernanda Ascencio. O objetivo principal é praticar a conversão da lógica algorítmica (pseudocódigo) para a linguagem de programação TypeScript e posteriormente, implementar os exercícios propostos sem o auxílio do pseudocódigo, apenas com a descrição do problema.

## Instruções para a Realização e Entrega

### 1. Onde escrever o código?

Nós usaremos o **TypeScript Playground**, um ambiente gratuito na internet que permite escrever e testar seus códigos.
* Acesse: [TypeScript Playground](https://www.typescriptlang.org/play)
* Apague qualquer texto que já venha escrito na tela esquerda e escreva a sua solução do exercício lá.

### 2. Como salvar o seu código no computador?

O Playground não salva os arquivos no seu computador automaticamente. Você precisará copiar o texto e salvar usando o **Bloco de Notas** do Windows.

1. No TypeScript Playground, selecione todo o código que você fez, clique com o botão direito e escolha **Copiar**.

2. Abra o programa **Bloco de Notas** no seu computador (basta pesquisar por "Bloco de Notas" no menu Iniciar).

3. Cole o código copiado dentro do Bloco de Notas.

4. Vá em **Arquivo > Salvar Como...**

5. **MUITO IMPORTANTE:** Na janela que abrir, na opção "Tipo", mude de "Documentos de texto (*.txt)" para **"Todos os arquivos (*.*)"**.

6. No campo "Nome do arquivo", digite o nome exato da atividade.
   - Para os exercícios guiados, use: `guiado_01.ts`, `guiado_02.ts`, etc.
   - Para os exercícios propostos, use: `proposto_01.ts`, `proposto_02.ts`, etc.

7. Clique em Salvar. Repita esse processo para cada exercício da lista.

### 3. Como enviar a lista pronta?

Para não ter que me enviar dezenas de arquivos soltos, você deve "zipar" (compactar) todos eles em uma única pasta.

1. Coloque todos os arquivos `.ts` que você salvou em uma mesma pasta no seu computador.

2. Selecione todos os arquivos, clique com o botão direito do mouse sobre eles.

3. Escolha a opção **"Enviar para"** e depois **"Pasta compactada (zipada)"**.

4. Um novo arquivo com o ícone de um zíper será criado. É esse arquivo `.zip` que você deverá me enviar.

**Precisa de ajuda com o uso do computador?**

Se você nunca fez esses procedimentos antes, assista a estes vídeos curtos e diretos que mostram o passo a passo na tela:

- [Vídeo: Como salvar arquivos com outras extensões no Bloco de Notas](https://www.youtube.com/results?search_query=como+salvar+arquivo+com+outra+extensao+no+bloco+de+notas+windows)

- [Vídeo: Como compactar (zipar) arquivos e pastas no Windows](https://www.youtube.com/results?search_query=como+compactar+arquivos+em+zip+windows)

---

Boa noite! Aqui estão os exercícios organizados conforme você solicitou, divididos em duas seções. Para os exercícios resolvidos, eles foram renumerados e os códigos em TypeScript foram adicionados de acordo com a sua regra (resto da divisão por 4 igual a 1), com todas as variáveis declaradas explicitamente no início e sem a utilização de funções.

# Exercícios Resolvidos

### Exercício 1
**Enunciado:** Faça um programa que receba três notas de um aluno, calcule e mostre a média aritmética e a mensagem constante na tabela a seguir. Aos alunos que ficaram para exame, calcule e mostre a nota que deverão tirar para serem aprovados, considerando que a média exigida é 6,0.

| MÉDIA ARITMÉTICA | MENSAGEM |
| :--- | :--- |
| 0,0 a 3,0 | Reprovado |
| 3,0 a 6,0 | Exame |
| 6,0 a 10,0 | Aprovado |
**

**Pseudocódigo:**
```text
ALGORITMO
DECLARE notal, nota2, nota3, media, nota_exame NUMÉRICO
ESCREVA "Digite a primeira nota: "
LEIA notal
ESCREVA "Digite a segunda nota: "
LEIA nota2
ESCREVA "Digite a terceira nota: "
LEIA nota3
media <- (notal + nota2 + nota3) / 3
ESCREVA "Média aritmética: ", media
SE media >= 0 E media < 3
ENTÃO ESCREVA "Reprovado"
SE media >= 3 E media < 6
ENTÃO INÍCIO
ESCREVA "Exame"
nota_exame <- 12 - media
ESCREVA "Deve tirar nota ", nota_exame, " para ser aprovado"
FIM
SE media >= 6 E media <= 10
ENTÃO ESCREVA "Aprovado"
FIM_ALGORITMO.
```
**

**Resolução em TypeScript:**
```typescript
let nota1: number;
let nota2: number;
let nota3: number;
let media: number;
let nota_exame: number;

nota1 = Number(prompt('Insira o valor: '));
nota2 = Number(prompt('Insira o valor: '));
nota3 = Number(prompt('Insira o valor: '));
media = (nota1 + nota2 + nota3) / 3;

console.log("Média aritmética: " + media);

if (media >= 0 && media < 3) {
    console.log("Reprovado");
} else if (media >= 3 && media < 6) {
    console.log("Exame");
    nota_exame = 12 - media;
    console.log("Deve tirar nota " + nota_exame + " para ser aprovado");
} else if (media >= 6 && media <= 10) {
    console.log("Aprovado");
}
```

---

### Exercício 2
**Enunciado:** Faça um programa que receba três números e mostre-os em ordem crescente. Suponha que o usuário digitará três números diferentes.

**Pseudocódigo:**
```text
ALGORITMO
DECLARE num1, num2, num3 NUMÉRICO
ESCREVA "Digite o primeiro número: "
LEIA numl
ESCREVA "Digite o segundo número: "
LEIA num2
ESCREVA "Digite o terceiro número: "
LEIA num3
SE num1 < num2 E numl < num3
ENTÃO SE num2 < num3
ENTÃO ESCREVA "A ordem crescente é: ",numl,"-", num2,"-", num3
SENÃO ESCREVA "A ordem crescente é: ",numl,"-", num3,"-", num2
SE num2 < numl E num2 < num3
ENTÃO SE numl < num3
ENTÃO ESCREVA "A ordem crescente é: ",num2,"-", num1,"-", num3
SENÃO ESCREVA "A ordem crescente é: ", num2, "-", num3, "-", numl
SE num3 < numl E num3 < num2
ENTÃO SE numl < num2
ENTÃO ESCREVA "A ordem crescente é: ",num3,"-", numl,"-", num2
SENÃO ESCREVA "A ordem crescente é: ",num3,"-", num2,"-", numl
FIM_ALGORITMO.
```
**

---

### Exercício 3
**Enunciado:** Faça um programa que receba um número inteiro e verifique se é par ou ímpar.

**Pseudocódigo:**
```text
ALGORITMO
DECLARE num, r NUMÉRICO
ESCREVA "Digite um número: "
LEIA num
r <- RESTO (num/2)
SE r = 0
ENTÃO ESCREVA "O número é par"
SENÃO ESCREVA "O número é ímpar"
FIM_ALGORITMO.
```
**

---

### Exercício 4
**Enunciado:** Faça um programa que mostre o menu de opções a seguir, receba a opção do usuário e os dados necessários para executar cada operação.
Menu de opções:
1. Somar dois números.
2. Raiz quadrada de um número.
Digite a opção desejada:.

**Pseudocódigo:**
```text
ALGORITMO
DECLARE num1, num2, soma, raiz, op NUMÉRICO
ESCREVA "MENU"
ESCREVA "1- Somar dois números"
ESCREVA "2- Raiz quadrada de um número"
ESCREVA "Digite sua opção: "
LEIA op
SE op = 1
ENTÃO INÍCIO
ESCREVA "Digite um valor para o primeiro número:"
LEIA numl
ESCREVA "Digite um valor para o segundo número:"
LEIA num2
soma <- num1 + num2
ESCREVA "A soma de ", numl," e ", num2," é", soma
FIM
SE op = 2
ENTÃO INÍCIO
ESCREVA "Digite um valor: "
LEIA num1
raiz <- raiz_quadrada(num1)
ESCREVA "A raiz quadrada de ", numl," é ", raiz
FIM
SE op <> 1 E op <> 2
ENTÃO ESCREVA "Opção inválida!"
FIM_ALGORITMO.
```
**

---

### Exercício 5
**Enunciado:** Faça um programa que determine a data cronologicamente maior entre duas datas fornecidas pelo usuário. Cada data deve ser composta por três valores inteiros, em que o primeiro representa o dia, o segundo, o mês e o terceiro, o ano.

**Pseudocódigo:**
```text
ALGORITMO
DECLARE d1, m1, a1, d2, m2, a2 NUMÉRICO
ESCREVA "Digite a primeira data"
ESCREVA " dia (dd): "
LEIA d1
ESCREVA " mês (mm): "
LEIA m1
ESCREVA " ano (aaaa): "
LEIA a1
ESCREVA "Digite a segunda data"
ESCREVA " dia (dd): "
LEIA d2
ESCREVA " mês (mm): "
LEIA m2
ESCREVA " ano (aaaa): "
LEIA a2
SE a1 > a2
ENTÃO ESCREVA "A maior data é: ", dl,"-",ml,"-", a1
SENÃO SE a2 > a1
ENTÃO ESCREVA "A maior data é: ",d2,"-",m2,"-", a2
SENÃO SE m1 > m2
ENTÃO ESCREVA "A maior data é: ",dl,"-", ml,"-", a1
SENÃO SE m2 > m1
ENTÃO ESCREVA "A maior data é: ",d2, "-",m2,"-", a2
SENÃO SE d1 > d2
ENTÃO ESCREVA "A maior data é: "-", dl,"-", ml," -",a1
SENÃO SE d2 > d1
ENTÃO ESCREVA "A maior data é: ",d2,"-", m2,"-",a2
SENÃO ESCREVA "As datas são iguais !"
FIM_ALGORITMO.
```
**

**Resolução em TypeScript:**
```typescript
let d1: number;
let m1: number;
let a1: number;
let d2: number;
let m2: number;
let a2: number;

console.log("Digite a primeira data");
d1 = Number(prompt('Insira o valor: '));
m1 = Number(prompt('Insira o valor: '));
a1 = Number(prompt('Insira o valor: '));

console.log("Digite a segunda data");
d2 = Number(prompt('Insira o valor: '));
m2 = Number(prompt('Insira o valor: '));
a2 = Number(prompt('Insira o valor: '));

if (a1 > a2) {
    console.log("A maior data é: " + d1 + "-" + m1 + "-" + a1);
} else if (a2 > a1) {
    console.log("A maior data é: " + d2 + "-" + m2 + "-" + a2);
} else if (m1 > m2) {
    console.log("A maior data é: " + d1 + "-" + m1 + "-" + a1);
} else if (m2 > m1) {
    console.log("A maior data é: " + d2 + "-" + m2 + "-" + a2);
} else if (d1 > d2) {
    console.log("A maior data é: " + d1 + "-" + m1 + "-" + a1);
} else if (d2 > d1) {
    console.log("A maior data é: " + d2 + "-" + m2 + "-" + a2);
} else {
    console.log("As datas são iguais !");
}
```

---

### Exercício 6
**Enunciado:** Faça um programa que receba o código correspondente ao cargo de um funcionário e seu salário atual e mostre o cargo, o valor do aumento e seu novo salário. Os cargos estão na tabela a seguir:

| CÓDIGO | CARGO | PERCENTUAL |
| :--- | :--- | :--- |
| 1 | Escriturário | 50% |
| 2 | Secretário | 35% |
| 3 | Caixa | 20% |
| 4 | Gerente | 10% |
| 5 | Diretor | Não tem aumento |
**

**Pseudocódigo:**
```text
ALGORITMO
DECLARE salario, aumento, novo_sal, cargo NUMÉRICO
ESCREVA "Digite o cargo do funcionário (1,2,3,4 ou 5)"
LEIA cargo
ESCREVA "Digite o valor do salário: "
LEIA salario
SE cargo = 1
ENTÃO INÍCIO
ESCREVA "O cargo é Escriturário"
aumento <- salario * 50/100
ESCREVA "O valor do aumento é: ", aumento
novo_sal <- salario + aumento
ESCREVA "O novo salário é: ", novo_sal
FIM
SENÃO SE cargo = 2
ENTÃO INÍCIO
ESCREVA "O cargo é Secretário"
aumento <- salario * 35 / 100
ESCREVA "O valor do aumento é: ", aumento
novo_sal <- salario + aumento
ESCREVA "O novo salário é: ", novo_sal
FIM
SENÃO SE cargo = 3
ENTÃO INÍCIO
ESCREVA "O cargo é Caixa"
aumento <- salario * 20 / 100
ESCREVA "O valor do aumento é: ", aumento
novo_sal <- salario + aumento
ESCREVA "O novo salário é: ", novo_sal
FIM
SENÃO SE cargo = 4
ENTÃO INÍCIO
ESCREVA "O cargo é Gerente"
aumento <- salario * 10 / 100
ESCREVA "O valor do aumento é: ", aumento
novo_sal <- salario + aumento
ESCREVA "O novo salário é: ", novo_sal
FIM
SENÃO SE cargo = 5
ENTÃO INÍCIO
ESCREVA "O cargo é Diretor"
aumento <- salario * 0 / 100
ESCREVA "O valor do aumento é: ", aumento
novo_sal <- salario + aumento
ESCREVA "O novo salário é: ", novo_sal
FIM
SENÃO ESCREVA "Cargo Inexistente!"
FIM_ALGORITMO.
```
**

---

### Exercício 7
**Enunciado:** Faça um programa que receba o salário inicial de um funcionário, calcule e mostre o novo salário, acrescido de bonificação e de auxílio escola.

| SALÁRIO | BONIFICAÇÃO | SALÁRIO | AUXÍLIO ESCOLA |
| :--- | :--- | :--- | :--- |
| Até R$ 500,00 | 5% do salário | Até R$ 600,00 | R$ 150,00 |
| Entre R$ 500,00 e R$ 1.200,00 | 12% do salário | Acima de R$ 600,00 | R$ 100,00 |
| Acima de R$ 1.200,00 | Sem bonificação | | |
**

**Pseudocódigo:**
```text
ALGORITMO
DECLARE sal, novo_sal, boni, aux NUMÉRICO
LEIA sal
SE sal <= 500
ENTÃO boni <- sal * 5/100
SENÃO SE sal <= 1200
ENTÃO boni <- sal * 12/100
SENÃO boni <- 0
SE sal <= 600
ENTÃO aux <- 150
SENÃO aux <- 100
novo_sal <- sal + boni + aux
ESCREVA novo_sal
FIM_ALGORITMO.
```
**

---

### Exercício 8
**Enunciado:** Um supermercado deseja reajustar os preços de seus produtos usando o seguinte critério: o produto poderá ter seu preço aumentado ou diminuído. Para o preço ser alterado, o produto deve preencher pelo menos um dos requisitos a seguir:

| VENDA MÉDIA MENSAL | PREÇO ATUAL | % DE AUMENTO | % DE DIMINUIÇÃO |
| :--- | :--- | :--- | :--- |
| < 500 | < R$ 30,00 | 10 | |
| > 500 e 1.200 | >= R$ 30,00 e < R$ 80,00 | 15 | |
| > 1.200 | >= R$ 80,00 | | 20 |
**

Faça um programa que receba o preço atual e a venda média mensal do produto, calcule e mostre o novo preço.

**Pseudocódigo:**
```text
ALGORITMO
DECLARE pre, venda, novo_pre NUMÉRICO
LEIA pre, venda
SE venda < 500 OU pre < 30
ENTÃO novo_pre <- pre + 10/100 * pre
SENÃO SE (venda >= 500 E venda < 1200) OU (pre >= 30 E pre < 80)
ENTÃO novo_pre <- pre + 15/100 * pre
SENÃO SE venda >= 1200 OU pre >= 80
ENTÃO novo_pre <- pre - 20/100 * pre
ESCREVA novo_pre
FIM_ALGORITMO.
```
**

---

### Exercício 9
**Enunciado:** Dados três valores X, Y e Z, verifique se eles podem ser os comprimentos dos lados de um triângulo e, se forem, verifique se é um triângulo equilátero, isósceles ou escaleno. Se eles não formarem um triângulo, escreva uma mensagem. Considere que:
* o comprimento de cada lado de um triângulo é menor que a soma dos outros dois lados;
* chama-se equilátero o triângulo que tem três lados iguais;
* denomina-se isósceles o triângulo que tem o comprimento de dois lados iguais;
* recebe o nome de escaleno o triângulo que tem os três lados diferentes.

**Pseudocódigo:**
```text
ALGORITMO
DECLARE x, y, z NUMÉRICO
LEIA x, y, z
SE x < y + z E y < x + z E z < x + y
ENTÃO INÍCIO
SE x = y E y = z
ENTÃO ESCREVA "Triângulo Equilátero"
SENÃO SE x = y OU x = z OU y = z
ENTÃO ESCREVA "Triângulo Isósceles"
SENÃO SE x <> y E x <> z E y <> z
ENTÃO ESCREVA "Triângulo Escaleno"
FIM
SENÃO ESCREVA "Essas medidas não formam um triângulo"
FIM_ALGORITMO.
```
**

**Resolução em TypeScript:**
```typescript
let x: number;
let y: number;
let z: number;

x = Number(prompt('Insira o valor: '));
y = Number(prompt('Insira o valor: '));
z = Number(prompt('Insira o valor: '));

if (x < y + z && y < x + z && z < x + y) {
    if (x === y && y === z) {
        console.log("Triângulo Equilátero");
    } else if (x === y || x === z || y === z) {
        console.log("Triângulo Isósceles");
    } else {
        console.log("Triângulo Escaleno");
    }
} else {
    console.log("Essas medidas não formam um triângulo");
}
```

---

### Exercício 10
**Enunciado:** Faça um programa que receba:
* O código de um produto comprado, supondo que a digitação do código do produto seja sempre válida, isto é, um número inteiro entre 1 e 10.
* O peso do produto em quilos.
* O código do país de origem, supondo que a digitação do código seja sempre válida, isto é, um número inteiro entre 1 e 3.

Tabelas:

| CÓDIGO DO PAÍS DE ORIGEM | IMPOSTO | CÓDIGO DO PRODUTO | PREÇO POR GRAMA |
| :--- | :--- | :--- | :--- |
| 1 | 0% | 1 a 4 | 10 |
| 2 | 15% | 5 a 7 | 25 |
| 3 | 25% | 8 a 10 | 35 |
**

Calcule e mostre:
* o peso do produto convertido em gramas;
* o preço total do produto comprado;
* o valor do imposto, sabendo que ele é cobrado sobre o preço total do produto comprado e depende do país de origem;
* o valor total, preço total do produto mais imposto.

**Pseudocódigo:**
```text
ALGORITMO
DECLARE cod_prod, peso_quilos, cod_pais, peso_gramas, pre_total, imposto, valor_total, pre_grama NUMÉRICO
LEIA cod_prod, peso_quilos, cod_pais
peso_gramas <- peso_quilos * 1000
ESCREVA peso_gramas
SE cod_prod >= 1 E cod_prod <= 4
ENTÃO pre_grama <- 10
SE cod_prod >= 5 E cod_prod <= 7
ENTÃO pre_grama <- 25
SE cod_prod >= 8 E cod_prod <= 10
ENTÃO pre_grama <- 35
pre_total <- peso_gramas * pre_grama
ESCREVA pre_total
SE cod_pais = 1
ENTÃO imposto <- 0
SE cod_pais = 2
ENTÃO imposto <- pre_total * 15/100
SE cod_pais = 3
ENTÃO imposto <- pre_total * 25/100
ESCREVA imposto
valor_total <- pre_total + imposto
ESCREVA valor_total
FIM_ALGORITMO.
```
**

---

### Exercício 11
**Enunciado:** Faça um programa que receba o salário base e o tempo de serviço de um funcionário. Calcule e mostre:
* O imposto, conforme a tabela a seguir.

| SALÁRIO BASE | % SOBRE O SALÁRIO BASE |
| :--- | :--- |
| < R$ 200,00 | isento |
| Entre R$ 200,00 (inclusive) e R$ 450,00 (inclusive) | 3% |
| Entre R$ 450,00 e R$ 700,00 | 8% |
| >= R$ 700,00 | 12% |
**

* A gratificação, de acordo com a tabela a seguir.

| SALÁRIO BASE | TEMPO DE SERVIÇO | GRATIFICAÇÃO |
| :--- | :--- | :--- |
| Superior a R$ 500,00 | Até 3 anos | 20 |
| | Mais de 3 anos | 30 |
| Até R$ 500,00 | Até 3 anos | 23 |
| | Entre 3 e 6 anos | 35 |
| | De 6 anos para cima | 33 |
**

* O salário líquido, ou seja, salário base menos imposto mais gratificação.
* A categoria, que está na tabela a seguir.

| SALÁRIO LÍQUIDO | CLASSIFICAÇÃO |
| :--- | :--- |
| Até R$ 350,00 | A |
| Entre R$ 350,00 e R$ 600,00 | B |
| De R$ 600,00 para cima | C |
**

**Pseudocódigo:**
```text
ALGORITMO
DECLARE sal_base, tempo, imposto, grat, sal_liq NUMÉRICO
LEIA sal_base, tempo
SE sal_base < 200
ENTÃO imposto <- 0
SENÃO SE sal_base <= 450
ENTÃO imposto <- 3/100 * sal_base
SENÃO SE sal_base < 700
ENTÃO imposto <- 8/100 * sal_base
SENÃO imposto <- 12/100 * sal_base
ESCREVA imposto
SE sal_base > 500
ENTÃO INÍCIO
SE tempo <= 3
ENTÃO grat <- 20
SENÃO grat <- 30
FIM
SENÃO INÍCIO
SE tempo <= 3
ENTÃO grat <- 23
SENÃO SE tempo < 6
ENTÃO grat <- 35
SENÃO grat <- 33
FIM
ESCREVA grat
sal_liq <- sal_base - imposto + grat
ESCREVA sal_liq
SE sal_liq <= 350
ENTÃO ESCREVA "Classificação A"
SENÃO SE sal_liq < 600
ENTÃO ESCREVA "Classificação B"
SENÃO ESCREVA "Classificação C"
FIM_ALGORITMO.
```
**

---

### Exercício 12
**Enunciado:** Faça um programa que receba o preço, a categoria (1- limpeza; 2 alimentação; ou 3 - vestuário) e a situação (R - produtos que necessitam de refrigeração; e N produtos que não necessitam de refrigeração) de um produto. Calcule e mostre:
* O valor do aumento, usando as regras que se seguem.

| PREÇO | CATEGORIA | PERCENTUAL DE AUMENTO |
| :--- | :--- | :--- |
| <= 25 | 1 | 5% |
| | 2 | 8% |
| | 3 | 10% |
| > 25 | 1 | 12% |
| | 2 | 15% |
| | 3 | 18% |
**

* O valor do imposto, usando as regras a seguir: O produto que preencher pelo menos um dos seguintes requisitos pagará imposto equivalente a 5% do preço; caso contrário, pagará 8%. Os requisitos são: Categoria: 2 , Situação: R.
* O novo preço, ou seja, o preço mais aumento menos imposto.
* A classificação, usando as regras a seguir.

| NOVO PREÇO | CLASSIFICAÇÃO |
| :--- | :--- |
| <= R$ 50,00 | Barato |
| Entre R$ 50,00 e R$ 120,00 | Normal |
| >= R$ 120,00 | Caro |
**

**Pseudocódigo do material resolvido (transcrição do material fornecido):**
```text
ALGORITMO
DECLARE pre, valor_adic, imposto NUMÉRICO
DECLARE pre_custo, desconto, novo_pre NUMÉRICO
DECLARE tipo, refrig LITERAL
LEIA pre, tipo, refrig
SE refrig = "N"
ENTÃO INÍCIO
SE tipo = "A"
ENTÃO INÍCIO
SE pre < 15
ENTÃO valor_adic <- 2
SENÃO valor_adic <- 5
FIM
SE tipo = "L"
ENTÃO INÍCIO
SE pre < 10
ENTÃO valor_adic <- 1,50
SENÃO valor_adic <- 2,50
FIM
SE tipo = "V"
ENTÃO INÍCIO
SE pre < 30
ENTÃO valor_adic <- 3
SENÃO valor_adic <- 2,5
FIM
FIM
SENÃO INÍCIO
SE tipo = "A"
ENTÃO valor_adic <- 8
SE tipo = "L"
ENTÃO valor_adic <- 0
SE tipo = "V"
ENTÃO valor_adic <- 0
FIM
ESCREVA valor_adic
SE pre < 25
ENTÃO imposto <- 5/100 * pre
SENÃO imposto <- 8/100 * pre
ESCREVA imposto
pre_custo <- pre + imposto
ESCREVA pre_custo
SE tipo = "A" E refrig = "S"
ENTÃO desconto <- 3/100 * pre_custo
SENÃO desconto <- 0
ESCREVA desconto
novo_pre <- pre_custo + valor_adic - desconto
ESCREVA novo_pre
SE novo_pre <= 50
ENTÃO ESCREVA "Barato"
SENÃO SE novo_pre < 100
ENTÃO ESCREVA "Normal"
SENÃO ESCREVA "Caro"
FIM_ALGORITMO.
```
**

---

# Exercícios Propostos

**1.** Faça um programa que receba quatro notas de um aluno, calcule e mostre a média aritmética das notas e a mensagem de aprovado ou reprovado, considerando para aprovação média 7.

**2.** Faça um programa que receba dois números e mostre o menor.

**3.** Faça um programa que receba dois números e execute as operações listadas a seguir, de acordo com a escolha do usuário. Se a opção digitada for inválida, mostre uma mensagem de erro e termine a execução do programa. Lembre-se de que, na operação 4, o segundo número deve ser diferente de zero.

| ESCOLHA DO USUÁRIO | OPERAÇÃO |
| :--- | :--- |
| 1 | Média entre os números digitados |
| 2 | Diferença do maior pelo menor |
| 3 | Produto entre os números digitados |
| 4 | Divisão do primeiro pelo segundo |


**4.** Uma empresa decide dar um aumento de 30% aos funcionários com salários inferiores a R$ 3000,00. Faça um programa que receba o salário do funcionário e mostre o valor do salário reajustado ou uma mensagem, caso ele não tenha direito ao aumento.

**5.** Um banco concederá um crédito especial aos seus clientes, de acordo com o saldo médio no último ano. Faça um programa que receba o saldo médio de um cliente e calcule o valor do crédito, de acordo com a tabela a seguir. Mostre o saldo médio e o valor do crédito.

| SALDO MÉDIO | PERCENTUAL |
| :--- | :--- |
| Acima de R$ 400,00 | 30% do saldo médio |
| R$ 400,00 a R$ 300,00 | 25% do saldo médio |
| R$ 300,00 a R$ 200,00 | 20% do saldo médio |
| Até R$ 200,00 | 10% do saldo médio |


**6.** Faça um programa que receba o salário atual de um funcionário e, usando a tabela a seguir, calcule e mostre o valor do aumento e o novo salário.

| SALÁRIO | PERCENTUAL DE AUMENTO |
| :--- | :--- |
| Até R$ 300,00 | 15% |
| R$ 300,00 a R$ 600,00 | 10% |
| R$ 600,00 a R$ 900,00 | 5% |
| Acima de R$ 900,00 | 0% |


**7.** Faça um programa que receba o preço de um produto, calcule e mostre, de acordo com as tabelas a seguir, o novo preço e a classificação.

**TABELA 1 - PERCENTUAL DE AUMENTO**
| PREÇO | % |
| :--- | :--- |
| Até R$ 50,00 | 5 |
| Entre R$ 50,00 e R$ 100,00 | 10 |
| Acima de R$ 100,00 | 15 |


**TABELA 2 - CLASSIFICAÇÕES**
| NOVO PREÇO | CLASSIFICAÇÃO |
| :--- | :--- |
| Até R$ 80,00 | Barato |
| Entre R$ 80,00 e R$ 120,00 (inclusive) | Normal |
| Entre R$ 120,00 e R$ 200,00 (inclusive) | Caro |
| Maior que R$ 200,00 | Muito caro |


**8.** Uma agência bancária possui dois tipos de investimentos, conforme o quadro a seguir. Faça um programa que receba o tipo de investimento e seu valor, calcule e mostre o valor corrigido após um mês de investimento, de acordo com o tipo de investimento.

| TIPO | DESCRIÇÃO | RENDIMENTO MENSAL |
| :--- | :--- | :--- |
| 1 | Poupança | 3% |
| 2 | Fundos de renda fixa | 4% |


**9.** Faça um programa que verifique a validade de uma senha fornecida pelo usuário. A senha é 4531. O programa deve mostrar uma mensagem de permissão de acesso ou não.

**10.** Faça um programa que receba a altura e o sexo de uma pessoa e calcule e mostre seu peso ideal, utilizando as seguintes fórmulas (onde h é a altura): para homens: (72.7 * h) - 58; para mulheres: (62.1 * h) - 44.7.

**11.** Faça um programa que receba o preço de um produto e seu código de origem e mostre sua procedência. A procedência obedece à tabela a seguir.

| CÓDIGO DE ORIGEM | PROCEDÊNCIA |
| :--- | :--- |
| 1 | Sul |
| 2 | Norte |
| 3 | Leste |
| 4 | Oeste |
| 5 ou 6 | Nordeste |
| 7 ou 8 ou 9 | Sudeste |
| 10 a 20 | Centro-oeste |
| 21 a 30 | Nordeste |


**12.** Faça um programa que receba: o código do produto comprado; e a quantidade comprada do produto . Calcule e mostre: o preço unitário do produto comprado, seguindo a Tabela I; o preço total da nota; o valor do desconto, seguindo a Tabela II e aplicado sobre o preço total da nota; e o preço final da nota depois do desconto .

**TABELA I**
| CÓDIGO | PREÇO |
| :--- | :--- |
| 1 a 10 | R$ 10,00 |
| 11 a 20 | R$ 15,00 |
| 21 a 30 | R$ 20,00 |
| 31 a 40 | R$ 30,00 |


**TABELA II**
| PREÇO TOTAL DA NOTA | % DE DESCONTO |
| :--- | :--- |
| Até R$ 250,00 | 5% |
| Entre R$ 250,00 e R$ 500,00 | 10% |
| Acima de R$ 500,00 | 15% |


**13.** Uma empresa decidiu dar uma gratificação de Natal a seus funcionários, baseada no número de horas extras e no número de horas que o funcionário faltou ao trabalho. O valor do prêmio é obtido pela consulta à tabela que se segue, na qual: H = número de horas extras - (2/3 * (número de horas falta)).

| H (MINUTOS) | PRÊMIO (R$) |
| :--- | :--- |
| >= 2.400 | 500,00 |
| 1.800 a 2.400 | 400,00 |
| 1.200 a 1.800 | 300,00 |
| 600 a 1.200 | 200,00 |
| < 600 | 100,00 |

---

<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/highlight.js/11.9.0/styles/github.min.css">

<script src="https://cdnjs.cloudflare.com/ajax/libs/highlight.js/11.9.0/highlight.min.js"></script>

<script src="https://cdnjs.cloudflare.com/ajax/libs/highlight.js/11.9.0/languages/typescript.min.js"></script>

<script>hljs.highlightAll();</script>
