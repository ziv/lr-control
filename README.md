# control

The Lanterna Rubra control repo: the recipes this organization checks its repositories against.

```
lanterna-rubra.yml   marks the root of the control repo
recipes/             one directory per recipe: recipe.yml or recipe.ts, its test, its fixtures
policies/            which recipes apply to which repositories, and how much they count
exemptions/          repositories excused from a recipe, with a reason and an end date
templates/           Handlebars templates used by fixes
```

## Working on recipes

```bash
bun install                                   # once: installs the recipe SDK
lr recipe new my-recipe --yaml                # scaffold a recipe (omit --yaml for TypeScript)
lr test                                       # run every recipe's tests
lr policy new my-policy --recipe my-recipe    # apply it: advisory first, enforced when ready
lr validate                                   # check the catalog, the policies and the exemptions
lr run --repo ../some-checkout                # evaluate a repository on this machine, with its score
lr fix --repo ../some-checkout --recipe <id>  # show the fix a recipe proposes (add --apply to write it)
```

Run `lr validate` and `lr test` in this repository's CI: a broken recipe should never be merged.
