<div align="center">
  <img src="assets/ara-300-logo.png" alt="ARA 300 Agent" width="420">
  <h1>ARA 300 · Laboratório de Equações</h1>
  <p><strong>Entenda cada etapa. Aprenda o caminho. Confira o resultado.</strong></p>
  <p><img src="https://img.shields.io/badge/vers%C3%A3o-1.0.0-176a82?style=flat-square" alt="Versão 1.0.0"> <img src="https://img.shields.io/badge/idioma-Portugu%C3%AAs%20(BR)-2563eb?style=flat-square" alt="Português do Brasil"> <img src="https://img.shields.io/badge/execu%C3%A7%C3%A3o-local-102a43?style=flat-square" alt="Execução local"></p>
</div>

> ARA 300 é um agente matemático especializado em equações polinomiais de primeiro e segundo grau. Ele mostra como os coeficientes, o discriminante e as raízes se relacionam — e, nas quadráticas, também calcula o vértice da parábola.

## Visão do produto

![Prévia do solucionador ARA 300](assets/preview.png)

## Uma resolução, passo a passo

![Demonstração animada do ARA 300](assets/ara-300-demo.gif)

## O que ele faz

- Resolve equações lineares e quadráticas com `x` em qualquer lado da igualdade.
- Apresenta as transformações em etapas e destaca os coeficientes.
- Calcula o discriminante e identifica zero, uma ou duas raízes reais.
- Calcula o vértice e descreve a concavidade da parábola.
- Aceita `x²` ou `x^2`, sinais de multiplicação implícitos (`3x`) e números decimais com ponto ou vírgula.
- Inclui exemplos rápidos, mensagens de validação e layout adaptável para telas menores.

## Experimente

Abra `index.html` em um navegador moderno e use uma das sugestões:

```text
3x - 12 = 0
x^2 - 5x + 6 = 0
2x^2 + 3x - 2 = 0
```

O aplicativo é estático, não precisa de conta nem envia as expressões para um servidor. A fonte tipográfica remota melhora a apresentação quando há conexão; as fontes locais alternativas mantêm o conteúdo legível offline.

## Como o ARA 300 pensa

1. Reorganiza os termos para a forma `ax² + bx + c = 0`.
2. Escolhe o método apropriado ao grau da equação.
3. Explica os cálculos e apresenta a interpretação do resultado.

**Escopo atual:** polinômios de até segundo grau com uma variável (`x`). Expressões com grau maior ou funções não polinomiais são identificadas como fora do escopo.

## Estrutura

```text
ARA-300-MathAgent/
├── assets/       # Logo e materiais visuais
├── src/          # Interface e lógica matemática
├── index.html
└── README.md
```

<div align="center"><sub>ARA 300 · Matemática com método · Desenvolvido por <a href="https://github.com/allyxzs">@allyxzs</a></sub></div>
