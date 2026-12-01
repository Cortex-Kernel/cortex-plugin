# New artwork in Cortex Studio

`prepare_draft_media` turns a saved draft's idea into a Studio project with a plan and a credit quote. It generates nothing and spends nothing. The user opens the project, checks the plan and price, and chooses **Make it**. Cortex then makes the media, and the user reviews it in the post editor.

## Before you prepare

1. The draft must already exist. Call `get_post_draft` and read `media_destinations` to see which formats its channel accepts, with any item limit.
2. Pick the Studio format from the draft's format: `single_image` → `image`, `multi_image` → `carousel` (2 to 8 slides), `video` → `direct_video`.
3. For a multi-shot film (several scenes, a story), Studio's single video isn't the right tool. Share `film_director_url` and explain that the film opens as a separate project.
4. To use saved photos as references (a product, a person, a place), find them with `find_media_assets` (`media_kind: "image"`) and pass their IDs in order. An image or carousel takes up to 4.

## The plan

`plan` holds a short factual `rationale` (how the direction uses the brief, the brand and the references) and one `recipe`.

**Image or carousel** (`workflow`: `image` or `carousel`):

- `model`: use `google/nano-banana-2.1` unless the user picked another. If the tool says a model is unavailable, choose another from the schema.
- `ratio`: `1:1` for Instagram, Facebook and LinkedIn feeds, `9:16` for TikTok and stories, `16:9` for X and wide banners.
- `style`: the visual style in one sentence of at most 300 characters (lighting, medium, mood, the brand's look).
- `palette`: up to 5 `#RRGGBB` colors from the brand, or empty.
- `layout_rules`: up to 5 short rules shared by every slide, such as "logo bottom right" or "headline in the top third".
- `slides`: exactly 1 for an image, 2 to 8 for a carousel. Each has a `title`, a `purpose` (the slide's job in the story), `visible_text` (the exact words to print on it, or empty for artwork alone), and a `prompt` (a concrete scene and composition, not adjectives).

A good carousel tells one story: a hook slide, one point per slide, and a closing slide with the call to action. Keep the printed words short. They are rendered into the image.

**Video** (`workflow`: `direct_video`). The user chooses the model, length, ratio and resolution, because they set the price. Propose settings that suit the channel (a 9:16 vertical video of 5 to 10 seconds for Reels and TikTok), and confirm them before you prepare:

| `model` | Fit |
|---|---|
| `kling4_flash` | Lower-cost video up to 20 s at 720p, any ratio |
| `gemini_omni_flash_1_2` | Fast, with native sound; 9:16 or 16:9 |
| `h3_max_turbo` | Fast, with native sound; 16:9 only |
| `kling4` | Reference-led, up to 30 s and 1080p (premium) |
| `seedance2_5` | Strongest reference control, up to 30 s (premium) |

If the tool says a model is unavailable, offer the others.

- `prompt`: one continuous shot in plain production language: the subject, the action, the camera, the light, the sound, and any spoken line in quotes. Don't repeat phrases.
- `duration_seconds`, `ratio` (`16:9`, `9:16`, `1:1`), `resolution`, `audio`: what the user chose. If a combination isn't allowed, the error lists what the model accepts.
- `reference_asset_ids`: saved images in order, when the video should show a real product, person or place.
- Leave `opening_frame_prompt` out unless an error asks for it.

## Call and report

Call `prepare_draft_media` with a new UUID as `request_id`. Reuse it with the same plan only to retry after a failure.

- `phase: reference_review_needed`: Studio has to check the chosen photos first. Share `studio_url` and ask the user to confirm the references there.
- Otherwise share `studio_url` and `customer_credits`, the quoted price in Cortex credits. A quote expires at `quote_expires_at`. Tell the user to open the link and choose **Make it** when they're happy.

Never say the media is made or attached at this point.

## Follow up

When the user comes back, call `get_post_draft` with `include_studio: true`. Each entry in `studio_projects` has:

- `phase`: `ready` (waiting for the user to start it), `generating`, `completed`, `failed` or `canceled`.
- `ready_asset_ids` against `expected_outputs`: how many outputs are saved so far.
- `attached`: whether the draft already uses those outputs. If it's false and outputs are ready, call `review_draft_media` with `ready_asset_ids` and share the link, so the user confirms the artwork.
- `recovery_action`: when set, something needs the user in Studio. Share the project's `studio_url`.

To reuse the same artwork on other drafts, make it once, then call `review_draft_media` for each other draft.
