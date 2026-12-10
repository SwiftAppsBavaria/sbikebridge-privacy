# sBikeBridge — 離線地圖

sBikeBridge 可以在 Apple 地圖上顯示你的行程，也可以在你自己的離線地圖上顯示。離線地圖是 Mac 上的一個檔案，完全不需要網路即可使用。當它被選為地圖來源時，顯示地圖不會從你的 Mac 向外傳送任何請求。

## 什麼是 MBTiles 檔案？

MBTiles 是一種開放的地圖格式：一個檔案就包含整張地圖。sBikeBridge 可以讀取兩種類型：

- **點陣地圖**（PNG、JPG、WebP）– 現成的地圖影像，例如帶有等高線的地圖。
- **向量地圖**（PBF，採用 OpenMapTiles 架構）– 由 sBikeBridge 自行繪製，顯示地名、標有海拔的山峰、山屋、水域和道路編號。

## 現成的地圖

- **OpenAndroMaps** – 免費的健行和騎車地圖：[openandromaps.org](https://www.openandromaps.org)
- **OpenMapTiles** – 以 OpenStreetMap 為基礎、按國家或地區提供的向量地圖：[openmaptiles.com](https://openmaptiles.com)
- **OpenTopoMap** – 帶有等高線和地形暈渲的地圖：[opentopomap.org](https://opentopomap.org)

## 自己製作向量地圖（Planetiler）

如果沒有現成的地圖涵蓋你所在的區域，你可以用免費的 OpenStreetMap 資料自己製作。我們推薦 [Planetiler](https://github.com/onthegomap/planetiler)。以阿爾卑斯山區為例，製作需要 20–40 分鐘，產生的檔案大小為 1.5–3 GB。請預留約 8 GB 記憶體和足夠的可用磁碟空間。

### 需要下載的內容

| 內容 | 下載量 |
|---|---|
| Java 25（Eclipse Temurin） | 135 MB，解壓縮後 295 MB |
| Planetiler | 91 MB |
| 海岸和湖泊的水域多邊形 | ≤ 860 MB |
| 用於低縮放層級的 Natural Earth | 42 MB |
| 地區本身，例如阿爾卑斯山區 | 2.35 GB（巴伐利亞 860 MB） |

以阿爾卑斯山區為例，總計最多約 3.5 GB。除了地區本身，其餘內容只在第一次下載；之後每增加一個地區，只需要該地區本身的大小。此外還需要容納製作完成的地圖以及執行期間產生的暫存檔案。

### 在哪裡製作地圖

Planetiler 可在 Mac、Linux 和 Windows 上執行。在 Mac 上，依照第 1 步和第 2 步操作即可——不需要管理者權限。在其他電腦上，請依照「在其他電腦上」中的說明安裝 Java，再把製作完成的 `.mbtiles` 檔案拷貝到 Mac 上。

### 1. 下載 Java 25（macOS，不需要管理者權限）

在「終端機」App 中操作。Java 只會放進你個人專屬資料夾中的 `planetiler` 資料夾；不安裝任何東西，不需要密碼，也不需要 Homebrew：

```
mkdir ~/planetiler && cd ~/planetiler
curl -L -o jdk.tar.gz "https://api.adoptium.net/v3/binary/latest/25/ga/mac/$(uname -m | sed -e s/arm64/aarch64/ -e s/x86_64/x64/)/jdk/hotspot/normal/eclipse"
mkdir jdk && tar -xzf jdk.tar.gz -C jdk --strip-components 1
jdk/Contents/Home/bin/java -version
```

最後一行必須顯示版本 25。第二行會依據 Mac 搭載的是 Apple 晶片還是 Intel 處理器，自動選擇合適的版本。

### 2. 下載 Planetiler 和地區資料，然後製作地圖

在同一個「終端機」視窗中繼續：

```
curl -L -o planetiler.jar https://github.com/onthegomap/planetiler/releases/latest/download/planetiler.jar
curl -L -o region.osm.pbf https://download.geofabrik.de/europe/alps-latest.osm.pbf
jdk/Contents/Home/bin/java -Xmx8g -jar planetiler.jar --osm-path=region.osm.pbf --download --area=region --output=region.mbtiles
```

本例使用的是阿爾卑斯山區。你可以在 [download.geofabrik.de](https://download.geofabrik.de) 上選擇其他區域，並將其網址（以 `-latest.osm.pbf` 結尾）填入第二行。第一次執行時，`--download` 還會下載水域多邊形和 Natural Earth。

完成後，`region.mbtiles` 就位於你個人專屬資料夾中的 `planetiler` 資料夾裡。

### 在其他電腦上

只要能執行 Java 25，就能執行 Planetiler。在那台電腦上安裝 Java，然後輸入第 2 步中的指令——以 `java` 取代 `jdk/Contents/Home/bin/java`：

- **Linux**（Ubuntu/Debian）：`sudo apt install openjdk-25-jdk-headless` · Fedora：`sudo dnf install java-25-openjdk` · Arch：`sudo pacman -S jdk-openjdk`。請先執行 `mkdir ~/planetiler && cd ~/planetiler`。
- **Windows**（以系統管理員身分執行 PowerShell）：`winget install EclipseAdoptium.Temurin.25.JDK`，然後開啟一個新視窗。以 `Invoke-WebRequest -OutFile` 取代 `curl -L -o`。

然後把製作完成的 `.mbtiles` 檔案拷貝到你的 Mac 上。

## 在 sBikeBridge 中使用地圖

1. 開啟 **「設定」›「地圖」**（⌘,）。
2. 選擇 **「加入地圖⋯」**，然後選取 `.mbtiles` 檔案。檔案會留在原來的位置；sBikeBridge 不會拷貝任何內容。
3. 在 **「地圖來源」** 中選擇該離線地圖，然後重新啟動 sBikeBridge。

地圖旁邊的垃圾桶按鈕只會將它從列表中移除——檔案本身會保留。

## 地形暈渲和等高線

在向量地圖上，只要該區域的高程模型可用，sBikeBridge 就會從中等縮放層級起繪製地形暈渲和標註海拔的等高線。不需要任何指令：在 **「設定」›「地圖」** 中，**「為所有行程載入圖磚⋯」** 會一次下載你所有行程所在區域的高程資料（SRTM，每個圖磚 1° × 1°，每個約 15 MB）。之後即可離線使用。

## 注意事項

- 以 OpenStreetMap 為基礎的地圖採用 ODbL 授權。如果你展示螢幕截圖，請註明「© OpenStreetMap contributors」。
- 較大的地區（例如縮放層級最高為 14 的阿爾卑斯山區）可能達到 2–8 GB。
