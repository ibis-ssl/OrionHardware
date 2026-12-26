# OrionHardware

機体の詳細を確認するための参照用リポジトリです。ここでは設計を変更しません。基板の設計・修正は [KiCAD_Projects](https://github.com/ChikuwaRobo/KiCAD_Projects) で行い、必要に応じて参照用コピーを更新します。

[機構のSTEP](STEP/)・[部品表](BOM/)

OrionはRoboCup SSL ibisの第3世代機です。エンコーダーはV4（MT6835）です。

## 基板プロジェクト

2026-12-26 のローカル作業ツリーからコピーしました。基準は [3bfe141](https://github.com/ChikuwaRobo/KiCAD_Projects/tree/3bfe141a0a95e9b1ba1b23fd7b5256d96f2f5407) です。基板名のリンクからフォルダを開き、同名の `.kicad_pro` をKiCadで参照してください。

| 基板 | 設計元のフォルダ |
| --- | --- |
| [mother_orion_v5](PCB/mother_orion_v5/) | `Orion/Mother_Orion-main/` |
| [ORION_VV_driver_v4](PCB/ORION_VV_driver_v4/) | `Orion/ORION_VV_driver_v3/` |
| [ORION_sub_v3](PCB/ORION_sub_v3/) | `Orion/Orion_sub_board/` |
| [ORION_boost_v4](PCB/ORION_boost_v4/) | `Orion/ORION_boost_v3/` |
| [ORION_enc_v4](PCB/ORION_enc_v4/) | `Orion/ORION_enc_v4/` |

電源基板 ORION_boost_v4 はAtlas・Orion共通です。プロジェクト内のライブラリと3Dモデルを同梱しています。外部ライブラリや絶対パスを参照する部品は、環境によって3D表示が欠ける場合があります。

ORION_enc_v4.kicad_pro は設計元の未コミットの設定変更を含みます。

MainのIMU用3Dモデル `crow_imu.step` は設計元の参照先にファイルがないため、同梱していません。
