# Apple Gift Card Scanner

Turn an existing 16-character Apple gift card code into a framed image for the App Store camera. Display it full screen, save a PNG, or print a card. The browser draws the image locally using Canvas.

**Giving the card to someone else?** Use `XXXX-XXXX-XXXX-XXXX` to test the layout. Scanning a real code with your own account may redeem the gift.

## Quick start

1. Download [index.html](public/index.html) using GitHub’s **Download raw file** button and open it in a browser on your computer. You can also use a hosted copy.
2. The page follows your system’s light or dark appearance. The scan area always uses black lettering on white. No font installation or file selection is required.
3. Enter your code and choose **Generate**. Spaces and hyphens are ignored. Lowercase letters are converted to uppercase.
4. On your iPhone, open the **App Store** and tap your profile picture. Choose **Redeem Gift Card or Code → Use Camera** and keep the entire black frame in view.
5. Select **×** when finished. Keep exported images and printouts private because they contain the full code.

The HTML includes the Scancardium font. The browser loads it from memory without a separate request. A successful preview shows **Scancardium** below the image. If loading fails, the page displays an error instead of substituting a different typeface. Start with **Wide 4:1** to preserve the natural character width.

## If the camera does not recognize the code

Try **Full screen**, reduce glare, and switch between **Wide 4:1** and **Compact 3:1**. Camera recognition has not been verified on a physical iPhone. If scanning fails, [enter the code manually in the App Store](https://support.apple.com/en-us/118242).

This tool only formats existing codes. It cannot issue gift cards, check balances, validate codes, or redeem them.

## Privacy and offline use

- The page contains no analytics, third-party scripts, or code that sends your redemption code to a server. It does not save codes in cookies, local storage, or IndexedDB.
- A hosted visit sends a normal page request to the hosting provider. For offline use, download a trusted copy and disconnect before opening it. Redeeming the code on your iPhone still requires internet access.
- To inspect network activity, open the browser’s **Network** panel, reload the page, and generate an image using the sample code. Check for outgoing requests while generating and exporting a PNG.
- Clearing the page leaves any saved images, clipboard entries, and print jobs intact. Never commit a real code or a screenshot of one.

## Deploy with Cloudflare Pages

Connect this GitHub repository under **Workers & Pages → Create application → Pages → Import an existing Git repository**. Use the following settings and select **Save and Deploy**.

| Setting | Value |
| --- | --- |
| Production branch | `main` |
| Framework preset | None |
| Build command | `exit 0` |
| Build output directory | `public` |
| Root directory | Leave blank |
| Environment variables | None |

Only the contents of `public/` are published. Open the assigned Pages URL and test with the sample code. With automatic deployments enabled, pushes to `main` update the production site.

See the [Cloudflare Pages static HTML guide](https://developers.cloudflare.com/pages/framework-guides/deploy-anything/) and [Git integration guide](https://developers.cloudflare.com/pages/get-started/git-integration/).

## Credits

The embedded Scancardium typeface is by Apple. The [TTF file](https://github.com/diax7/redeem-apple-gift-cards-without-typing/blob/main/fonts/Scancardium_2.0.ttf) comes from a third-party repository. The font is not covered by any license granted by this project. Check applicable font permissions before redistribution.

The frame design draws on [equinux’s research into App Store camera recognition](https://blog.equinux.com/2017/07/cracking-the-code-behind-apples-app-store-promo-card-design/). This independent project is not affiliated with or endorsed by Apple.
