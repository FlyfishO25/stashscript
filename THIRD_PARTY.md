# Third-party attribution and snapshots

These files are third-party works by [your98k](https://github.com/your98k/Rule-Hub), not original FlyfishO25 code. All original author metadata, comments and embedded credits are retained. Source project states personal study/research and noncommercial use; the mirror does not grant a new license.

## Source snapshot

Retrieved 2026-12-26 from [Rule-Hub revision 614af83](https://github.com/your98k/Rule-Hub/tree/614af83e96a90a0cc722880ef4d6272475b42e64).

| File | Upstream version | Original source | Upstream SHA-256 | Mirror SHA-256 |
| --- | --- | --- | --- | --- |
| `DiDi.stoverride` | 2.0.0 | [Stash/DiDi.stoverride](https://github.com/your98k/Rule-Hub/blob/614af83e96a90a0cc722880ef4d6272475b42e64/Stash/DiDi.stoverride) | `29d27e0af49a9c222569b4e25285e4e7837cd276bc8dd00b95cef86d1ae6bb21` | `e6ba37b7aefa309bfa5b29c25a6da97daa0827bf679550ddf795ce26700dfaa6` |
| `MeituanWaimai.stoverride` | 1.2.0 | [Stash/MeituanWaimai.stoverride](https://github.com/your98k/Rule-Hub/blob/614af83e96a90a0cc722880ef4d6272475b42e64/Stash/MeituanWaimai.stoverride) | `f4635cd1e0e6299131cecc88ed3af3b28314db886be1bc6d66e692e40d1f7c50` | `f4635cd1e0e6299131cecc88ed3af3b28314db886be1bc6d66e692e40d1f7c50` |
| `TaoBao.stoverride` | 2.0.0 | [Stash/TaoBao.stoverride](https://github.com/your98k/Rule-Hub/blob/614af83e96a90a0cc722880ef4d6272475b42e64/Stash/TaoBao.stoverride) | `f90ff8c18766e4ab8d402b94009f2ad297d298eedb04e3514875a256fdc383e1` | `f90ff8c18766e4ab8d402b94009f2ad297d298eedb04e3514875a256fdc383e1` |
| `YouTube-ADBlock-Enhanced.stoverride` | 1.3.4 | [Stash/YouTube-ADBlock-Enhanced.stoverride](https://github.com/your98k/Rule-Hub/blob/614af83e96a90a0cc722880ef4d6272475b42e64/Stash/YouTube-ADBlock-Enhanced.stoverride) | `33a8250fdf7c78802362b53bdb27c9015f51063a57e2bab7974055d81b90ea5d` | `33a8250fdf7c78802362b53bdb27c9015f51063a57e2bab7974055d81b90ea5d` |
| `js/didi-extra.js` | snapshot | [Script/didi-extra.js](https://github.com/your98k/Rule-Hub/blob/614af83e96a90a0cc722880ef4d6272475b42e64/Script/didi-extra.js) | `354a67d385ecbbdf9a3d9ae0e7cc06dce7514aa80aa4ab73fc84a7857c808c86` | `354a67d385ecbbdf9a3d9ae0e7cc06dce7514aa80aa4ab73fc84a7857c808c86` |

## Mirror changes

- Only the DiDi script-provider URL was changed to the reviewed copy at `js/didi-extra.js` on this repository’s main branch. All other override bytes and the JS are unchanged.
- Icons remain the original display-only external URLs. Taobao and YouTube icons credit [lige47/QuanX-icon-rule](https://github.com/lige47/QuanX-icon-rule); DiDi icon credits [sooyaaabo/IconLibrary](https://github.com/sooyaaabo/IconLibrary); Meituan icon credits Rule-Hub.
- YouTube’s five JS payloads are inline (no remote executable script provider). Do not enable an older YouTube override at the same time.

## Review scope

YAML and mock JSON were parsed, regex patterns and jq expressions were checked against synthetic inputs, and all JS payloads passed syntax checks. No real-device testing was performed. The scripts still use MitM, and some rules may interfere with payment, ride, order, or ad flows. DiDi’s optional risky gateway/legacy trip switches are off by default; optional YouTube translation makes Google requests. Meituan forces a plaintext HTTP fallback and blocks broad IP ranges. Disable an override if normal service is affected.

This is a reviewed snapshot, not a guarantee of continued safety. The repository main branch remains mutable; review any future changes before syncing.

## 京东 / JingDong snapshot (2026-12-26)

Original override is [your98k / Rule-Hub JingDong v3.1.1](https://github.com/your98k/Rule-Hub/blob/614af83e96a90a0cc722880ef4d6272475b42e64/Stash/JingDong.stoverride). All author metadata and credits are preserved. The only changes are three remote provider URLs redirected to the mirror under `js/` on main. Source SHA-256: `7adb16f0580c34f1ec29584b1c67d0d422f654469a4e919bbaf495272425a15b`; mirror SHA-256: `a40c4a359f097c063cc1279eae7ecefd0d11c48a6ee5d3c2d1e358c54081aa5e`.

| Vendored file | Original script (credit) | SHA-256 |
| --- | --- | --- |
| `js/JingDongPure.js` | [your98k/Rule-Hub](https://github.com/your98k/Rule-Hub/blob/614af83e96a90a0cc722880ef4d6272475b42e64/Script/JingDongPure.js) | `e3c02301e55938abdbd4a180646972befa2fbd36e54be2863dfde4bda948f689` |
| `js/jd_price_notify.js` | [mw418/Loon](https://github.com/mw418/Loon/blob/main/script/jd_price.js) | `4265f76ce4466ce52b8b6c3fa7d037a17ce9a63fc5030ebf1dc879c2a707be43` |
| `js/jd_price_embed.js` | [wf021325/qx](https://github.com/wf021325/qx/blob/master/js/jd_price.js) | `d6d03a94e85607a4355d9bc0eaed16319cf5872f79e6dc6e4d668fa6d1578ecb` |

The price scripts retain their original attribution to githubdulong, wf021325, mw418 and referenced contributors. The inlined JD ad-cleaner is identical to the downloaded JS. Price comparison captures and stores the Manmanbuy request body/device ID, then sends product and associated lookup credentials to Manmanbuy services. The embedded price comparison and credential capture are enabled by default; disable them in Stash if only using ad blocking. The notification variant can log the identifier; avoid sharing script logs. No live credentials, HTTP traffic or app were used in this review. JavaScript syntax, mock JSON and YAML checked locally; no real-device validation.
