# 🪜 Staircase DP Visualizer

Visualizador interativo do clássico problema de **Programação Dinâmica: Climbing Stairs** (Subida de Escada). O app demonstra como decompor o problema recursivo em subproblemas utilizando memoização e tabelas de Programação Dinâmica, ilustrado com uma animação visual do macaco saltando degraus para alcançar a banana.

---

## 📌 O Problema

Dado uma escada com $N$ degraus e uma lista de pulos permitidos (ex: `[1, 3]` ou `[1, 2]`), de quantas formas diferentes é possível chegar ao topo, sabendo que a ordem dos saltos importa?

### Relação de Recorrência

Para qualquer degrau $i$, o número total de maneiras é a soma das maneiras de alcançar as casas prévias a partir das quais um salto é permitido:

$$\text{DP}[i] = \sum_{p \in \text{passos}} \text{DP}[i - p] \quad (\text{para } i - p \ge 0)$$

Com caso-base $\text{DP}[0] = 1$ (chão).

---

## 🚀 Funcionalidades

* **Simulação Visual:** Escada e elementos animados em tempo real.
* **Tabela de DP Dinâmica:** Cálculo automático da tabela conforme os parâmetros mudam.
* **Geração de Caminhos:** Lista todas as permutações válidas de pulos até o topo.
* **Execução Passo a Passo:** Permite selecionar qualquer caminho e assistir à trajetória do salto.
* **Totalmente Customizável:** Altere o número de degraus ($N$) e os tamanhos dos pulos diretamente na interface.

---

## 🛠️ Como Executar

O projeto foi construído em formato **single-file** (Vanilla HTML/CSS/JavaScript), dispensando dependências ou builds:

1. Clone o repositório:
   ```bash
   git clone [https://github.com/SEU-USUARIO/staircase-dp-visualizer.git](https://github.com/SEU-USUARIO/staircase-dp-visualizer.git)
