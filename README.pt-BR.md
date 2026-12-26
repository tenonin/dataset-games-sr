# SRGame: dataset de super-resolução de imagens para jogos

[English](README.md)

A super-resolução reconstrói uma imagem nítida a partir de outra em baixa resolução. Os jogos usam essa técnica para rodar mais rápido sem perder qualidade, mas as redes por trás dela raramente divulgam os dados de treino. O SRGame é um dataset de imagens de jogos feito para essa pesquisa, criado no meu TCC na CESAR School, em 2022.

![O mesmo quadro de Skyrim em quatro versões: original, bicúbico, bicúbico com borrão e bicúbico com ruído sal e pimenta](docs/degradations.jpg)

*Recorte de um quadro de Skyrim e suas versões reduzidas 4 vezes.*

## O dataset

**2.441 imagens de 9 jogos**, todas em PNG e 1920×1080:

| Origem | Jogos | Coletadas | Mantidas |
| --- | --- | --- | --- |
| Atronach Detector (Skyrim) | 1 | 2.400 | 2.259 |
| Envios de voluntários | 8 | 253 | 182 |
| **Total** | **9** | **2.653** | **2.441** |

As imagens em outra resolução foram retiradas. Cada imagem mantida tem versões em baixa resolução em três escalas e três tipos de degradação: bicúbico, bicúbico + borrão e bicúbico + sal e pimenta.

Este repositório tem os scripts de processamento e o TCC completo. As imagens não estão incluídas.

## Resultados

Cada imagem em baixa resolução foi ampliada de volta com interpolação bicúbica e comparada com a original. Isso serve de referência para modelos de super-resolução. Os valores são PSNR (dB) / SSIM, e quanto maior, melhor.

| Degradação | 2x | 3x | 4x |
| --- | --- | --- | --- |
| Bicúbico | 34,96 / 0,968 | 31,11 / 0,938 | 28,89 / 0,907 |
| Bicúbico + borrão | 29,73 / 0,908 | 28,16 / 0,874 | 26,98 / 0,848 |
| Bicúbico + sal e pimenta | 23,00 / 0,754 | 19,72 / 0,661 | 16,96 / 0,556 |

O ruído pesa mais que a resolução: uma imagem reduzida 2 vezes com sal e pimenta tem resultado pior que uma reduzida 4 vezes sem ele.

## Scripts

Rode a partir da pasta `models`, nesta ordem:

| Script | O que faz |
| --- | --- |
| `check_resolution.py` | Move para outra pasta as imagens que não têm 1920 pixels de largura |
| `downscale.py` | Cria as versões em baixa resolução (50%, 35% e 25% do tamanho original) |
| `upscale.py` | Amplia de volta com interpolação bicúbica |
| `psnr_ssim.py` | Calcula o PSNR e o SSIM médios |

O `salt_pepper.py` tem a função de ruído usada pelo `downscale.py`, o `rename.py` copia imagens para a pasta principal e o `log.txt` guarda as métricas originais.

```bash
pip install opencv-python scikit-image matplotlib
```

Os scripts usam caminhos fixos do Windows. Antes de rodar, troque os caminhos no início de cada arquivo e dentro das chamadas `cv2.imwrite`, e crie as pastas de saída, porque o OpenCV não as cria.

## Leia mais

- [TCC completo](_TCC____Lucas_Tenorio%20(5).pdf)
- [Dissertação de mestrado](https://tenonin.github.io/?lang=pt#tese), que continua este trabalho treinando o Real-ESRGAN e o HAT com imagens de jogos

Por [Lucas Andrade Tenório](https://tenonin.github.io/?lang=pt). As imagens dos jogos pertencem às suas publicadoras.
