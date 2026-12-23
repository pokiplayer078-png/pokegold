# ChessBrain

**ChessBrain** é um analisador de partidas de xadrez feito no Brasil, com interface em português e foco em clareza. A aplicação é estática e funciona sem backend.

## O que já funciona

- Importar PGN colando o texto, escolhendo um arquivo ou arrastando-o para a página.
- Abrir uma partida de demonstração (a Partida da Ópera, de Paul Morphy).
- Navegar pelo tabuleiro, girar a posição e copiar o FEN.
- Consultar a lista de lances e saltar diretamente para qualquer movimento.
- Analisar a posição selecionada com Stockfish.
- Revisar a partida lance a lance e marcar melhor lance, excelente, bom, imprecisão, erro e erro grave.
- Consultar um resumo dos momentos críticos.

## Como executar

1. Baixe ou clone este projeto.
2. Abra um terminal nesta pasta e execute: python -m http.server 8000
3. Acesse http://localhost:8000 no navegador.
4. Abra a demonstração ou importe um arquivo .pgn.

Não há etapa de compilação, instalação de dependências ou backend. É necessário ter conexão com a internet para carregar chess.js e os arquivos do motor Stockfish na primeira utilização.

## Tecnologias

- HTML, CSS e JavaScript moderno, sem framework.
- chess.js 1.4.0 para regras, notação e leitura de PGN.
- Stockfish.js 19.0.2 — build Lite single-threaded em WebAssembly, executado em um Web Worker.

## Licenças e identidade

ChessBrain é um projeto independente e não é afiliado ao Chess.com. A interface e os ícones são próprios; a experiência usa padrões conhecidos de análise de xadrez sem copiar logotipos ou recursos gráficos proprietários.

Stockfish.js é distribuído sob GNU GPL v3.0. Consulte o repositório oficial em https://github.com/nmrugg/stockfish.js e o pacote https://www.npmjs.com/package/stockfish para os avisos completos de licença e os arquivos correspondentes. chess.js é distribuído sob BSD 2-Clause.

## Observações da análise

Os marcadores são uma classificação simplificada baseada na perda estimada de avaliação entre a posição antes e depois do lance. O índice de precisão é apenas indicativo e não reproduz a fórmula oficial do Chess.com. A profundidade do motor afeta os resultados.

Os PGNs não são enviados a um servidor do ChessBrain: leitura e análise acontecem no navegador. O carregamento das bibliotecas e do motor depende dos respectivos CDNs.
