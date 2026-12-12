# Jericho Compass integration boundary

Status: **documented; SDK integration held pending authenticated source custody and release reconciliation.**

Jericho Compass is intended to protect the journeys that use PromiseStep, while PromiseStep continues to own its own local-first preservation and correction semantics. The shared cross-application contract is versioned as `jericho-journey/1`.

## Required integration behavior

- Preserve PromiseStep's original-first and append-only correction model. Jericho must not replace or reinterpret the SDK's own source-of-truth rules.
- Treat local role/grant examples as local examples only. They must never authorize an external service effect.
- Keep the public `/api/v1/` reference API read-only.
- Before any external service effect, require a trusted owner-service verifier for the exact actor, action, target, scope, and expiry. Missing or failed verification must refuse the action.
- For baseline-sensitive changes, preserve a reference to the established working baseline and a genuine recovery path.
- Keep originals, corrections, refusal results, and conflicting/older archive handling intact. Do not erase contrary evidence.
- Do not treat a local policy decision as a production service grant or as independent verification.

## Why code integration is held

The current GitHub `main` branch is a documentation repository, not the complete producing SDK/site source. The independently verified 492-member local source candidate is recorded as **not deployed**. The existing Cloudflare Pages production release and separate preview.2 deployment remain distinct, and the complete producing preview.2 website/build/Worker source has not been recovered. The technical architecture and release-readiness records explicitly prohibit replacing that hosted behavior with a partial branch or recovered output fragments.

Therefore this file does not add SDK code, modify the public API, create infrastructure, change Cloudflare, or deploy anything. It records the required integration boundary so Jericho can be added to the authenticated SDK and service boundaries after the actual source and current release behavior are reconciled.

## Acceptance evidence required

1. Recover and authenticate the exact producing source and preserve existing production release bytes.
2. Integrate the shared policy at the SDK's actual consequential operation boundary, not just in examples or UI.
3. Verify refusal for missing, expired, wrong-action, wrong-target, and insufficient-scope authorization.
4. Verify originals/corrections/archive conflicts and existing PromiseStep journeys remain unchanged.
5. Run the established local SDK, Python, TypeScript, package, website, and mobile checks against the reconciled source.
6. Deploy only through the existing authorized Cloudflare Pages path, retain rollback, and verify the live journey before recording adoption.

A documentation entry, local candidate, SDK example, or client-side decision is not proof that the production SDK or service is protected.
