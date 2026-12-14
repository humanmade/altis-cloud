# Private Dependencies

Altis automatically configures the build server to access your primary repository (the one you provided when your first environment
was created).

If you need to add additional private dependencies to your environment, further configuration will be required.

This configuration is not necessary for public repositories. If you experience permission errors with public repositories, ensure
you are using a `https://host/repo.git` URL for your repository rather than the `git@host:repo` format.

GitHub is the only officially supported repository host, however it is possible to successfully use dependencies from other hosts.

**Note:** Altis Support is unable to assist with configuring access to private dependencies on third-party hosts.

## Private Composer repositories

Composer
supports [authentication via HTTP Basic Auth or bearer tokens](https://getcomposer.org/doc/articles/authentication-for-private-packages.md)
which can be used for your private dependencies.

In some cases, such as license keys or other unimportant tokens, you can commit these directly to your `composer.json`
or `auth.json` file, per Composer's documentation.

For authentication which must be kept secret, you can use [build secrets](../variables-secrets.md) to store the authentication keys
or tokens. These will be available in your build script as environment variables, which you can then use to configure Composer.

You can either set multiple secrets (one per domain) and configure them in your build script, or set a single auth variable. We
recommend setting multiple variables unless you have strict security requirements.

### Multiple secrets

With multiple secrets, you set one secret for each auth token, and tell Composer to use the appropriate one for each domain you use.
This requires setting the configuration for each domain in your build script, using the `composer config` command.

This is the easiest method, however does mean your secrets are temporarily stored on the filesystem, so is strictly less secure than
the single secret method.

For example, if you have a private repository at `composer.example.com` which takes a bearer token of `abcd1234`:

1. Add your private authentication token as a [build secret](../variables-secrets.md)

2. In your build script, set the Composer authentication key for this domain. For example, if you set your build secret with the
   name `EXAMPLE_AUTH`:

   ```bash
   composer config bearer.composer.example.com "$SECRET_EXAMPLE_AUTH"
   ```

   This must be set *before* your `composer install` command.

3. (Optional) Clean up the `auth.json` file after installation (`rm auth.json`). This must be run *after* your `composer install`
   command.

**Note:** `composer config` writes configuration items to the `auth.json` file in your working directory. This directory is
persisted across builds as part of the build cache, so for security, you may wish to delete this file.

### Single secret

Composer provides a single `$COMPOSER_AUTH` variable to configure authentication for all external
repositories, [using the same format as auth.json](https://getcomposer.org/doc/03-cli.md#composer-auth).

This is more secure, as the value is never written to the filesystem, but may be hard to manage as the complex secret value cannot
be retrieved once set.

For example, if you have a private repository at `composer.example.com` which takes a bearer token of `abcd1234`,
your `COMPOSER_AUTH` variable would look like:

```json
{
    "bearer": {
        "composer.example.com": "abcd1234"
    }
}
```

To use this:

1. Add this whole JSON configuration as a single [build secret](../variables-secrets.md)

2. In your build script, tell Composer to use this secret by setting `COMPOSER_AUTH`. For example, if you set your build secret with
   the name `EXAMPLE_AUTH`:

   ```bash
   export COMPOSER_AUTH="$SECRET_EXAMPLE_AUTH"
   ```

   This must be set before your `composer install` command.

## GitHub

If you have dependencies in private GitHub repositories, how you give Altis access depends on how your environment is linked to
GitHub.

### Environments linked with the Altis Cloud app

If your environment deploys through a [GitHub connection](docs://cloud/dashboard/connections/), your build can access any
repository the Altis Cloud app can access in your connected organization. To use a private dependency:

- Add the repository to the app's repository access. See
  [Manage repository access](docs://cloud/dashboard/connections/#manage-repository-access).

You can reference the repository with an HTTPS URL, such as `https://github.com/example-org/example-package.git`, or an SSH URL,
such as `git@github.com:example-org/example-package.git`. The build fetches every `git@github.com:` and `ssh://git@github.com/`
URL over HTTPS, using the Altis Cloud app's access. This applies to public repositories too, so they don't need an SSH key.

A build can access every repository the Altis Cloud app can access in the organization your environment deploys from, and any
public repository. It can't use the app's access to private repositories in other organizations, even if those organizations also
have the app installed or are connected to your instance. For those, use a build secret with an access token, as described in the
Composer section above, or your own SSH key, as described below.

#### Using your own SSH key for another organization

If you use your own SSH key for repositories in another GitHub organization, the build must keep that organization on SSH.
Otherwise it fetches those URLs over HTTPS, where the Altis Cloud app has no access.

Add a rule for the organization in your build script, before `composer install`, `npm install` or any Git step. Replace
`other-org` with the organization's name:

```bash
export GIT_CONFIG_COUNT=1
export GIT_CONFIG_KEY_0="url.git@github.com:other-org/.insteadOf"
export GIT_CONFIG_VALUE_0="git@github.com:other-org/"
```

Git uses the most specific matching rule, so `git@github.com:other-org/` URLs stay on SSH, and other GitHub URLs still use the
app. For more than one organization, add one rule per organization and raise `GIT_CONFIG_COUNT` to match, for example
`GIT_CONFIG_KEY_1` and `GIT_CONFIG_VALUE_1` for the second.

Then set up your key:

1. Generate a new SSH key pair locally, following
   [GitHub's instructions](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent#generating-a-new-ssh-key).
   The key **must not** have a passphrase.

2. Give the public key read access to the repositories, for example as a
   [deploy key](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/managing-deploy-keys#deploy-keys) on each
   repository.

3. Add the private key as a [build secret](../variables-secrets.md).

   **Note:** If your key is longer than 4096 characters, you will not be able to store it in a build secret. Instead, you can store
   a shorter secret and use it to encrypt your key, then commit the encrypted file to your repository. `.config` is a convenient
   place to put this file.

4. In your build script, write the key, trust GitHub's host key and register the key with SSH, before `composer install` or any
   Git step. For example, if your secret is called `OTHER_ORG_KEY`:

   ```bash
   mkdir -p ~/.ssh
   echo "$SECRET_OTHER_ORG_KEY" > ~/.ssh/other_org_key
   chmod 0600 ~/.ssh/other_org_key
   ssh-keyscan github.com >> ~/.ssh/known_hosts
   ssh-add ~/.ssh/other_org_key
   ```

5. (Optional) Delete the key after your install steps: `rm ~/.ssh/other_org_key`.

**Note:** You may not use the pre-configured Altis authentication keys for this. Any attempt to access these keys is a violation
of the terms of service, and will lead to account termination.

For example, your build script may look like:

```bash
#!/bin/bash
export GIT_CONFIG_COUNT=1
export GIT_CONFIG_KEY_0="url.git@github.com:other-org/.insteadOf"
export GIT_CONFIG_VALUE_0="git@github.com:other-org/"

mkdir -p ~/.ssh
echo "$SECRET_OTHER_ORG_KEY" > ~/.ssh/other_org_key
chmod 0600 ~/.ssh/other_org_key
ssh-keyscan github.com >> ~/.ssh/known_hosts
ssh-add ~/.ssh/other_org_key

composer install
```

### Environments linked with the humanmade-cloud user

If your environment still deploys using the `@humanmade-cloud` user, provide
the [@humanmade-cloud](https://github.com/humanmade-cloud) user with read access to the repository using GitHub's access management
tools.
