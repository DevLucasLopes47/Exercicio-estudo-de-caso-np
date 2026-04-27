# 📦 Estudo de Caso A1 — O Problema da Entrega Inteligente

## 👨‍💻 Aluno

Lucas Lopes

## 📚 Disciplina

Estruturas de Dados e Análise de Algoritmos

## 👨‍🏫 Professor

Alexandre Montanha

---

# 📌 Questão 1 — Classificação do Problema

### a) Classificação

O problema apresentado pela FastBite pode ser classificado como **NP-Completo**. Isso acontece porque ele é uma extensão de problemas clássicos como o Problema do Caixeiro Viajante (TSP) e o Problema de Roteamento de Veículos (VRP), que já são conhecidos como NP-Completos.

Na prática, isso significa que não existe um algoritmo conhecido que consiga encontrar a melhor solução em tempo polinomial para todos os casos. Apesar disso, é possível verificar uma solução candidata em tempo polinomial, o que caracteriza o problema como pertencente à classe NP.

---

### b) Redução ao TSP

Para relacionar com o TSP, podemos imaginar um cenário simplificado com apenas um entregador. Nesse caso, cada ponto de coleta e entrega pode ser tratado como uma “cidade”, e o objetivo seria encontrar a menor rota que passe por todos esses pontos.

Dessa forma, o problema da FastBite pode ser visto como uma generalização do TSP, o que reforça sua complexidade.

---

### c) Força bruta

Se considerarmos 8 pedidos, apenas as possíveis ordens de entrega já resultam em:

**8! = 40.320 combinações**

Quando incluímos a distribuição desses pedidos entre 3 entregadores, o número de possibilidades cresce ainda mais, tornando o problema exponencial.

Na prática, testar todas essas combinações em menos de 2 segundos é inviável, principalmente em cenários reais com dezenas de pedidos simultâneos.

---

# 📌 Questão 2 — Abordagem Gulosa (Greedy)

### a) Funcionamento

O algoritmo funciona analisando cada pedido individualmente e atribuindo-o ao entregador mais próximo do restaurante.

Após essa etapa, cada entregador organiza sua rota escolhendo sempre o próximo ponto mais próximo do local atual. Esse processo continua até que todos os pedidos sejam atendidos.

---

### b) Característica gulosa

Esse algoritmo é considerado guloso porque, em cada passo, ele toma a decisão que parece melhor naquele momento (menor distância), sem considerar o impacto dessa escolha no resultado final.

---

### c) Contraexemplo

Um possível contraexemplo ocorre quando um entregador próximo recebe um pedido isolado, enquanto outro entregador poderia atender vários pedidos próximos entre si.

Nesse caso, a escolha local não leva à melhor solução global, resultando em maior tempo total de entrega.

---

### d) Complexidade

A complexidade do algoritmo pode ser estimada como:

* Atribuição: **O(n * m)**
* Organização de rotas: **O(n²)**

No geral, é um algoritmo eficiente e viável para execução em tempo real.

---

# 📌 Questão 3 — Programação Dinâmica e Divisão e Conquista

### a) Programação Dinâmica

A Programação Dinâmica pode ser aplicada ao problema de roteamento de um único entregador, tratando-o como um TSP.

O subproblema consiste em encontrar o menor caminho possível que visita um subconjunto de pontos e termina em um ponto específico.

No entanto, o custo cresce rapidamente:

* Tempo: **O(k² * 2^k)**
* Memória: também exponencial

Por isso, essa abordagem se torna inviável para valores maiores de k em tempo real.

---

### b) Divisão e Conquista

A estratégia de Divisão e Conquista pode ser aplicada dividindo a cidade em regiões menores e resolvendo o problema em cada uma delas separadamente.

Isso reduz a complexidade local, mas apresenta limitações, principalmente nas áreas de fronteira entre regiões, onde uma decisão local pode não ser a melhor globalmente.

---

# 📌 Questão 4 — Comparação das Abordagens

### Análise

* **Greedy:** rápido, porém pode gerar soluções subótimas
* **Programação Dinâmica:** solução ótima, porém inviável em tempo real
* **Divisão e Conquista:** melhora a escalabilidade, mas pode gerar inconsistências

De forma geral, a abordagem gulosa combinada com outras técnicas é a mais adequada para o contexto da FastBite.

---

# 📌 Questão 5 — Solução de Engenharia Real

### a) Heurística

Heurísticas são estratégias que buscam soluções boas o suficiente em tempo reduzido, sem garantir a melhor solução possível.

Elas são fundamentais em problemas complexos como esse, onde o tempo de resposta é crítico.

---

### b) Solução prática

Uma solução real poderia envolver:

1. Divisão dos pedidos por região
2. Aplicação de algoritmo guloso inicial
3. Refinamento local (troca de pedidos entre entregadores)
4. Limite de tempo para processamento

---

### c) Quando buscar solução ótima

Buscar a solução ótima pode ser viável em cenários menores, como:

* Poucos pedidos
* Processamento offline
* Planejamento logístico antecipado

---

# 📌 Questão 6 — Reflexão Crítica

Em sistemas de larga escala, muitas vezes é mais importante ter uma solução rápida do que perfeita. Isso acontece porque o tempo de resposta impacta diretamente a experiência do usuário.

Dessa forma, soluções heurísticas que entregam resultados satisfatórios em pouco tempo acabam sendo mais valiosas do que soluções ótimas que não conseguem ser executadas dentro do limite necessário.

---
