# Roteiro de revisão para o contador

Calculadora da Reforma Tributária. Endereço: https://calculadora-cbs-ibs.vercel.app. Preparado em 31/10/2026.

Revisor: ______________________________  Data da revisão: ____/____/________

## 1. O que a calculadora faz e o que você confere

1. A calculadora estima o imposto mensal de uma empresa, de 2026 a 2033.
2. Ela compara o imposto de hoje com o imposto de cada ano da transição para CBS e IBS.
3. Ela atende MEI, Simples tradicional, Simples híbrido, Lucro Presumido e Lucro Real.
4. O cálculo roda no navegador e a página não guarda nenhum dado.
5. Você confere as regras sem ler código.
6. Na seção 2, marque OK ou Ajustar em cada premissa.
7. Na seção 3, responda as seis perguntas abertas.
8. Na seção 4, refaça os três exemplos à mão e compare com o resultado.
9. Quando marcar Ajustar, escreva o valor correto em Observação.
10. Esta revisão não altera a calculadora. A equipe de desenvolvimento aplica os ajustes depois.

## 2. Premissas

Marque OK ou Ajustar em cada linha. Escreva o valor correto em Observação.
A coluna Fonte cita o que o repositório registra. Ela não repete o texto da lei.
Os valores vêm do arquivo de regras e das tabelas do Simples da calculadora.

### 2.1 Premissas gerais

