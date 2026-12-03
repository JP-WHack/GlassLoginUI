# GlassLoginUI

> ライブカメラ映像を背景に透かす、SwiftUI の透明ログイン UI。

`Swift`&nbsp;&nbsp;`SwiftUI`&nbsp;&nbsp;`MIT`

───────────────

## Overview

リアルタイムのカメラプレビューを背景に使った、透明 UI のログイン画面。ぼかしたカメラ映像が UI 要素の背景として透けて見え、SwiftUI のマスク機能で切り抜かれる。SwiftUI と AVFoundation の組み合わせによる視覚表現の実装例。

## Features

- 端末のカメラ映像をリアルタイムに背景表示
- カメラ映像へのブラー効果
- マスクで切り抜いた透明なテキストフィールドとボタン
- AVFoundation によるカメラ権限の処理
- MVVM 構成（`StateObject`）

## Stack

| 項目 | 詳細 |
|------|------|
| 言語 | Swift 5.0 以上 |
| フレームワーク | SwiftUI / AVFoundation / Combine |
| 最小 OS | iOS 14.0 以上 |
| カメラ | AVCaptureSession |

## Setup

Xcode プロジェクトに `ContentView.swift` を取り込み、実機でビルドして実行する（シミュレーターではカメラプレビューは表示されない）。`Info.plist` に `NSCameraUsageDescription` を設定する。

```xml
<key>NSCameraUsageDescription</key>
<string>ログイン画面の背景にカメラプレビューを表示するために使用します</string>
```

## License

MIT License — 誰でも自由に利用・改変・再配布できる。詳細は [LICENSE](LICENSE) を参照。

───────────────

<sub>MIT License · JP-WHack</sub>
