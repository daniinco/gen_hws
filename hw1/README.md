HW_1_part_A.ipynb — нуотбук а
HW_1_part_B.ipynb — ноутбук b

runs/vae/20261127-192543-660451/ — логи обучения VAE за 20 эпох - лоссы, изображения, граф модели и результат редактирования при alpha = 1
runs/alpha_comparison/ — сравнение alpha = 0, 0.5, 1, 2 на оицах
runs/stylegan/20261127-212900-811151/ — логи обучения GAN за 20 эпох, генерация лиц, интерполяция и style mixing

runs/stylegan/20261127-225826-378067/ — логи GAN с R1 за 10 эпох, генерация лиц, интерполяция и style mixing

Для просмотра видимо надо написать из hw1

```bash
tensorboard --logdir runs
```
После запуска открыть http://localhost:6006.

vae_checkpoint_epoch_20.pth — веса VAE после 20 эпох
stylegan_G_epoch_20.pth — веса генератора GAN после 20 эпох
stylegan_D_epoch_20.pth — веса дискриминатора GAN после 20 эпох
stylegan_G_epoch_10.pth — веса генератора GAN с R1 после 10 эпох
stylegan_D_epoch_10.pth — веса дискриминатора GAN с R1 после 10 эпох

Примеры изображений из финального GAN с R1 после 10 эпох:

Генерация лиц - images/stylegan_generation.png
Интерполяция - images/stylegan_interpolation.png
Style mixing - images/stylegan_mixing.png
