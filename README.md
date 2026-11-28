# Smart Express

Online ordering for **Smart Express**, 74 Wood Ln, Dagenham RM8 2NT.

| File | What it is | Who uses it |
|------|------------|-------------|
| `index.html` | Customer ordering page | Customers |
| `shop.html`  | Shop app | Owner, managers and workers |

Both are single self-contained pages — no build step, no dependencies.
Data lives in Firebase (Firestore + Auth).

## Deploying

Push to `main`. GitHub Pages serves it from the repo root.

- Customer page: `https://<user>.github.io/<repo>/`
- Shop app: `https://<user>.github.io/<repo>/shop.html`

## After the address changes

Add the new domain in **Firebase → Authentication → Settings →
Authorised domains**, or nobody can sign in.
