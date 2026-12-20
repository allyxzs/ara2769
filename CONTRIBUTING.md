# Contributing to ARA 2769 — Habitat Guardian (Owls)

Thank you for helping owls keep the habitats they need. ARA 2769 is a local-first, trilingual (EN/PT/ES) wildlife agent: a single `index.html` with six facts, six species cards and a three-question quiz, plus habitat notes that never leave the user's browser.

## Ground rules

- **Local-first, always.** No accounts, servers, analytics, trackers or network calls. User notes live only in `localStorage` under `ara2769` keys, and export happens only when the user chooses it.
- **Trilingual parity (i18n).** Every user-facing string, fact, card and quiz item must exist in English, Português and Español with the same meaning. Never add a feature in one language only.
- **Owl ethics first.** Habitat advice must protect rough prey-rich grass, hedgerows, old trees and dark, quiet roosting corners; discourage pesticides and rodenticides; and recommend nest boxes only where appropriate with local expert guidance. Never publish exact roost or nest locations, and never encourage disturbing, handling or baiting owls.
- **Permission and law.** Habitat work needs the landowner's permission and must follow local wildlife law, including licence requirements for inspecting occupied nest boxes.
- **Specific, real content.** Prefer concrete guardian practice — rotational cutting, hedgerow rotation, proofing instead of poison, gentle fixed-point listening — over generic nature text.

## Workflow

1. Open `index.html` in a browser and check all three languages before and after your change.
2. Keep the project dependency-free: plain HTML, CSS and JavaScript, no build step.
3. Update `docs/guide.md` and `examples/scenarios.md` when behaviour or habitat advice changes, keeping EN/PT/ES sections equivalent.
4. Run the tests from the repository root:

   ```sh
   node tests/run.mjs
   ```

   All checks must pass. CI runs the same command on every push and pull request.
5. Write a clear commit message and describe what changed, in which languages, and how you verified it.

## Resumo PT

Contribua mantendo o ARA 2769 local-first: sem contas, servidores ou rastreadores, com notas apenas no `localStorage`. Mantenha paridade trilíngue EN/PT/ES em todos os textos, proteja gramados ásperos, sebes e árvores velhas, desencoraje pesticidas e rodenticidas, recomende caixas-ninho só onde apropriado e nunca divulgue pousos ou ninhos exatos. Rode `node tests/run.mjs` antes de enviar.

## Resumen ES

Contribuye manteniendo ARA 2769 local-first: sin cuentas, servidores ni rastreadores, con notas solo en `localStorage`. Mantén la paridad trilingüe EN/PT/ES en todos los textos, protege hierbas ásperas, setos y árboles viejos, desaconseja pesticidas y rodenticidas, recomienda cajas nido solo donde corresponda y nunca reveles dormideros o nidos exactos. Ejecuta `node tests/run.mjs` antes de enviar.