| # | Item | Valor usado | Fonte | OK / Ajustar | Observação |
|---|---|---|---|---|---|
| 1 | CBS de referência em 2027 | 11,3% | Proposta do TCU (Agência Senado, 28/10/2026). O Senado fixa o valor por resolução. A matéria cita o prazo de 22/12/2026; outras fontes citam 15/12/2026. Sem resolução, a proposta vale em 1º/01/2027. |  |  |
| 2 | CBS de referência de 2028 a 2033 | 11,3% por ano (repete 2027) | Projeção editável. A lei não fixa número de 2028 em diante. |  |  |
| 3 | IBS pleno de 2029 a 2033 | 18,7% | Projeção do Comitê Gestor do IBS. Não é alíquota fixada em lei. |  |  |
| 4 | Soma de CBS e IBS em 2033 | 30% (11,3% + 18,7%) | Soma das duas linhas acima. Resolução CGIBS 14/2026: 27,91% (IBS 18,7% e CBS 9,21%), como parâmetro de projeção. Teto de 26,5% da LC 214/2025: as fontes divergem sobre a aplicação em 2033. Ver pergunta 1. |  |  |
| 5 | Teste de 2026 | CBS 0,9% e IBS 0,1% sobre a base líquida, multiplicados pelo fator do grupo. Fora do total. Não vale para o Simples. | LC 214/2025, art. 348, § 1º, e art. 348, III, "c" (especificação da calculadora). Recolhimento dispensado. |  |  |
| 6 | CBS e IBS em 2027 e 2028 | CBS = (11,3% − 0,1%) × fator do grupo = 11,2% no grupo geral. IBS = 0,1% × fator do grupo. | Arts. 344 e 347 (especificação da calculadora). |  |  |
| 7 | Parte do IBS pleno cobrada | 2029: 10%; 2030: 20%; 2031: 30%; 2032: 40%; 2033: 100% | EC 132/2023, ADCT, arts. 125 a 129, e LC 214/2025 (regras.js). |  |  |
| 8 | Parte dos tributos antigos que continua (ICMS e ISS) | 2026: 100%; 2027: 100%; 2028: 100%; 2029: 90%; 2030: 80%; 2031: 70%; 2032: 60%; 2033: 0% | ADCT, art. 128 (especificação da calculadora). |  |  |
| 9 | PIS, Cofins e IPI | Zero a partir de 2027. O IPI continua só no produto com IPI mantido (Zona Franca de Manaus). | Especificação da calculadora. |  |  |
| 10 | Fator do grupo: geral | alíquota × 1,0 (sem redução) | regras.js. |  |  |
| 11 | Grupo: Redução de 30%: profissões regulamentadas por conselho | alíquota × 0,7 | regras.js: art. 127 |  |  |
| 12 | Grupo: Redução de 40%: hotelaria, parques, restaurantes, transporte | alíquota × 0,6 | regras.js: arts. 275, 281, 286 |  |  |
| 13 | Grupo: Redução de 50%: operações com imóveis | alíquota × 0,5 | regras.js: art. 261 |  |  |
| 14 | Grupo: Redução de 60%: saúde, educação, medicamentos, alimentos | alíquota × 0,4 | regras.js: arts. 128 a 142 |  |  |
| 15 | Grupo: Redução de 70%: locação de imóveis | alíquota × 0,3 | regras.js: art. 261, parágrafo único |  |  |
| 16 | Grupo: Alíquota zero: cesta básica e itens listados | alíquota × 0,0 | regras.js: arts. 125, 143 a 149 |  |  |
| 17 | Efeito do grupo no Simples | Nenhum no Simples tradicional (as tabelas do DAS não têm redução). O Simples híbrido aplica o fator do grupo a CBS e IBS. | Especificação da calculadora. |  |  |
| 18 | PIS/Cofins do Lucro Presumido | 3,65% sobre (faturamento − ICMS). Sem crédito. | regras.js. |  |  |
| 19 | PIS/Cofins do Lucro Real | 9,25% sobre (faturamento − ICMS), menos 9,25% das compras. | regras.js. |  |  |
| 20 | CPP | 20% da folha mensal (folha de 12 meses ÷ 12). Sem RAT e sem terceiros. | Rodapé da página; regras.js. |  |  |
| 21 | IRPJ e CSLL | IRPJ 15% mais adicional de 10% sobre a base mensal acima de R$ 20.000. CSLL 9%. | regras.js. |  |  |
| 22 | Presunção do Lucro Presumido | IRPJ: comércio 8%, indústria 8%, serviço 32%. CSLL: comércio 12%, indústria 12%, serviço 32%. | regras.js. |  |  |
| 23 | Acréscimo da presunção | Fator 1,1 (mais 10%) na parte da receita acima de R$ 5.000.000 por ano. A calculadora aplica um doze avos por mês. | LC 224/2025 (regras.js). |  |  |
| 24 | Lucro no Lucro Real | Lucro = margem informada × base líquida. IRPJ e CSLL incidem sobre esse lucro. | Especificação da calculadora. |  |  |
| 25 | Limites do Simples | Limite de R$ 4.800.000 por ano. Sublimite de R$ 3.600.000. Acima do sublimite, ICMS, ISS e IBS saem do DAS. | regras.js; LC 123, art. 13-A (especificação da calculadora). |  |  |
| 26 | Faixas do Simples (receita de 12 meses, até R$) | 180.000; 360.000; 720.000; 1.800.000; 3.600.000; 4.800.000 | regras.js. |  |  |
| 27 | Fator R | Folha de 12 meses ÷ receita de 12 meses. De 28% para cima vale o Anexo III. Abaixo vale o Anexo V. | regras.js. |  |  |
| 28 | Anexo I do Simples em 2026 (faixas 1 a 6) | Nominal: 4%; 7,3%; 9,5%; 10,7%; 14,3%; 19%. Dedução (R$): 0; 5.940; 13.860; 22.500; 87.300; 378.000 | dados/simples.js (LC 214/2025, Anexos XVIII a XXII, e LC 155/2016). |  |  |
| 29 | Anexo II do Simples em 2026 (faixas 1 a 6) | Nominal: 4,5%; 7,8%; 10%; 11,2%; 14,7%; 30%. Dedução (R$): 0; 5.940; 13.860; 22.500; 85.500; 720.000 | dados/simples.js (LC 214/2025, Anexos XVIII a XXII, e LC 155/2016). |  |  |
| 30 | Anexo III do Simples em 2026 (faixas 1 a 6) | Nominal: 6%; 11,2%; 13,5%; 16%; 21%; 33%. Dedução (R$): 0; 9.360; 17.640; 35.640; 125.640; 648.000 | dados/simples.js (LC 214/2025, Anexos XVIII a XXII, e LC 155/2016). |  |  |
| 31 | Anexo IV do Simples em 2026 (faixas 1 a 6) | Nominal: 4,5%; 9%; 10,2%; 14%; 22%; 33%. Dedução (R$): 0; 8.100; 12.420; 39.780; 183.780; 828.000 | dados/simples.js (LC 214/2025, Anexos XVIII a XXII, e LC 155/2016). |  |  |
| 32 | Anexo V do Simples em 2026 (faixas 1 a 6) | Nominal: 15,5%; 18%; 19,5%; 20,5%; 23%; 30,5%. Dedução (R$): 0; 4.500; 9.900; 17.100; 62.100; 540.000 | dados/simples.js (LC 214/2025, Anexos XVIII a XXII, e LC 155/2016). |  |  |
| 33 | 6ª faixa do Simples em 2027 e 2028 | Anexo I: 18,9% (antes 19%); Anexo II: 29,9% (antes 30%); Anexo III: 32,9% (antes 33%); Anexo IV: 32,9% (antes 33%); Anexo V: 30,4% (antes 30,5%). De 2029 em diante a 6ª faixa volta ao valor de 2026. As demais faixas não mudam. | dados/simples.js. |  |  |
| 34 | Tabelas de 2033 | A calculadora usa as alíquotas de 2029 em 2033. | Especificação da calculadora; dados/simples.js. |  |  |
| 35 | Partilha do DAS (exemplo do Anexo III, 2ª faixa) | 2026: PIS/Cofins 17,1%, ISS 32%; 2029: CBS 17,1%, IBS 3,2%, ISS 28,8%; 2033: CBS 17,1%, IBS 32%. Cada linha da partilha soma 100%. | dados/simples.js. |  |  |
| 36 | Teto do ISS na 5ª faixa (Anexos III e IV) | ISS fixo no teto. Teto por ano: 2026: 5%; 2027: 5%; 2029: 4,5%; 2030: 4%; 2031: 3,5%; 2032: 3%; 2033: sem teto. O restante segue a linha de teto da tabela. | dados/simples.js. |  |  |
| 37 | Indústria no Simples | Anexo II em 2026. Anexo I de 2027 em diante, salvo produto com IPI mantido. | LC 123, art. 18, §§ 4º e 5º (especificação da calculadora). |  |  |
| 38 | Anexo IV | A CPP fica fora do DAS (20% da folha). | Especificação da calculadora. |  |  |
| 39 | Crédito ao cliente no Simples tradicional | (CBS + IBS do DAS) × parte das vendas para empresas. | Especificação da calculadora. |  |  |
| 40 | Regra do Simples híbrido | O DAS perde as fatias de CBS e IBS. CBS e IBS seguem o regime regular, com fator do grupo e crédito de compras. Em 2026 repete o tradicional. Base da CBS e do IBS = receita sem CBS e IBS − ICMS e ISS do DAS. Repasse padrão: receita sem CBS e IBS = (faturamento − DAS de hoje) ÷ (1 − alíquota efetiva × (1 − fatia de CBS e IBS)). | LC 123, art. 13, § 9º. Opção semestral em setembro e março (art. 13, § 10). |  |  |
| 41 | Crédito de compras do fornecedor do regime regular | Compras × alíquota cheia de CBS e IBS do ano. O fator do grupo não reduz o crédito. Crédito acima do débito é descartado. Ver pergunta 6. | Especificação da calculadora. |  |  |
| 42 | Crédito de compras do fornecedor do Simples | Compras × 6% × fatia de CBS e IBS do Anexo I, 1ª faixa. Fatias: 2027: CBS 15,33% e IBS 0,17%; 2029: CBS 15,5% e IBS 3,4%; 2033: CBS 15,5% e IBS 34%. | regras.js. Ver pergunta 5. |  |  |
| 43 | Repasse padrão | No Lucro Presumido e no Lucro Real, a empresa mantém a base líquida de hoje e repassa a diferença ao preço. No Simples híbrido, mantém o faturamento menos o DAS de hoje. A outra opção mantém o preço e absorve a diferença. | Especificação da calculadora. |  |  |
| 44 | MEI | Limite de R$ 81.000 por ano. INSS de 5% do salário mínimo (R$ 1.621,00). Valores fixos por mês: ver a tabela 2.2. | LC 123, Anexo VII (LC 214/2025, Anexo XXIII), conforme regras.js. |  |  |
| 45 | ICMS por estado | Alíquota interna padrão de 2026, com fundo de pobreza quando houver. Ver a tabela 2.3. | regras.js (fonte secundária). Ver pergunta 2. |  |  |

