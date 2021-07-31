 Anaconda enviroment

## Instalação
Para a execução dos scripts que serão mencionados posteriormente, será necessária a instalação de certos programas.

#### Anaconda
Distribuição que nos dará as ferramentas necessárias para uma execução mais prática e direta.
O download da distribuição pode ser encontrado no [site oficial](https://www.anaconda.com), e até o momento por este [link](https://www.anaconda.com/distribution/#download-section).

**Importante: É recomendado que após a instalação completa do Anaconda, seja criado um Ambiente, ou Environment, _específico_ para o projeto.**
#### Spyder
IDE que utilizaremos para plotar as projeções e para debugar os scripts.
As instruções para download podem ser encontradas neste [link](https://docs.spyder-ide.org/installation.html).

Agora será necessário a instalação de pacotes pelo Anaconda. Abra o **Anaconda Prompt** e digite estes comandos no terminal:

Biblioteca para Python e suas dependencias, necessárias para manipulação de dados **NetCDF's**. Para mais informações [acesse](https://anaconda.org/anaconda/netcdf4).
> conda install -c conda-forge netCDF4

Biblioteca **matplotlib basemap** responsável por plotar dados 2D de mapas em Python. Para mais informações [acesse](https://matplotlib.org/basemap/index.html).
> conda install -c conda-forge basemap

Biblioteca parecida com a **PIL**, responsável por auxiliar no processamento de imagens pelo interpretador Python. 
> conda install -c anaconda pillow 

Biblioteca **GDAL** responsável por manipular dados GeoEspaciais
> conda install -c conda-forge gdal