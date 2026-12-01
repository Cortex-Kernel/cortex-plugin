# Channels and formats

Formats Cortex can publish on each channel:

| Channel (`target_channel`) | `text_post` | `link_post` | `single_image` | `multi_image` (max) | `video` |
|---|---|---|---|---|---|
| `instagram` | no | no | yes | 20 | yes |
| `tiktok` | no | no | yes | 35 | yes |
| `linkedin` | yes | yes | yes | 20 | yes |
| `facebook` | yes | yes | yes | 10 | yes |
| `twitter` (X) | yes | yes | yes | 4 | yes |

If a tool rejects a format, its error gives the reason. `get_post_draft` returns `media_destinations`, the live list for a saved draft.

## Text that gets posted

Cortex posts the caption, then a blank line, then the hashtags joined by spaces. On LinkedIn and Facebook it also adds `link_url` at the end unless the caption already contains it. Keep the full text within the limit:

- **X**: 280 characters, including the hashtags.
- Instagram allows 2,200 characters and TikTok 2,200. LinkedIn allows 3,000 and Facebook much more. Shorter posts usually do better.

## Caption craft by channel

- **LinkedIn**: a first line that earns the "see more" click, short paragraphs, one clear point, a question or next step at the end. Up to 3 hashtags.
- **Instagram**: the caption supports the visual. Hook in the first line, line breaks for air, a call to action. 3 to 8 relevant hashtags.
- **TikTok**: one or two short lines that add to the video. 2 to 4 hashtags.
- **X**: one idea, plain and direct, within the limit. 0 to 2 hashtags.
- **Facebook**: conversational, short. 0 to 2 hashtags.

Match the brand's language: if earlier drafts are in Portuguese, write in Portuguese.
