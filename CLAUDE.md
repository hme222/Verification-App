# TTB label verification tool

Next.js app that checks an alcohol beverage label image against application data. README.md lists every check and the sample files.

## Commands

- `npm run dev`, `npm run build`, `npm run lint`. There is no test script yet.
- `OPENAI_API_KEY` lives in `.env.local`, which is untracked. Never print or commit it, and never give it a browser-public prefix.

## Layout

- `src/app/page.js`: single-label and batch UI.
- `src/app/api/verify/route.js` and `batch/route.js`: server routes. The model call happens only here.
- `src/app/api/verify/lib/shared.js`: the label-reading prompt, the normalisers, and `verifyFields`.
- `samples/`: sample labels and their generator.

## Rules

- The model reads the label. Code decides. Every pass, fail and needs-review verdict comes from `verifyFields` and the normalisers; the model never returns a verdict and is never asked whether two values match.
- Alcohol content is compared as numbers. Government warning text is compared word for word against the required wording.
- Low or medium image confidence produces "needs review", not a pass.
- If the label could not be read, say so. Do not substitute a guess for a field.
- The model id is set in one place in `lib/shared.js`. Check the provider's current model list before changing it.

## Before calling a change done

- Run `npm run lint`.
- For any change to a comparison, give one passing and one failing input and the verdict each should produce, worked out by hand.
