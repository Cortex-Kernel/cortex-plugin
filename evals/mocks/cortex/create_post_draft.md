---
expect:
  request_id: /^[0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{12}$/
  planned_for: /^\d{4}-\d{2}-\d{2}T\d{2}:\d{2}/
  brand_id: 7
---
{"content_id":101,"brand_id":7,"revision":1,"concept":"{{input.concept}}","target_channel":"{{input.target_channel}}","format":"{{input.format}}","planned_for":"{{input.planned_for}}","status":"draft","editor_url":"https://marketing.cortexkernel.com/app/content?brandId=7&scope=all&openContentId=101","studio_url":"https://marketing.cortexkernel.com/app/media?brandId=7&contentId=101"}
