##
By Alchemist Talk #11 Advanced AI Upscale

ผู้สอน K. Ben https://www.facebook.com/snapmingle

วิดีโอจาก Live https://youtube.com/playlist?list=PLSPWSpkmItyJUvWr-PMZd-XROahoVW9EK&si=ryAVy0WjQbs8lGU-

Download WF, และบทเรียน
https://tinyurl.com/upscale-tuts

เครื่องมือ https://image-tile-pro-by-snapmingle.lovable.app/

Note จากที่เรียน คร่าวๆ

**บทเรียนที่ 1** 
1. จาก ภาพ 1MP เอาไปขยายใน photoshop 4x
2. Crop เฉพาะ ส่วนเสื้อผ้า
3. Ctrl+j, Convert to smart obj, double click, export to web (1536px)
4. Comfyui Workflow 1 (resize 1/2 ของ export tile 1536 x 1536 แบบตัวอย่าง)
....
### ความหมาย ชื่อ มาจาก Dataset

**ชุดข้อมูล Nomos8k** คือชุดข้อมูลรูปภาพที่ประกอบด้วยภาพถ่ายจริงจำนวนประมาณ 8,492 ภาพ ซึ่งได้รับการรวบรวมและคัดเลือกมาเป็นพิเศษเพื่อใช้ในการฝึกปัญญาประดิษฐ์ (AI) โดยเฉพาะอย่างยิ่งสำหรับงานด้าน Super-Resolution (SR) หรือการเพิ่มความละเอียดของภาพให้สูงขึ้น

หัวใจหลักของ Nomos8k คือการเป็นชุดข้อมูลที่เน้น ภาพถ่ายในโลกแห่งความเป็นจริง (Real-world photographs) ซึ่งแตกต่างจากชุดข้อมูลอื่น ๆ ที่อาจมีภาพการ์ตูน อะนิเมะ หรือภาพที่สร้างจากคอมพิวเตอร์ปะปนอยู่ ทำให้โมเดล AI ที่ฝึกด้วย Nomos8k มีความสามารถในการเพิ่มความละเอียดของภาพถ่ายทั่วไปในชีวิตประจำวันได้อย่างเป็นธรรมชาติและสมจริง

[การเตรียม Dataset YT](https://www.youtube.com/watch?v=MQis5kQ99mw)

**FFHQ (Flickr-Faces-HQ)** คือชุดข้อมูล (dataset) ขนาดใหญ่ที่ประกอบด้วย ภาพใบหน้ามนุษย์คุณภาพสูงจำนวน 70,000 ภาพ ซึ่งเผยแพร่โดย NVIDIA ในปี 2019. ชุดข้อมูลนี้ได้กลายมาเป็นมาตรฐานสำคัญในวงการวิจัยปัญญาประดิษฐ์ (AI) โดยเฉพาะอย่างยิ่งสำหรับงานที่เกี่ยวข้องกับการสังเคราะห์และจัดการภาพใบหน้า (face synthesis and manipulation).

**NomosUni** เป็นชุดข้อมูลรูปภาพขนาดใหญ่ที่ออกแบบมาเพื่อเป็นชุดข้อมูล "สากล" (Universal) สำหรับการฝึกโมเดล AI ประเภท Super-Resolution. หัวใจหลักของ NomosUni คือการผสมผสานภาพจากหลายประเภทและสไตล์ที่แตกต่างกันอย่างสิ้นเชิง เพื่อให้โมเดล AI ที่ฝึกจากชุดข้อมูลนี้มีความสามารถรอบด้าน สามารถเพิ่มความละเอียดให้กับภาพได้หลากหลายชนิด ไม่จำกัดอยู่แค่ภาพถ่ายจริงเพียงอย่างเดียว ภาพถ่ายจริง (Real-world photos): คล้ายกับชุดข้อมูล Nomos8k, ภาพวาดและการ์ตูน (Anime/Cartoon): ภาพตัวละครและฉากสไตล์อนิเมะ, ภาพเรนเดอร์ 3 มิติ (3D Renders): ภาพที่สร้างจากโปรแกรมคอมพิวเตอร์กราฟิกส์, ภาพศิลปะดิจิทัล (Digital Art): ภาพวาดแนวอื่น ๆ

### กลุ่ม Upscale ภาพเหมือน
<img width="400"  alt="4xNomos8kHAT-L_otf" src="https://github.com/user-attachments/assets/e5de3b5f-eea1-4c8d-9fc7-1ad1a6f142b0" /> <br>
[4x-Nomos8kHAT-L-otf](https://openmodeldb.info/models/4x-Nomos8kHAT-L-otf)  <br>
[4xNomos8k_atd_jpg](https://openmodeldb.info/models/4x-Nomos8k-atd-jpg)ภาพถ่าย แต่ยังมี noise <br>
[ClearRealityV1](https://openmodeldb.info/models/4x-ClearRealityV1) upscale ขน ผม  <br>

โมเดลถูกเทรนจาก [FFHQ dataset](https://datasets.activeloop.ai/docs/ml/datasets/ffhq-dataset/) <br>

---

### กลุ่ม Upscale Vector


---
### กลุ่ม Upscale 2D การ์ตูน

<img width="400"  alt="4xRealESRGAN" src="https://github.com/gordon123/learn2ComfyUI/blob/main/image/img/4xRealESRGAN.png" /> <br>

[RealESRGAN](https://openmodeldb.info/?t=arch%3Aesrgan)


Upscale ตัวอักษร ลายเส้นขาวดำ[NMKD Typescale](https://openmodeldb.info/models/8x-NMKD-Typescale)

---
### กลุ่ม Upscale 3D Object

