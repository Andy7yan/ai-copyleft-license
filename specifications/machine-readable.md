# Machine-readable rights reservations

A rights reservation signals the rights holder's position. It cannot establish that someone agreed to a contract or that a statutory exception is unavailable.

## Example for a site operator

The [TDM Reservation Protocol community group report](https://www.w3.org/community/reports/tdmrep/CG-FINAL-tdmrep-20240202/) describes several mechanisms. Its centralized JSON method requires control of the served path at the site's origin. For material at https://example.org/papers/ the operator could serve the following at https://example.org/.well-known/tdmrep.json with the application/json media type.

```json
[
  {
    "location": "/papers/",
    "tdm-reservation": 1
  }
]
```

This example signals a general TDM reservation for that path. It does not encode AICL's narrower training conditions. Check scope and authority before using it. Verify the actual response at the origin and test an included and an excluded URL. Review mirrors separately.

Committing a file to a GitHub repository does not place it at the root of github.com or raw.githubusercontent.com. For a documentation site, verify the deployed URL even when using a custom domain. The report also describes HTTP headers and HTML metadata.

## Legal scope

See [Directive (EU) 2019/790, Articles 3 and 4](https://eur-lex.europa.eu/eli/dir/2019/790/oj/eng). Article 4(3) addresses express reservation by appropriate means. Article 4(4) preserves Article 3, which covers qualifying scientific research by specified institutions under its conditions. Check national implementation and the specific material involved.

No AICL metadata standard has been adopted. This repository does not deploy a reservation.