### 2.2 MEI: valores fixos por mês

O valor de 2027 vale também para 2028. O ICMS vale para comércio e indústria. O ISS vale para serviço. Valores em reais.

| Ano | ICMS | ISS | CBS | IBS | OK / Ajustar | Observação |
|---|---|---|---|---|---|---|
| 2026 | 1,00 | 5,00 | 0,000 | 0,000 |  |  |
| 2027 | 1,00 | 5,00 | 0,994 | 0,006 |  |  |
| 2029 | 0,90 | 4,50 | 1,000 | 0,200 |  |  |
| 2030 | 0,80 | 4,00 | 1,000 | 0,400 |  |  |
| 2031 | 0,70 | 3,50 | 1,000 | 0,600 |  |  |
| 2032 | 0,60 | 3,00 | 1,000 | 0,800 |  |  |
| 2033 | 0,00 | 0,00 | 1,000 | 2,000 |  |  |

### 2.3 ICMS por estado

O ICMS por estado vem de fonte secundária. É a alíquota interna padrão de 2026, com fundo de pobreza quando houver.
AL e MA divergem entre fontes (ver pergunta 2). Marque os estados com valor errado.

| UF | ICMS usado | OK / Ajustar | Observação |
|---|---|---|---|
| AC | 19% |  |  |
| AL | 21,5% |  |  |
| AM | 20% |  |  |
| AP | 18% |  |  |
| BA | 20,5% |  |  |
| CE | 20% |  |  |
| DF | 20% |  |  |
| ES | 17% |  |  |
| GO | 19% |  |  |
| MA | 23% |  |  |
| MG | 18% |  |  |
| MS | 17% |  |  |
| MT | 17% |  |  |
| PA | 19% |  |  |
| PB | 20% |  |  |
| PE | 20,5% |  |  |
| PI | 22,5% |  |  |
| PR | 19,5% |  |  |
| RJ | 22% |  |  |
| RN | 20% |  |  |
| RO | 19,5% |  |  |
| RR | 20% |  |  |
| RS | 17% |  |  |
| SC | 17% |  |  |
| SE | 20% |  |  |
| SP | 18% |  |  |
| TO | 20% |  |  |

