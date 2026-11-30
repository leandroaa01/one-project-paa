# Algorithm for Bin Packing

Projeto desenvolvido por Daniel Coelho dos Santos (<daniel.coelho.708@ufrn.edu.br>) e Leandro Andrade de Araujo (<leandro.andrade.401@ufrn.edu.br>) para a disciplina Projeto e Analise de Algoritmos (PAA) da UFRN.

## Sobre o projeto

O projeto implementa heuristicas e metodos de busca para o problema de empacotamento em caixas (Bin Packing). A primeira unidade aborda algoritmos aproximativos, a segunda trata de buscas exatas e aleatorizadas, e a terceira implementa uma meta-heuristica.

O programa le instancias dos arquivos `data/binpack1.txt` e `data/binpack2.txt`, permite executar cada instancia individualmente e gera tabelas CSV para comparacao dos resultados.

## Estrategias implementadas

### Primeira unidade

- **First-Fit:** percorre os bins na ordem existente e coloca o item no primeiro bin com capacidade suficiente.
- **First-Fit Decreasing com Remanejamento:** organiza os itens em ordem decrescente, aplica First-Fit e tenta remover bins realocando seus itens.
- **Best-Fit:** coloca o item no bin que deixar a menor capacidade restante depois da insercao.
- **Best-Fit Decreasing com Remanejamento:** organiza os itens em ordem decrescente, aplica Best-Fit e repete a remocao de bins quando todos os itens cabem em outros bins.

### Segunda unidade

- **Branch-and-Bound:** realiza busca exata em arvore, ordena os itens em ordem decrescente e utiliza limites inferiores, limites superiores e podas para encontrar a solucao otima. A busca usa um limite de 600 segundos por instancia.
- **Las Vegas (busca exata aleatorizada):** reutiliza a estrutura de Branch-and-Bound, aleatoriza a ordem de exploracao dos candidatos e ainda comprova a otimalidade quando a busca termina sem interrupcao.

### Terceira unidade

- **Simulated Annealing:** implementa uma meta-heuristica probabilistica baseada em resfriamento. Uma solucao candidata e representada por uma permutacao dos indices dos itens; a permutacao inicial e embaralhada e decodificada com Best-Fit para produzir os bins.

  Cada vizinho e criado trocando aleatoriamente a posicao de dois itens. Se o vizinho usa menos bins, ele e aceito automaticamente. Vizinho com mais bins pode ser aceito pela probabilidade `exp(-delta / temperatura)`, onde `delta` e o aumento no numero de bins. O algoritmo reinicia a busca com a semente configurada, registra a melhor solucao encontrada e valida se todos os itens foram preservados e se as capacidades nao foram ultrapassadas.

  Os parametros padrao sao temperatura inicial `T0 = 0,3`, temperatura minima `0,003`, `30` niveis de temperatura e pelo menos `50` iteracoes por nivel. O algoritmo usa um resfriamento geometrico:

  ```text
  alpha = (temperatura_minima / temperatura_inicial) ^ (1 / quantidade_de_niveis)
  temperatura = temperatura * alpha
  ```

  O numero de iteracoes em cada nivel e o maior valor entre `50` e a quantidade de itens da instancia. Portanto, instancias com `250` itens executam `250` iteracoes por nivel.

## Menu principal

O programa possui tres areas principais:

1. Executar o arquivo `data/binpack1.txt`.
2. Executar o arquivo `data/binpack2.txt`.
3. Gerar uma tabela CSV de desempenho de um dos metodos.

Ao executar uma instancia, o usuario pode:

- executar a instancia atual;
- pular para a instancia seguinte;
- calcular estatisticas dos itens em ordem decrescente;
- voltar ao menu principal.

## Geracao de tabelas

O menu de tabelas oferece:

1. Best-Fit e Best-Fit Decreasing com Remanejamento.
2. First-Fit e First-Fit Decreasing com Remanejamento.
3. Branch-and-Bound.
4. Las Vegas.
5. Simulated Annealing, com semente informada pelo usuario.
6. Calibracao da temperatura do Simulated Annealing.
7. Simulated Annealing com temperatura inicial personalizada.

As tabelas usam a capacidade registrada em cada instancia.

Os CSV sao escritos em `data/output/`. Os nomes evitam sobrescrever execucoes anteriores quando o mesmo tipo de tabela ja existe.

