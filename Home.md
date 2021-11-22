Welcome to the goft wiki!

![demo image](https://github.com/tkomatsu/goft/wiki/images/goft.png "goft demo")
## Installation
Install with source if you want to use my development version.

New features are available in only my development version.

You need to install [go](https://golang.org/doc/install) first, then install goft using this command:

```sh
git clone https://github.com/tkomatsu/goft goft && cd $_
make install
```

## Configration
After installation, configue the setting.

Config file is `~/.config/goft/config.yml`.

Set `client_id`, `client_secret` and `redirect_uri`.

Before set them, create new app for goft in [intra](https://profile.intra.42.fr/oauth/applications/new).

I recommend you set redirect URI to `http://localhost:4200`.
