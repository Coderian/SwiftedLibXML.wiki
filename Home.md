Welcome to the SwiftedLibXML wiki!
# 概要
LibXMLをswiftで使用するのを簡略化するためのクラス

## 作成した理由
* .xsdを使用して.xmlのチェックをしたかった。
* Swiftで使用しやすくしたかった。

## 今後の予定
1. xmlNodeでのXML作成

## 組み込み方法
SwiftedLibXMl-Bridging-Header.h,SwiftedLibXML.swiftをiosプロジェクトに追加
target/General/Linked Frameworks and Librariesにlibxml2.2tbdを追加
target/Build Settings/Serach Pathsに$SDKROOT/usr/include/libxml2を追加
project/Build Settings/Swift Compiler - Code Generation/Objective-C Bridging HeaderにSwiftedLibXML-Bridging-Header.hを追加

## 注意事項
* thread safeではありません。
* frameworkのプロジェクトですがfreamworkとしてのテストはされておりません。
### swift/ios関連のお仕事募集しております。m(_ _)m