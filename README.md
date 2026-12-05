# lupine-template-cv-starter

A CV written in Markdown: a web site, and an app for iOS, Android, macOS and Windows. Made with [Lupine.js](https://github.com/uuware/lupine.js) · [Live demo](https://uuware.github.io/lupine-template-cv-starter/)

<!-- screenshots macos=1 windows=2 web=/ ios=1,3 android=2,4 -->
<table>
  <tr><th>macOS</th><th>Windows</th><th>Web</th></tr>
  <tr><td><a href="apps/lupine-template-cv-starter/docs/macos-1-cv.png"><img src="apps/lupine-template-cv-starter/docs/macos-1-cv.png" width="253" alt="macOS"></a></td><td><a href="apps/lupine-template-cv-starter/docs/windows-2-experience.png"><img src="apps/lupine-template-cv-starter/docs/windows-2-experience.png" width="253" alt="Windows"></a></td><td><a href="apps/lupine-template-cv-starter/docs/web-1.png"><img src="apps/lupine-template-cv-starter/docs/web-1.png" width="253" alt="Web"></a></td></tr>
</table>
<table>
  <tr><th colspan="2">iOS</th><th colspan="2">Android</th></tr>
  <tr><td><a href="apps/lupine-template-cv-starter/docs/ios-1-cv.png"><img src="apps/lupine-template-cv-starter/docs/ios-1-cv.png" width="183" alt="iOS"></a></td><td><a href="apps/lupine-template-cv-starter/docs/ios-3-chinese.png"><img src="apps/lupine-template-cv-starter/docs/ios-3-chinese.png" width="183" alt="iOS"></a></td><td><a href="apps/lupine-template-cv-starter/docs/android-2-experience.png"><img src="apps/lupine-template-cv-starter/docs/android-2-experience.png" width="183" alt="Android"></a></td><td><a href="apps/lupine-template-cv-starter/docs/android-4-dark.png"><img src="apps/lupine-template-cv-starter/docs/android-4-dark.png" width="183" alt="Android"></a></td></tr>
</table>
<!-- /screenshots -->

## A new project from it

```bash
npx create-lupine@latest my-cv
# choose cv-starter
```

## Or this repository

```bash
npm install
cp .env-sample .env                                   # then fill in the keys (CRYPTO_KEY ...)
npm run dev                                           # the site, http://localhost:11080
npm run native -- macos   --app=lupine-template-cv-starter --run
npm run native -- ios     --app=lupine-template-cv-starter --run
npm run native -- android --app=lupine-template-cv-starter --run
npm run native -- windows --app=lupine-template-cv-starter --run
npm run native -- test macos --app=lupine-template-cv-starter            # its tests
```

Write your CV in `apps/lupine-template-cv-starter/app/markdown` (`en`, `zh`; the first page is `<lang>/index.md`, its `sidebar` lists the other parts). The apps for phones and desktops need their tools (Xcode, Android Studio, Visual Studio): `npx lupine-native doctor` tells what is missing. See [Getting started](https://uuware.github.io/lupine.js/en/native/started).

## GitHub Pages

`npm run build`, then `npm run cp-docs` copies the page to `docs/`; in the settings of the repository, Pages from the `docs` folder of the branch. In a repository of another name, rename the folder `apps/lupine-template-cv-starter/web/src/lupine-template-cv-starter` and the paths in its `index.tsx`, `index.html`, `404.html` and in `lupine.json`.

---

Powered by [Lupine.js](https://github.com/uuware/lupine.js). If you find it helpful, a star on [GitHub](https://github.com/uuware/lupine.js) is always appreciated ⭐️
