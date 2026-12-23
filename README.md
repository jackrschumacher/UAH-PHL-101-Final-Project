# UAH-PHL-101-Final-Project

[![Hugo Version](https://img.shields.io/badge/dynamic/yaml?url=https%3A%2F%2Fraw.githubusercontent.com%2Fjackrschumacher%2FUAH-PHL-101-Final-Project%2Fmain%2Fspace-art%2F.hvm&query=%24&label=hugo&color=FF4088&logo=hugo)](https://github.com/jackrschumacher/UAH-PHL-101-Final-Project) [![GitHub repo size](https://img.shields.io/github/repo-size/jackrschumacher/UAH-PHL-101-Final-Project)](https://github.com/jackrschumacher/UAH-PHL-101-Final-Project)

Space Art site for Philosophy 101 final project.

## Building locally

The site lives in `space-art/` and uses the [hugo-theme-gallery](https://github.com/nicokaiser/hugo-theme-gallery) theme as a Hugo module. The Hugo version is pinned in `space-art/.hvm` (managed with [hvm](https://github.com/jmooring/hvm)).

Requirements:

- Hugo (version in `space-art/.hvm`)
- Go (for Hugo modules)
- [Dart Sass](https://sass-lang.com/dart-sass/)

```bash
cd space-art
hugo server
```

### Installing Dart Sass

Starting with Hugo v0.172.0, Hugo no longer has built-in Sass support (LibSass), even in the extended edition. The theme's `main.scss` is compiled with Dart Sass, which must be installed separately and be on your `PATH`.

**Linux (snap):**

```bash
sudo snap install dart-sass
```

**Linux (manual):**

```bash
DART_SASS_VERSION=1.97.3
curl -LO "https://github.com/sass/dart-sass/releases/download/${DART_SASS_VERSION}/dart-sass-${DART_SASS_VERSION}-linux-x64.tar.gz"
tar -C "$HOME/.local" -xf "dart-sass-${DART_SASS_VERSION}-linux-x64.tar.gz"
rm "dart-sass-${DART_SASS_VERSION}-linux-x64.tar.gz"
echo 'export PATH="$HOME/.local/dart-sass:$PATH"' >> ~/.bashrc
```

**macOS:**

```bash
brew install sass/sass/sass
```

**Windows:**

```powershell
choco install sass
# or
scoop install sass
```

Verify with `sass --version`. Note that the `sass` package from npm is the JavaScript build and is **not** supported by Hugo.

The Cloudflare build (`build.sh`) installs Dart Sass automatically.

## Hugo v0.172.0 compatibility changes

Upgrading to Hugo v0.172.0 required two changes:

1. **Dart Sass is now required.** See [Installing Dart Sass](#installing-dart-sass). Since Hugo no longer has built-in Sass in either edition, `space-art/.hvm` uses the standard edition (`v0.172.0/standard`).
2. **`Image.Exif` was removed from Hugo** (deprecated in v0.155.0). The theme's latest release (v4.9.3) still uses it, so the project overrides the theme's gallery partial at `space-art/layouts/partials/gallery.html`. It is a copy of the theme's file with two lines changed:
   - `$image.Exif` → `$image.Meta`
   - `.Tags.ImageDescription` → `.Exif.ImageDescription`

   Delete this override once the theme ships a fix.

## Hugo v0.173.0 compatibility changes

Hugo v0.173.0 removed `.Site.LanguageCode` and `.Language.LanguageCode`, which theme v4.9.3 still uses, so the build failed. The project now overrides these theme files, each a copy with only the deprecated calls replaced:

| File | Change |
| --- | --- |
| `layouts/_default/baseof.html` | `site.LanguageCode` → `site.Language.Locale` |
| `layouts/_default/sitemap.xml` | `.Language.LanguageCode` → `.Language.Locale` |
| `layouts/_default/rss.xml` | `.Language.LanguageCode` → `.Language.Locale`, `.Params.description` → `.Description` |
| `layouts/partials/opengraph.html` | `.Language.LanguageCode` → `.Language.Locale` |
| `layouts/partials/title.html` | `.Params.Description` → `.Description` |
| `assets/css/main.scss` | Sass `@import` → `@use` |

`hugo.toml` was also updated: `imaging.quality` became `imaging.jpeg.quality`/`imaging.webp.quality`, and the deprecated `[imaging.exif]` block was removed (Hugo's default `imaging.meta` settings already exclude GPS data).

Delete these overrides once the theme ships a fix.
