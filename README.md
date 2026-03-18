RPG Maker Character Portrait Workflow Summary

Purpose:
This workflow is tuned specifically for RPG Maker style character portraits. It redraws small source character images into cleaner modern anime portrait art while keeping the original character identity, colors, and simple pose. It is optimized more for portrait / character-sheet style outputs than for full complex scenes.

Main models / systems used:
- Main SDXL anime checkpoint
- Anime style LoRA
- microsoft/Florence-2-large
- CLIP-ViT-H-14-laion2B-s32B-b79K
- ip-adapter-plus_sdxl_vit-h
- controlnet-union-sdxl
- RMBG-2.0

Recommended support preprocessors:
1. Zoe Depth Map
2. Anime Lineart
3. OpenPose (optional / available for structure help)

What each part is for:
- Main checkpoint = final portrait redraw model
- LoRA = pushes the result toward the target anime style
- Florence2 = automatic image description / prompt help
- JoyTag = automatic anime-style tag extraction
- IPAdapter = reference-style guidance from the sample image
- Zoe Depth = preserves overall body / portrait shape
- Anime Lineart = preserves silhouette and line structure
- OpenPose = available for pose guidance if needed
- RMBG-2.0 = optional background removal for transparent portrait output

Workflow focus:
- Best for RPG Maker character portraits and simple standing character images
- Better for single characters than complex scenes
- Can output with or without background removal
- Built to preserve original colors, especially skin, hair, eyes, and fantasy skin tones

Basic flow:
Batch / input image -> Florence2 + JoyTag prompt support -> IPAdapter reference guidance -> ControlNet guided portrait redraw -> optional RMBG background removal -> resize back to output dimensions -> save image

Important notes:
- Use a square IPAdapter reference image when possible
- Background removal is optional and intended for clean portrait cutouts
- This workflow is portrait-focused, not tuned for complex multi-character scenes

Main models used in this workflow:
- Main checkpoint: anitoonPonyXL_v50.safetensors
- LoRA: SDXL_Niji_V6_DLC_LoRA_v4.safetensors
- Florence model: microsoft/Florence-2-large
- CLIP Vision model required for IPAdapter: CLIP-ViT-H-14-laion2B-s32B-b79K
- IPAdapter model: ip-adapter-plus_sdxl_vit-h
- ControlNet model: controlnet-union-sdxl.safetensors
- Background removal model: RMBG-2.0

Custom nodes / extensions used:
- Florence2 nodes
- CXH_JoyTag / Comfyui Joytag
- ComfyUI_IPAdapter_plus
- ComfyUI-ControlNet-Aux
- WAS Node Suite
- KJNodes
- ComfyUI-Image-Saver
- rgthree-comfy
