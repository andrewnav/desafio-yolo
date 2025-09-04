# Desafio YOLO - Detecção de Objetos

Este projeto foi desenvolvido como parte de um desafio prático para treinar e avaliar uma rede YOLO utilizando um subconjunto do dataset COCO.

## 🚀 Objetivo
- Criar uma base de dados rotulada (ou utilizar COCO já rotulado).
- Treinar a rede YOLO em duas ou mais classes.
- Realizar inferência em imagens de validação, exibindo os objetos detectados.

## 🛠️ Como o projeto foi construído
O desenvolvimento foi realizado em **Google Colab**, adaptado para rodar em **CPU** por conta de limitações de GPU gratuitas.  
Para testes rápidos, foram usadas configurações reduzidas:
- Imagens por classe: **~200**
- Tamanho da imagem: **320px**
- Batch size: **10**
- Epochs: **3–20**

⚠️ Esses parâmetros podem ser ajustados (ex.: aumentar `epochs`, `img` para 640, etc.) para obter **melhores resultados** quando houver acesso a GPU.
