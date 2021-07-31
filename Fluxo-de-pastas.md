# Fluxo de pastas

O fluxo de pastas do projeto está bem intuitivo para possibilitar um fácil acesso e navegação.

Primeiramente, o repositório que possui todos os scripts utilizados na máquina IRE.0038, basicamente o nosso servidor, é este [aqui](https://github.com/BaiaViva/BaiaViva) e é sobre seu fluxo de pastas que esta documentação será direcionada.

Atualmente o diretório está dessa forma:

![](https://i.imgur.com/2hlnYmh.png)

## Estruturação Geral


Está dividida em:

### Colortables

- Paleta de cores que utilizamos nas projeções

### Output

- Diretórios onde armazenamos as projeções em seus formatos .jpeg, .png ou .tif.

### Scripts

- Todos os scripts que realizam as projeções com os samples, extraindo, calculando, convertendo e finalmente plotando as imagens.

### Shapefiles

- Os arquivos necessários para definir formas na projeção, no nosso caso delimitam fronteiras interestaduais e fronteiras em torno do Globo.

## Tipos de projeções e pastas relacionadas

### CloudTopTemperature 

Referente às projeções de Temperatura de Topo de Nuvem.

### GLM

Referente às projeções de Descargas Elétricas

### TrueColor

Referente às projeções de Composição colorida.

## Automatização das projeções

Os arquivos do diretório ShellScript são os responsáveis (junto com crontab) por automatizar os processos de criação de projeções.

### Crontab
![](https://i.imgur.com/ESCOaBh.png)

E a partir da execução dos shellscripts no crontab, somos capazes de automatizar os processos de plotar imagens.