## 3. Perguntas abertas

### Pergunta 1. A soma de CBS e IBS em 2033

**Pergunta.** A página usa soma de 30% em 2033. Convém manter, usar 27,91% ou limitar a 26,5%?

**Resposta atual da calculadora.** A calculadora soma CBS de 11,3% e IBS de 18,7%. O total é 30% em 2033. O rodapé da página explica a soma.

**Fatos conferidos em 31/10/2026.** A Resolução CGIBS 14/2026 traz 27,91% (IBS 18,7% e CBS 9,21%) como parâmetro de projeção. O teto de 26,5% está na LC 214/2025. As fontes divergem sobre a aplicação automática do teto em 2033.

**Impacto no resultado.** Cada cenário muda o total de 2033 nos regimes que calculam CBS e IBS por alíquota. O Simples tradicional não muda: o DAS vem da tabela e fica em R$ 2.580,00 no exemplo 1. No cenário C, a calculadora reduz só o IBS. Qual tributo cede ao teto é outra decisão.

| Caso (2033) | Cenário | Total de tributos por mês | Diferença para o cenário A | Preço ao cliente |
|---|---|---|---|---|
| Exemplo 2, Lucro Presumido | A. 30% (página hoje: CBS 11,3% + IBS 18,7%) | 17.503,46 | 0,00 | 102.709,10 |
| Exemplo 2, Lucro Presumido | B. 27,91% (Resolução CGIBS 14/2026: CBS 9,21% + IBS 18,7%) | 16.688,21 | -815,25 | 101.057,85 |
| Exemplo 2, Lucro Presumido | C. 26,5% (teto: CBS 11,3% + IBS 15,2%) | 16.138,21 | -1.365,25 | 99.943,86 |
| Exemplo 3, Lucro Real | A. 30% (página hoje: CBS 11,3% + IBS 18,7%) | 15.065,50 | 0,00 | 103.757,50 |
| Exemplo 3, Lucro Real | B. 27,91% (Resolução CGIBS 14/2026: CBS 9,21% + IBS 18,7%) | 14.437,98 | -627,52 | 102.502,98 |
| Exemplo 3, Lucro Real | C. 26,5% (teto: CBS 11,3% + IBS 15,2%) | 14.014,63 | -1.050,88 | 101.656,63 |
| Exemplo 1 no Simples híbrido | A. 30% (página hoje: CBS 11,3% + IBS 18,7%) | 9.857,80 | 0,00 | 37.277,80 |
| Exemplo 1 no Simples híbrido | B. 27,91% (Resolução CGIBS 14/2026: CBS 9,21% + IBS 18,7%) | 9.258,49 | -599,31 | 36.678,49 |
| Exemplo 1 no Simples híbrido | C. 26,5% (teto: CBS 11,3% + IBS 15,2%) | 8.854,17 | -1.003,63 | 36.274,17 |

**Sua decisão.** ( ) Manter 30%.  ( ) Usar 27,91%.  ( ) Limitar a 26,5%.  Outra: ______________

### Pergunta 2. O ICMS de AL e MA

**Pergunta.** O ICMS por estado vem de fonte secundária, e AL e MA divergem entre fontes. Qual valor usar?

**Resposta atual da calculadora.** A calculadora usa AL 21,5% e MA 23%. O usuário pode editar o campo ICMS na página.

**Impacto no resultado.** Cada ponto de ICMS muda o total. A tabela mostra o efeito de 1 ponto no exemplo 2, comércio com faturamento de R$ 100.000 por mês.
Em 2033 o ICMS deixa de existir, mas o ICMS de hoje ainda muda o resultado. O repasse padrão mantém a base líquida de hoje. ICMS maior reduz a base líquida e, por isso, reduz CBS e IBS.

| Ano | Total com ICMS de 18% | Total com ICMS de 19% | Diferença do total | Diferença do preço ao cliente |
|---|---|---|---|---|
| 2026 | 20.073,00 | 20.636,50 | 563,50 | 0,00 |
| 2029 | 20.080,25 | 20.415,00 | 334,75 | -265,59 |
| 2033 | 17.503,46 | 17.192,44 | -311,02 | -1.252,55 |

**Sua decisão.** AL: ______ %.  MA: ______ %.  Fonte que você usa: ______________

### Pergunta 3. O híbrido nunca perde?

