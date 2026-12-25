# family-safety

<!-- release-kit: security -->
## Security

- Run `npx release-kit security` (or `node ../release-kit/bin/release-kit.mjs security`) before finishing a change to packages, settings, servers or anything a stranger can reach. Fix what is marked ❌. A risk is accepted only by the owner, in `security.json`, with a reason and an end date.
- Secrets never go in code, tests, docs or commit messages. A secret that was ever saved in git must be replaced, not just deleted.
- Every API route: check who is calling, check that they may touch exactly that record, validate the input, and limit size and number of calls. Test the "not allowed" case, not only the working one.
- Never call an address that a user typed without blocking internal addresses. Never paste values into SQL, HTML or shell commands.
- Servers listen on 127.0.0.1 unless something in front handles encryption. Containers do not run as root. Database ports are never open to the network.
- Apps contain no secrets: everything in an app or web page can be read by its users. Prices, scores that matter and purchases are checked on a server or by the store.
- Collect only the personal data the feature needs, and say so in the privacy text.
<!-- /release-kit: security -->
