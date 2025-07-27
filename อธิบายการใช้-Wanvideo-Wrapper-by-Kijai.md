----- กำลังเขียน ------


WanVideo Block Swap

| Parameter         | Recommended Value       | Description                                  |
|------------------|-------------------------|----------------------------------------------|
| `blocks_to_swap` | 20 – 30 (max 40)        | Number of transformer blocks offloaded to CPU |
| `offload_img_emb`| `false` (or `true`)     | Whether to offload image embedding to CPU     |

- `blocks_to_swap = 20` is default; lower means faster but more VRAM use  
- Increasing improves VRAM but slows processing  
- Use `offload_img_emb = true` if image embedding is large
