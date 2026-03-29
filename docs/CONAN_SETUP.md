# Conan 2.x パッケージ管理 セットアップガイド

## 概要

本プロジェクトでは **Conan 2.x** を使用して C++ の外部ライブラリを管理します。  
取得したパッケージは **`vendor/`** ディレクトリに展開し、git で管理（vendor 化）します。

`vendor/` はリポジトリにコミット済みのため、クローン直後から **Conan なしでビルド**できます。

---

## 管理パッケージ一覧

| パッケージ | バージョン | 用途 |
|-----------|-----------|------|
| `spdlog` | 1.12.0 | 高速ロギングライブラリ |
| `libpqxx` | 7.7.5 | PostgreSQL C++ クライアント |
| `cxxopts` | 3.1.1 | コマンドライン引数パーサ（header-only） |
| `nlohmann_json` | 3.11.3 | JSON パーサ・シリアライザ（header-only） |
| `libsodium` | 1.0.20 | 暗号化・署名・ハッシュライブラリ |

---

## 前提条件

| ツール | バージョン | 確認コマンド |
|--------|-----------|-------------|
| Python | 3.9 以上 | `python3 --version` |
| pip | 21 以上 | `pip3 --version` |
| GCC | 11 以上 | `gcc --version` |
| インターネット接続 | — | 初回セットアップ時のみ必要 |

---

## パッケージ管理の手順

