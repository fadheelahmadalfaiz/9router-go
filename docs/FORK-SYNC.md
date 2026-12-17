# Auto-Sync Fork: `fadheelahmadalfaiz/9router-go`

Fork ini **mirror penuh** ke upstream [`luqman-v1/9router-go`](https://github.com/luqman-v1/9router-go).
Setiap ada update di upstream `main`, `main` fork otomatis disamakan.

## Workflow: `Sync Upstream`

File: `.github/workflows/sync-upstream.yml`

### Trigger

| Trigger | Jadwal / Cara |
| --- | --- |
| `schedule` | Setiap jam, menit ke-7 (`cron: "7 * * * *"`) |
| `workflow_dispatch` | Manual dari tab **Actions → Sync Upstream → Run workflow** |

### Yang Dilakukan

1. Checkout `main` fork dengan full history.
2. Fetch upstream `luqman-v1/9router-go@main`.
3. Hitung berapa commit fork tertinggal dari upstream.
4. Kalau sudah sama, selesai tanpa push (laporan "already up to date").
5. Kalau upstream maju:
   - `main` di-reset ke isi upstream (`git reset --hard upstream/main`) —
     semua kode produk, `VERSION`, test, dan workflow upstream ikut update.
   - File khusus fork dikembalikan di atasnya:
     - `.github/workflows/sync-upstream.yml`
     - `.github/workflows/publish-image.yml`
     - `.github/workflows/pages.yml`
     - `docs/FORK-SYNC.md`
   - Dibuat satu commit `chore(sync): mirror upstream ...`, lalu di-push
     dengan `--force-with-lease` memakai secret `SYNC_TOKEN`.
6. Push ke `main` otomatis memicu **Publish Image** (GHCR) dan workflow CI
   upstream.

## Strategi: Full Mirror

- `main` = kode upstream terbaru + 1 commit berisi file meta fork di atas.
- Patch lokal lama fork (tab Logs, Test All Models, URL state, dll) **tidak
  lagi ada di `main`** karena bentrok dengan perubahan besar upstream.
  Patch tersebut diamankan di branch:
  `backup/local-patches-2026-10-30`.
- Kalau suatu saat butuh patch lokal lagi, jangan commit langsung ke `main`
  (nanti tertimpa sync berikutnya). Simpan di branch terpisah lalu buat
  fork/PR, atau ubah workflow ini secara sengaja.

## Syarat

- Secret `SYNC_TOKEN`: classic PAT dengan scope `repo` + `workflow`
  (dibutuhkan karena upstream sering mengubah file di `.github/workflows/`).
- Actions → General → Workflow permissions: **Read and write permissions**.
- Branch `main` tidak diproteksi terhadap force-push (atau token diizinkan).

## Runbook

**Trigger manual:**
```bash
gh workflow run sync-upstream.yml --repo fadheelahmadalfaiz/9router-go --ref main
```

**Lihat status:**
```bash
gh run list --repo fadheelahmadalfaiz/9router-go --workflow sync-upstream.yml
```

**Cek versi sekarang vs upstream:**
```bash
curl -s https://raw.githubusercontent.com/fadheelahmadalfaiz/9router-go/main/VERSION
curl -s https://raw.githubusercontent.com/luqman-v1/9router-go/main/VERSION
```

**Matikan auto-sync** (edit `sync-upstream.yml`, hapus blok `schedule`):
```yaml
on:
  workflow_dispatch:
```

## Dampak ke Deployment

Easypanel `app_9router-go` di VPS2 dikonfigurasi:

```json
{
  "source": { "type": "github", "owner": "fadheelahmadalfaiz", "repo": "9router-go", "ref": "main", "autoDeploy": true },
  "build":  { "type": "dockerfile" }
}
```

Setiap push ke `main` (termasuk commit dari sync) memicu rebuild image + deploy
otomatis. Data persisten di-bind ke host:
- Host: `/etc/easypanel/projects/app/9router-go/data`
- Container: `/root/.9router`

## Rantai Workflow di Fork

```
luqman-v1/9router-go (upstream, sumber update)
        │
        │  schedule tiap jam :07 / manual
        ▼
Sync Upstream  ──reset ke upstream + restore file fork──►  main fork
        │
        ├─►  CI (upstream)
        └─►  Publish Image (GHCR multi-arch)
                    │
                    ▼
              Easypanel  ──autoDeploy──►  app_9router-go
```

## Image: `ghcr.io/fadheelahmadalfaiz/9router-go`

Workflow `.github/workflows/publish-image.yml` mem-build image multi-arch
(`linux/amd64` + `linux/arm64`) lalu push ke GHCR setiap ada push ke `main`.

### Tags otomatis (stable vs pre-release)

Channel dideteksi otomatis dari isi file `VERSION` (aturan yang sama dengan
release upstream): kalau ada suffix `-` (misal `1.9.19-exp.1`, `2.0.0-rc.1`)
dianggap **pre-release**; kalau semver polos (misal `1.9.19`) dianggap
**stable**.

| Tag | Channel | Arti |
| --- | --- | --- |
| `latest` | stable | Build stable terbaru — **tidak pernah ditimpa pre-release** |
| `main` | semua | Head branch `main`, bisa stable atau pre-release |
| `pre-release` | pre-release | Alias untuk build pre-release (berguna untuk deploy terpisah) |
| `exp` | pre-release | Alias tambahan, mengikuti konvensi upstream |
| `<major.minor>` | stable | Misal `1.9` |
| `<major.minor>-exp` | pre-release | Misal `1.9-exp` |
| `<VERSION>` | semua | Dari file `VERSION`, misal `1.9.19` |
| `v<VERSION>` | semua | Sama dengan di atas, mengikuti konvensi tag rilis |
| `sha-xxxxxx` | semua | Commit spesifik, immutable — dipakai untuk rollback |

Label OCI image juga diisi otomatis:
`org.opencontainers.image.version=<VERSION>`,
`io.9router.channel=stable|pre-release`, `io.9router.prerelease=true|false`.

Catatan: kalau Easypanel membangun langsung dari branch `main` dengan
`autoDeploy`, maka deploy akan mengikuti `main` (termasuk pre-release).
Untuk deploy stable-only, arahkan Easypanel ke image GHCR tag `latest`
(bukan build dari branch), atau pakai tag `pre-release` untuk environment
testing.

### Pakai di server

```bash
docker pull ghcr.io/fadheelahmadalfaiz/9router-go:latest

docker run -d --name 9router-go --restart unless-stopped \
  -p 20130:20130 \
  -v /etc/easypanel/projects/app/9router-go/data:/root/.9router \
  -e PORT=20130 \
  -e INITIAL_PASSWORD='your-password' \
  ghcr.io/fadheelahmadalfaiz/9router-go:latest
```
