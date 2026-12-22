# Amin Abaee — Open Access Research

The homepage of a non-commercial, open-source research project: a single static
page in plain HTML and CSS, with no JavaScript, backend, or build step.

| Path | Purpose |
|---|---|
| `public/index.html` | The page |
| `public/styles.css` | Its stylesheet |
| `netlify.toml` | Tells Netlify to publish `public/` |

## Preview locally

```sh
python3 -m http.server 8000 --directory public
```

## Deploy on Netlify

1. Open <https://app.netlify.com/start> and connect your GitHub account.
2. Choose this repository and the `main` branch.
3. Leave the build command empty. `netlify.toml` already sets the publish directory.
4. Deploy. You can change the `.netlify.app` address in the project settings.

Netlify redeploys after every push to `main`.

## License

[MIT](LICENSE)

## Code of Conduct

Everyone taking part in this project is expected to follow the
[Code of Conduct](CODE_OF_CONDUCT.md).

This is a non-commercial project. No paid services or commercial support are offered.