**Pergunta.** O estudo do híbrido conclui que, com todas as vendas a clientes com crédito, o híbrido nunca perde. A conclusão se sustenta?

**Resposta atual da calculadora.** O estudo parte do Simples tradicional com o mesmo volume de vendas. O cliente com crédito paga o maior preço que mantém o custo real dele. O cliente sem crédito paga o preço de hoje. O estudo não prevê a reação dos clientes.

**Impacto no resultado.** Uma varredura de 3.360 combinações, com 100% das vendas a empresas, não achou perda. A varredura cobre 2027 a 2033. Ela inclui comércio, indústria e serviço (Anexos III a V), 5 faixas de receita, 4 grupos e compras com crédito. O menor ganho é R$ 3,14 por mês.
O ganho é pequeno. No exemplo 1 (R$ 30.000 por mês), o híbrido só empata com cerca de 99% das vendas a empresas. Abaixo disso o híbrido perde.

| Ano | Ganho por mês com 100% das vendas a empresas | Ganho por mês com 0% das vendas a empresas | Vendas a empresas no empate |
|---|---|---|---|
| 2027 | 31,45 | -2.317,36 | 98,7% |
| 2029 | 35,90 | -2.656,80 | 98,7% |
| 2033 | 55,45 | -5.353,25 | 99,0% |

**Sua decisão.** ( ) A conclusão se sustenta.  ( ) A conclusão precisa de ressalva: ______________

### Pergunta 4. O que a lista "Fora do cálculo" omite

**Pergunta.** A lista "Fora do cálculo" do rodapé omite algo que muda o resultado?

**Resposta atual da calculadora.** O rodapé lista: substituição tributária, DIFAL, benefícios estaduais, regimes específicos detalhados, Imposto Seletivo e split payment. O rodapé também diz que a CPP usa 20% da folha, sem RAT e terceiros.

**Itens que a calculadora simplifica ou não trata, e que o rodapé não cita.** Marque os que mudam o resultado.

1. ( ) Presunção reduzida por atividade no Lucro Presumido. A calculadora usa 32% para todo serviço.
2. ( ) Apuração trimestral do Lucro Presumido e do adicional de IRPJ. A calculadora calcula por mês.
3. ( ) Acréscimo de 10% na presunção acima de R$ 5.000.000 por ano. A calculadora usa um doze avos do limite por mês.
4. ( ) Crédito de CBS e IBS sobre ativo imobilizado, energia e outras despesas. A calculadora só credita "compras".
5. ( ) Lucro Real com margem única. A calculadora não trata ajustes, prejuízo fiscal nem compensação.
6. ( ) Outro item: ______________

**Impacto no resultado.** A calculadora não calcula o que ela não trata. O efeito depende da empresa. Para encargos sobre a folha, cada 1 ponto sobre R$ 240.000 por ano soma R$ 200,00 por mês.

### Pergunta 5. O crédito do fornecedor do Simples

**Pergunta.** A estimativa usa alíquota efetiva de 6% com a partilha do Anexo I, 1ª faixa. A 1ª faixa do Anexo I tem alíquota de 4%. O valor 6% se sustenta?

**Resposta atual da calculadora.** A calculadora multiplica as compras do Simples por 6%. Depois multiplica pela fatia de CBS e IBS do Anexo I, 1ª faixa. A 1ª faixa do Anexo III tem alíquota de 6%.

- 2027: CBS 15,33% e IBS 0,17%.
- 2029: CBS 15,5% e IBS 3,4%.
- 2033: CBS 15,5% e IBS 34%.

**Impacto no resultado.** A tabela usa o exemplo 2 com R$ 20.000 por mês de compras do Simples. Ela compara a efetiva de 6% com a de 4%.

| Ano | Total com efetiva de 6% | Total com efetiva de 4% | Diferença |
|---|---|---|---|
| 2027 | 20.561,57 | 20.623,57 | 62,00 |
| 2029 | 19.853,45 | 19.929,05 | 75,60 |
| 2033 | 16.909,46 | 17.107,46 | 198,00 |

**Sua decisão.** ( ) Manter 6%.  ( ) Usar 4%.  ( ) Outro valor: ______ %.

### Pergunta 6. O crédito de compras acima do débito

**Pergunta.** Quando o crédito passa do débito, a calculadora zera o imposto e descarta o excesso. O crédito usa a alíquota cheia, mesmo no grupo com redução. Esse tratamento convém?

**Resposta atual da calculadora.** O valor a pagar de CBS, IBS e ICMS nunca fica negativo. O excesso de crédito não vira saldo credor nem ressarcimento. O crédito de compras usa a alíquota cheia do ano. O fator do grupo reduz só o débito.

**Impacto no resultado.** A tabela usa o exemplo 3 no grupo de alíquota zero. O crédito existe, mas não reduz nenhum tributo.

