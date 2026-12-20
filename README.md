# THE ARCHIVE — Liber Lacunae

A standalone three-stage puzzle sequence. GitHub Pages frontend; Supabase Edge Function and private Postgres schema validate answers.

## Deployment

- Repository: `zaz1kFN/THE-ARCHIVE`
- Entry page: `index.html`
- Supabase function: `archive-gate`
- Database namespace: `archive_private`
- Final destination: https://zaz1kfn.github.io/THE-NULL-ORDER/

Enable GitHub Pages in **Settings → Pages → Deploy from a branch → main / root**.

## Security notes

- Correct answers are not included in the public HTML or browser JavaScript.
- Answer HMACs and their pepper are stored in the private database schema.
- The Edge Function uses the server-side Supabase service-role environment variable; it is never sent to the browser.
- Submission attempts are rate-limited per player and hashed IP digest.
- The browser stores only a random player UUID; progress is validated and persisted server-side.
- Browser-origin checks are a friction layer, not authentication. A determined attacker can reproduce HTTP requests. This does not prove or detect whether a participant used an AI model.

## Puzzle sequence

The three answers are stored only as HMAC values in the private database. The intended methods are coordinate reversal, Vigenere decryption, and affine inversion. The next folio is revealed only after the previous one is accepted.
