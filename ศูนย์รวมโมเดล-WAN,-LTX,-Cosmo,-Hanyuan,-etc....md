### Driver ที่ควรติดตั้ง เวลาทำพวก เสียงหรือ วิดีโอ
```
source /workspace/venv/bin/activate
apt update && apt install -y ffmpeg
```
### ตัวEncoder สำหรับ Generate วิดีโอ

> [!NOTE]
> ตัว Encoder พื้นฐานเหล่านี้ สามารถโหลดได้จาก Model manager โดยตรง \
> BF16 เหมาะเอาไว้ Train model \
> FP16 เหมาะเจนคุณภาพสูง กินแรมเยอะ \
> FP8 เหมาะเจนคุณภาพกลาง ๆ ไว้ทดสอบ \
> [GGUF เหมาะกับเครื่องแรมไม่เยอะ](https://huggingface.co/city96/models)
 
clip_vision / clip_vision_h.safetensors \
vae / wan_2.1_vae.safetensors \
text_encoders / umt5_xxl_fp8_e4m3fn_scaled.safetensors 
[Clip Vision / open-clip-xlm-roberta-large-vit-huge-14_visual_fp32.safetensors](https://huggingface.co/Kijai/WanVideo_comfy/blob/main/open-clip-xlm-roberta-large-vit-huge-14_visual_fp32.safetensors)

### Custom Nodes ที่ควรลงเสริมช่วยเรื่องการเจน Video เซิสจาก Custom Manager \
[ComfyUI-VideoHelperSuite](https://github.com/Kosinkadink/ComfyUI-VideoHelperSuite) \
[ComfyUI_LayerStyle](https://github.com/chflame163/ComfyUI_LayerStyle) \
[ComfyUI-Easy-Use](https://github.com/yolain/ComfyUI-Easy-Use) \
[ComfyUI-KJNodes](https://github.com/kijai/ComfyUI-KJNodes) \
[ComfyUI-WanVideoWrapper](https://github.com/kijai/ComfyUI-WanVideoWrapper)

### Text to video model
[Comfy-Org/Wan2.1 t2v 14B (fp8_e4m3fn)](https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged/tree/main/split_files/diffusion_models) โหลดได้จาก Model Manager \
[Comfy-Org/Wan2.1 t2v 14B (fp16)](https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged/tree/main/split_files/diffusion_models) โหลดได้จาก Model Manager \
[Comfy-Org/Wan2.1 t2v 14B (fp8_scaled)](https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged/tree/main/split_files/diffusion_models) โหลดได้จาก Model Manager \
[Comfy-Org/Wan2.1 t2v 1.3B (bf16)](https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged/tree/main/split_files/diffusion_models) โหลดได้จาก Model Manager \

[Wan-AI/Wan2.1-VACE-14B](https://huggingface.co/Wan-AI/Wan2.1-VACE-14B)  \
[vrgamedevgirl84/Wan14BT2VFusioniX](https://huggingface.co/vrgamedevgirl84/Wan14BT2VFusioniX)  \
8 Steps [QuantStack/Wan2.1_T2V_14B_FusionX_VACE](https://huggingface.co/QuantStack/Wan2.1_T2V_14B_FusionX_VACE) \
8 Steps [QuantStack/Wan2.1_T2V_14B_FusionX_VACE-GGUF](https://huggingface.co/QuantStack/Wan2.1_T2V_14B_FusionX_VACE-GGUF)


### Image to Video model
หลัก ๆ โหลดตัวพื้นฐานได้จาก Moedel Manager, หาตัว 480p fp8 เอามาทดลอง แล้วค่อยใช้ fp16 ตัวใหญ่ เวลาจะเอาคุณภาพจริงๆ ตัวอย่างเช่น
[Comfy-Org/Wan2.1 i2v 480p 14B (fp16)](https://huggingface.co/Kijai/WanVideo_comfy/resolve/main/Wan2_1-I2V-ATI-14B_fp8_e4m3fn.safetensors)

### Video to video model

### Lora

[alibaba-pai/Wan2.1-Fun-Reward-LoRAs](https://huggingface.co/alibaba-pai/Wan2.1-Fun-Reward-LoRAs) \
8 step LoRa [vrgamedevgirl84/Wan14BT2VFusioniX](https://huggingface.co/vrgamedevgirl84/Wan14BT2VFusioniX/tree/main/FusionX_LoRa) \
[Wan21_CausVid_14B_T2V_lora_rank32_v2.safetensors](https://huggingface.co/Kijai/WanVideo_comfy/blob/main/Wan21_CausVid_14B_T2V_lora_rank32_v2.safetensors) \
Wan21_CausVid_bidirect2_T2V_1_3B_lora_rank32.safetensors
[Lightxv2 lora](https://huggingface.co/Kijai/WanVideo_comfy/tree/main/Lightx2v)
