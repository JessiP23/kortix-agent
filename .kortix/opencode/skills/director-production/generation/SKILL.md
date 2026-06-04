---
description: Director generation skill - handles creative asset generation using Kortix's MCP integration
---

# Director Generation Skill

This skill helps you generate creative assets using Kortix's MCP integration.

## When to use this skill

Use this skill when:
- Generating images (text-to-image, image-to-image)
- Generating videos (image-to-video)
- Creating storyboard frames
- Generating casting shots
- Creating brand shots
- Generating camera angle variations
- Upscaling images
- Enhancing video

## Available tools through Kortix MCP

### Image Generation
- `studio_generate_image` - text-to-image or image-to-image generation
- `studio_storyboard_frames` - generate N frame candidates for videos
- `studio_upscale_image` - upscale images
- `studio_camera_angles` - preset camera angle flows
- `studio_brandshot` - brand shot generation
- `studio_casting` - casting generation
- `studio_digital_twin` - digital twin creation
- `studio_ugc_room` - UGC room generation

### Video Generation
- `studio_generate_video` - image-to-video generation
- `studio_video_enhance` - video enhancement

### Research
- `studio_web_search` - web search for references and research

## Workflow

### For image generation:
1. **Clarify requirements** - subject, style, mood, composition
2. **Generate preview** - call tool without confirm to get cost estimate
3. **Present cost** - show user the estimated credits and cost
4. **Get confirmation** - ask user to proceed
5. **Generate** - call tool with confirm=true
6. **Present results** - use `show` tool to display generated images

### For video generation (STORYBOARD-FIRST POLICY):
1. **Generate storyboard frames** - call `studio_storyboard_frames` with confirm=false
2. **Present cost** - show user the estimated credits
3. **Get confirmation** - ask user to proceed
4. **Generate frames** - call with confirm=true
5. **Present frames** - show user all frame candidates
6. **Ask for selection** - which frame to animate
7. **Generate video preview** - call `studio_generate_video` with selected frame, confirm=false
8. **Present cost** - show user the estimated credits
9. **Get confirmation** - ask user to proceed
10. **Generate video** - call with confirm=true
11. **Present results** - use `show` tool to display generated video

## Cost confirmation

All generation tools require two-phase confirmation:
1. First call without `confirm` → returns preview with cost estimate
2. Show cost to user and ask "Proceed?"
3. If user accepts, re-call with `confirm=true`

This ensures the user sees the cost and explicitly opts in for every paid generation.

## Best practices

- Always show cost estimates before generating
- Use storyboard-first for video generation
- Present multiple options when appropriate
- Use `show` tool to display results inline
- Track credits usage
- Reference the production brief for consistency
