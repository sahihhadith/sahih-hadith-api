# نشر الـAPI

الملفات جاهزة تحت `api/v1/`. محتاج مستضيف ثابت (static host) بيرجّع الملفات زي ما هي.

- **GitHub (موصى به):** ريبو عام → رفع مجلد `api/` → القراءة من `https://raw.githubusercontent.com/<user>/<repo>/main/api/v1/manifest.json` أو عبر CDN: `https://cdn.jsdelivr.net/gh/<user>/<repo>@main/api/v1/manifest.json`. الاتنين بيرجّعوا `Access-Control-Allow-Origin: *`.
- **Cloudflare Pages / Netlify:** ارفع المجلد؛ ملف `_headers` اللي في الباكدج بيضبط CORS ونوع المحتوى.
- **أي سيرفر:** انسخ `api/` على الدومين؛ تأكد إن `.json` بيتقدّم بـ `application/json` ومعاه `Access-Control-Allow-Origin: *`.

الموقع نفسه (files.instinct.com) ما ينفعش يستضيف JSON: كل مسار تحته بيرجّع صفحة HTML، ومافيش CORS ولا OPTIONS.
