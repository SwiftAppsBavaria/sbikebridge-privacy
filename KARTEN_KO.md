# sBikeBridge — 오프라인 지도

sBikeBridge는 투어를 Apple 지도 또는 직접 준비한 오프라인 지도에 표시합니다. 오프라인 지도는 Mac에 있는 파일이며 인터넷 없이 완전히 작동합니다. 오프라인 지도를 지도 소스로 선택하면 지도를 표시하는 동안 어떤 요청도 Mac 밖으로 나가지 않습니다.

## MBTiles 파일이란?

MBTiles는 공개 지도 형식으로, 지도 전체가 파일 하나에 담겨 있습니다. sBikeBridge는 두 가지 종류를 읽습니다.

- **래스터 지도**(PNG, JPG, WebP) – 등고선이 들어간 것 등, 완성된 지도 이미지입니다.
- **벡터 지도**(PBF, OpenMapTiles 스키마) – sBikeBridge가 직접 그리며 지명, 고도가 표시된 산봉우리, 산장, 수역, 도로 번호를 보여 줍니다.

## 완성된 지도

- **OpenAndroMaps** – 하이킹과 자전거용 무료 지도: [openandromaps.org](https://www.openandromaps.org)
- **OpenMapTiles** – OpenStreetMap을 바탕으로 한 국가별·지역별 벡터 지도: [openmaptiles.com](https://openmaptiles.com)
- **OpenTopoMap** – 등고선과 음영 기복이 있는 지도: [opentopomap.org](https://opentopomap.org)

## 벡터 지도 직접 만들기(Planetiler)

내 지역을 담은 완성된 지도가 없다면 무료 OpenStreetMap 데이터로 직접 만들 수 있습니다. [Planetiler](https://github.com/onthegomap/planetiler)를 권장합니다. 알프스 지역은 20–40분이 걸리며 1.5–3 GB 크기의 파일이 만들어집니다. 메모리는 약 8 GB, 디스크 여유 공간도 충분히 확보하십시오.

### 다운로드되는 항목

| 항목 | 다운로드 |
|---|---|
| Java 25(Eclipse Temurin) | 135 MB, 압축 해제 후 295 MB |
| Planetiler | 91 MB |
| 해안과 호수의 수역 폴리곤 | ≤ 860 MB |
| 낮은 확대 수준용 Natural Earth | 42 MB |
| 지역 자체(예: 알프스) | 2.35 GB(바이에른 860 MB) |

알프스의 경우 합계 최대 약 3.5 GB입니다. 지역을 제외한 모든 항목은 처음 한 번만 다운로드되며, 이후 지역마다 그 지역의 크기만큼만 더 필요합니다. 여기에 완성된 지도와 실행 중의 임시 파일 공간이 더해집니다.

### 지도를 만들 곳

Planetiler는 Mac, Linux, Windows에서 실행됩니다. Mac에서는 1단계와 2단계를 따라 관리자 권한 없이 진행할 수 있습니다. 다른 컴퓨터에서는 ‘다른 컴퓨터에서’에 설명된 대로 Java를 설치한 다음 완성된 `.mbtiles` 파일을 Mac으로 복사하십시오.

### 1. Java 25 다운로드(macOS, 관리자 권한 불필요)

‘터미널’ 앱에서 진행합니다. Java는 홈 폴더 안의 `planetiler` 폴더에만 저장되며, 아무것도 설치되지 않고 암호도 Homebrew도 필요 없습니다.

```
mkdir ~/planetiler && cd ~/planetiler
curl -L -o jdk.tar.gz "https://api.adoptium.net/v3/binary/latest/25/ga/mac/$(uname -m | sed -e s/arm64/aarch64/ -e s/x86_64/x64/)/jdk/hotspot/normal/eclipse"
mkdir jdk && tar -xzf jdk.tar.gz -C jdk --strip-components 1
jdk/Contents/Home/bin/java -version
```

마지막 줄에 버전 25이 표시되어야 합니다. 두 번째 줄은 Apple 실리콘 Mac인지 Intel 프로세서 Mac인지에 맞는 빌드를 자동으로 선택합니다.

### 2. Planetiler와 지역을 다운로드한 다음 지도 만들기

같은 터미널 창에서 계속합니다.

```
curl -L -o planetiler.jar https://github.com/onthegomap/planetiler/releases/latest/download/planetiler.jar
curl -L -o region.osm.pbf https://download.geofabrik.de/europe/alps-latest.osm.pbf
jdk/Contents/Home/bin/java -Xmx8g -jar planetiler.jar --osm-path=region.osm.pbf --download --area=region --output=region.mbtiles
```

이 예에서는 알프스를 사용합니다. 다른 지역은 [download.geofabrik.de](https://download.geofabrik.de)에서 고른 다음 그 주소(`-latest.osm.pbf`로 끝남)를 두 번째 줄에 넣으십시오. 처음 실행할 때 `--download`가 수역 폴리곤과 Natural Earth도 함께 받아 옵니다.

작업이 끝나면 홈 폴더 안의 `planetiler` 폴더에 `region.mbtiles`가 있습니다.

### 다른 컴퓨터에서

Planetiler는 Java 25이 실행되는 곳이면 어디서나 실행됩니다. 그 컴퓨터에 Java를 설치한 다음 2단계의 명령을 입력하십시오. 단, `jdk/Contents/Home/bin/java` 대신 `java`를 사용합니다.

- **Linux**(Ubuntu/Debian): `sudo apt install openjdk-25-jdk-headless` · Fedora: `sudo dnf install java-25-openjdk` · Arch: `sudo pacman -S jdk-openjdk`. 먼저 `mkdir ~/planetiler && cd ~/planetiler`를 실행하십시오.
- **Windows**(관리자 권한으로 PowerShell 실행): `winget install EclipseAdoptium.Temurin.25.JDK`를 실행한 다음 새 창을 여십시오. `curl -L -o` 대신 `Invoke-WebRequest -OutFile`을 사용합니다.

그런 다음 완성된 `.mbtiles` 파일을 Mac으로 복사하십시오.

## sBikeBridge에서 지도 사용하기

1. **‘설정’ › ‘지도’**를 엽니다(⌘,).
2. **‘지도 추가…’**를 선택하고 `.mbtiles` 파일을 고릅니다. 파일은 원래 위치에 그대로 있으며, sBikeBridge는 아무것도 복사하지 않습니다.
3. **‘지도 소스’**에서 오프라인 지도를 선택하고 sBikeBridge를 다시 시작합니다.

지도 옆의 휴지통 버튼은 지도를 목록에서만 제거하며, 파일 자체는 그대로 남습니다.

## 음영 기복과 등고선

벡터 지도에서는 해당 지역의 고도 모델이 준비되면 sBikeBridge가 중간 확대 수준부터 음영 기복과 고도가 표시된 등고선을 그립니다. 명령은 필요 없습니다. **‘설정’ › ‘지도’**에서 **‘모든 투어의 타일 불러오기…’**를 선택하면 모든 투어 지역의 고도 데이터(SRTM, 타일당 1° × 1°, 각각 약 15 MB)를 한 번 다운로드합니다. 그 후에는 오프라인으로 작동합니다.

## 참고 사항

- OpenStreetMap을 바탕으로 한 지도는 ODbL 라이선스를 따릅니다. 스크린숏을 공개할 때는 ‘© OpenStreetMap contributors’를 표기해 주십시오.
- 큰 지역(예: 확대 수준 14까지의 알프스)은 2–8 GB 크기가 될 수 있습니다.
