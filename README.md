# JMeter - Testes de Performance

Projeto de estudo com um plano de teste de performance no Apache JMeter, aplicado em duas APIs REST públicas: consulta de CEP (ViaCEP) e posts (JSONPlaceholder).

![Dashboard do JMeter](docs/dashboard.png)

## O que o plano cobre

**Consulta de CEP (ViaCEP)**
- GET com massa de dados vinda de um arquivo CSV (`CSV Data Set Config`)
- Asserções de status, de conteúdo (JSON Path) e de tempo máximo de resposta
- Temporizador constante entre as consultas

**Posts (JSONPlaceholder)**
- GET com parâmetro aleatório (`__Random`)
- Extração de valor da resposta (`JSON Extractor`) e reuso na próxima requisição
- Controlador lógico `If` para seguir só quando o valor foi extraído
- POST com corpo JSON e asserção de status 201

**Geral**
- Usuários, ramp-up, iterações e tempo máximo parametrizados (editáveis na interface ou por linha de comando)
- Execução e geração do dashboard HTML tanto pela interface gráfica quanto pela linha de comando

## Estrutura

```
test-plans/   Plano de teste (.jmx)
data/         Massa de dados (ceps.csv)
results/      Resultados e dashboard gerados na execução
docs/         Imagem usada neste README
```

## Tecnologias

- Apache JMeter 5.6.3
- Java 8 ou superior

## Como instalar

1. Instale o Java e confirme com `java -version`.
2. Baixe o JMeter em https://jmeter.apache.org/download_jmeter.cgi e extraia o arquivo.
3. (Só para a linha de comando) Coloque a pasta `bin` do JMeter no PATH ou use o caminho completo nos comandos abaixo.

## Parâmetros

| Parâmetro | Padrão | Descrição |
|---|---|---|
| `usuarios` | 5 | Usuários simultâneos por grupo |
| `rampUp` | 10 | Segundos para subir todos os usuários |
| `iteracoes` | 2 | Repetições por usuário |
| `tempoMaximoMs` | 3000 | Tempo máximo aceito por requisição |
| `massa` | `../data/ceps.csv` | Arquivo CSV com os CEPs (caminho relativo à pasta `test-plans/`) |

## Como executar pela interface gráfica (sem comandos)

### 1. Abrir o plano

1. Na pasta `bin` do JMeter, dê dois cliques em `jmeter.bat` (Windows) ou execute `jmeter.sh` (Linux/macOS).
2. No menu **File > Open**, abra `test-plans/apis-publicas.jmx`.

### 2. Ajustar os parâmetros

1. Na árvore à esquerda, clique no primeiro item, **Performance - APIs públicas**.
2. Na tabela **Variáveis do plano**, cada valor tem o formato `${__P(usuarios,5)}`. Altere **só o número depois da vírgula**. Por exemplo, `${__P(usuarios,10)}` passa a usar 10 usuários.
3. Salve com **Ctrl+S**.

> Mantenha o formato `${__P(nome,valor)}`: assim o mesmo parâmetro continua podendo ser trocado pela linha de comando.

### 3. Executar

1. Clique no botão verde **Start** (▶), ou use **Ctrl+R**.
2. Acompanhe em **Relatório resumido** (números gerais) e **Árvore de resultados** (cada requisição, com a resposta e as asserções).
3. Para limpar a tela antes de uma nova execução, use **Run > Clear All** (**Ctrl+E**).

O componente **Salvar resultados (para o dashboard)** grava cada execução em `results/resultado-gui.jtl`. Cada nova execução **adiciona** linhas a esse arquivo. Para começar do zero, apague o arquivo antes de executar. Se o JMeter perguntar o que fazer com o arquivo que já existe, escolha sobrescrever (*overwrite*).

### 4. Gerar o dashboard HTML

1. No menu **Tools > Generate HTML report**, use o botão **Browse...** de cada campo para escolher:
   - **Results file**: o arquivo `results/resultado-gui.jtl` deste projeto
   - **user.properties file**: deixe em branco
   - **Output directory**: uma pasta vazia, por exemplo uma nova pasta `results/dashboard-gui`. Pelo botão **Browse...** dá para criar essa pasta na própria janela.
2. Clique em **Generate report** e abra o `index.html` gerado nessa pasta.

> A interface gráfica é suficiente para cargas pequenas como as deste projeto. Para cargas grandes, o próprio JMeter recomenda a linha de comando, porque a interface consome muita memória.

## Como executar pela linha de comando

Execute os comandos **dentro da pasta `test-plans/`**:

```bash
cd test-plans
jmeter -n -t apis-publicas.jmx -l ../results/resultado.jtl -e -o ../results/dashboard
```

O dashboard fica em `results/dashboard/index.html`.

**Antes de executar de novo**, apague `results/resultado.jtl` e a pasta `results/dashboard`. Sem isso, o JMeter recusa gerar o dashboard numa pasta que não está vazia e junta os resultados novos aos antigos no `.jtl`.

> A opção `-f` do JMeter, que apagaria esses arquivos automaticamente, falha com este plano no Java 24 ou superior ("Could not delete results file"). Por isso a limpeza é manual.

Para trocar os parâmetros, use `-J<parâmetro>=<valor>`:

```bash
jmeter -n -t apis-publicas.jmx -Jusuarios=10 -JrampUp=20 -Jiteracoes=3 -l ../results/resultado.jtl -e -o ../results/dashboard
```

> As APIs usadas são públicas e gratuitas. Mantenha uma carga baixa para não sobrecarregar os serviços.
