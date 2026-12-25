# Fork 快照合集

Ian（ian-o19）57 個 fork 的程式碼快照，依分類 → 倉庫 → 上游整理。快照日期：2026-12-21（manual 於 2026-12-22 補入；Qure、-、wool_scripts、lige_icon 於 2026-12-23 補入；codeapp 於 2026-12-24 補入；freefall、dsh-Go 於 2026-12-25 補入）。

- 每個子目錄保留原倉庫的 LICENSE，授權以各子目錄為準。
- 這是手動快照，不會自動跟上游同步；上游更新時需重新快照。比對基準是下方與 `manifests/` 記錄的 commit 與 SHA-256。
- 體積較大的 14 個倉庫放在專屬倉庫 `fork-collection-<名稱>`，本倉庫只留指向說明。
- 推送工具限制：只能推送 UTF-8 文字檔（單次 16 MiB / 2,000 檔），二進位檔（圖片、.aar、字型等）無法經此通道推送；每個二進位檔的路徑、大小與 SHA-256 都記錄在 `manifests/`，完整內容仍在各自的 fork 倉庫。另外 GetSomeFries 有 2 個範例 JSON 因含疑似密鑰被推送通道攔截，未收入（路徑與雜湊在 manifests/GetSomeFries.json）。

## 代理客戶端與核心

