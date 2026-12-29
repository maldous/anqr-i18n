# Contributing to ANQR Translations

Thank you for helping translate ANQR! **No coding or Git experience required** - you can contribute directly from your web browser.

## 🌐 Quick Start

1. Go to the [README](README.md) and find your language in the table
2. Click **✏️ edit** under either **Static** or **Locales** column
3. Make your changes in the GitHub editor
4. Propose the change on a new branch. Open a pull request against the content branch you edited, `static` or `locales`.

That's it! We'll review and merge your contribution.

## 📁 What's the Difference?

| Type | What it contains | Examples |
|------|------------------|----------|
| **Static** | Long-form page content | About page, Guide, Privacy Policy, Terms of Service |
| **Locales** | Short UI strings | Button labels, menu items, tooltips, error messages |

## 📝 Translation Guidelines

### File Format

All translation files use a simple tab-separated format:

```
ID<TAB>translated text
```

For example:
```
100	Welcome to ANQR
101	Create beautiful QR codes with custom styling
102	Get Started
```

### Tips

- Only translate the text after the tab character
- Keep the ID numbers exactly the same
- Preserve any placeholders like `{name}` or `{{variable}}`
- Don't translate URLs or technical terms
- Keep translations concise for UI elements

## ➕ Adding a New Language

1. Choose the correct language code (e.g., `pt-PT` for Portuguese-Portugal)
   - Reference: [ISO 639-1 codes](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes)

2. Create both files:
   - [Create static content file](https://github.com/maldous/anqr-i18n/new/static?filename=xx-XX.txt)
   - [Create locales file](https://github.com/maldous/anqr-i18n/new/locales?filename=xx-XX.txt)

3. Copy content from `en-GB.txt` as your starting template

4. Translate and submit as a pull request

## 💻 Using Git (Optional)

For translation files, start each contribution from the matching content
branch. The files live in the root of that branch. For example, after
forking the repository, edit the Spanish static text in a feature branch.

```bash
git clone https://github.com/YOUR-USERNAME/anqr-i18n.git
cd anqr-i18n
git remote add upstream https://github.com/maldous/anqr-i18n.git
git fetch upstream static
git switch -c feature/spanish-static upstream/static
# Edit es-ES.txt in the repository root.
git add es-ES.txt
git commit -m "Update Spanish static content"
git push -u origin feature/spanish-static
```

Target `static` in the pull request. For UI strings, start a separate branch
from `upstream/locales` after fetching it and target `locales`.

## Repository maintenance

For changes to the guides and tooling, start a feature branch from
`develop` and open a reviewed pull request back to `develop`. Stabilize a
version on `release/<version>` before promotion to `master`. Start urgent
fixes on `hotfix/<topic>` from `master` and bring release and hotfix changes
back into `develop`. Keep both content branches on their independent
histories. Check the affected content on its own branch before accepting a
translation.

## ❓ Questions?

- **Website**: [anqr.link](https://anqr.link)
- **Issues**: [Open an issue](https://github.com/maldous/anqr-i18n/issues/new)

Thank you for making ANQR accessible to more people! 🙏
