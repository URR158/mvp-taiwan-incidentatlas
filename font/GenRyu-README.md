# 主標題字型：源流明體

「臺灣事故宅地圖」主標題使用 ButTaiwan 的源流明體 GenRyuMin2 TW B（台灣繁體、700）。

- 官方專案：https://github.com/ButTaiwan/genryu-font
- 固定版本：030cd4fa3dd6b0607c5e7f35f13977a2e0a10522
- 原始檔：https://raw.githubusercontent.com/ButTaiwan/genryu-font/030cd4fa3dd6b0607c5e7f35f13977a2e0a10522/otf/TW/GenRyuMin2TW-B.otf
- 原始 OTF SHA-256：5e7d2c11cf9860c94ac7d1fba742329f6015f7042c736232e1e69eb8ab12d5da
- 授權：SIL Open Font License 1.1，保留於 GenRyu-LICENSE.txt；WOFF2 也保留原始字型的名稱與授權資訊。
- 網頁資產：GenRyuMin2TW-B-title.woff2，3644 bytes，只含主標題七字，避免載入整份 16 MB 字型。

以 FontTools 4.60.1（含 WOFF2/Brotli 支援）製作，可由原始檔重新封裝：

    python -m fontTools.subset GenRyuMin2TW-B.otf --text=臺灣事故宅地圖 --flavor=woff2 --name-IDs=* --output-file=GenRyuMin2TW-B-title.woff2

若未來更改主標題文字，需要重新產生子集。CSS 只套用在 .head h1。
