# Extension Tools for EspoCRM

Tools for EspoCRM extension development.

Commands:

* `node build --all` – fetch the Espo instance, fully install and prepare;
* `node build --prepare-test` – fetch the Espo instance and run composer install;
* `node build --copy` – copy extension files to the site directory;
* `node build --require` – install required extensions (see below) to the site directory.

## Required extensions

Extensions the developed extension needs can be declared in `config.json` (or `config-default.json`). They are installed
to the `site` instance with the EspoCRM package manager (`bin/instance`, available since EspoCRM v11.0) upon
`node build --all`. To install them again (e.g. after changing the requirements), run `node build --require`.

The format is the same as in the `data/instance.json` file of the package manager.

```json
{
    "repositories": [
        {
            "name": "my-repository",
            "url": "https://repository.example.com/repository.json",
            "tokenEnv": "MY_REPOSITORY_TOKEN"
        },
        {
            "name": "my-extension",
            "url": "https://github.com/my-company/my-extension",
            "type": "github",
            "owns": ["my-extension"]
        }
    ],
    "requirements": {
        "my-extension": "^1.2",
        "other-extension": "^2.0"
    }
}
```

* `repositories` – added with `bin/instance repository:add` (or updated with `repository:update` if already added).
* `repositories[].tokenEnv` – optional; the name of an environment variable holding the access token. If the variable
  is set, the token is stored with `bin/instance repository:set-token`. If not, the step is skipped and a token stored
  earlier (if any) remains. The token itself is never kept in the config, so `config-default.json` is safe to commit.
* `requirements` – passed to `bin/instance require`. A null or empty constraint lets the package manager determine it.

Requirements removed from the config are not uninstalled from the site.