> **注意:** 以下の手順は「パッケージを追加・更新・削除するとき」のみ実行します。  
> 通常の開発者は「[通常のビルド手順](#通常のビルド手順)」のみを使用します。

### パッケージを追加する

1. `conanfile.txt` の `[requires]` に追加する：

    ```ini
    [requires]
    spdlog/1.12.0
    newpackage/x.y.z   ← 追加
    ```

2. `CMakeLists.txt` に `find_package` を追加する：

    ```cmake
    find_package(newpackage REQUIRED)
    ```

3. セットアップスクリプトを実行して `vendor/` を更新する：

    ```bash
    bash tools/conan_setup.sh
    ```

4. 変更を git にコミットする：

    ```bash
    git add vendor/ CMakeUserPresets.json conanfile.txt CMakeLists.txt
    git commit -m "build: :package: newpackage を Conan で追加"
    ```

---

### パッケージバージョンを更新する

1. `conanfile.txt` のバージョン番号を変更する

2. セットアップスクリプトを実行する：

    ```bash
    bash tools/conan_setup.sh
    ```

3. 変更を git にコミットする：

    ```bash
    git add vendor/ CMakeUserPresets.json conanfile.txt
    git commit -m "build: :package: spdlog を x.y.z に更新"
    ```

---

### パッケージを削除する

1. `conanfile.txt` の `[requires]` から該当行を削除する

2. `CMakeLists.txt` の `find_package` と `target_link_libraries` の該当行を削除する

3. セットアップスクリプトを実行する：

    ```bash
    bash tools/conan_setup.sh
    ```

4. 変更を git にコミットする：

    ```bash
    git add vendor/ CMakeUserPresets.json conanfile.txt CMakeLists.txt
    git commit -m "build: :package: oldpackage を削除"
    ```

---

> **⚠️ 再実行時の注意（べき等性について）**  
> `bash tools/conan_setup.sh` は何度実行しても安全ですが、`vendor/` と `CMakeUserPresets.json` の内容は毎回**上書き**されます。  
> パッケージのバージョンや設定を変えていなくても、タイムスタンプなどのメタデータ変化により  
> `git status` で差分が出ることがあります。  
> 意図しない差分が出た場合は以下で元に戻してください：
> ```bash
> git restore vendor/ CMakeUserPresets.json
> ```

---

## 通常のビルド手順

`vendor/` がコミット済みの場合、Conan は不要です。

```bash
# cmake 構成（デフォルトは Release）
cmake -S . -B build -DCMAKE_TOOLCHAIN_FILE=vendor/conan_toolchain.cmake

# ビルド
cmake --build build

# テスト実行
cmake --build build --target run_tests
```

カバレッジ測定・デバッグビルドの場合は `CMAKE_BUILD_TYPE` を明示指定します：

```bash
# カバレッジ測定（RelWithDebInfo = デバッグ情報付き最適化ビルド）
cmake -DENABLE_COVERAGE=ON -DCMAKE_BUILD_TYPE=RelWithDebInfo \
      -S . -B build -DCMAKE_TOOLCHAIN_FILE=vendor/conan_toolchain.cmake
cmake --build build --target coverage

# デバッグビルド
cmake -DCMAKE_BUILD_TYPE=Debug \
      -S . -B build -DCMAKE_TOOLCHAIN_FILE=vendor/conan_toolchain.cmake
cmake --build build
```

---

## ディレクトリ構造

```
project_root/
├── conanfile.txt             # パッケージ依存定義（git 管理）
├── requirements.txt          # Conan バージョン固定（git 管理）
├── profiles/
│   └── linux-rhel9           # Conan ビルドプロファイル（git 管理）
├── vendor/
│   ├── .gitkeep              # git 管理のためのプレースホルダ
│   ├── conan_toolchain.cmake # Conan 生成ツールチェーン（参照用）
│   └── full_deploy/
│       └── host/
│           ├── spdlog/1.12.0/      # headers + libs
│           ├── libpqxx/7.7.5/      # headers + libs
│           ├── cxxopts/3.1.1/      # headers (header-only)
│           ├── nlohmann_json/3.11.3/ # headers (header-only)
│           └── libsodium/1.0.20/   # headers + libs
└── tools/
    └── conan_setup.sh        # 初回セットアップスクリプト
```

### vendor/ の CMake 統合の仕組み

`conan install` により `vendor/conan_toolchain.cmake` と各パッケージの `*Config.cmake` が生成されます。  
cmake 構成時にツールチェーンファイルを指定することで、`find_package` がこれらを自動解決します：

```bash
cmake -S . -B build -DCMAKE_TOOLCHAIN_FILE=vendor/conan_toolchain.cmake
```

`CMakeLists.txt` 側では以下のように `find_package` を呼ぶだけで全パッケージが利用可能になります：

```cmake
find_package(spdlog REQUIRED)
find_package(cxxopts REQUIRED)
find_package(libpqxx REQUIRED)
find_package(nlohmann_json REQUIRED)
find_package(libsodium REQUIRED)
```

---

## バイナリへの同梱について

`[options]` で `shared=False`（スタティックリンク）を指定しているため、  
各ライブラリのコードは実行ファイルに直接組み込まれます。

| パッケージ | タイプ | バイナリへの同梱 |
|---------|------|----------------|
| `spdlog` | コンパイル済みライブラリ | `.a` がリンク時に同梱される |
| `cxxopts` | header-only | ビルド時にコンパイルされ同梱される |
| `nlohmann_json` | header-only | ビルド時にコンパイルされ同梱される |
| `libsodium` | コンパイル済みライブラリ | `.a` がリンク時に同梱される |
| `libpqxx` | コンパイル済みライブラリ | `.a` がリンク時に同梱される |

> **注意: libpqxx の libpq 依存について**  
> `libpqxx` は内部で PostgreSQL の C クライアントライブラリ（`libpq`）を利用します。  
> Conan の `--build=missing` で `libpq` をソースからビルドするか、  
> システムの `libpq` (例: `dnf install libpq-devel`) が必要になる場合があります。

---

## 動作確認テスト

各パッケージが正しくリンクされていることを確認するスモークテストが  
`test/unit/packages/ConanPackagesTest.cpp` に定義されています。

```bash
cmake --build build --target run_tests
```

| テスト名 | 内容 |
|--------|------|
| `SpdlogTest.*` | ストリームへの出力・ログレベルフィルター |
| `CxxoptsTest.*` | オプションパース・デフォルト値 |
| `NlohmannJsonTest.*` | JSON パース・シリアライズ・エラーハンドリング |
| `LibsodiumTest.*` | 初期化・乱数生成・ SHA-256 ハッシュの再現性 |
| `LibpqxxTest.*` | ヘッダリンク確認（DB接続不要） |

## Conan バージョンの管理

Conan のバージョンは `requirements.txt` で固定されています：

```
conan==2.7.1
```

Conan バージョンを更新する場合：
1. `requirements.txt` のバージョンを変更する
2. `bash tools/conan_setup.sh` を再実行する
3. `requirements.txt` を commit する

---

## トラブルシューティング

### `vendor/full_deploy が見つかりません` エラー

```
CMake Error: [Conan] vendor/full_deploy が見つかりません。
```

**原因:** `vendor/` が削除または破損している  
**対処:** `bash tools/conan_setup.sh` を実行して `vendor/` を再生成してください。

---

### `find_package(spdlog) failed` エラー

**原因:** vendor パッケージが破損または古い  
**対処:** vendor を再生成してください：

```bash
rm -rf vendor/full_deploy
bash tools/conan_setup.sh
```

---

### `conan: command not found`

**原因:** `~/.local/bin` が `PATH` に未追加  
**対処:**

```bash
export PATH="$HOME/.local/bin:$PATH"
# または ~/.bashrc に追記
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

---

### GCC バージョン不一致エラー

**原因:** `profiles/linux-rhel9` の `compiler.version=11` と実際の GCC バージョンが異なる  
**対処:** `profiles/linux-rhel9` の `compiler.version` を実際のバージョンに合わせてください：

```bash
gcc --version  # バージョン確認
```
