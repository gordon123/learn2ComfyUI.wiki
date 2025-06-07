Welcome to the lean2ComfyUI wiki!

### การคำนวณค่า tensors ไม่ให้แตกต่าง ระหว่าง input image vs model

🧾 1. จากโค้ด wanvideo/modules/encoder.py <br>
```
self.patch_embed = PatchEmbed(
    img_size=(832, 480),
    patch_size=16,
    in_chans=3,
    embed_dim=768,
) 
```

จาก patch size = 16 <br>
ถ้า กว้าง 832 x ยาว 480 <br>
832/16=52 Tokens <br>
480/16=30 Tokens <br>

52x30=1560 tokens! <br>

เพราะงั้นเวลาเล่น กับ image to video, ต้องคำนึงถึงจำนวน Tokens = 1560/frame <br>

ถ้าจะ resize image ให้ถึงนึงถึง ```(w/16)*(H/16)=1560 เสมอ```  <br>

สมมติเรามีรูปขนาด 1024p x 1024p <br>

### Simple math node <br>
ต้องการ ```W ใช้สูตร floor(1560/floor(height/16))*16``` <br>
= จะเท่ากับ W384 x H1024 เพื่อได้ Token 1560/frame <br>

## 📦 ความหมายของ `[B, W, H, C]` ใน latent shape

| Index | ชื่อ              | ค่า  | ความหมาย |
|-------|-------------------|------|-----------|
| 1     | `B` = Batch size  | 1    | จำนวนภาพใน batch นี้ (คือรูปเดียว frame เดียวตอนนั้น) |
| 2     | `W` = Width       | 52   | จำนวน patch ด้านกว้าง (W = 832 / 16) |
| 3     | `H` = Height      | 30   | จำนวน patch ด้านสูง (H = 480 / 16) |
| 4     | `C` = Channel/Dim | 768  | ความยาวของ embedding vector (dimension ต่อ token) |

### 🧪embedding dim = 768 คืออะไร?
ค่ามาตรฐาน ViT/Transformer: <br>
ViT Base: 768 <br>
ViT Large: 1024 หรือ 1152 <br>

สรุป [1, 52, 30, 768] = 1 รูป, แบ่งเป็น 52x30 patch, patch แต่ละอันมีเวกเตอร์ขนาด 768 มิติ <br>
→ Patch กลายเป็น Token <br>
→ Token กลายเป็น vector <br>
→ Vector ถูกหมุนด้วย RoPE <br>
→ ป้อนเข้า Transformer เพื่อให้วิดีโอเข้าใจภาพขยับ! 🎥🧠 <br>

<img src="https://github.com/gordon123/learn2ComfyUI/blob/main/image/wan-tensors.png?raw=true" alt="WAN Tensor Flow" width="600"/>