| Ano | CBS e IBS a pagar (grupo alíquota zero) | Crédito de CBS e IBS das compras (30.000) | Efeito das compras no total de tributos |
|---|---|---|---|
| 2029 | 0,00 | 3.951,00 | 0,00 |
| 2033 | 0,00 | 9.000,00 | 0,00 |

**Sua decisão.** ( ) Manter.  ( ) Acumular o saldo credor.  ( ) Crédito com a alíquota do grupo.  Outra: ______________

## 4. Exemplos resolvidos

Os valores vêm da execução da calculadora. Todos os valores estão em reais por mês, com 2 casas decimais.
A soma de valores arredondados pode diferir em R$ 0,01.
Refaça cada passo à mão. Marque OK ou Ajustar ao fim de cada exemplo.

### Exemplo 1. Simples tradicional, serviço, Anexo III

**Entrada.**

- Faturamento do mês: R$ 30.000,00.
- Receita de 12 meses: R$ 360.000,00.
- Grupo: geral (as tabelas do Simples não têm redução por grupo).
- Vendas para empresas: 50%.

**Passos.**

| Passo | Conta | 2026 | 2029 | 2033 |
|---|---|---|---|---|
| 1 | Faixa pela receita de 12 meses (360.000) | 2ª faixa | 2ª faixa | 2ª faixa |
| 2 | Alíquota nominal do Anexo III na faixa | 11,2% | 11,2% | 11,2% |
| 3 | Parcela a deduzir | 9.360,00 | 9.360,00 | 9.360,00 |
| 4 | Alíquota efetiva = (360.000 × nominal − dedução) ÷ 360.000 | 8,6% | 8,6% | 8,6% |
| 5 | DAS = faturamento do mês × alíquota efetiva | 2.580,00 | 2.580,00 | 2.580,00 |
| 6 | Fatia do PIS/Cofins no DAS | 17,1% | – | – |
| 7 | Fatia do ISS no DAS | 32% | 28,8% | – |
| 8 | Fatia da CBS no DAS | – | 17,1% | 17,1% |
| 9 | Fatia do IBS no DAS | – | 3,2% | 32% |
| 10 | Fatias do IRPJ / CSLL / CPP no DAS | 4% / 3,5% / 43,4% | 4% / 3,5% / 43,4% | 4% / 3,5% / 43,4% |
| 11 | Cada tributo = DAS × fatia (valores na tabela de resultado) | – | – | – |
| 12 | Crédito ao cliente = (CBS + IBS) × 50% das vendas a empresas | 0,00 | 261,87 | 633,39 |

**Resultado.**

| Item (R$ por mês) | 2026 | 2029 | 2033 |
|---|---|---|---|
| DAS (soma dos tributos abaixo) | 2.580,00 | 2.580,00 | 2.580,00 |
| PIS/Cofins | 441,18 | 0,00 | 0,00 |
| ISS | 825,60 | 743,04 | 0,00 |
| CBS | 0,00 | 441,18 | 441,18 |
| IBS | 0,00 | 82,56 | 825,60 |
| IRPJ | 103,20 | 103,20 | 103,20 |
| CSLL | 90,30 | 90,30 | 90,30 |
| CPP | 1.119,72 | 1.119,72 | 1.119,72 |
| **Total de tributos** | **2.580,00** | **2.580,00** | **2.580,00** |
| Diferença para 2026 | 0,00 | 0,00 | 0,00 |
| Diferença para 2026 (%) | 0,00% | 0,00% | 0,00% |
| Preço ao cliente | 30.000,00 | 30.000,00 | 30.000,00 |
| Crédito ao cliente | 0,00 | 261,87 | 633,39 |
| Sobra da empresa (preço ao cliente menos total de tributos) | 27.420,00 | 27.420,00 | 27.420,00 |

**Sua decisão.** ( ) OK.  ( ) Ajustar. Observação: ______________

### Exemplo 2. Lucro Presumido, comércio

**Entrada.**

- Faturamento do mês: R$ 100.000,00.
- Compras do mês, fornecedor do regime regular: R$ 40.000,00.
- ICMS: 18%.
- Folha de 12 meses: R$ 240.000,00.
- Grupo: geral.
- Vendas para empresas: 50%.
- Repasse: manter a base líquida de hoje.
- IRPJ, CSLL e CPP: incluídos.

**Passos.**