A tabela normal do Simulated Annealing (`resultados_SimulatedAnnealing-*.csv`) grava o arquivo e a instancia, a quantidade de itens, a capacidade, o melhor resultado conhecido, os parametros de temperatura e resfriamento, a semente base, a semente da instancia, o numero de bins encontrado, o excesso em relacao ao otimo e o tempo em milissegundos. A semente base pode ser escolhida ao gerar a tabela:

- pressione Enter para usar `20261123`;
- digite `a` para sortear uma semente aleatoria;
- informe outro inteiro sem sinal entre `0` e `4294967295`.

Reutilizar uma semente gera as mesmas sementes por instancia. Cada instancia recebe `semente_base + numero_da_instancia`.

A calibracao (`calibracao_temperatura_SA-*.csv`) testa as temperaturas iniciais `0,05; 0,1; 0,2; 0,3; 0,4; 0,5; 0,75; 1; 1,5; e 3,0`. Para cada temperatura, executa tres repeticoes em todas as instancias dos dois arquivos, com sementes pareadas entre temperaturas. Para cada repeticao e temperatura sao registrados repeticao, semente, bins, excesso e tempo. O arquivo `resumo_calibracao_temperatura_SA-*.csv` consolida a media de bins, media de excesso, melhores e piores resultados, numero de solucoes que atingiram a referencia e tempo medio.

A temperatura minima usada na calibracao e `1%` da temperatura inicial. Assim, os 30 niveis e o minimo de 50 iteracoes sao mantidos em cada configuracao. A melhor temperatura inicial e definida pela menor media de bins; em caso de empate, escolhe-se a menor temperatura.

Na calibracao registrada no projeto, `T0 = 0,3` obteve a menor media de bins. A execucao normal usa esse valor, com temperatura minima `0,003` e os mesmos 30 niveis e 50 iteracoes minimas.

A opcao 7 gera uma tabela normal usando o `T0` informado pelo usuario, entre `0,05` e `8,0`. A temperatura minima sera `1%` do `T0`, mantendo 30 niveis e pelo menos 50 iteracoes por nivel. O CSV registra o T0 escolhido e as sementes usadas.

## Estrutura do repositorio

```text
.
├── CMakeLists.txt
├── install.sh
├── Main.cpp
├── README.md
├── data/
│   ├── binpack1.txt
│   ├── binpack2.txt
│   └── output/
│       ├── resultados_BestFit.csv
│       ├── resultados_FirstFit.csv
│       ├── resultados_BranchAndBound-600s.csv
│       ├── resultados_LasVegas-1200s.csv
│       ├── resultados_SimulatedAnnealing-*.csv
│       ├── calibracao_temperatura_SA-*.csv
│       └── resumo_calibracao_temperatura_SA-*.csv
├── docs/
│   └── relatorio/
├── include/
│   ├── Bin.hpp
│   ├── Reader.hpp
│   ├── Runner.hpp
│   ├── BranchAndBoundConfig.hpp
│   ├── LasVegasConfig.hpp
│   ├── DadosBestFit.hpp
│   ├── DadosFirstFit.hpp
│   ├── DadosBranchAndBound.hpp
│   ├── DadosLasVegas.hpp
│   ├── DadosSA.hpp
│   └── strategies/
│       ├── FirstFit.hpp
│       ├── FirstFitDecreasingRepack.hpp
│       ├── BestFit.hpp
│       ├── BranchAndBound.hpp
│       ├── LasVegas.hpp
│       └── SimulatedAnnealing.hpp
└── src/
    ├── Reader.cpp
    ├── Runner.cpp
    └── strategies/
        ├── FirstFit.cpp
        └── FirstFitDecreasingRepack.cpp
```

## Compilacao e execucao

### Requisitos

- CMake 3.28 ou superior.
- Compilador C++ com suporte a C++23.

No Debian ou Ubuntu, por exemplo:

```bash
sudo apt install cmake g++
```

### Compilar

Clone o repositorio e entre no diretorio:

```bash
git clone https://github.com/leandroaa01/one-project-paa.git
cd one-project-paa
```

Compile com CMake:

```bash
cmake -S . -B build
cmake --build build
```

Ou execute o script fornecido pelo projeto:

```bash
./install.sh
```

### Executar

```bash
./bin/BinPack
```

Durante a execucao interativa, selecione o arquivo de teste e depois uma das sete estrategias disponiveis. As buscas exatas podem imprimir o progresso de nos visitados e podados.
