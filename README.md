<p align="center">
  <a href="https://rafaellasantosmd.github.io/arqcompsimulador/">
    <img src="https://img.shields.io/badge/%E2%96%B6%20ABRIR%20O%20SIMULADOR-5b9bff?style=for-the-badge&labelColor=0a1230" alt="Abrir o simulador" height="48">
  </a>
</p>

<p align="center"><a href="https://rafaellasantosmd.github.io/arqcompsimulador/">https://rafaellasantosmd.github.io/arqcompsimulador/</a></p>

# Simulador do Ciclo de Instrução

Trabalho de Arquitetura e Organização de Computadores. Simulador interativo que mostra, micro-operação por micro-operação, a busca, a decodificação e a execução de instruções, seguindo o **Material 9** (seção 2.1, Ciclo Básico, e seção 2.3, Exemplo de Ciclo de Instrução).

## Como abrir

Abra o `index.html` no navegador. Não precisa instalar nada nem ter internet.

## O que o simulador mostra

- **Componentes:** Unidade de Controle (UC), decodificador de instruções, ULA, registradores CI, RI, REM, RDM e ACC, memória principal (MP) e os barramentos de endereços, dados e controle.
- **Micro-operações com a mesma numeração do material:** 1.1 a 1.6 (busca da instrução), 2.1 (incrementa CI), 3.1 a 3.3 (decodificação), 4.1 a 4.5 (busca de operando) e 5.1 (execução).
- **Controles:** próximo passo, voltar passo, instrução inteira, execução automática com velocidade ajustável, reiniciar, base binária ou decimal.
- **Painel didático:** explicação de cada micro-operação, prévia da próxima e lista das micro-operações da instrução em andamento.
- **Fluxograma do ciclo (seção 2.2):** o nó da fase em andamento acende junto com a micro-operação, incluindo a pergunta "há mais operandos?" (4.6).
- **O que mudou no passo:** chips mostram o valor antigo e o novo de cada registrador ou célula alterada.
- **Modo Desafio:** antes de cada passo o simulador pergunta qual componente recebe o valor (ou o valor do CI e do ACC) e mostra placar e sequência de acertos.
- **Modo Apresentação:** tecla F ou botão Apresentar, tela cheia com fonte maior, só diagrama, fluxograma e explicação.
- **Animações com anime.js v4 (embutido no HTML, funciona offline, licença MIT):** o dado viaja pelo fio seguindo o caminho SVG (`createMotionPath`) com rastro desenhado (`createDrawable`) e faíscas; registradores embaralham os bits e fixam o valor da esquerda para a direita; componentes dão um "pulo" elástico ao mudar; fluxograma, lista de micro-operações e chips entram em cascata (`stagger`); fim do programa dispara ondas de choque e confete com física; entrada animada da tela; bits flutuando no fundo do tema escuro. O botão "Efeitos" liga e desliga tudo, e prefers-reduced-motion desliga automaticamente.
- **Intro cinematográfica com scroll (anime.js `onScroll`):** a página abre com um herói 3D (chip em CSS 3D, título com efeito por letra) e uma história de ~6 telas de rolagem em que a câmera 3D percorre a CPU enquanto o dado viaja pelos barramentos nas fases Busca, Decodificação e Execução. Há barra de progresso, legendas por capítulo, letterbox e granulado. O botão "Pular para o simulador" leva direto à ferramenta. Tudo é CSS 3D (sem WebGL, sem biblioteca extra).
- **Vista 3D do simulador:** na aba "Vista 3D" (ao lado de "Diagrama 2D") a CPU vira uma maquete de prédios 3D, com altura de verdade (a UC é a torre mais alta), fachada com janelas acesas e sombra na base. As trilhas dos barramentos também são 3D (vigas elevadas, na cor de cada barramento). Quando o dado passa, a trilha acende em ciano com fluxo elétrico e o pacote corre por cima dela, deixando rastro brilhante e soltando faíscas, com um estouro na chegada. Câmera arrastável com o mouse, presets (Isométrica, Topo, Rasante, CPU, Memória) e botão Orbitar. Os pacotes de dados fazem arcos sobre as trilhas, o registrador ativo sobe e o que mudou brilha. No fim do programa a câmera dá uma volta de 360 graus. A lógica é a mesma do 2D, só muda a camada visual.
- **Atalhos e acessibilidade:** a tecla F liga/desliga o Modo Apresentação (que esconde a intro); durante a intro, Espaço e setas não sequestram a rolagem. Com "Efeitos: OFF" ou prefers-reduced-motion a intro e as animações somem e o simulador funciona normalmente.
- **Acessibilidade:** região aria-live que anuncia cada passo, foco visível, respeito a prefers-reduced-motion e layout para celular com botões fixos embaixo. Tema, base e velocidade ficam salvos no navegador.
- **Editor de programa:** permite escrever o estado inicial (registradores e memória) e programas próprios.
- **Tema escuro e tema claro**, este último melhor para projetor.

Atalhos: `→` próximo passo, `←` voltar, `Espaço` executar/pausar, `R` reiniciar.

## Máquina simulada (Material 9, seção 2.3)

- Endereço de 8 bits, célula de 12 bits, instrução de 1 operando com opcode de 4 bits e operando de 8 bits (endereçamento direto).
- ACC, RI e RDM com 12 bits. CI e REM com 8 bits.

| Opcode | Sigla | Operação | Origem |
|---|---|---|---|
| 0001 | LDA | (ACC) ← (OPE) | material |
| 0010 | STR | (OPE) ← (ACC) | material |
| 0011 | ADD | (ACC) ← (ACC) + (OPE) | material |
| 0100 | SUB | (ACC) ← (ACC) - (OPE) | material |
| 0101 | JMP | (CI) ← OPE | extensão |
| 0110 | JZ | se (ACC) = 0, (CI) ← OPE | extensão |
| 0000 | HALT | para a CPU | extensão |

O programa padrão reproduz o exemplo da página 13: CI = 5, memória de 04 a 11 e a execução da instrução `0001 00001010` (LDA 10). Resultado conferido com a resposta do material: REM = 00001010, RDM = RI = 0001 00001010 (na busca), CI = 6 e ACC = 0000 00000001.

## Publicar (link para o entregável)

1. Criar um repositório no GitHub e enviar estes arquivos.
2. Settings > Pages > Source: `Deploy from a branch`, branch `main`, pasta `/ (root)`.
3. Em 1 ou 2 minutos o simulador fica em `https://<usuario>.github.io/<repositorio>/`.

Alternativa sem GitHub: arrastar a pasta para https://app.netlify.com/drop.

## Estrutura do código (`index.html`)

1. Arquitetura da máquina e programas de exemplo
2. Formatação (binário, decimal)
3. `micro()`: executa uma micro-operação e descreve o que aconteceu
4. Montador: converte o texto do editor em memória e registradores
5. Caminhos de dados e barramentos (SVG)
6. Renderização
7. Animação
8. Modo Desafio, eventos e inicialização

## Uso de IA Generativa

Desenvolvido com o Claude (Anthropic). Registrem aqui os prompts usados e as correções feitas pelo grupo.