| Passo | Conta | 2026 | 2029 | 2033 |
|---|---|---|---|---|
| 1 | Parte do ICMS que continua (tributos antigos) | 100% | 90% | 0% |
| 2 | Alíquota de ICMS aplicada = 18% × parte que continua | 18% | 16,2% | 0% |
| 3 | ICMS de venda hoje = faturamento × 18% | 18.000,00 | – | – |
| 4 | PIS/Cofins hoje = (faturamento − ICMS de venda) × 3,65% | 2.993,00 | – | – |
| 5 | Base líquida = faturamento − ICMS de venda − PIS/Cofins (fica fixa nos anos seguintes) | 79.007,00 | 79.007,00 | 79.007,00 |
| 6 | Receita sem CBS e IBS: 2026 = faturamento; depois = base líquida ÷ (1 − alíquota de ICMS aplicada) | 100.000,00 | 94.280,43 | 79.007,00 |
| 7 | Alíquota da CBS = referência de 11,3% | – | 11,3% | 11,3% |
| 8 | Alíquota do IBS = 18,7% × parte do IBS pleno do ano | – | 1,87% | 18,7% |
| 9 | CBS de venda = base líquida × alíquota da CBS | – | 8.927,79 | 8.927,79 |
| 10 | IBS de venda = base líquida × alíquota do IBS | – | 1.477,43 | 14.774,31 |
| 11 | Crédito de CBS = compras (40.000) × alíquota da CBS | – | 4.520,00 | 4.520,00 |
| 12 | Crédito de IBS = compras (40.000) × alíquota do IBS | – | 748,00 | 7.480,00 |
| 13 | CBS a pagar = CBS de venda − crédito de CBS | – | 4.407,79 | 4.407,79 |
| 14 | IBS a pagar = IBS de venda − crédito de IBS | – | 729,43 | 7.294,31 |
| 15 | ICMS a pagar = (receita sem CBS e IBS − compras) × alíquota de ICMS aplicada | 10.800,00 | 8.793,43 | 0,00 |
| 16 | Base do IRPJ = receita sem CBS e IBS × 8% | 8.000,00 | 7.542,43 | 6.320,56 |
| 17 | IRPJ = base × 15% + 10% do que passa de 20.000 por mês | 1.200,00 | 1.131,37 | 948,08 |
| 18 | CSLL = receita sem CBS e IBS × 12% × 9% | 1.080,00 | 1.018,23 | 853,28 |
| 19 | CPP = folha de 12 meses (240.000) ÷ 12 × 20% | 4.000,00 | 4.000,00 | 4.000,00 |
| 20 | Preço ao cliente = receita sem CBS e IBS + CBS de venda + IBS de venda | 100.000,00 | 104.685,65 | 102.709,10 |
| 21 | Crédito ao cliente = (CBS de venda + IBS de venda) × 50% das vendas a empresas | 0,00 | 5.202,61 | 11.851,05 |
| 22 | Teste de 2026, fora do total: CBS 0,9% e IBS 0,1% da base líquida | 711,06 e 79,01 | – | – |

**Resultado.**

| Item (R$ por mês) | 2026 | 2029 | 2033 |
|---|---|---|---|
| ICMS | 10.800,00 | 8.793,43 | 0,00 |
| PIS/Cofins | 2.993,00 | 0,00 | 0,00 |
| CBS | 0,00 | 4.407,79 | 4.407,79 |
| IBS | 0,00 | 729,43 | 7.294,31 |
| IRPJ | 1.200,00 | 1.131,37 | 948,08 |
| CSLL | 1.080,00 | 1.018,23 | 853,28 |
| CPP | 4.000,00 | 4.000,00 | 4.000,00 |
| **Total de tributos** | **20.073,00** | **20.080,25** | **17.503,46** |
| Diferença para 2026 | 0,00 | 7,25 | -2.569,54 |
| Diferença para 2026 (%) | 0,00% | 0,04% | -12,80% |
| Preço ao cliente | 100.000,00 | 104.685,65 | 102.709,10 |
| Crédito ao cliente | 0,00 | 5.202,61 | 11.851,05 |
| Sobra da empresa (preço ao cliente menos total de tributos) | 79.927,00 | 84.605,41 | 85.205,64 |

**Sua decisão.** ( ) OK.  ( ) Ajustar. Observação: ______________

### Exemplo 3. Lucro Real, serviço, grupo com redução de 30%

**Entrada.**

- Faturamento do mês: R$ 100.000,00.
- Compras do mês, fornecedor do regime regular: R$ 30.000,00.
- ISS: 5%.
- Margem de lucro estimada: 10%.
- Folha de 12 meses: R$ 240.000,00.
- Grupo: redução de 30% (fator 0,7).
- Vendas para empresas: 50%.
- Repasse: manter a base líquida de hoje.
- IRPJ, CSLL e CPP: incluídos.

**Passos.**

