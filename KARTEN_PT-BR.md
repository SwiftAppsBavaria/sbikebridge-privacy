# sBikeBridge — Mapas offline

O sBikeBridge mostra seus passeios, à sua escolha, nos Mapas da Apple ou no seu próprio mapa offline. Um mapa offline é um arquivo no seu Mac e funciona totalmente sem internet. Quando ele é a fonte do mapa escolhida, exibir o mapa não envia nenhuma solicitação para fora do seu Mac.

## O que é um arquivo MBTiles?

MBTiles é um formato de mapa aberto: um único arquivo que contém o mapa inteiro. O sBikeBridge lê dois tipos:

- **Mapas raster** (PNG, JPG, WebP) – imagens de mapa prontas, por exemplo com curvas de nível.
- **Mapas vetoriais** (PBF) no esquema OpenMapTiles – o sBikeBridge os desenha por conta própria e mostra localidades, picos com sua altitude, abrigos de montanha, rios e lagos e números de estradas.

## Mapas prontos

- **OpenAndroMaps** – mapas para caminhada e ciclismo, gratuitos: [openandromaps.org](https://www.openandromaps.org)
- **OpenMapTiles** – mapas vetoriais por país ou região, baseados no OpenStreetMap: [openmaptiles.com](https://openmaptiles.com)
- **OpenTopoMap** – mapas com curvas de nível e relevo sombreado: [opentopomap.org](https://opentopomap.org)

## Criar você mesmo um mapa vetorial (Planetiler)

Se nenhum mapa pronto cobre a sua região, você pode criar um a partir dos dados livres do OpenStreetMap. Recomendamos o [Planetiler](https://github.com/onthegomap/planetiler). Uma região dos Alpes leva de 20 a 40 minutos e gera um arquivo de 1,5–3 GB. Conte com cerca de 8 GB de memória e espaço livre suficiente no disco.

### O que é baixado

| O quê | Download |
|---|---|
| Java 25 (Eclipse Temurin) | 135 MB, 295 MB descompactado |
| Planetiler | 91 MB |
| Polígonos de água para costas e lagos | ≤ 860 MB |
| Natural Earth para os níveis de zoom baixos | 42 MB |
| a própria região, por exemplo os Alpes | 2,35 GB (Baviera 860 MB) |

Para os Alpes, isso soma no máximo cerca de 3,5 GB. Tudo, exceto a região, é baixado só na primeira vez; cada região adicional custa apenas o seu próprio tamanho. A isso se somam o mapa pronto e os arquivos temporários durante a execução.

### Onde criar o mapa

O Planetiler funciona no Mac, no Linux e no Windows. No Mac, os passos 1 e 2 guiam você pelo processo – sem direitos de administrador. Em outro computador, instale o Java como descrito em “Em outro computador” e depois copie o arquivo `.mbtiles` pronto para o seu Mac.

### 1. Baixar o Java 25 (macOS, sem direitos de administrador)

No app *Terminal*. O Java vai apenas para a pasta `planetiler` na sua pasta de início; nada é instalado, não é preciso senha e nem o Homebrew:

```
mkdir ~/planetiler && cd ~/planetiler
curl -L -o jdk.tar.gz "https://api.adoptium.net/v3/binary/latest/25/ga/mac/$(uname -m | sed -e s/arm64/aarch64/ -e s/x86_64/x64/)/jdk/hotspot/normal/eclipse"
mkdir jdk && tar -xzf jdk.tar.gz -C jdk --strip-components 1
jdk/Contents/Home/bin/java -version
```

A última linha deve mostrar a versão 25. A segunda linha escolhe sozinha a versão certa para Macs com chip da Apple ou com processador Intel.

### 2. Baixar o Planetiler e a região e criar o mapa

Continue na mesma janela do Terminal:

```
curl -L -o planetiler.jar https://github.com/onthegomap/planetiler/releases/latest/download/planetiler.jar
curl -L -o region.osm.pbf https://download.geofabrik.de/europe/alps-latest.osm.pbf
jdk/Contents/Home/bin/java -Xmx8g -jar planetiler.jar --osm-path=region.osm.pbf --download --area=region --output=region.mbtiles
```

O exemplo usa os Alpes. Escolha outra região em [download.geofabrik.de](https://download.geofabrik.de) e coloque o endereço dela (termina em `-latest.osm.pbf`) na segunda linha. Na primeira execução, `--download` também baixa os polígonos de água e o Natural Earth.

Ao terminar, `region.mbtiles` está na pasta `planetiler` da sua pasta de início.

### Em outro computador

O Planetiler funciona em qualquer lugar onde o Java 25 funcione. Instale o Java lá e depois digite os comandos do passo 2 – com `java` em vez de `jdk/Contents/Home/bin/java`:

- **Linux** (Ubuntu/Debian): `sudo apt install openjdk-25-jdk-headless` · Fedora: `sudo dnf install java-25-openjdk` · Arch: `sudo pacman -S jdk-openjdk`. Antes, execute `mkdir ~/planetiler && cd ~/planetiler`.
- **Windows** (PowerShell como administrador): `winget install EclipseAdoptium.Temurin.25.JDK` e depois abra uma janela nova. Use `Invoke-WebRequest -OutFile` em vez de `curl -L -o`.

Depois copie o arquivo `.mbtiles` pronto para o seu Mac.

## Usar o mapa no sBikeBridge

1. Abra **Ajustes › Mapa** (⌘,).
2. Escolha **Adicionar Mapa…** e selecione o arquivo `.mbtiles`. O arquivo fica onde está; o sBikeBridge não copia nada.
3. Em **Fonte do mapa**, escolha o mapa offline e reinicie o sBikeBridge.

O botão de lixeira ao lado de um mapa só o remove da lista – o próprio arquivo é mantido.

## Relevo sombreado e curvas de nível

Nos mapas vetoriais, o sBikeBridge desenha relevo sombreado e curvas de nível com a altitude a partir de um nível de zoom médio, assim que o modelo de elevação da região estiver disponível. Nenhum comando é necessário: em **Ajustes › Mapa**, **Carregar Blocos para Todos os Passeios…** baixa uma única vez os dados de elevação (SRTM, 1° × 1° por bloco, cerca de 15 MB cada) das regiões de todos os seus passeios. Depois disso, funciona offline.

## Observações

- Os mapas baseados no OpenStreetMap são licenciados sob a ODbL. Se você mostrar capturas de tela, indique “© colaboradores do OpenStreetMap”.
- Regiões maiores (como os Alpes até o nível de zoom 14) podem ter de 2 a 8 GB.
