# How cloudmountain.au goes live (one time, then edit → commit → push)

1. **GitHub Desktop → File → New Repository is NOT needed.** Use *File → Add Local Repository* and pick this folder.
2. **Publish repository** → owner **matri-collective**, name **cloudmountain.au**. Tick "Keep this code private" only if the Pages plan allows private Pages; otherwise leave it public (the folder holds nothing private).
3. On github.com → the repo → **Settings → Pages** → Source: *Deploy from a branch*, branch **main**, folder **/ (root)**. The custom domain field fills itself from `CNAME`.
4. At **GoDaddy → cloudmountain.au → DNS**:
   - four **A** records for `@`: 185.199.108.153 · 185.199.109.153 · 185.199.110.153 · 185.199.111.153
   - one **CNAME** for `www` → `matri-collective.github.io`
5. Back in Settings → Pages, wait for the certificate, then tick **Enforce HTTPS**.

After that, every change is: edit → commit → push, live in about a minute.
