# sBikeBridge — 离线地图

sBikeBridge 可以在 Apple 地图上显示你的行程，也可以在你自己的离线地图上显示。离线地图是 Mac 上的一个文件，完全无需联网即可使用。当它被选为地图来源时，显示地图不会从你的 Mac 向外发送任何请求。

## 什么是 MBTiles 文件？

MBTiles 是一种开放的地图格式：一个文件就包含整张地图。sBikeBridge 可以读取两种类型：

- **栅格地图**（PNG、JPG、WebP）– 现成的地图图像，例如带有等高线的地图。
- **矢量地图**（PBF，采用 OpenMapTiles 架构）– 由 sBikeBridge 自行绘制，显示地名、带海拔的山峰、山屋、水域和道路编号。

## 现成的地图

- **OpenAndroMaps** – 免费的徒步和骑行地图：[openandromaps.org](https://www.openandromaps.org)
- **OpenMapTiles** – 基于 OpenStreetMap、按国家或地区提供的矢量地图：[openmaptiles.com](https://openmaptiles.com)
- **OpenTopoMap** – 带等高线和地形晕渲的地图：[opentopomap.org](https://opentopomap.org)

## 自己制作矢量地图（Planetiler）

如果没有现成的地图覆盖你所在的区域，你可以用免费的 OpenStreetMap 数据自己制作。我们推荐 [Planetiler](https://github.com/onthegomap/planetiler)。以阿尔卑斯山区为例，制作需要 20–40 分钟，生成的文件大小为 1.5–3 GB。请预留约 8 GB 内存和足够的可用磁盘空间。

### 需要下载的内容

| 内容 | 下载量 |
|---|---|
| Java 25（Eclipse Temurin） | 135 MB，解压后 295 MB |
| Planetiler | 91 MB |
| 海岸和湖泊的水域多边形 | ≤ 860 MB |
| 用于低缩放级别的 Natural Earth | 42 MB |
| 地区本身，例如阿尔卑斯山区 | 2.35 GB（巴伐利亚 860 MB） |

以阿尔卑斯山区为例，总计最多约 3.5 GB。除地区本身外，其余内容只在第一次下载；之后每增加一个地区，只需该地区自身的大小。此外还需要容纳制作完成的地图以及运行期间产生的临时文件。

### 在哪里制作地图

Planetiler 可在 Mac、Linux 和 Windows 上运行。在 Mac 上，按照第 1 步和第 2 步操作即可——无需管理员权限。在其他电脑上，请按“在其他电脑上”中的说明安装 Java，然后把制作完成的 `.mbtiles` 文件复制到 Mac 上。

### 1. 下载 Java 25（macOS，无需管理员权限）

在“终端”应用中操作。Java 只会放到你个人文件夹中的 `planetiler` 文件夹里；不安装任何东西，不需要密码，也不需要 Homebrew：

```
mkdir ~/planetiler && cd ~/planetiler
curl -L -o jdk.tar.gz "https://api.adoptium.net/v3/binary/latest/25/ga/mac/$(uname -m | sed -e s/arm64/aarch64/ -e s/x86_64/x64/)/jdk/hotspot/normal/eclipse"
mkdir jdk && tar -xzf jdk.tar.gz -C jdk --strip-components 1
jdk/Contents/Home/bin/java -version
```

最后一行必须显示版本 25。第二行会根据 Mac 搭载的是 Apple 芯片还是 Intel 处理器，自动选择合适的版本。

### 2. 下载 Planetiler 和地区数据，然后制作地图

在同一个终端窗口中继续：

```
curl -L -o planetiler.jar https://github.com/onthegomap/planetiler/releases/latest/download/planetiler.jar
curl -L -o region.osm.pbf https://download.geofabrik.de/europe/alps-latest.osm.pbf
jdk/Contents/Home/bin/java -Xmx8g -jar planetiler.jar --osm-path=region.osm.pbf --download --area=region --output=region.mbtiles
```

本例使用的是阿尔卑斯山区。你可以在 [download.geofabrik.de](https://download.geofabrik.de) 上选择其他区域，并将其地址（以 `-latest.osm.pbf` 结尾）填入第二行。首次运行时，`--download` 还会下载水域多边形和 Natural Earth。

完成后，`region.mbtiles` 就位于你个人文件夹中的 `planetiler` 文件夹里。

### 在其他电脑上

只要能运行 Java 25，就能运行 Planetiler。在那台电脑上安装 Java，然后输入第 2 步中的命令——用 `java` 代替 `jdk/Contents/Home/bin/java`：

- **Linux**（Ubuntu/Debian）：`sudo apt install openjdk-25-jdk-headless` · Fedora：`sudo dnf install java-25-openjdk` · Arch：`sudo pacman -S jdk-openjdk`。请先运行 `mkdir ~/planetiler && cd ~/planetiler`。
- **Windows**（以管理员身份运行 PowerShell）：`winget install EclipseAdoptium.Temurin.25.JDK`，然后打开一个新窗口。用 `Invoke-WebRequest -OutFile` 代替 `curl -L -o`。

然后把制作完成的 `.mbtiles` 文件复制到你的 Mac 上。

## 在 sBikeBridge 中使用地图

1. 打开 **“设置”›“地图”**（⌘,）。
2. 选择 **“添加地图…”**，然后选择 `.mbtiles` 文件。文件保留在原位置；sBikeBridge 不会复制任何内容。
3. 在 **“地图来源”** 中选择该离线地图，然后重新启动 sBikeBridge。

地图旁边的废纸篓按钮只会将其从列表中移除——文件本身会保留。

## 地形晕渲和等高线

在矢量地图上，只要该区域的高程模型可用，sBikeBridge 就会从中等缩放级别起绘制地形晕渲和标注海拔的等高线。无需任何命令：在 **“设置”›“地图”** 中，**“为所有行程载入瓦片…”** 会一次性下载你所有行程所在区域的高程数据（SRTM，每个瓦片 1° × 1°，每个约 15 MB）。之后即可离线使用。

## 注意事项

- 基于 OpenStreetMap 的地图采用 ODbL 许可。如果你展示截图，请注明“© OpenStreetMap contributors”。
- 较大的地区（例如缩放级别最高为 14 的阿尔卑斯山区）可能达到 2–8 GB。
