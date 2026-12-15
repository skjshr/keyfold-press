# Keyfold Press · Free

**Print a different QR card for every copy of a zine, game or album.** One A4 or US Letter sheet holds ten inserts. Use the links you've already issued. There's no account, remote URL checker or upload step.

[Open the tool](https://keyfold-press.pages.dev/)　·　[日本語版を使う](https://keyfold-press.pages.dev/ja/)　·　[Sample sheet](examples/sample-A4.pdf)

![A download card with a mountain illustration, a fallback URL and a QR code](sample.png)

## Print a first sheet

1. [Download the offline edition](https://github.com/skjshr/keyfold-press/releases/latest/download/Keyfold-Free.zip), extract the folder, then open `index.html` in Chrome or Edge. You can also run it directly on the website.
2. For individual URLs, try the ten lines in [sample-links.txt](examples/sample-links.txt). If your distributor gives you a single redemption page, choose **One URL + codes**, enter `https://example.com/claim` and paste [sample-codes.txt](examples/sample-codes.txt).
3. Enter a title. Print a **Test PDF** at actual size. The top line should measure 50 mm. Each finished card is 85 × 49 mm.
4. Clear the test data. Paste up to ten real entries, check the count and select **Save PDF + history**. Unzip the result and print the PDF once. Save the history privately for the next run.

### Which QR changes?

| What you have | What the reader sees |
| --- | --- |
| A separate link for each copy, such as an itch.io short key | A unique QR and the same URL printed underneath the title |
| One claim page and separate serials | One common QR with a different serial printed on each card |

HTTPS URLs can be up to 120 ASCII characters. Codes accept 1 to 32 printable ASCII characters without spaces. Blank lines and spaces around each entry are ignored. This tool checks for duplicate entries in a sheet. It does not issue keys, check whether they have been claimed, or follow redirects. Stick to one URL format per project.

**Don't share live keys in screenshots, bug reports or public repositories.** The history file contains hashes, but short codes may still be guessed. The sample links here point to example.com and grant no access.

## 同人誌・ゲーム・音源のDLカードを作る

ZIPを展開し、`ja/index.html`をPC版ChromeまたはEdgeで開きます。1行に1件ずつ個別URLを貼るか、共通の受取ページとシリアルを指定します。試し刷りで50mmの目盛りを確認し、本番は1部だけ印刷してください。無料版は1回10枚まで。履歴はその回だけの記録なので、印刷済みの範囲を別途控えてください。

[同人音楽のシリアル式カードを自作する手順](https://keyfold-press.pages.dev/dl-card/)　·　[How to print itch.io download keys](https://keyfold-press.pages.dev/itch-keys/)

## Inside the download

The two HTML files contain the interface, input checks and local PDF renderer. You can inspect them in a text editor. No build step, server, API key or background service is required. QR Code Generator by Kazuhiko Arase and fflate by Arjun Barrett are included under their MIT licenses. See the notices in the HTML files. QR Code is a registered trademark of DENSO WAVE INCORPORATED.

You can use the cards you make in commercial releases with artwork and links you have the right to distribute. Free edition for personal and studio use. The separate [Studio edition](https://keyfold-press.pages.dev/#studio-offer) adds custom banners, runs of up to 500 cards and checks against a saved history file. This repository contains only the free edition.
