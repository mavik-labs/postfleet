# Research Sources and Verification Notes

This project used broad parallel research across official docs, standards, and implementation references.

Last verification sweep: `2026-05-22` (local session).

## Primary Input Source

- Video source: https://youtu.be/eh1SDHX84vQ?si=xY775QOfL_hvRolJ
- Transcript extraction docs:
  - `01-transcript/chapter-by-chapter-extraction.md`
  - `01-transcript/timeline-point-index.md`

## Official Platform/Policy Sources

### TikTok

- https://developers.tiktok.com/doc/content-posting-api-get-started
- https://developers.tiktok.com/doc/content-sharing-guidelines
- https://developers.tiktok.com/doc/content-posting-api-reference-direct-post
- https://developers.tiktok.com/doc/content-posting-api-reference-query-creator-info
- https://developers.tiktok.com/doc/tiktok-api-v2-rate-limit
- https://www.tiktok.com/legal/page/us/terms-of-service/en

### Meta / Instagram

- https://developers.facebook.com/docs/instagram-platform/content-publishing/
- https://developers.facebook.com/docs/instagram-platform/instagram-graph-api/reference/ig-user/content_publishing_limit/
- https://developers.facebook.com/docs/instagram-platform/overview/
- https://developers.facebook.com/docs/development/terms-and-policies/automated-data-collection/
- https://developers.facebook.com/docs/development/create-an-app/app-dashboard/data-deletion-callback/
- https://developers.facebook.com/terms
- https://help.instagram.com/581066165581870

### X

- https://docs.x.com/x-api/getting-started/pricing
- https://docs.x.com/x-api/fundamentals/rate-limits
- https://docs.x.com/x-api/posts/create-post
- https://docs.x.com/x-api/media/introduction
- https://docs.x.com/x-api/posts/get-engagement-analytics
- https://developer.x.com/en/developer-terms/policy
- https://developer.x.com/en/developer-terms/agreement
- https://cdn.cms-twdigitalassets.com/content/dam/legal-twitter/site-assets/terms-of-service-2025-05-08/en/x-terms-of-service-2025-05-08.pdf

---

## Security/Compliance Standards

- OAuth 2.0 Security BCP (RFC 9700): https://datatracker.ietf.org/doc/html/rfc9700
- NIST SP 800-61 Rev. 3: https://csrc.nist.gov/pubs/sp/800/61/r3/final
- OWASP OAuth Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/OAuth2_Cheat_Sheet.html
- OPA: https://www.openpolicyagent.org
- OpenFGA: https://openfga.dev

---

## EU AI Transparency / Provenance

- EU AI Act framework: https://digital-strategy.ec.europa.eu/en/policies/regulatory-framework-ai
- EU AI Act implementation timeline: https://ai-act-service-desk.ec.europa.eu/en/ai-act/timeline/timeline-implementation-eu-ai-act
- Article 50 reference text (working legal reference): https://artificialintelligenceact.eu/article/50/
- C2PA guidance: https://spec.c2pa.org/specifications/specifications/2.2/guidance/Guidance.html

---

## Cloud and Cost References

- AWS Fargate pricing: https://aws.amazon.com/fargate/pricing/
- AWS RDS PostgreSQL pricing: https://aws.amazon.com/rds/postgresql/pricing/
- AWS MediaConvert pricing: https://aws.amazon.com/mediaconvert/pricing/
- CloudFront pricing: https://aws.amazon.com/cloudfront/pricing/pay-as-you-go/
- Datadog pricing: https://www.datadoghq.com/pricing/list/

---

## Architecture and OSS References

- Postiz architecture/docs: https://docs.postiz.com/howitworks
- Temporal: https://temporal.io
- BullMQ: https://bullmq.io
- Ory: https://www.ory.sh
- Grafana OTel stack: https://grafana.com/oss/opentelemetry/

---

## Legal Case References (US)

- hiQ v LinkedIn (9th Circuit opinion): https://cdn.ca9.uscourts.gov/datastore/opinions/2022/04/18/17-16783.pdf
- Facebook v Power Ventures (9th Circuit opinion): https://cdn.ca9.uscourts.gov/datastore/opinions/2016/07/12/13-17102.pdf
- hiQ consent judgment: https://storage.courtlistener.com/recap/gov.uscourts.cand.312704/gov.uscourts.cand.312704.405.0.pdf

---

## Verification Notes

1. Some platform docs include stale or conflicting values (especially limits/pricing).
2. Runtime checks must supersede static docs where discrepancy appears.
3. X pricing and tiering language can change quickly; keep a configurable pricing adapter.
4. Instagram quota control should use `content_publishing_limit` endpoint as truth.
5. TikTok audit status and creator-info response must be first-class runtime checks.
6. Platform documentation can drift; capture runtime observations in Platform Health records and treat those as operational truth.

