# Privacy and security

## Privacy
- **No account, no backend, no analytics.** The app makes no network requests beyond loading its own files from
  GitHub Pages.
- **Your data stays in your browser.** Settings, recent timers and the current timer are kept in local storage on your
  device. Nothing is sent anywhere.
- **No cookies,** and the page sends no referrer when you follow a link.
- To clear everything, clear the site data for `dirkharrington.github.io` in your browser.

## Security
The project follows **OWASP ASVS 4.0.3 Level 1**. In short:
- A strict Content Security Policy: scripts, styles, images and fonts only from the app itself, with no inline code.
- The app refuses to run inside another site's frame.
- Every change to `main` goes through a pull request with both required checks green. These cover lint, type checks,
  unit tests at 100% coverage, end-to-end and accessibility tests, a check of the built files, and the security
  scanners: `npm audit`, semgrep, trivy (dependencies, secrets and misconfiguration) and zizmor.
- After every deploy, a job checks the live site's security settings.

Details are in [`docs/security/`](https://github.com/dirkharrington/chronograph/tree/main/docs/security). If you find a security issue, please don't post the details in a public issue. Open an issue asking for a private
contact instead.
