# sBikeBridge — Mapas offline

O sBikeBridge mostra os seus passeios, à sua escolha, nos Mapas da Apple ou num mapa offline próprio. Um mapa offline é um ficheiro no seu Mac e funciona totalmente sem internet. Se for a fonte do mapa escolhida, a apresentação do mapa não envia nenhum pedido para fora do seu Mac.

## O que é um ficheiro MBTiles?

MBTiles é um formato de mapa aberto: um único ficheiro que contém o mapa inteiro. O sBikeBridge lê dois tipos:

- **Mapas raster** (PNG, JPG, WebP) – imagens de mapa prontas, por exemplo com curvas de nível.
- **Mapas vetoriais** (PBF) no esquema OpenMapTiles – o sBikeBridge desenha-os por si próprio e mostra localidades, cumes com a respetiva altitude, abrigos de montanha, rios e lagos e números de estradas.

## Mapas prontos

- **OpenAndroMaps** – mapas para caminhada e ciclismo, gratuitos: [openandromaps.org](https://www.openandromaps.org)
- **OpenMapTiles** – mapas vetoriais por país ou região, baseados no OpenStreetMap: [openmaptiles.com](https://openmaptiles.com)
- **OpenTopoMap** – mapas com curvas de nível e relevo sombreado: [opentopomap.org](https://opentopomap.org)

## Criar um mapa vetorial por si próprio (Planetiler)

Se nenhum mapa pronto cobrir a sua zona, pode criar um a partir dos dados livres do OpenStreetMap. Recomendamos o [Planetiler](https://github.com/onthegomap/planetiler). Uma região dos Alpes demora 20 a 40 minutos e gera um ficheiro de 1,5–3 GB. Conte com cerca de 8 GB de memória e espaço livre suficiente no disco.

### O que é descarregado

| O quê | Transferência |
|---|---|
| Java 25 (Eclipse Temurin) | 135 MB, 295 MB descompactado |
| Planetiler | 91 MB |
| Polígonos de água para costas e lagos | ≤ 860 MB |
| Natural Earth para os níveis de zoom baixos | 42 MB |
| a própria região, por exemplo os Alpes | 2,35 GB (Baviera 860 MB) |

Para os Alpes, isto soma no máximo cerca de 3,5 GB. Tudo, exceto a região, é descarregado apenas na primeira vez; cada região adicional custa apenas o seu próprio tamanho. A isto juntam-se o mapa pronto e os ficheiros temporários durante a execução.

### Onde criar o mapa

O Planetiler funciona no Mac, no Linux e no Windows. No Mac, os passos 1 e 2 guiam-no pelo processo – sem direitos de administrador. Noutro computador, instale o Java como descrito em «Noutro computador» e copie depois o ficheiro `.mbtiles` pronto para o seu Mac.

### 1. Descarregar o Java 25 (macOS, sem direitos de administrador)

Na aplicação *Terminal*. O Java vai apenas para a pasta `planetiler` na sua pasta pessoal; nada é instalado, não é precisa palavra-passe, nem o Homebrew:

```
mkdir ~/planetiler && cd ~/planetiler
curl -L -o jdk.tar.gz "https://api.adoptium.net/v3/binary/latest/25/ga/mac/$(uname -m | sed -e s/arm64/aarch64/ -e s/x86_64/x64/)/jdk/hotspot/normal/eclipse"
mkdir jdk && tar -xzf jdk.tar.gz -C jdk --strip-components 1
jdk/Contents/Home/bin/java -version
```

A última linha tem de mostrar a versão 25. A segunda linha escolhe automaticamente a versão certa para Macs com chip da Apple ou com processador Intel.

### 2. Descarregar o Planetiler e a região e criar o mapa

Continue na mesma janela do Terminal:

```
curl -L -o planetiler.jar https://github.com/onthegomap/planetiler/releases/latest/download/planetiler.jar
curl -L -o region.osm.pbf https://download.geofabrik.de/europe/alps-latest.osm.pbf
jdk/Contents/Home/bin/java -Xmx8g -jar planetiler.jar --osm-path=region.osm.pbf --download --area=region --output=region.mbtiles
```

O exemplo usa os Alpes. Escolha outra zona em [download.geofabrik.de](https://download.geofabrik.de) e coloque o respetivo endereço (termina em `-latest.osm.pbf`) na segunda linha. Na primeira execução, `--download` descarrega também os polígonos de água e o Natural Earth.

No fim, `region.mbtiles` encontra-se na pasta `planetiler` da sua pasta pessoal.

### Noutro computador

O Planetiler funciona em qualquer sítio onde o Java 25 funcione. Instale lá o Java e introduza depois os comandos do passo 2 – com `java` em vez de `jdk/Contents/Home/bin/java`:

- **Linux** (Ubuntu/Debian): `sudo apt install openjdk-25-jdk-headless` · Fedora: `sudo dnf install java-25-openjdk` · Arch: `sudo pacman -S jdk-openjdk`. Antes, execute `mkdir ~/planetiler && cd ~/planetiler`.
- **Windows** (PowerShell como administrador): `winget install EclipseAdoptium.Temurin.25.JDK` e depois abra uma janela nova. Use `Invoke-WebRequest -OutFile` em vez de `curl -L -o`.

Depois, copie o ficheiro `.mbtiles` pronto para o seu Mac.

## Usar o mapa no sBikeBridge

1. Abra **Definições › Mapa** (⌘,).
2. Escolha **Adicionar mapa…** e selecione o ficheiro `.mbtiles`. O ficheiro fica onde está; o sBikeBridge não copia nada.
3. Em **Fonte do mapa**, escolha o mapa offline e reinicie o sBikeBridge.

O botão do lixo ao lado de um mapa apenas o retira da lista – o próprio ficheiro é mantido.

## Relevo sombreado e curvas de nível

Nos mapas vetoriais, o sBikeBridge desenha relevo sombreado e curvas de nível com a altitude a partir de um nível de zoom médio, assim que o modelo de altitude da zona estiver disponível. Não são precisos comandos: em **Definições › Mapa**, **Carregar blocos para todos os passeios…** descarrega uma única vez os dados de altitude (SRTM, 1° × 1° por bloco, cerca de 15 MB cada) das zonas de todos os seus passeios. A partir daí, funciona offline.

## Notas

- Os mapas baseados no OpenStreetMap estão licenciados ao abrigo da ODbL. Se mostrar capturas de ecrã, indique «© Contribuidores do OpenStreetMap».
- Regiões maiores (como os Alpes até ao nível de zoom 14) podem ter 2 a 8 GB.
