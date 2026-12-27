---
description: How to publish mod updates from CI using trusted publishing
---

# Trusted Publishing

If you're already building your mod with GitHub Actions, you might as well have it submit updates to the index for you automatically! Trusted publishing lets CI workflows publish new versions of your mods **without having to store a long-lived access token in your repository**.

It works by telling the Geode index which repositories and workflows are allowed to publish updates to your mod. When the allowed workflow runs, GitHub (or Codeberg) can vouch for it using [OpenID Connect](https://docs.github.com/en/actions/concepts/security/openid-connect).

Trusted publishing only works for **updates**, so your mod has to be on the index already. Your mod's repository also needs to be **public**, and hosted on either GitHub or Codeberg (with more forges hopefully coming soon :tm:).

## Adding a trusted publisher

> :information_source: All developers of the mod can view trusted publishers, but only the **owner** can actually add and remove them

### Using the website
1. [Log in](https://geode-sdk.org/login) on the website and go to your mod's page
2. Open the **Publishing** tab
3. Fill in [the details](#publisher-options) and click **Add publisher**

### Using Geode CLI
1. Make sure you have the [**latest** CLI](/getting-started/geode-cli) set up
2. Log into the index using `geode index login`, if you haven't done so already
3. Run `geode index publishers add` in your mod's directory (or `geode index publishers add --mod you.your_mod`) and answer all the questions

If you'd rather add a publisher without having to answer the prompts, you can pass all of the data as options instead:

```bash
geode index publishers add --mod you.your_mod --provider github --repo owner/my-mod --workflow publish.yml --event release --ref "refs/tags/v*" -y
```

## Publisher options

These options help the index determine whether the workflow that sent a new mod update is actually allowed to do so. Only workflows that match all of these options are able to publish updates. Keep in mind that anyone that can run a matching workflow can publish mod updates to your mod, so it's a good idea to only allow workflows that you actually use.

### Repository

The repository that the workflow is in, written as `owner/repo`. You can rename the repository later without any issues, but if you transfer it to someone else (e.g. an organization), you will have to re-add the publisher.

### Workflow file

> :warning: Workflows reused from other repositories are not supported.

The file name or path of the workflow, for example `publish.yml` or `.github/workflows/publish.yml`. The file must be in `.github/workflows` on GitHub Actions, or in `.forgejo/workflows` on Codeberg.

### Environment

The [GitHub environment](https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/manage-environments) the workflow has to run in. Environments allow you to set up additional protection rules so it is good for security, but it's optional and not supported on Codeberg.

### Allowed triggers

The events that can trigger the workflow. By default these are `push`, `release` and `workflow_dispatch`, but you can also use `schedule` on both GitHub and Codeberg, and `repository_dispatch` on GitHub. In the CLI you can use the `--event` option more than once, for example `--event push --event release`

### Refs

The branches and tags the workflow is allowed to run on, with `*` matching a suffix (`refs/tags/v*` matches all refs that start with `refs/tags/v`). This is optional, and leaving it empty allows any ref. In the CLI you can use `--ref` multiple times just like `--event`.

## Setting up the workflow

Now that the index trusts your workflow, it's finally time to set it up! Creating a new trusted publisher on the website shows you an example workflow file, but you can create your own:

```yml
name: Publish to Geode Index

on:
  release:
    types: [published]

env:
  MOD_ID: you.your_mod
  API: https://api.geode-sdk.org

jobs:
  publish:
    runs-on: ubuntu-latest
    permissions:
      id-token: write # lets the workflow file prove its identity
    steps:
      - name: Get publishing token
        id: auth
        shell: bash
        run: |
          # we ask GitHub for a new OIDC token...
          OIDC=$(curl -sSf -H "Authorization: bearer $ACTIONS_ID_TOKEN_REQUEST_TOKEN" \
            "$ACTIONS_ID_TOKEN_REQUEST_URL&audience=$API" | jq -r .value)
          
          # ...exchange it for a Geode publishing token
          RESPONSE=$(curl -sS --fail-with-body -X POST "$API/v1/oidc/exchange" \
            -H "Content-Type: application/json" \
            -d "{\"token\":\"$OIDC\",\"mod_id\":\"$MOD_ID\"}") || { echo "$RESPONSE"; exit 1; }
          
          TOKEN=$(jq -r .payload <<< "$RESPONSE")
          echo "::add-mask::$TOKEN"
          echo "token=$TOKEN" >> "$GITHUB_OUTPUT" # ...store it for a later step...
      - name: Submit version
        shell: bash
        env:
          TOKEN: ${{ steps.auth.outputs.token }} # ...retrieve it...
          DOWNLOAD_LINK: https://github.com/${{ github.repository }}/releases/download/${{ github.ref_name }}/${{ env.MOD_ID }}.geode
        run: |
          # ...and send the update to the index, using the token to authorize
          curl -sS --fail-with-body -X POST "$API/v1/mods/$MOD_ID/versions" \
            -H "Authorization: Bearer $TOKEN" \
            -H "Content-Type: application/json" \
            -d "{\"download_link\":\"$DOWNLOAD_LINK\"}"
```

With that set up, all you need to do is release a new mod version using the Releases tab with the built mod attached, and the update will be automatically sent to the Geode index.

### Codeberg

The same workflow can be used on Codeberg with a few simple changes:

* Place the file in `.forgejo/workflows` instead
* Replace the `permissions` and `id-token: write` lines with `enable-openid-connect: true`
* Change `runs-on` to one of Codeberg's runners, like `codeberg-tiny`
* Change `https://github.com` to `https://codeberg.org`

## Releasing updates

Your updates published via trusted publishers go through [the same process](/mods/publishing#releasing-updates) as any other update. If the developer who **added the trusted publisher** is [verified](/mods/publishing#what-are-verified-developers), updates will be accepted automatically as long as the mod already has an accepted version.

## Changing or removing a trusted publisher

You can remove trusted publishers from the **Publishing** tab, or by using `geode index publishers remove`.

Once a trusted publisher is added, it cannot be modified. If you want to change something (or you've renamed your workflow file), you need to delete the old publisher and add a new one. This is also necessary if the developer who added the trusted publisher is no longer a developer of the mod, as the publisher inherits the the permissions of the develoepr who added it (or, in this case, lack thereof).

## Why is my workflow failing?

If you get the error `No trusted publisher matches this workflow`, something about the workflow is different from what the index expects. Double check all of the [publisher options](#publisher-options), especially that the event is allowed and that your refs are written in full. Workflows reused from other repositories aren't allowed either.

If `ACTIONS_ID_TOKEN_REQUEST_URL` is empty, your workflow is missing `id-token: write` on GitHub or `enable-openid-connect: true` on Codeberg.

If you want to publish multiple mods using the same workflow, make sure to generate a new OIDC token for each one as they can only be used once.