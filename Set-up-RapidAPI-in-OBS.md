# Use your RapidAPI key in OBS-Multi-RTMP

First follow [Get a RapidAPI key](Get-a-RapidAPI-key), steps 1–7, to subscribe to **TikTok LIVE Studio API Signer** and copy the key. The same signer is used by this plugin's **TikTok — LIVE Studio / Mobile** connections.

Install the [latest plugin release](https://github.com/Loukious/obs-multi-rtmp/releases/latest) for your OBS version. See the [installation instructions](https://github.com/Loukious/obs-multi-rtmp#readme); the plugin requires OBS **32.2.1 or newer**.

## TikTok as your main OBS stream

1. In OBS, open **Settings → Stream**.
2. Set **Streaming provider** to **TikTok** and choose **LIVE Studio / Mobile**.
3. Paste your key into the **RapidAPI key** field. Choose your desktop or Android client and configure the required TikTok login and stream details.
4. Click **Apply**, then **OK** to save and close Settings.

For TikTok login, use **Log in with QR code** after entering your key, or select an existing TikTok cookie file. You can then use OBS's normal **Start Streaming** control once your stream setup is complete.

## TikTok as an additional output

1. In OBS, open **Docks → Multiple output**.
2. Click **Add new target**, or edit the target you want to configure.
3. In the **Service** tab, set **Connect using** to **TikTok — LIVE Studio / Mobile**.
4. Paste your key into the **RapidAPI key** field. Choose the desktop or Android client and provide your TikTok login and stream details.
5. Click **OK** to save the target.

Use **Log in with QR code** or select a TikTok cookie file for this target. Once setup is complete, **Start** in the Multiple output dock starts that output.

## Check your key and subscription

The **RapidAPI quota** bar below the key displays usage after a signer response supplies it. **Unknown** before a response is normal. If authentication fails, confirm that the account/application owning the key has an active subscription to [TikTok LIVE Studio API Signer](https://rapidapi.com/Loukious/api/tiktok-live-studio-api-signer1).

**TikTok — Streamlabs** uses a Streamlabs token. Choose **LIVE Studio / Mobile** when following the RapidAPI instructions here.

The last three screenshots in [Get a RapidAPI key](Get-a-RapidAPI-key) show the separate TikTok Stream Key Generator app. Use the OBS paths above to configure this plugin.

See the [plugin's usage instructions](https://github.com/Loukious/obs-multi-rtmp#how-to-use-it) for complete login, topic, game, and layout setup. Keep your key and TikTok cookies private.