| 倉庫 | 上游 | 快照 commit | 位置 |
|---|---|---|---|
| [sing-box](https://github.com/ian-o19/sing-box) | [SagerNet/sing-box](https://github.com/SagerNet/sing-box) | `bbfdc9d5c06c` | [sing-box/](./sing-box/) |
| [Everywhere](https://github.com/ian-o19/Everywhere) | [NodePassProject/Everywhere](https://github.com/NodePassProject/Everywhere) | `d90a2403e87d` | [Everywhere/](./Everywhere/) |
| [Anywhere](https://github.com/ian-o19/Anywhere) | [NodePassProject/Anywhere](https://github.com/NodePassProject/Anywhere) | `8b1ec05bc5e0` | [Anywhere/](./Anywhere/) |
| [anywhere-macos](https://github.com/ian-o19/anywhere-macos) | [NodePassProject/Anywhere-macOS](https://github.com/NodePassProject/Anywhere-macOS) | `791e97348986` | [anywhere-macos/](./anywhere-macos/) |
| [ClashMetaForAndroid](https://github.com/ian-o19/ClashMetaForAndroid) | [shunf4/ClashMetaForAndroid](https://github.com/shunf4/ClashMetaForAndroid) | `7c3480c6a229` | [ClashMetaForAndroid/](./ClashMetaForAndroid/) |
| [NekoBoxForAndroid](https://github.com/ian-o19/NekoBoxForAndroid) | [MatsuriDayo/NekoBoxForAndroid](https://github.com/MatsuriDayo/NekoBoxForAndroid) | `5768494d8ae3` | [NekoBoxForAndroid/](./NekoBoxForAndroid/) |
| [v2rayNG](https://github.com/ian-o19/v2rayNG) | [2dust/v2rayNG](https://github.com/2dust/v2rayNG) | `c149b06cdcc7` | [v2rayNG/](./v2rayNG/) |
| [v2flyNG](https://github.com/ian-o19/v2flyNG) | [2dust/v2flyNG](https://github.com/2dust/v2flyNG) | `cde84eb729f0` | [v2flyNG/](./v2flyNG/) |
| [AndroidLibXrayLite](https://github.com/ian-o19/AndroidLibXrayLite) | [2dust/AndroidLibXrayLite](https://github.com/2dust/AndroidLibXrayLite) | `2588aa7d8eb8` | [專屬倉庫](https://github.com/ian-o19/fork-collection-AndroidLibXrayLite) |
| [v2ray-core](https://github.com/ian-o19/v2ray-core) | [v2fly/v2ray-core](https://github.com/v2fly/v2ray-core) | `1d5839f89560` | [v2ray-core/](./v2ray-core/) |
| [surfboard](https://github.com/ian-o19/surfboard) | [getsurfboard/surfboard](https://github.com/getsurfboard/surfboard) | `4ad978c1fad5` | [surfboard/](./surfboard/) |
| [manual](https://github.com/ian-o19/manual) | [getsurfboard/manual](https://github.com/getsurfboard/manual) | `059ed60ad34e` | [manual/](./manual/) |

## 規則集

| 倉庫 | 上游 | 快照 commit | 位置 |
|---|---|---|---|
| [ai-proxy-rules](https://github.com/ian-o19/ai-proxy-rules) | [VPSDance/ai-proxy-rules](https://github.com/VPSDance/ai-proxy-rules) | `5b1d987cd0b6` | [ai-proxy-rules/](./ai-proxy-rules/) |
| [rules](https://github.com/ian-o19/rules) | [HotKids/Rules](https://github.com/HotKids/Rules) | `9eb0871e3e4c` | [專屬倉庫](https://github.com/ian-o19/fork-collection-rules) |
| [Rules-For-Quantumult-X](https://github.com/ian-o19/Rules-For-Quantumult-X) | [yeahwu/Rules-For-Quantumult-X](https://github.com/yeahwu/Rules-For-Quantumult-X) | `2857aed86a8c` | [專屬倉庫](https://github.com/ian-o19/fork-collection-Rules-For-Quantumult-X) |
| [ios_rule_script](https://github.com/ian-o19/ios_rule_script) | [blackmatrix7/ios_rule_script](https://github.com/blackmatrix7/ios_rule_script) | `0b6897dc17e0` | [專屬倉庫](https://github.com/ian-o19/fork-collection-ios_rule_script) |
| [Google-IP-Range](https://github.com/ian-o19/Google-IP-Range) | [yeahwu/Google-IP-Range](https://github.com/yeahwu/Google-IP-Range) | `caf703ddbd37` | [Google-IP-Range/](./Google-IP-Range/) |
| [ddgksf2013](https://github.com/ian-o19/ddgksf2013) | [ddgksf2013/ddgksf2013](https://github.com/ddgksf2013/ddgksf2013) | `dd96698b7c4c` | [ddgksf2013/](./ddgksf2013/) |
| [GeoCN](https://github.com/ian-o19/GeoCN) | [ljxi/GeoCN](https://github.com/ljxi/GeoCN) | `96ae0efc2897` | [GeoCN/](./GeoCN/) |
| [ProxyResource](https://github.com/ian-o19/ProxyResource) | [luestr/ProxyResource](https://github.com/luestr/ProxyResource) | `b7f70ce6ed20` | [專屬倉庫](https://github.com/ian-o19/fork-collection-ProxyResource) |

## 代理工具與腳本

| 倉庫 | 上游 | 快照 commit | 位置 |
|---|---|---|---|
| [subconverter](https://github.com/ian-o19/subconverter) | [tindy2013/subconverter](https://github.com/tindy2013/subconverter) | `a0d4eab28cb8` | [subconverter/](./subconverter/) |
| [v2ray-wss](https://github.com/ian-o19/v2ray-wss) | [yeahwu/v2ray-wss](https://github.com/yeahwu/v2ray-wss) | `9649a29986c4` | [v2ray-wss/](./v2ray-wss/) |
| [Blitz](https://github.com/ian-o19/Blitz) | [ReturnFI/Blitz](https://github.com/ReturnFI/Blitz) | `281afcc35121` | [Blitz/](./Blitz/) |
| [Script](https://github.com/ian-o19/Script) | [githubdulong/Script](https://github.com/githubdulong/Script) | `e4f002ae48fc` | [專屬倉庫](https://github.com/ian-o19/fork-collection-Script) |
| [argosbx](https://github.com/ian-o19/argosbx) | [yonggekkk/argosbx](https://github.com/yonggekkk/argosbx) | `5b36f3ff317a` | [argosbx/](./argosbx/) |
| [proxy-tools](https://github.com/ian-o19/proxy-tools) | [DustinWin/proxy-tools](https://github.com/DustinWin/proxy-tools) | `9f80e9987ef9` | [proxy-tools/](./proxy-tools/) |
| [Xray](https://github.com/ian-o19/Xray) | [233boy/Xray](https://github.com/233boy/Xray) | `66e04223735b` | [Xray/](./Xray/) |
| [iRingo](https://github.com/ian-o19/iRingo) | [NSRingo/iRingo](https://github.com/NSRingo/iRingo) | `838d8d252e53` | [iRingo/](./iRingo/) |
| [GetSomeFries](https://github.com/ian-o19/GetSomeFries) | [VirgilClyne/GetSomeFries](https://github.com/VirgilClyne/GetSomeFries) | `b4aa767bcbc4` | [GetSomeFries/](./GetSomeFries/) |
| [For-own-use](https://github.com/ian-o19/For-own-use) | [Tartarus2014/For-own-use](https://github.com/Tartarus2014/For-own-use) | `9899229f4f93` | [For-own-use/](./For-own-use/) |
| [uBlock](https://github.com/ian-o19/uBlock) | [gorhill/uBlock](https://github.com/gorhill/uBlock) | `5f4b98cf0e1e` | [專屬倉庫](https://github.com/ian-o19/fork-collection-uBlock) |
| [mini](https://github.com/ian-o19/mini) | [Orz-3/mini](https://github.com/Orz-3/mini) | `0e2bab71d8db` | [mini/](./mini/) |
| [Qure](https://github.com/ian-o19/Qure) | [Koolson/Qure](https://github.com/Koolson/Qure) | `4ec0bc969be9` | [Qure/](./Qure/) |
| [-](https://github.com/ian-o19/-) | [weigeshen/-](https://github.com/weigeshen/-) | `4e1161687a38` | [-/](./-/) |
| [wool_scripts](https://github.com/ian-o19/wool_scripts) | [fmz200/wool_scripts](https://github.com/fmz200/wool_scripts) | `4eb469822dfe` | [wool_scripts/](./wool_scripts/) |
| [lige_icon](https://github.com/ian-o19/lige_icon) | [lige47/lige_icon](https://github.com/lige47/lige_icon) | `935020a34e7a` | [lige_icon/](./lige_icon/) |

## AI 工具

| 倉庫 | 上游 | 快照 commit | 位置 |
|---|---|---|---|
| [siri-llm](https://github.com/ian-o19/siri-llm) | [SirilLM/siri-llm](https://github.com/SirilLM/siri-llm) | `b2ee15aa31bb` | [siri-llm/](./siri-llm/) |
| [muse-xkit](https://github.com/ian-o19/muse-xkit) | [Jonnyhlkw/muse-xkit](https://github.com/Jonnyhlkw/muse-xkit) | `72602c6dbecf` | [muse-xkit/](./muse-xkit/) |
| [gpt-engineer](https://github.com/ian-o19/gpt-engineer) | [AntonOsika/gpt-engineer](https://github.com/AntonOsika/gpt-engineer) | `a90fcd543eed` | [專屬倉庫](https://github.com/ian-o19/fork-collection-gpt-engineer) |
| [rea](https://github.com/ian-o19/rea) | [morluto/rea](https://github.com/morluto/rea) | `601641751783` | [專屬倉庫](https://github.com/ian-o19/fork-collection-rea) |
| [gemini-skills](https://github.com/ian-o19/gemini-skills) | [google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills) | `f4f25e3c8b55` | [gemini-skills/](./gemini-skills/) |
| [codeapp](https://github.com/ian-o19/codeapp) | [thebaselab/codeapp](https://github.com/thebaselab/codeapp) | `5033a0d3fad3` | [專屬倉庫](https://github.com/ian-o19/fork-collection-codeapp) |
| [freefall](https://github.com/ian-o19/freefall) | [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) | `6a7010af3c87` | [freefall/](./freefall/) |
| [dsh-Go](https://github.com/ian-o19/dsh-Go) | [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) | `9a2c6fe1f132` | [專屬倉庫](https://github.com/ian-o19/fork-collection-dsh-Go) |

## Awesome 清單

| 倉庫 | 上游 | 快照 commit | 位置 |
|---|---|---|---|
| [awesome-mac](https://github.com/ian-o19/awesome-mac) | [jaywcjlove/awesome-mac](https://github.com/jaywcjlove/awesome-mac) | `5e73a1bbd3cc` | [awesome-mac/](./awesome-mac/) |
| [awesome-compose](https://github.com/ian-o19/awesome-compose) | [docker/awesome-compose](https://github.com/docker/awesome-compose) | `2fee7d3e736c` | [專屬倉庫](https://github.com/ian-o19/fork-collection-awesome-compose) |
| [awesome-rust](https://github.com/ian-o19/awesome-rust) | [rust-unofficial/awesome-rust](https://github.com/rust-unofficial/awesome-rust) | `2500d8c97ded` | [awesome-rust/](./awesome-rust/) |
| [awesome-nodejs](https://github.com/ian-o19/awesome-nodejs) | [sindresorhus/awesome-nodejs](https://github.com/sindresorhus/awesome-nodejs) | `b8e1c0c38795` | [awesome-nodejs/](./awesome-nodejs/) |
| [Awesome-Hacking](https://github.com/ian-o19/Awesome-Hacking) | [Hack-with-Github/Awesome-Hacking](https://github.com/Hack-with-Github/Awesome-Hacking) | `440486fd08b0` | [Awesome-Hacking/](./Awesome-Hacking/) |
| [HelloGitHub](https://github.com/ian-o19/HelloGitHub) | [521xueweihan/HelloGitHub](https://github.com/521xueweihan/HelloGitHub) | `10518f58df8f` | [HelloGitHub/](./HelloGitHub/) |

## Android 與系統

| 倉庫 | 上游 | 快照 commit | 位置 |
|---|---|---|---|
| [Magisk](https://github.com/ian-o19/Magisk) | [topjohnwu/Magisk](https://github.com/topjohnwu/Magisk) | `5ac1a11142c4` | [Magisk/](./Magisk/) |
| [termux-app](https://github.com/ian-o19/termux-app) | [termux/termux-app](https://github.com/termux/termux-app) | `e61a5bec9cb0` | [termux-app/](./termux-app/) |

## 輸入法

| 倉庫 | 上游 | 快照 commit | 位置 |
|---|---|---|---|
| [lokey-frost-pack](https://github.com/ian-o19/lokey-frost-pack) | [Kianuni/lokey-frost-pack](https://github.com/Kianuni/lokey-frost-pack) | `23e7e278bbf5` | [lokey-frost-pack/](./lokey-frost-pack/) |
| [Lokey-Audit](https://github.com/ian-o19/Lokey-Audit) | [Kianuni/Lokey-Audit](https://github.com/Kianuni/Lokey-Audit) | `4d34816cc8bb` | [Lokey-Audit/](./Lokey-Audit/) |
| [rime-wanxiang](https://github.com/ian-o19/rime-wanxiang) | [amzxyz/rime-wanxiang](https://github.com/amzxyz/rime-wanxiang) | `9fbab29803e7` | [專屬倉庫](https://github.com/ian-o19/fork-collection-rime-wanxiang) |
| [wanxiang-ime](https://github.com/ian-o19/wanxiang-ime) | [amzxyz/wanxiang-ime](https://github.com/amzxyz/wanxiang-ime) | `c0b55e7312d7` | [專屬倉庫](https://github.com/ian-o19/fork-collection-wanxiang-ime) |

## 日曆與生活

| 倉庫 | 上游 | 快照 commit | 位置 |
|---|---|---|---|
| [chinese-days](https://github.com/ian-o19/chinese-days) | [vsme/chinese-days](https://github.com/vsme/chinese-days) | `a34a63c0277e` | [chinese-days/](./chinese-days/) |
