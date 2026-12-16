# Changelog

## 0.2.0

- Instant booking. When the selected location advertises instant reservations (`reservations.instant`), `/book` shows `InstantBookingForm`: the guest picks a free time and the table is confirmed at once, by email. Request-only and provider locations keep the request form and the provider link. New routes `src/app/api/reservations/route.ts` and `src/app/api/reservations/availability/route.ts`. `llms.txt` says so.
- Use `@laudrohq/sdk` ^0.11.0 and `@laudrohq/site-kit` ^0.13.0.
- To upgrade a site made from an earlier version: copy the two routes, `src/components/InstantBookingForm.tsx`, the `bookInstantIntro`, `bookUnknownHint` and `llmsInstant` texts in `src/lib/lang.ts` and the changes in `src/app/[lang]/book/page.tsx`; raise the two packages.

## 0.1.1

- Use `@laudrohq/sdk` 0.10.3 and `@laudrohq/site-kit` 0.12.3, the first releases from their own repos.

## 0.1.0

- First release from this repo.
