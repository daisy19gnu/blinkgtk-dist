# blinkgtk-dist — BlinkGTK Binary Distribution

BlinkGTK の公開バイナリ配布リポジトリです。配布物は本リポジトリの **[Releases](https://github.com/daisy19gnu/blinkgtk-dist/releases)** に置かれます。ソースコードは配布しません。

This is the public binary distribution repository for BlinkGTK. All artifacts are published under **[Releases](https://github.com/daisy19gnu/blinkgtk-dist/releases)**. Source code is not distributed.

> **各リリースの「Source code (zip / tar.gz)」について**: これは GitHub がすべてのリリースに自動生成するアーカイブで、**本配布リポジトリ (README・INSTALL 等) のスナップショットであり、BlinkGTK エンジンのソースコードではありません**。実際の配布物は各リリースに添付されたパッケージ(`.rpm` / `.tar.gz` / `.tar.bz2` / `.deb`)です。
>
> **About "Source code (zip / tar.gz)" on each release**: this is an archive GitHub auto-generates for every release. It is a **snapshot of this distribution repository (README, INSTALL, etc.) — not the BlinkGTK engine source code**. The actual distributables are the packages (`.rpm` / `.tar.gz` / `.tar.bz2` / `.deb`) attached to each release.

- プロジェクトサイト / Project site: <https://blinkgtk.org/>
- 連絡先 / Contact: `contact@blinkgtk.org`

## バージョン表記について / About version numbers

パッケージ名やパス中の **`0.1`(例: `libblinkgtk-0.1.so.0`、`/usr/share/doc/blinkgtk-0.1/`)は API バージョン**です。GTK4 の `gtk-4.0` や WebKitGTK の `webkitgtk-6.0` と同じ規約で、**製品バージョン(v1.1.0 等)とは独立**しており、API/ABI に互換性のない変更が入るときにのみ変わります。

The **`0.1` in package names and paths (e.g. `libblinkgtk-0.1.so.0`, `/usr/share/doc/blinkgtk-0.1/`) is the API version** — the same convention as GTK4's `gtk-4.0` and WebKitGTK's `webkitgtk-6.0`. It is **independent of the product version** (v1.1.0 etc.) and only changes on incompatible API/ABI revisions.

### v1.2.2-build4 / build5 の同梱ヘッダにあった `Since: 1.2.3` について（v1.2.2-build6 で解消）

v1.2.2-build4 / build5 の devel パッケージに同梱した `blink_gtk.h` に、
**存在しない版 `1.2.3` を指す `Since:` が入っています。** 対象は次の 4 つです。

```
blink_gtk_init()               v1.2.2-build5 で利用できます (正しくは Since: 1.2.2)
blink_web_view_get_gpu_mode()  v1.2.2-build5 で利用できます (正しくは Since: 1.2.2)
blink_gtk_init_with_sandbox()  まだ出していません
blink_gtk_sandbox_init()       まだ出していません
```

`1.2.3` という版はありません。**v1.2.2-build6 で書き直しました。**build4 / build5 をお使いの場合のみ該当し、動作には影響しません。

In the devel package of v1.2.2-build4 / build5, `blink_gtk.h` carries
`Since: 1.2.3` — **a version that does not exist.** The first two functions
above are available in v1.2.2-build5 (they should read `Since: 1.2.2`); the
sandbox functions are not released yet. This will be corrected in the next
release. It does not affect behaviour.

## パッケージの選び方 / Choosing a package

| 環境 / Your system | 選ぶもの / Pick |
|---|---|
| Fedora 45 (x86_64) | `blinkgtk-bin-<ver>.fc45.x86_64.rpm`(開発するなら `-devel`、Python/GJS なら `-gir` も。v1.2.3-build1 から) |
| Fedora 44 (x86_64) | tarball `blinkgtk-<ver>-linux-x86_64.tar.gz` (v1.2.8-build5 から / from v1.2.8-build5)。RPM は v1.2.3 まで / the RPM is available up to v1.2.3 |
| Debian 13・Ubuntu 26.04 LTS 以降 / Debian 13, Ubuntu 26.04 LTS or later (amd64) | `libblinkgtk-0.1-0_<ver>-1_amd64.deb`(開発するなら `-dev`、Python/GJS なら `gir1.2-blinkgtk-0.1_<ver>-1_amd64.deb` も / also `-dev` for development and `gir1.2-…` for Python or GJS)。glibc 2.39 以上 / glibc 2.39 or later |
| その他の Linux / Other Linux (glibc 2.39+, x86_64) | `blinkgtk-<ver>-linux-x86_64.tar.gz` または / or `.tar.bz2`(同一内容 / identical contents) |

v1.2.8-build5 から配布物は 1 種類です。v1.2.8-build4 で名前に `+deb13` の付く DEB を入れた方は、新しい DEB をそのまま上から入れて更新できます。
From v1.2.8-build5 there is one set of files. If you installed a v1.2.8-build4 DEB with `+deb13` in the name, install the new DEB over it to update.

各バージョンの**内容物一覧**は [`manifests/`](./manifests/) を参照してください(実パッケージから自動生成)。
See [`manifests/`](./manifests/) for **per-version package manifests** (auto-generated from the actual packages).

## インストール / Installation

詳細は [INSTALL-ja.md](./INSTALL-ja.md) / [INSTALL-en.md](./INSTALL-en.md) を参照。概要 / Quick start:

```sh
# Fedora 45: dnf リポジトリを登録すると dnf upgrade で追随できる (v1.2.4-build1 から blinkgtk-release で登録)
# Fedora 45: register the dnf repository, then dnf upgrade keeps you current (from v1.2.4-build1, via blinkgtk-release)
# 以前 curl で置いた .repo の方も、この 1 行を 1 回だけ実行してください。Fedora 44 は v1.2.3 に留まります
# If you placed the .repo with curl before, run this line once. Fedora 44 stays on v1.2.3
sudo dnf install https://blinkgtk.org/repo/fedora/blinkgtk-release.noarch.rpm
sudo dnf install blinkgtk-bin

# RPM を個別に / individual RPM (blinkgtk-release も一緒に / together with blinkgtk-release)
sudo dnf install ./blinkgtk-release-*.noarch.rpm ./blinkgtk-bin-<ver>.fc45.x86_64.rpm

# DEB (Debian 13・Ubuntu 26.04 LTS 以降 / or later)
sudo apt install ./libblinkgtk-0.1-0_<ver>-1_amd64.deb

# tarball (ルートに展開 / extract to root)
sudo tar -C / -xzf blinkgtk-<ver>-linux-x86_64.tar.gz --no-same-owner --keep-directory-symlink && sudo ldconfig
```

## Windows (BlinkGTK for Windows)

BlinkGTK-Windows が作成している Windows 版です。v1.2.3-build3 から、Linux 版と同じ版数の付け方です (同じ版数なら同じ Chromium)。いまの最新は v1.2.8-build3 (Chromium 159.0.8154.58) で、portable ZIP のほかにインストーラ (ユーザー単位、管理者権限は不要) もあります。
Windows 10 (64bit) 以降の x64 が対象で、確認したのは Windows 11 Pro (build 26300) です。既定の描画経路は software (試験段階の GPU の経路もあります) で、コード署名はまだありません。
The Windows build, produced by BlinkGTK-Windows. From v1.2.3-build3 it uses the same version numbering as the Linux build (the same version means the same Chromium). The latest is v1.2.8-build3 (Chromium 159.0.8154.58); besides the portable ZIP, an installer (per-user, no administrator rights needed) is available. It targets x64 Windows 10 (64-bit) or later and was verified on Windows 11 Pro (build 26300). The default rendering path is software (an experimental GPU path is available), and the package is not code-signed yet.

| 版 / Version | 日付 / Date | Chromium | ファイル / Files |
|---|---|---|---|
| **v1.2.8-build3-windows** | 2026-12-14 | 159.0.8154.58 | [portable ZIP](https://github.com/daisy19gnu/blinkgtk-dist/releases/download/v1.2.8-build3-windows/blinkgtk-1.2.8-build3-windows-x64.zip) · [installer](https://github.com/daisy19gnu/blinkgtk-dist/releases/download/v1.2.8-build3-windows/blinkgtk-1.2.8-build3-windows-x64-setup.exe) · [devel ZIP](https://github.com/daisy19gnu/blinkgtk-dist/releases/download/v1.2.8-build3-windows/blinkgtk-devel-1.2.8-build3-windows-x64.zip) · [SHA256SUMS](https://github.com/daisy19gnu/blinkgtk-dist/releases/download/v1.2.8-build3-windows/SHA256SUMS) |
| **v1.2.8-build2-windows** | 2026-12-11 | 159.0.8154.58 | [portable ZIP](https://github.com/daisy19gnu/blinkgtk-dist/releases/download/v1.2.8-build2-windows/blinkgtk-1.2.8-build2-windows-x64.zip) · [installer](https://github.com/daisy19gnu/blinkgtk-dist/releases/download/v1.2.8-build2-windows/blinkgtk-1.2.8-build2-windows-x64-setup.exe) · [devel ZIP](https://github.com/daisy19gnu/blinkgtk-dist/releases/download/v1.2.8-build2-windows/blinkgtk-devel-1.2.8-build2-windows-x64.zip) · [SHA256SUMS](https://github.com/daisy19gnu/blinkgtk-dist/releases/download/v1.2.8-build2-windows/SHA256SUMS) |
| **v1.2.7-build1-windows** | 2026-11-20 | 158.0.8127.36 | [portable ZIP](https://github.com/daisy19gnu/blinkgtk-dist/releases/download/v1.2.7-build1-windows/blinkgtk-1.2.7-build1-windows-x64.zip) · [installer](https://github.com/daisy19gnu/blinkgtk-dist/releases/download/v1.2.7-build1-windows/blinkgtk-1.2.7-build1-windows-x64-setup.exe) · [devel ZIP](https://github.com/daisy19gnu/blinkgtk-dist/releases/download/v1.2.7-build1-windows/blinkgtk-devel-1.2.7-build1-windows-x64.zip) · [SHA256SUMS](https://github.com/daisy19gnu/blinkgtk-dist/releases/download/v1.2.7-build1-windows/SHA256SUMS) |
| **v1.2.6-build4-windows** | 2026-11-07 | 157.0.8103.38 | [portable ZIP](https://github.com/daisy19gnu/blinkgtk-dist/releases/download/v1.2.6-build4-windows/blinkgtk-1.2.6-build4-windows-x64.zip) · [devel ZIP](https://github.com/daisy19gnu/blinkgtk-dist/releases/download/v1.2.6-build4-windows/blinkgtk-devel-1.2.6-build4-windows-x64.zip) · [SHA256SUMS](https://github.com/daisy19gnu/blinkgtk-dist/releases/download/v1.2.6-build4-windows/SHA256SUMS) |
| **v1.2.5-build5-windows** | 2026-11-02 | 156.0.8078.79 | [portable ZIP](https://github.com/daisy19gnu/blinkgtk-dist/releases/download/v1.2.5-build5-windows/blinkgtk-1.2.5-build5-windows-x64.zip) · [devel ZIP](https://github.com/daisy19gnu/blinkgtk-dist/releases/download/v1.2.5-build5-windows/blinkgtk-devel-1.2.5-build5-windows-x64.zip) · [SHA256SUMS](https://github.com/daisy19gnu/blinkgtk-dist/releases/download/v1.2.5-build5-windows/SHA256SUMS) |
| v1.2.5-build3-windows | 2026-10-30 | 156.0.8078.73 | [portable ZIP](https://github.com/daisy19gnu/blinkgtk-dist/releases/download/v1.2.5-build3-windows/blinkgtk-1.2.5-build3-windows-x64.zip) · [devel ZIP](https://github.com/daisy19gnu/blinkgtk-dist/releases/download/v1.2.5-build3-windows/blinkgtk-devel-1.2.5-build3-windows-x64.zip) · [SHA256SUMS](https://github.com/daisy19gnu/blinkgtk-dist/releases/download/v1.2.5-build3-windows/SHA256SUMS) |
| v1.2.5-build2-windows | 2026-10-27 | 156.0.8078.47 | [portable ZIP](https://github.com/daisy19gnu/blinkgtk-dist/releases/download/v1.2.5-build2-windows/blinkgtk-1.2.5-build2-windows-x64.zip) · [devel ZIP](https://github.com/daisy19gnu/blinkgtk-dist/releases/download/v1.2.5-build2-windows/blinkgtk-devel-1.2.5-build2-windows-x64.zip) · [SHA256SUMS](https://github.com/daisy19gnu/blinkgtk-dist/releases/download/v1.2.5-build2-windows/SHA256SUMS) |
| v1.2.5-build1-windows | 2026-10-23 | 156.0.8078.47 | [portable ZIP](https://github.com/daisy19gnu/blinkgtk-dist/releases/download/v1.2.5-build1-windows/blinkgtk-1.2.5-build1-windows-x64.zip) · [devel ZIP](https://github.com/daisy19gnu/blinkgtk-dist/releases/download/v1.2.5-build1-windows/blinkgtk-devel-1.2.5-build1-windows-x64.zip) · [SHA256SUMS](https://github.com/daisy19gnu/blinkgtk-dist/releases/download/v1.2.5-build1-windows/SHA256SUMS) |
| v1.2.4-build4-windows | 2026-10-18 | 155.0.8059.39 | [portable ZIP](https://github.com/daisy19gnu/blinkgtk-dist/releases/download/v1.2.4-build4-windows/blinkgtk-1.2.4-build4-windows-x64.zip) · [devel ZIP](https://github.com/daisy19gnu/blinkgtk-dist/releases/download/v1.2.4-build4-windows/blinkgtk-devel-1.2.4-build4-windows-x64.zip) · [SHA256SUMS](https://github.com/daisy19gnu/blinkgtk-dist/releases/download/v1.2.4-build4-windows/SHA256SUMS) |
| v1.2.4-build2-windows | 2026-10-11 | 155.0.8059.39 | [portable ZIP](https://github.com/daisy19gnu/blinkgtk-dist/releases/download/v1.2.4-build2-windows/blinkgtk-1.2.4-build2-windows-x64.zip) · [devel ZIP](https://github.com/daisy19gnu/blinkgtk-dist/releases/download/v1.2.4-build2-windows/blinkgtk-devel-1.2.4-build2-windows-x64.zip) · [SHA256SUMS](https://github.com/daisy19gnu/blinkgtk-dist/releases/download/v1.2.4-build2-windows/SHA256SUMS) |
| v1.2.3-build4-windows | 2026-09-29 | 154.0.8037.57 | [portable ZIP](https://github.com/daisy19gnu/blinkgtk-dist/releases/download/v1.2.3-build4-windows/blinkgtk-1.2.3-build4-windows-x64.zip) · [devel ZIP](https://github.com/daisy19gnu/blinkgtk-dist/releases/download/v1.2.3-build4-windows/blinkgtk-devel-1.2.3-build4-windows-x64.zip) · [SHA256SUMS](https://github.com/daisy19gnu/blinkgtk-dist/releases/download/v1.2.3-build4-windows/SHA256SUMS) |
| v1.2.3-build3-windows | 2026-09-28 | 154.0.8037.57 | [portable ZIP](https://github.com/daisy19gnu/blinkgtk-dist/releases/download/v1.2.3-build3-windows/blinkgtk-1.2.3-build3-windows-x64.zip) · [devel ZIP](https://github.com/daisy19gnu/blinkgtk-dist/releases/download/v1.2.3-build3-windows/blinkgtk-devel-1.2.3-build3-windows-x64.zip) · [SHA256SUMS](https://github.com/daisy19gnu/blinkgtk-dist/releases/download/v1.2.3-build3-windows/SHA256SUMS) |
| v1.2.1-build3-windows | 2026-09-24 | 152.0.7977.64 | [portable ZIP](https://github.com/daisy19gnu/blinkgtk-dist/releases/download/v1.2.1-build3-windows/blinkgtk-1.2.1-build3-windows-x64.zip) · [devel ZIP](https://github.com/daisy19gnu/blinkgtk-dist/releases/download/v1.2.1-build3-windows/blinkgtk-devel-1.2.1-build3-windows-x64.zip) · [SHA256SUMS](https://github.com/daisy19gnu/blinkgtk-dist/releases/download/v1.2.1-build3-windows/SHA256SUMS) |

はじめかた / Getting started: [日本語](https://blinkgtk.org/docs/windows-getting-started-ja.html) · [English](https://blinkgtk.org/docs/windows-getting-started-en.html)

## 検証 / Verification

各 Release の `SHA256SUMS` と照合してください / Verify against `SHA256SUMS` in each Release:

```sh
sha256sum -c SHA256SUMS --ignore-missing
```

RPM は GPG 署名済みです。公開鍵は本リポジトリの [`BlinkGTK-GPG-KEY.asc`](./BlinkGTK-GPG-KEY.asc) です:

RPMs are GPG-signed. The public key is [`BlinkGTK-GPG-KEY.asc`](./BlinkGTK-GPG-KEY.asc) in this repository:

```sh
sudo rpm --import BlinkGTK-GPG-KEY.asc
rpm --checksig blinkgtk-bin-<ver>.fc45.x86_64.rpm    # 'digests signatures OK' を確認
```

## 計測につかう道具 / Measurement tools

[`tools/multiview-host/`](./tools/multiview-host) に、**WebView を N 個作って同じ URL を読ませるホスト**を置いています。配布 SDK だけで組めます (C 言語、依存は BlinkGTK と GTK4 のみ)。view 数を増やしたときのコストを他のエンジンと比べる用途を想定しています。

- `--views N` / `--url URL` / `--seconds T`
- `--profile-per-view` — view ごとに別の profile と cache を使う (v1.2.2-build6 以降)
- `--fresh-profiles` — 起動前に profile を消す。**毎回まっさらから測る**
- `--cache-bust` — 各 view の URL に `?blinkgtk_view=<i>` を足す

名前付き profile は HTTP キャッシュをディスクに置くため、`--fresh-profiles` を付けないと 2 回目以降は温まった状態から始まります。

A host that creates N WebViews and loads the same URL in each is provided under [`tools/multiview-host/`](./tools/multiview-host). It builds against the distributed SDK alone (C, depending only on BlinkGTK and GTK4), and is intended for comparing the cost of adding views against other engines. A named profile keeps its HTTP cache on disk, so without `--fresh-profiles` the second and later runs start warm.

## 不具合報告・質問 / Reporting problems

配布パッケージの不具合や質問は、本リポジトリの **[Issues](https://github.com/daisy19gnu/blinkgtk-dist/issues)** にご報告ください(テンプレートがあります)。報告前に [`INSTALL-ja.md`](./INSTALL-ja.md) のトラブルシューティングもご確認ください。詳しくは [`SUPPORT.md`](./SUPPORT.md)。

Report problems or ask questions via **[Issues](https://github.com/daisy19gnu/blinkgtk-dist/issues)** (templates provided). Please also check the troubleshooting section of [`INSTALL-en.md`](./INSTALL-en.md) first. See [`SUPPORT.md`](./SUPPORT.md).

> 本配布物は無保証です。Issue への対応はベストエフォートで、商用サポートではありません(反映を保証しません)。 / Packages are provided as-is; issue handling is best-effort and not commercial support.
>
> 商用サポート・受託開発のご相談は <https://blinkgtk.com/> へ。 / For commercial support or custom development, see <https://blinkgtk.com/>.
>
> BlinkGTK は上流 Chromium に追従します。Web の描画・互換性に関する挙動は上流 Chromium と共通のことが多く、原因が上流にある場合は BlinkGTK 側で修正できないことがあります。 / BlinkGTK tracks upstream Chromium; web rendering/compatibility behavior is often shared with upstream, and some issues originate upstream and cannot be fixed in BlinkGTK.

## バージョン一覧 / Versions

| バージョン / Version | 日付 / Date | Chromium | 累計DL※ / Downloads※ | 概要 / Summary |
|---|---|---|---:|---|
| **v1.2.8-build5**（最新 / current） | 2026-12-27 | 159.0.8154.112 | 0 | Chromium 159.0.8154.112 に更新し、Chromium のセキュリティ修正 252 件を取り込みました。配布物は 1 種類になり、RPM は Fedora 45、DEB は Debian 13・Ubuntu 26.04 LTS 以降、tarball はそれらと Fedora 44 などで使えます (glibc 2.39 以上)。日本語などを含むメッセージが届かない問題と、ウィンドウを閉じるとき・終了するときの異常終了を直し、ページの一部だけが変わるときの CPU を減らしました。アプリを作り直す必要はありません / Updated to Chromium 159.0.8154.112 with 252 Chromium security fixes. There is now one set of files: the RPM for Fedora 45, the DEB for Debian 13 or later and Ubuntu 26.04 LTS or later, and a tarball that also runs on Fedora 44 and others (glibc 2.39 or later). Messages with non-ASCII text such as Japanese now reach the application, crashes when closing a window or exiting are fixed, and pages where only a small part changes use less CPU. You do not need to rebuild your application |
| v1.2.8-build4 | 2026-12-14 | 159.0.8154.58 | 42 | ページの一部が変わるとき、画面 (Wayland のコンポジタ) に知らせる範囲が 256 ピクセルの区画全体に広がっていたのを直しました。コンポジタが描き直す量が 1.2.7 と同じに戻ります。画面に出る内容は変わりません。アプリを作り直す必要はありません。2026-12-22 に Debian・Ubuntu 向けの配布物 (名前に `debian13`・`+deb13`) を足しました / When part of a page changes, the area reported to the Wayland compositor is no longer the whole 256-pixel tile, so the compositor redraws as much as with 1.2.7. What appears on the screen does not change. You do not need to rebuild your application. On 2026-12-22, files for Debian and Ubuntu (with `debian13` or `+deb13` in the name) were added |
| v1.2.8-build3 | 2026-12-11 | 159.0.8154.58 | 29 | EGL で 2 つ以上のビューを使うとき、各ビューにそのビューの中身が出るように直しました。ビューを閉じたときや、実行中に描画経路を切り替えたときに他のビューが止まる問題も直しました。build2 で失敗にしていた EGL の複数ビューの撮影は、撮ろうとしたビューの画像で成功します。アプリを作り直す必要はありません / With two or more views on EGL, each view now shows its own contents. Other views no longer stop when a view is closed or the render path is switched at run time. Captures with two or more views on EGL, which build2 returned as failures, now succeed with the requested view. You do not need to rebuild your application |
| v1.2.8-build2 | 2026-12-10 | 159.0.8154.58 | 25 | 撮影の要求を重ねたとき、前の要求に失敗が届くようにしました。EGL で 2 つ以上のビューを使う間は撮影を失敗で返します。EGL で 2 つ以上のビューを使うと画面に別のビューの中身が出る問題は次のビルドで直します (それまでは software でお使いください)。アプリを作り直す必要はありません / Overlapping capture requests now report failure for the earlier request. With two or more views on EGL, captures now fail. The window showing another view's contents with two or more views on EGL will be fixed in the next build (use software mode until then). You do not need to rebuild your application |
| v1.2.8-build1 | 2026-12-09 | 159.0.8154.58 | 23 | Chromium 159 へ更新し、上流のセキュリティ修正 (Chromium 159 の 273 件と、158.0.8127.107 の 229 件) を取り込みました。アクセシビリティ・右クリックメニューの API と、読み込みの進み具合の通知を足しました。コンテンツ保護のコピー禁止と、他のアプリとのコピー・貼り付けを直しました。アプリを作り直す必要はありません / Updated to Chromium 159 with upstream security fixes (273 in Chromium 159 and 229 in 158.0.8127.107). Adds accessibility and context-menu APIs and load-progress notifications. Fixes copy blocking under content protection and copy and paste with other applications. You do not need to rebuild your application |
| v1.2.7-build5 | 2026-11-25 | 158.0.8127.88 | 51 | Chromium 158.0.8127.88 に更新し、Chromium のセキュリティ修正 1 件 (Critical、CVE-2026-134401) を取り込みました。修正はリリースに入っています。使い方と公開 API は build4 と同じなので、アプリを作り直す必要はありません / Updated to Chromium 158.0.8127.88 with 1 Chromium security fix (Critical, CVE-2026-134401). The fix is included in this release. Usage and the public API are the same as build4, so you do not need to rebuild your application. |
| v1.2.7-build4 | 2026-11-24 | 158.0.8127.36 | 20 | `blink_web_view_open_devtools()` を呼ぶとアプリが異常終了していたのを直しました。指定したポートでリモートデバッグの口が開き、ブラウザの開発者ツールから表示中のページに接続できます (この機械の中 `127.0.0.1` からの接続だけを受け付けます)。`/json/version` の `Browser` は `Chrome/158.0.8127.36` を返します。公開 API は変わりません / Calling `blink_web_view_open_devtools()` no longer crashes the application. The remote debugging port opens on the requested port, and you can connect to the displayed page from a browser's developer tools (only connections from this machine, `127.0.0.1`, are accepted). `/json/version` now reports `Chrome/158.0.8127.36` in `Browser`. The public API is unchanged. |
| v1.2.7-build3 | 2026-11-23 | 158.0.8127.36 | 12 | バッジ・端末内の音声認識・Web アプリのインストールの API を呼ぶページが止まる・異常終了する問題を修正しました。クライアント証明書を任意で求めるサイトが開け、ページ内でドラッグした後もクリックが届きます。ページを離れる前の確認 (`beforeunload`) がハンドラに `BLINK_JS_DIALOG_BEFORE_UNLOAD` で届くようになり、種類を見ずに `TRUE` を返すハンドラは見直しが要ります。送る言語は `--lang` か `LC_ALL`・`LC_MESSAGES`・`LANG` から決まります / Pages that call the badge, on-device speech recognition or web app install APIs no longer stop or crash. Sites that optionally ask for a client certificate now open, and clicks reach the page after a drag inside it. The leave-page confirmation (`beforeunload`) now reaches the handler as `BLINK_JS_DIALOG_BEFORE_UNLOAD`; handlers that return `TRUE` without checking the type need a change. The language sent to servers now comes from `--lang` or `LC_ALL`, `LC_MESSAGES` and `LANG`. |
| v1.2.7-build2 | 2026-11-22 | 158.0.8127.36 | 22 | 拡大率 1 の画面でソフトウェア描画を使うとき、古い画面やページの入っていない画面を出さないようにしました。使っていなかった X11 向けのコードを外しました。公開 API は変わりません / On scale-1 displays with software rendering, old screens and screens without the page are no longer shown. Unused X11 code was removed. The public API is unchanged. |
| v1.2.7-build1 | 2026-11-19 | 158.0.8127.36 | 26 | Chromium 158 へ更新し、上流のセキュリティ修正 204 件を取り込みました。software の既定経路では、変わった範囲を更新範囲として渡します。アプリの CPU 時間が下がるとは確認されていません / Updated to Chromium 158 with 204 upstream security fixes. On the default software path, changed areas are passed as update regions. An application CPU-time reduction has not been demonstrated. |
| v1.2.6-build4 | 2026-11-07 | 157.0.8103.38 | 51 | メモリの取扱いの修正を行いました。Chromium は build1〜build3 と同じで、使い方の変更はありません / Fixed how memory is handled. Chromium is the same as build1 to build3; nothing changes in how you use BlinkGTK. |
| v1.2.6-build3 | 2026-11-06 | 157.0.8103.38 | 19 | メモリの取扱いの修正を行いました。Chromium は build1・build2 と同じで、使い方の変更はありません / Fixed how memory is handled. Chromium is the same as build1 and build2; nothing changes in how you use BlinkGTK. |
| v1.2.6-build2 | 2026-11-05 | 157.0.8103.38 | 30 | メモリの取扱いの修正を行いました。Chromium は build1 と同じで、使い方の変更はありません / Fixed how memory is handled. Chromium is the same as build1; nothing changes in how you use BlinkGTK. |
| v1.2.6-build1 | 2026-11-04 | 157.0.8103.38 | 19 | Chromium 157 に更新しました。縦書きで、ルビの付いた字の下線・傍線がルビと重ならなくなり、つないだ形の絵文字が 1 つの絵文字として表示され、`text-decoration-inset` が使えます。縦書きの行を最後まで埋める上流の修正を取り込み、起動の短縮を入れ直しました (頁の読み込みの完了が約 0.3 秒早い)。 / Updated to Chromium 157. In vertical text, underlines on ruby-annotated text no longer overlap the ruby, joined emoji render as a single emoji, and `text-decoration-inset` works. Includes the upstream fix that keeps vertical lines filled, and restores the startup optimization (pages finish loading about 0.3 s sooner). |
| v1.2.5-build5 | 2026-11-01 | 156.0.8078.79 | 53 | ページがファイルを選ぶ API (`showOpenFilePicker()` など) を呼ぶとアプリが異常終了する問題 (build2〜build4) を修正しました。File System Access で、ホームの設定のディレクトリなどの開いてはいけない場所を止めるようにしました (build4 の FileSystem の 4 件の CVE はこの版から有効)。起動の短縮の 1 つを外したため、起動は少し遅くなります。 / Fixed a crash of the application when a page calls the file picker APIs such as `showOpenFilePicker()` (build2 to build4). File System Access now stops sensitive locations such as configuration directories in your home directory (the four FileSystem CVE fixes of build4 take effect from this build). One startup improvement was removed, so startup is slightly slower. |
| **v1.2.5-build4** | 2026-11-01 | 156.0.8078.79 | 23 | Chromium 156.0.8078.79 に更新し、セキュリティ修正 21 件 (Critical 1 件・High 19 件・Medium 1 件) を取り込みました。うち FileSystem の 4 件は、build4 では BlinkGTK に届いておらず、build5 から有効です。使い方の変更はありません。CVE の一覧はリリースノートにあります。 / Updated to Chromium 156.0.8078.79 with 21 security fixes (1 Critical, 19 High, 1 Medium). The four FileSystem fixes did not reach BlinkGTK in build4 and take effect from build5. No changes in how you use BlinkGTK. The CVE list is in the release notes. |
| **v1.2.5-build3** | 2026-10-29 | 156.0.8078.73 | 43 | Chromium 156.0.8078.73 に更新し、上流のセキュリティ修正を取り込みました。 / Updated to Chromium 156.0.8078.73 with upstream security fixes. |
| **v1.2.5-build2** | 2026-10-27 | 156.0.8078.47 | 57 | 頁の配色 (light / dark)・フォームの部品・スクロールバーが GTK のテーマの明暗に合い、アプリの実行中にテーマを切り替えると頁も切り替わります (以前の動きには `BLINKGTK_FOLLOW_GTK_THEME=0`)。起動を短くしました。 / The page color scheme (light / dark), form controls and scrollbars follow the GTK theme, including switches while the app runs (`BLINKGTK_FOLLOW_GTK_THEME=0` keeps the previous behavior). Startup is faster. |
| **v1.2.5-build1** | 2026-10-22 | 156.0.8078.47 | 50 | レンダリングエンジンを Chromium 156 に更新しました。Python (PyGObject) から使えるようになりました。起動用のコマンド `blinkgtk-run` を同梱しています (`blinkgtk-run python3 app.py` の形で実行)。`set_user_agent()` が `load_uri()` で開いた頁と `reload()` にも反映され、拡大率は倍率 (1.0 = 100%) として扱われ、読み込みが終わると `is-loading` が False に戻ります。 / Updated to Chromium 156. BlinkGTK can now be used from Python (PyGObject); the launcher `blinkgtk-run` is included (run as `blinkgtk-run python3 app.py`). `set_user_agent()` now also applies to pages opened with `load_uri()` and to `reload()`, the zoom level is treated as a factor (1.0 = 100%), and `is-loading` returns to False when loading finishes. |
| **v1.2.4-build4** | 2026-10-14 | 155.0.8059.39 | 45 | 頁を移った後に本文をクリックするとアプリが異常終了することがある問題 と、支援技術を有効にして頁を移るとアプリが応答しなくなることがある問題 を修正しました。同梱の INSTALL・README の DEB のファイル名の誤りも修正しました。それ以外は build3 と同じです。 / Fixed a crash when clicking the page after a navigation and an issue where the app could stop responding when navigating with accessibility enabled. The DEB file names in the bundled INSTALL and README are also corrected. Otherwise the same as build3. |
| **v1.2.4-build3** | 2026-10-14 | 155.0.8059.39 | 26 | 1 行に収まる割注を組めるようになりました (`-blinkgtk-warichu: auto`、書き方は試験段階)。software の非同期の撮影で、静止した頁が 2 秒で時間切れになるのにファイルが残る問題、EGL の撮影で赤と青が入れ替わる問題、白い背景の頁で描画経路の切替が必ず元に戻る問題を修正しました。非同期の撮影は、software では、ほとんどの場合、要求した時点の画面を返します。組み込み AI の API は「使えない」と答えます。 / Inline cutting notes (warichu) that fit on one line can now be set (`-blinkgtk-warichu: auto`; the syntax is experimental). Fixed: static-page captures (software async) that timed out after 2 seconds but left a file, swapped red and blue in EGL captures, and render path switches that always rolled back on white pages. The async capture on the software path now, in most cases, returns the screen at the time of the request. The built-in AI APIs report that they are unavailable. |
| **v1.2.4-build2** | 2026-10-11 | 155.0.8059.39 | 47 | 新しい版の案内 (`BLINKGTK_UPDATE_CHECK=1` か `blink_gtk_set_update_check(TRUE)`、既定はオフ) が、版の一覧の応答の大きさ (934,807 バイト) で必ず失敗していた問題を修正しました (受け取りの上限 256 KB → 4 MiB)。案内を有効にしていない場合は build1 と動作は変わりません。 / Fixed the update notice (`BLINKGTK_UPDATE_CHECK=1` or `blink_gtk_set_update_check(TRUE)`, off by default), which always failed because the release list response (934,807 bytes) exceeded the 256 KB receive limit; the limit is now 4 MiB. With the notice disabled (the default), behavior is the same as build1. |
| **v1.2.4-build1** | 2026-10-07 | 155.0.8059.39 | 100 | レンダリングエンジンを Chromium 155 に更新しました。ルビの後の行が上にずれる不具合の上流の修正が入り、縦書きの行末のぶら下げが既定で有効です。拡大率 1 の画面では、ソフトウェアの描画で撮影の要求と読み出しを省き、CPU の使用率が下がります。RPM は Fedora 45 以降向けだけになりました (Fedora 44 は v1.2.3 まで)。 / Updated to Chromium 155. Includes the upstream fix for lines after ruby shifting up; hanging punctuation at the line end in vertical text is enabled by default. On a scale-1 display software rendering no longer issues capture requests and readback, which lowers CPU usage. RPMs are now for Fedora 45 or later only (Fedora 44 up to v1.2.3). |
| **v1.2.3-build4** | 2026-09-28 | 154.0.8037.57 | 172 | software の描画で画素のコピーを省き、拡大率 2 でアニメーションが約 24% 多く回るようになりました。load_html の base_uri が反映されない問題、支援技術のバスが応答しないと最初の描画が約 25 秒遅れる問題、許可の保存を UI スレッドで読む問題、ibus でビューを閉じるときの警告を修正しています / Software rendering no longer copies every frame, so animations run about 24% more often at scale 2. Also fixes load_html not applying base_uri, a first paint delayed by about 25 seconds when the accessibility bus does not respond, stored permissions being read on the UI thread, and GTK warnings with ibus when a view is closed |
| **v1.2.3-build3** | 2026-09-26 | 154.0.8037.57 | 96 | 独自スキーム (`ebook://` など) で配った 5 MB 以上の音声を `<audio>` で開くと、アプリのウィンドウごと応答しなくなる問題を直しました。長い朗読音声もそのまま再生・シークできます。公開 API は変わりません / Opening audio of 5 MB or more served over a custom scheme (such as `ebook://`) with `<audio>` no longer makes the whole application window stop responding. Long narration audio can be played and seeked as is. The public API is unchanged |
| **v1.2.3-build2** | 2026-09-25 | 154.0.8037.57 | 107 | ページを PDF ファイルに書き出せるようになりました (`blink_web_view_print_to_pdf_with_options()`)。ダウンロードの保存、リンク先と新しいウィンドウの開き方の判断、カメラとマイク、HTTP 認証への応答、許可の決定を覚える口、既定のフォントと最小文字サイズの指定も加わりました。swiftshader モードで画面に何も出なかった問題も直しています (外部利用者のご報告)。実行時に CUPS のライブラリ (`libcups.so.2`) が要ります。`/usr/bin/blinkgtk-simple-browser` は `/usr/bin/blinkgtk-browser` になりました。 / Pages can now be written to PDF files. Saving downloads, deciding where links and new windows open, the camera and microphone, answering HTTP authentication, remembering permission decisions, and choosing default fonts and a minimum font size are added. swiftshader mode showing nothing on screen is fixed (reported by an external user). The CUPS library (`libcups.so.2`) is now required at run time. `/usr/bin/blinkgtk-simple-browser` is now `/usr/bin/blinkgtk-browser`. |
| **v1.2.3-build1** | 2026-09-24 | 154.0.8037.57 | 95 | レンダリングエンジンを Chromium 154 に更新しました。`blink_web_view_set_javascript_enabled(FALSE)` などの設定がページに反映されるようになりました（1.2.2 までは値を覚えるだけで、`FALSE` にしてもスクリプトは実行されていました）。画像と localStorage の無効化、既定の文字サイズも効きます。既定の文字コードはまだ効きません。入力メソッドは GTK の選択に従います（1.2.2 の動作は `BLINKGTK_IM_MODULE=ibus`）。独自スキームの MIME の引数と `fetch()`、パッケージ版でのリソースの自動検出も直しました（外部利用者のご報告）。Fedora 45 向けの RPM（.fc45）も用意しています。 / Updated to Chromium 154. Settings such as `blink_web_view_set_javascript_enabled(FALSE)` now take effect (up to 1.2.2 the value was only stored and scripts still ran). Turning off images and localStorage, and the default font size, also work; the default encoding does not yet. The input method follows GTK's choice (`BLINKGTK_IM_MODULE=ibus` restores 1.2.2). Custom-scheme MIME parameters and `fetch()`, and resource detection in packaged builds, are fixed (reported by an external user). Fedora 45 RPMs (.fc45) are also provided. |
| v1.2.2-build6 | 2026-09-19 | 153.0.8010.36 | 119 | WebView ごとに別の profile と cache を使えるようになりました（`blink_web_view_new_with_profile()`）。これまで 1 プロセスの全 WebView が profile と cache を共有しており、同じ URL を複数の view で開くと 2 つ目以降はキャッシュに当たるため、**実際の読み込みは 1 回しか起きません**でした。view を増やしたときのコストを測る用途では、そのままでは測れません（外部利用者のご報告）。名前付き profile は HTTP キャッシュを `profiles/<name>/Cache` に置きます（既定の view はメモリ上のまま）。**キャッシュは終了後も残る**ので、毎回まっさらから始めたい場合は profile ディレクトリを消してから起動してください。あわせて `permission-request` シグナルの種別名が 13 種から 40 種になり、これまで `"unknown"` で届いていた 27 種（`screen-wake-lock` / `local-fonts` / `persistent-storage` など）を見分けられます。 / Each WebView can now have its own profile and cache (`blink_web_view_new_with_profile()`). Until now every WebView in a process shared one profile and cache, so opening the same URL in several views served all but the first from that cache and **only one load actually happened** — which made it impossible to measure what an additional view costs (reported by an external user). A named profile keeps its HTTP cache on disk at `profiles/<name>/Cache`; views from `blink_web_view_new()` keep an in-memory cache. **The cache survives shutdown**, so remove the profile directory first when a run must start cold. The `permission-request` signal now names 40 kinds instead of 13, so the 27 that used to arrive as `"unknown"` (`screen-wake-lock`, `local-fonts`, `persistent-storage` and others) can be told apart. |
| v1.2.2-build5 | 2026-09-14 | 153.0.8010.36 | 87 | 描画経路を API から選べるようになりました（`blink_gtk_set_gpu_mode()` を `blink_gtk_init()` の前に呼びます）。これまで `blink_web_view_new_with_gpu_mode()` で EGL を指定しても経路は切り替わらず、環境変数 `BLINKGTK_GPU_MODE` を併用していない場合は CPU ピクセル経路で動いていました（外部利用者のご報告）。描画経路はエンジンの初期化中に 確定し、GPU プロセスへ渡す起動フラグもそこで決まるため、WebView を作る時点ではもう 変えられません。起動ログはどちらの場合も EGL と表示するので、指定が効いているかを外から 確かめる手段もありませんでした。`blink_web_view_get_gpu_mode()` は初期化の後、実際に 動いている経路を返します。 / The rendering path can now be chosen from the API (call `blink_gtk_set_gpu_mode()` before `blink_gtk_init()`). Asking for EGL through `blink_web_view_new_with_gpu_mode()` did not change the path, so applications that did not also set `BLINKGTK_GPU_MODE` were running on the CPU pixel path (reported by an external user). The rendering path is settled during engine initialisation, together with the startup flags handed to the GPU process, so it can no longer be changed by the time a WebView is created. The startup log named EGL in both cases, so there was no way to tell from outside whether the request had taken effect. `blink_web_view_get_gpu_mode()` now reports the path actually in use after initialisation. |
| v1.2.2-build4 | 2026-09-13 | 153.0.8010.36 | 80 | Virtio GPU を使う環境（仮想機械など）で、GPU 描画（`BLINKGTK_GPU_MODE=egl`）の画面が最初から最後まで白いままになる問題を解消しました（外部利用者のご報告）。エンジンは「この画面は空だ」と判定するために描かれた画像を CPU 側から読んでいますが、この種の GPU では描画が機械の外側で行われるため読み取り側には何も見えず、中身はあるのに空と判定していました。動きのないページほど当たりやすく、開いたまま白が続きます。あわせて、スクリーンリーダなどの支援技術を**後から起動しても読み上げが効く**ようになりました。これまではアプリの起動時点で支援技術が動いている必要がありました。 / Fixed a problem where the EGL path (`BLINKGTK_GPU_MODE=egl`) stayed blank from start to finish on systems using a Virtio GPU, such as virtual machines (reported by an external user). The engine reads the drawn image from the CPU side to decide whether a frame is empty, but on this kind of GPU the drawing happens outside the machine, so that read sees nothing and frames that did have content were judged empty. Pages without animation were the most affected, staying blank for as long as they were open. Assistive technology started after the application now reaches the content as well; previously a screen reader had to be running before launch.  |
| v1.2.2-build3 | 2026-09-11 | 153.0.8010.36 | 86 | ページの読み込みが終わる前に窓を閉じると落ちる問題を解消しました。本を開いた直後に閉じる、といった普通の操作で当たっていました（外部利用者のご報告）。利用者側の回避（閉じる前に完了を待つ）はもう要りません。あわせて、画面に出たかどうかを compositor に問い合わせる診断を追加しました。「中身が空だった」と「中身はあったが画面に出なかった」を区別できます。`BLINKGTK_GX_LOG=1` のときだけ記録し、既定では描画も表示判定も変わりません。 / Closing the window before a page finished loading no longer crashes. Opening a book and closing it right away — an ordinary action — triggered it (reported by an external user). The workaround (waiting for the load to finish before closing) is no longer needed. This build also adds a diagnostic that asks the compositor whether a frame reached the screen, distinguishing "the content was empty" from "the content was there but never displayed". It is printed only with `BLINKGTK_GX_LOG=1`; nothing changes by default. |
| v1.2.2-build2 | 2026-09-10 | 153.0.8010.36 | 100 | 同梱していたリリースノートの誤りを訂正しました。build1 の記述で「前版の回避を取り除いた」としていましたが取り除いておらず、この版でも入ったままです。**プログラムの中身は build1 と同じ**で、組版の結果は変わりません（版数を名乗る文字列だけが 1.2.2-build2 になります）。誤りは利用者 (EPUB リーダーの開発者) からの照会で判明しました。 / Corrects an error in the release notes shipped with build1, which said our previous workaround had been removed; it had not, and it is still present. **The program is otherwise identical to build1** and typeset output does not change; only the reported version string becomes 1.2.2-build2. The error was found through an enquiry from a user (an EPUB reader developer). |
| v1.2.2-build1 | 2026-09-10 | 153.0.8010.36 | 48 | レンダリングエンジンを Chromium 153 に更新しました。縦組みで閉じ括弧が行末に来ると行が途中で切れる現象が直ります（35 文字入る行に 17 文字しか入らず、`text-align: justify` が残りを引き伸ばすため字間が倍に開いていました）。13 通りの設定のうち 8 通りで起きていたものがすべて解消します。横組みでは起きません。当方から上流へ報告し（crbug 542686223）Chromium 側で修正されたものです。同梱のデモが `--version` に応じるようになり、不具合を報告するときに版を一意に示せます。測ったのは 1 行に入る文字数で、段組みの列末に残る余地は測っていません。 / Updated to Chromium 153. In vertical writing, lines no longer break half-way when a closing bracket falls at the line end (a line with room for 35 characters held only 17, and `text-align: justify` then doubled the inter-character advance). Of 13 configurations, 8 exhibited it and all are now fixed; it does not occur in horizontal writing. We reported it upstream (crbug 542686223) and Chromium fixed it. The bundled demo now answers `--version`, so a problem report can identify the build exactly. |
| v1.2.1-build3 | 2026-09-08 | 152.0.7977.64 | 74 | 不具合を報告するときに、どの版で起きたかが実行時に分かるようになりました（`blink_gtk_get_version_full()` が `1.2.1-build3` を返します）。同じ版でも build が違えば挙動が違うことがあり、これまではパッケージ名でしか判別できませんでした。画面が出ないときの配送ログが、実際に呼んだ操作と Wayland の buffer 識別子を記すようになり、測定を打ち切る枚数も伸ばせます（`BLINKGTK_DELIVER_LOG_MAX` / `BLINKGTK_CONTENT_PROBE_MAX`）。描画経路のライブ切替に EGL が加わりました（`BLINKGTK_GPU_MODE=egl` で起動した場合のみ）。 / The build number is now available at run time when reporting a problem (`blink_gtk_get_version_full()` returns `1.2.1-build3`). Behaviour can differ between builds of one version, and until now only the package file name identified a build. The frame-delivery log records the operation actually performed and the Wayland buffer id, and the measurement caps can be raised (`BLINKGTK_DELIVER_LOG_MAX` / `BLINKGTK_CONTENT_PROBE_MAX`). Live render-path switching now covers the EGL path (only when started with `BLINKGTK_GPU_MODE=egl`). |
| v1.2.1-build2 | 2026-08-30 | 152.0.7977.64 | 188 | GPU が使用できない環境でも、フォールバックによりソフトウェア描画で表示されるようになりました（ドライバが無い、仮想環境で GPU が見えない場合など）。描画データが 5 秒間届かなければ切り替わり、理由を標準エラー出力に記します。GPU が使える環境では切り替わりません。あわせて、画面を撮影した画像で赤と青が入れ替わることがある問題を修正しました（8 枚中 4 枚 → 0 枚）。 / Where the GPU path is unavailable (no driver, no GPU inside a virtual machine, and so on), BlinkGTK now falls back to software rendering and keeps drawing; it switches when no frame arrives within five seconds and writes the reason to standard error. It does not switch on machines where the GPU path works. Captured screenshots no longer come out with red and blue exchanged (four of eight images before, none now). |
| v1.2.1-build1 | 2026-08-27 | 152.0.7977.64 | 74 | レンダリングエンジンを Chromium 152 に更新しました。縦組みで、閉じ括弧が行末に来ると行が途中までしか埋まらない現象（34 文字入る行に 17 文字）が直り、段組みでも列が最後の 1 行を次の列へ送らなくなります。`direction: rtl` との併用時の行格子も保たれます。**組版の結果が変わります。** パッケージの宙吊り symlink も修正（RPM は 12 版、DEB はリソース 6 本が Debian に無い場所を指していました）。 / Updated to Chromium 152. In vertical writing, lines no longer break half-way when a closing bracket falls at the line end (a line with room for 34 characters held only 17), and columns now fill to capacity. The line grid is preserved with `direction: rtl`. **Typeset output changes.** Dangling symlinks in the packages are also fixed (12 releases in the RPM; in the DEB, six resources pointed at a path that does not exist on Debian). |
| v1.2.0-build9 | 2026-08-16 | 151.0.7922.108 | 87 | 描画経路を再起動なしで切り替えられるようになりました（BlinkShift 公開 API。切替は数百ミリ秒、失敗時は自動で元へ）。GtkApplication と正しく併用できる `blink_gtk_application_run()` と提示ポリシー API を追加、大きなユーザースクリプトが届かない問題も解消。 / Render paths can now be switched live without restarting (BlinkShift public API — a few hundred ms, automatic rollback on failure). Adds `blink_gtk_application_run()` for correct GtkApplication integration and a presentation-policy API; fixes large user scripts never reaching the renderer. |
| v1.2.0-build8 | 2026-08-12 | 151.0.7922.108 | 31 | セキュリティ点検の結果を反映しました。**サイトごとのプロセス分離が既定で有効**になり（メモリ使用量が増えることがあります）、sandbox の可否判定を実測に変更、状態を問い合わせる API を追加しました。 / Applied the results of a security review: per-site process isolation is now on by default (which can increase memory use), sandbox availability is measured rather than inferred, and a new API reports the sandbox state. |
| v1.2.0-build7 | 2026-08-12 | 151.0.7922.108 | 25 | 開発用パッケージが同梱するヘッダの版数を是正しました（build1〜6 は 1 版前を名乗っていました）。実行時 API は当初から正しく、影響はコンパイル時のマクロのみです。実行部分は build6 と同一です。 / Corrected the version macros in the header shipped with the development package; build1-6 claimed the previous release. The runtime API was always correct, so only compile-time macros were affected. The runtime is identical to build6. |
| v1.2.0-build6 | 2026-08-11 | 151.0.7922.108 | 24 | Chromium 151 系の最新安定版に更新しました。ウィンドウ操作と入力の経路の不具合が直り、登録したユーザースクリプトがページ本文より先に走ります。 / Updated to the latest stable in the Chromium 151 series. Fixes defects in the window and input paths; user scripts now run before the page's own scripts. |
| **v1.2.0-build5** | 2026-08-10 | 151.0.7922.71 | 26 | 欧文の分綴 (`hyphens: auto`) が効くようになりました。52 言語の辞書を同梱。終了処理と診断出力も整理しています。 / Western hyphenation (`hyphens: auto`) now works, with dictionaries for 52 languages. Shutdown and diagnostic output also tidied up. |
| **v1.2.0-build4** | 2026-08-08 | 151.0.7922.71 | 34 | `dnf` でインストールと更新ができるようになりました。動き続けるページ (Canvas・CSS アニメーション・動画) が静止しません。 / Install and update with `dnf`. Continuously animating pages no longer freeze. |
| v1.2.0-build2 | 2026-08-03 | 151.0.7922.71 | 52 | 版が正しく名乗られるように (`navigator.userAgent`)。縦書き版面の実測値を JavaScript から読めます。 / Correct version in `navigator.userAgent`; vertical-writing metrics readable from JavaScript. |
| v1.2.0-build1 | 2026-08-01 | 151.0.7922.71 | 58 | Chromium 151 へ更新。圏点を付けても行送りが太らず、ルビのはみ出しが指定どおりに効きます。 / Chromium 151. Emphasis marks no longer inflate line height; ruby overhang behaves as specified. |
| v1.1.0-build6 | 2026-07-29 | 150.0.7871.46 | 187 | 同梱ドキュメントを全面是正し、記載と実装の一致を機械検査する仕組みを導入しました。 / Bundled documentation overhauled, with mechanical checks that it matches the implementation. |

※ パッケージ (rpm / deb / tar.gz / tar.bz2) の取得数。SHA256SUMS・署名・公開鍵は含みません。公開後に添付を差し替えた版は、差し替える前の取得数も含みます。当プロジェクト自身の取得 (公開物の確認や試験のためのもの) は、記録しているものを差し引いています (2026-10 以降の分。それより前の分は記録が無く、差し引いていません)。
  Counts package downloads only (rpm / deb / tar.gz / tar.bz2); checksum, signature and key files are excluded. For versions whose files were replaced after release, downloads before the replacement are included. Downloads made by the project itself (to verify or test the published files) are subtracted where recorded (from 2026-10 onward; earlier ones were not recorded and are not subtracted).

> **累計ダウンロード数について / About the download counts**
> 2026-10-14 時点の GitHub Releases の集計値です。取り下げた版は一覧から
> 外しています。取り下げ版のうち 2026-08-16 に GitHub からリリースごと
> 削除した 5 件 (v1.2.0-build3 / v1.1.0-build2〜5) の実績 129 件は、削除時点の
> 記録に基づき blinkgtk.org / blinkgtk.com の累計表示へ恒久的に加算しています
> (パッケージ実体は当プロジェクトの保管庫に全数保存)。
>
> These are GitHub Releases counts. Withdrawn versions are omitted from this
> table. Five withdrawn releases (v1.2.0-build3, v1.1.0-build2..5) were removed
> from GitHub on 2026-08-16; their 129 recorded downloads are permanently
> included in the totals shown on blinkgtk.org / blinkgtk.com, and the package
> files themselves remain archived by the project.
