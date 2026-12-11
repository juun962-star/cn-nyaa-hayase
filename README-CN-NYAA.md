# Nyaa Chinese Mirror for Hayase

This is the Anitorrent pack with an additional independent Hayase torrent source:
**Nyaa (Chinese Mirror)**, searching `https://cn.nyaa.net`.

## Deploy to your GitHub repository

Upload the contents of this folder to the root of:
`https://github.com/juun962-star/cn-nyaa-hayase`

Keep the folder structure. In particular, the repository must contain:
- `hayase/index.json`
- `dist/cn-nyaa.js`

Then add this repository manifest URL in Hayase:
`https://raw.githubusercontent.com/juun962-star/cn-nyaa-hayase/main/hayase/index.json`

The Chinese mirror source uses the same RSS parser and torrent-result mapping as the original Nyaa source, but searches the all-anime category (`1_0`) so Chinese/non-English and English-translated anime categories are not intentionally excluded.

This is an implementation based on the supplied Anitorrent source. Live access and in-app Hayase behavior still need to be tested after deployment.
