---
expect:
  request_id: /^[0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{12}$/
  brand_id: 7
---
{"content_id":{{input.content_id}},"project_id":5501,"studio_url":"https://marketing.cortexkernel.com/app/media/5501?brandId=7","phase":"ready","customer_credits":48,"quote_expires_at":"2026-12-02T12:00:00Z"}
