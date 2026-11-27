HW_1_part_A.ipynb — нуотбук а
HW_1_part_B.ipynb — ноутбук b

runs/vae/20261127-192543-660451/ — логи обучения VAE за 20 эпох - лоссы, изображения, граф модели и результат редактирования при alpha = 1
runs/alpha_comparison/ — сравнение alpha = 0, 0.5, 1, 2 на оицах

Для просмотра видимо надо написать из hw1

```bash
tensorboard --logdir runs
```
После запуска открыть http://localhost:6006.

vae_checkpoint_epoch_20.pth — веса VAE после 20 эпох