| Passo | Conta | 2026 | 2029 | 2033 |
|---|---|---|---|---|
| 1 | Parte do ISS que continua (tributos antigos) | 100% | 90% | 0% |
| 2 | Alíquota de ISS aplicada = 5% × parte que continua | 5% | 4,5% | 0% |
| 3 | ISS de venda hoje = faturamento × 5% | 5.000,00 | – | – |
| 4 | PIS/Cofins de venda hoje = faturamento × 9,25% | 9.250,00 | – | – |
| 5 | Crédito de PIS/Cofins = compras (30.000) × 9,25% | 2.775,00 | – | – |
| 6 | PIS/Cofins a pagar = venda − crédito | 6.475,00 | – | – |
| 7 | Base líquida = faturamento − ISS de venda − PIS/Cofins de venda (fica fixa nos anos seguintes) | 85.750,00 | 85.750,00 | 85.750,00 |
| 8 | Receita sem CBS e IBS: 2026 = faturamento; depois = base líquida ÷ (1 − alíquota de ISS aplicada) | 100.000,00 | 89.790,58 | 85.750,00 |
| 9 | ISS a pagar = receita sem CBS e IBS × alíquota de ISS aplicada | 5.000,00 | 4.040,58 | 0,00 |
| 10 | Alíquota da CBS = 11,3% × fator do grupo (0,7) | – | 7,91% | 7,91% |
| 11 | Alíquota do IBS = 18,7% × parte do IBS pleno do ano × fator do grupo (0,7) | – | 1,309% | 13,09% |
| 12 | CBS de venda = base líquida × alíquota da CBS | – | 6.782,83 | 6.782,83 |
| 13 | IBS de venda = base líquida × alíquota do IBS | – | 1.122,47 | 11.224,68 |
| 14 | Crédito de CBS = compras (30.000) × 11,3% (alíquota cheia, sem fator do grupo) | – | 3.390,00 | 3.390,00 |
| 15 | Crédito de IBS = compras (30.000) × 18,7% × parte do IBS pleno do ano (sem fator do grupo) | – | 561,00 | 5.610,00 |
| 16 | CBS a pagar = CBS de venda − crédito de CBS | – | 3.392,83 | 3.392,83 |
| 17 | IBS a pagar = IBS de venda − crédito de IBS | – | 561,47 | 5.614,67 |
| 18 | Lucro = base líquida × margem de 10% | 8.575,00 | 8.575,00 | 8.575,00 |
| 19 | IRPJ = lucro × 15% + 10% do que passa de 20.000 por mês | 1.286,25 | 1.286,25 | 1.286,25 |
| 20 | CSLL = lucro × 9% | 771,75 | 771,75 | 771,75 |
| 21 | CPP = folha de 12 meses (240.000) ÷ 12 × 20% | 4.000,00 | 4.000,00 | 4.000,00 |
| 22 | Preço ao cliente = receita sem CBS e IBS + CBS de venda + IBS de venda | 100.000,00 | 97.695,87 | 103.757,50 |
| 23 | Crédito ao cliente = (CBS de venda + IBS de venda) × 50% das vendas a empresas | 0,00 | 3.952,65 | 9.003,75 |
| 24 | Teste de 2026, fora do total: CBS 0,9% e IBS 0,1% da base líquida × 0,7 | 540,22 e 60,03 | – | – |

**Resultado.**

| Item (R$ por mês) | 2026 | 2029 | 2033 |
|---|---|---|---|
| ISS | 5.000,00 | 4.040,58 | 0,00 |
| PIS/Cofins | 6.475,00 | 0,00 | 0,00 |
| CBS | 0,00 | 3.392,83 | 3.392,83 |
| IBS | 0,00 | 561,47 | 5.614,67 |
| IRPJ | 1.286,25 | 1.286,25 | 1.286,25 |
| CSLL | 771,75 | 771,75 | 771,75 |
| CPP | 4.000,00 | 4.000,00 | 4.000,00 |
| **Total de tributos** | **17.533,00** | **14.052,87** | **15.065,50** |
| Diferença para 2026 | 0,00 | -3.480,13 | -2.467,50 |
| Diferença para 2026 (%) | 0,00% | -19,85% | -14,07% |
| Preço ao cliente | 100.000,00 | 97.695,87 | 103.757,50 |
| Crédito ao cliente | 0,00 | 3.952,65 | 9.003,75 |
| Sobra da empresa (preço ao cliente menos total de tributos) | 82.467,00 | 83.643,00 | 88.692,00 |

**Sua decisão.** ( ) OK.  ( ) Ajustar. Observação: ______________

## Termos técnicos

- **CBS**: Contribuição sobre Bens e Serviços. É o tributo federal que substitui PIS e Cofins.
- **IBS**: Imposto sobre Bens e Serviços. É o tributo de estados e municípios que substitui ICMS e ISS.
- **DAS**: guia única mensal do Simples. Ela reúne os tributos pela alíquota efetiva e pela partilha da tabela.
- **Simples híbrido**: opção em que CBS e IBS saem do DAS e seguem as regras do regime regular.
- **Base líquida**: faturamento menos ICMS, ISS, PIS e Cofins de hoje. A calculadora mantém esse valor no repasse padrão.
