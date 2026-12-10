# sBikeBridge — オフラインマップ

sBikeBridgeは、ツアーをApple マップか、自分で用意したオフラインマップのどちらかに表示します。オフラインマップはMac上のファイルで、インターネットにまったく接続せずに使えます。マップソースとして選んでいる場合、マップの表示中にMacから外部へリクエストが送られることはありません。

## MBTilesファイルとは？

MBTilesはオープンなマップ形式で、マップ全体が1つのファイルに収められています。sBikeBridgeは次の2種類を読み込めます。

- **ラスターマップ**（PNG、JPG、WebP）– 等高線入りなど、でき上がったマップ画像です。
- **ベクターマップ**（PBF、OpenMapTilesスキーマ）– sBikeBridgeが自ら描画し、地名、標高付きの山頂、山小屋、水域、道路番号を表示します。

## 既製のマップ

- **OpenAndroMaps** – ハイキングとサイクリング向けの無料マップ：[openandromaps.org](https://www.openandromaps.org)
- **OpenMapTiles** – OpenStreetMapをもとにした、国別・地域別のベクターマップ：[openmaptiles.com](https://openmaptiles.com)
- **OpenTopoMap** – 等高線と陰影起伏付きのマップ：[opentopomap.org](https://opentopomap.org)

## ベクターマップを自分で作成する（Planetiler）

お住まいの地域をカバーする既製のマップがない場合は、無料のOpenStreetMapデータから自分で作成できます。おすすめは[Planetiler](https://github.com/onthegomap/planetiler)です。アルプス地域の場合、作成には20〜40分かかり、1.5〜3 GBのファイルができます。メモリは約8 GB、ディスクの空き容量も十分に用意してください。

### ダウンロードされるもの

| 内容 | ダウンロード |
|---|---|
| Java 25（Eclipse Temurin） | 135 MB、展開後295 MB |
| Planetiler | 91 MB |
| 海岸線と湖の水域ポリゴン | ≤ 860 MB |
| 低いズームレベル用のNatural Earth | 42 MB |
| 地域そのもの（例：アルプス） | 2.35 GB（バイエルン 860 MB） |

アルプスの場合、合計で最大約3.5 GBになります。地域以外のものは初回だけダウンロードされ、2つ目以降の地域ではその地域のサイズ分だけで済みます。このほか、完成したマップと、処理中の一時ファイルの容量が必要です。

### マップを作成する場所

PlanetilerはMac、Linux、Windowsで動作します。Macでは、手順1と2に沿って進めれば、管理者権限なしで作成できます。別のコンピュータでは、「別のコンピュータで」の説明に従ってJavaをインストールし、完成した`.mbtiles`ファイルをMacにコピーしてください。

### 1. Java 25をダウンロードする（macOS、管理者権限不要）

「ターミナル」アプリで行います。Javaはホームフォルダ内の`planetiler`フォルダに置かれるだけで、何もインストールされません。パスワードもHomebrewも不要です：

```
mkdir ~/planetiler && cd ~/planetiler
curl -L -o jdk.tar.gz "https://api.adoptium.net/v3/binary/latest/25/ga/mac/$(uname -m | sed -e s/arm64/aarch64/ -e s/x86_64/x64/)/jdk/hotspot/normal/eclipse"
mkdir jdk && tar -xzf jdk.tar.gz -C jdk --strip-components 1
jdk/Contents/Home/bin/java -version
```

最後の行でバージョン25と表示される必要があります。2行目は、Appleシリコン搭載のMacかIntelプロセッサ搭載のMacかに応じて、適切なビルドを自動的に選びます。

### 2. Planetilerと地域をダウンロードして、マップを作成する

同じターミナルウインドウで続けます：

```
curl -L -o planetiler.jar https://github.com/onthegomap/planetiler/releases/latest/download/planetiler.jar
curl -L -o region.osm.pbf https://download.geofabrik.de/europe/alps-latest.osm.pbf
jdk/Contents/Home/bin/java -Xmx8g -jar planetiler.jar --osm-path=region.osm.pbf --download --area=region --output=region.mbtiles
```

この例ではアルプスを使っています。別の地域は[download.geofabrik.de](https://download.geofabrik.de)で選び、そのアドレス（末尾が`-latest.osm.pbf`）を2行目に入れてください。初回の実行では、`--download`によって水域ポリゴンとNatural Earthもダウンロードされます。

完了すると、ホームフォルダ内の`planetiler`フォルダに`region.mbtiles`ができています。

### 別のコンピュータで

PlanetilerはJava 25が動く環境ならどこでも動きます。そのコンピュータにJavaをインストールし、手順2のコマンドを入力してください。ただし`jdk/Contents/Home/bin/java`の代わりに`java`を使います：

- **Linux**（Ubuntu/Debian）：`sudo apt install openjdk-25-jdk-headless` · Fedora：`sudo dnf install java-25-openjdk` · Arch：`sudo pacman -S jdk-openjdk`。先に`mkdir ~/planetiler && cd ~/planetiler`を実行してください。
- **Windows**（管理者としてPowerShellを実行）：`winget install EclipseAdoptium.Temurin.25.JDK`を実行し、新しいウインドウを開きます。`curl -L -o`の代わりに`Invoke-WebRequest -OutFile`を使います。

その後、完成した`.mbtiles`ファイルをMacにコピーしてください。

## sBikeBridgeでマップを使う

1. **「設定」›「マップ」**を開きます（⌘,）。
2. **「マップを追加…」**を選び、`.mbtiles`ファイルを選択します。ファイルは元の場所に置かれたままで、sBikeBridgeは何もコピーしません。
3. **「マップソース」**でオフラインマップを選び、sBikeBridgeを再起動します。

マップの横にあるゴミ箱ボタンは、マップをリストから外すだけです。ファイル自体は残ります。

## 陰影起伏と等高線

ベクターマップでは、その地域の標高モデルがそろうと、sBikeBridgeは中程度のズームレベル以上で陰影起伏と標高値付きの等高線を描画します。コマンドは不要です。**「設定」›「マップ」**の**「すべてのツアーのタイルを読み込む…」**で、すべてのツアーの地域の標高データ（SRTM、1タイルあたり1° × 1°、各約15 MB）を一度だけダウンロードします。以降はオフラインで使えます。

## 注意事項

- OpenStreetMapをもとにしたマップは、ODbLライセンスで提供されています。スクリーンショットを公開する場合は、「© OpenStreetMap contributors」と表記してください。
- 大きな地域（ズームレベル14までのアルプスなど）は、2〜8 GBになることがあります。
