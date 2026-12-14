# المساهمة · Contributing

شكرًا لاهتمامك بـ«جمّع». المشروع ملفان فقط (`index.html` و`app.js`) بدون مكتبات ولا خطوة بناء، فأي تعديل يُجرَّب بفتح `index.html` في المتصفح مباشرة.

Thanks for helping with Jammi. The app is two files (`index.html` and `app.js`) with no dependencies and no build step: open `index.html` in a browser to test any change.

## Report a problem

- Open an issue using the **Bug report** template.
- Include your browser and version, the steps, what you expected, and what happened.
- Use synthetic or public sample images only. Never attach private documents.

## Suggest a feature

Open an issue using the **Feature request** template and describe the use case first. Features must keep the core promise: images are processed locally and never uploaded.

## Send a change

1. Fork the repository and create a branch.
2. Keep the app dependency-free: no external scripts, fonts, analytics, or network requests.
3. If you touch the PDF writer, open the output in at least two PDF readers.
4. Test in at least one Chromium browser and one of Firefox or Safari, including a mobile-width window.
5. Keep the interface right-to-left and the Arabic wording consistent with the existing text.
6. Open a pull request that explains what changed and how you tested it.

Good first contributions: translations, accessibility fixes, tests, and image-handling fixes. Look for issues labelled `good first issue`.

By contributing, you agree that your contribution is licensed under the MIT License.
