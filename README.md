# PureShot

email tshiajan@gail.com

A photo editor for iPhone and Android that makes pictures look clean and true to
how your eye sees them - plus AdMob advertising built in, so the app can earn from
day one.

---

## What it does

- **Open any photo** from the phone gallery. The original is never touched - the
  app only saves a new copy.
- **11 looks (presets)**: Original, Clean, True Tone, Portrait, Golden, Cool,
  Vivid, Fade, Mono, Sepia, Night.
- **Manual controls**: brightness, contrast, shade (film fade), saturation,
  warmth, tint - each with a live preview.
- **Crop tools**: rotate left/right, flip, and centre-crop to 1:1, 4:5, 16:9
  or 9:16 (ready for Instagram, WhatsApp status, YouTube thumbnails).
- **Compare**: press and hold the photo to see the untouched original.
- **Save to gallery** in full resolution, or **share** straight to WhatsApp and
  the rest.

## How it earns money

All advertising is AdMob, and there are three placements, each with a different
job:

| Placement | Where it appears | Why it is there |
| --- | --- | --- |
| Banner | Bottom of the editor | Steady background income while people edit |
| Interstitial (full screen) | After every 3rd save or share | Highest volume, but capped so it never feels spammy |
| Rewarded video | Unlocks the Pro looks | The best earner - people choose to watch it because they get something |

The Pro looks (Golden, Vivid, Fade, Mono, Sepia, Night) stay locked until the
user watches one rewarded video. That single design choice usually earns several
times more than banners alone, and it gives you a natural place to sell a real
"Pro" upgrade later.

---

## Run it on your computer

You need **Node.js 18 or newer**, and the free **Expo Go / EAS** tooling.

```bash
npm install
npx expo install --fix     # lines up library versions with your Expo SDK
npx expo prebuild --clean  # generates the native iOS and Android projects
npx expo run:android       # or: npx expo run:ios
```

> **Important:** this app uses AdMob, which is a native module. It will **not**
> run inside the plain Expo Go app - you must use a development build
> (`npx expo run:android` / `npx expo run:ios`) or an EAS cloud build. That is
> normal for any app with real ads.

### Builds without a Mac

If you do not have a Mac, Expo can build the iPhone version in the cloud:

```bash
npm install -g eas-cli
eas login
eas build --platform all --profile production
```

Then `eas submit` uploads to the stores for you.

---

## Turn on your own ads (do this before publishing)

Right now every ad uses Google's **official test IDs**, so nothing is charged and
nothing is earned. That is deliberate - clicking your own live ads can get an
AdMob account banned.

1. Create a free account at <https://admob.google.com>.
2. Add two apps: one for Android, one for iOS (use the package name
   `com.pureshot.app`).
3. In each app create three ad units: **Banner**, **Interstitial**, **Rewarded**.
4. Paste the six IDs into `src/lib/adUnits.ts` and set `TEST_MODE = false`.
5. Put the two **app IDs** (they look like `ca-app-pub-XXXX~YYYY`) into
   `app.json` under the `react-native-google-mobile-ads` plugin.
6. Rebuild the app. Ads are now live.

### When will it actually pay?

Be realistic about this part:

- AdMob pays per **1,000 ad impressions** (eCPM). In South Africa a banner
  typically earns roughly R5-R20 per thousand impressions; interstitials and
  rewarded video earn more per view but are seen less often.
- You need **volume** to earn meaningfully. Roughly speaking, a few thousand
  daily active users is where an ad-only photo app starts paying a real
  monthly amount. Before that, expect pocket money, not income.
- AdMob pays out once your balance passes **$100** (about R1,800).
- The fastest way to grow is store optimisation: a strong icon, 6-8 good
  screenshots, and a description that mentions the outcomes people search for
  ("brighten dark photos", "remove yellow tint", "natural skin tones").

---

## Publish checklist

- [ ] Replace the app name and bundle/package IDs (`app.json`) with your own.
- [ ] Replace `assets/icon.png` (1024x1024) and `assets/adaptive-icon.png`.
- [ ] Take real screenshots on a phone for both stores.
- [ ] Write a short and full description for each store.
- [ ] Add a **privacy policy** page - both stores require one for an app that
      shows ads. It must say you use AdMob and that Google may collect an
      advertising ID.
- [ ] Google Play: one-off **$25** developer fee.
- [ ] Apple App Store: **$99 per year**.
- [ ] Apple requires a **Privacy Manifest / data disclosure** for ad SDKs - the
      Expo AdMob plugin handles the technical part, you just answer the store
      questionnaire honestly.

---

## What is not included yet

These are the honest gaps, in the order I would close them:

1. **Real sharpen / clarity.** The current "Clean" looks adjust tone and colour;
   true local-contrast sharpening needs a custom GPU shader. Worth adding next -
   it is the single most requested photo-app feature.
2. **Undo / redo history.** Every change is currently destructive once you press
   a crop button (though the original file on disk is never modified).
3. **Free-form crop** with draggable corners - only preset ratios are in place.
4. **A one-time "Remove Ads" purchase.** Banners annoy a slice of users; selling
   a R49-R79 unlock usually earns more per user than ads alone and is the natural
   next step after AdMob is stable.
5. **HEIC and RAW support** - iPhone photos in HEIC open fine on iOS, but if you
   see odd behaviour on very large RAW files, convert them first.

## Project layout

```
App.tsx                     app shell, starts the ad SDK
src/screens/EditorScreen.tsx  the whole editor screen
src/lib/matrix.ts           colour maths (brightness, contrast, warmth...)
src/lib/presets.ts          the 11 looks
src/lib/render.ts           full-resolution export
src/lib/ads.ts              ad loading, frequency caps, rewarded unlock
src/lib/adUnits.ts          <-- your AdMob IDs go here
src/components/             sliders, preset strip, tabs, banner
```
