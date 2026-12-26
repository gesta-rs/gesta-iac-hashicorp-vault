# gesta-iac-hashicorp-vault

[HashiCorp Vault](https://developer.hashicorp.com/vault) for
[gesta](https://gesta-rs.github.io/gesta/)'s infrastructure as code:

- `VaultTransit` seals a stage's state under a Transit key, so CI opens it with a short-lived identity
  and no stored key.
- `VaultKv` reads a program's secrets from a KV engine.

```toml
[dependencies]
gesta-iac-hashicorp-vault = "0.2"
```

| `gesta-iac-hashicorp-vault` | `gesta-iac` |
|---|---|
| 0.2 | 0.4 |
| 0.1 | 0.3 |

OpenBao works the same way.

## Seal a stage with a Transit key

```rust
use gesta_iac::StageId;
use gesta_iac::seal::KeyWrapper;
use gesta_iac_hashicorp_vault::VaultTransit;

fn keys(_stage: &StageId) -> Vec<Box<dyn KeyWrapper>> {
    vec![VaultTransit::new("gesta-state").into()]
}

let stage = StageId::new("shop", "prod").unwrap();
assert_eq!(keys(&stage)[0].describe(), "HashiCorp Vault key transit/gesta-state");
```

Give the function to your runner: `Runner::new("shop").key_wrappers(keys)`. `VaultTransit::new` names a
key of the [Transit engine](https://developer.hashicorp.com/vault/docs/secrets/transit). The key's
type must be an AEAD cipher, such as the default `aes256-gcm96`, and not derived.

[Key services](https://gesta-rs.github.io/gesta/infrastructure/key-services/) says how to seal a
stage with it, and why to keep a key of your own beside it.

### Permissions

Make the key yourself, then grant `update` on its two paths:

```hcl
path "transit/decrypt/gesta-state" { capabilities = ["update"] }
path "transit/encrypt/gesta-state" { capabilities = ["update"] }
```

Opening a stage needs only the first. Do not grant `create` on the second: with it, Vault makes a
key that is missing instead of refusing.

## Read secrets from a KV engine

```rust
use gesta_iac::StageId;
use gesta_iac::secrets::SecretSource;
use gesta_iac_hashicorp_vault::VaultKv;

fn sources(stage: &StageId) -> Vec<Box<dyn SecretSource>> {
    vec![VaultKv::new("secret", format!("shop/{}", stage.stage())).into()]
}

let stage = StageId::new("shop", "prod").unwrap();
assert_eq!(sources(&stage)[0].describe(), "HashiCorp Vault secret/shop/prod");
```

Give the function to your runner: `Runner::new("shop").secrets(sources)`. `VaultKv::new(mount, path)`
reads the latest version of one secret from a KV version 2 engine, once, when the run starts. `.v1()`
reads a version 1 engine. It needs `read` on `secret/data/shop/prod` (version 2 puts `data/` after the
mount).

Each of the secret's keys is a secret. One that is not a string is read as its JSON text (`3306`,
`true`). An object, a list or `null` is not a secret, and the next source is asked. A secret that does
not exist, a refused credential or an answer that cannot be read fails the run.

## Address and credentials

`VAULT_ADDR` is required. `VAULT_NAMESPACE` and `VAULT_CACERT` (a file of certificate authorities to
trust too) are optional. `VAULT_SKIP_VERIFY` is not read: certificates are always checked.

Every variable is looked up in the run's
[secret sources](https://gesta-rs.github.io/gesta/infrastructure/secrets/), the environment first. The
first row whose variables are all set is used:

| Credentials | From |
|---|---|
| A token | `VAULT_TOKEN` |
| AppRole | `VAULT_ROLE_ID` and `VAULT_SECRET_ID` |
| JWT auth | `VAULT_ROLE` and an OIDC token: `VAULT_JWT`, else the file `VAULT_JWT_FILE` names, else GitHub Actions', asked for with the audience `VAULT_JWT_AUDIENCE` if that is set |

`.auth_mount(path)` names where AppRole or JWT auth is mounted, if not at `approle` or `jwt`. Each
variable may start with `BAO_` in place of `VAULT_`.

### In GitHub Actions

A job with `id-token: write` gets an OIDC token that says which repository and branch it runs for.
Vault's JWT auth trades it for a Vault token, so the repository stores no secret:

```yaml
permissions:
  contents: read
  id-token: write
env:
  VAULT_ADDR: https://vault.example.com
  VAULT_ROLE: shop-deploy
steps:
  - uses: actions/checkout@v4
  - run: cargo run -p shop-infra -- deploy --stage prod --yes
```

Bind the role to the repository and the branch.

## Tests

`cargo test` runs against a fake Vault on localhost. `tests/dev_server.rs` runs against a real one in
dev mode. It is opt-in, and its first lines say what it needs.

## Licence

MIT or Apache-2.0, at your option.
