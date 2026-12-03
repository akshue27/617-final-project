# 617-final-project: Predicting Modality Degradation in Vision-Language Models under Compression 

The following project examines and aims to predict how both modalities (vision, text) in CLIP (OpenCLIP
ViT-B32) perform under compression of various kinds. Alignment is traced as the modalities' encoders are 
compressed; we assess which modality collapses first and whether this can be predicted from the geometry
of the uncompressed encoders'.

### Repository
- `CLIP_Compression.ipynb`: experiment notebook ("Run All" on a GPU)
- `report.pdf`: final write-up
- `figures/`: all generated figures (spectra, sweeps, weight flatness, simulation)
- `results/`: all numerical results (JSON) and saved spectra
- `refs.bib`: references

Embeddings are not included in the GitHub due to exceeding the file size limit. 

### Data, Model
- **Model:** OpenCLIP ViT-B/32 (`laion2b_s34b_b79k`; also `openai` for generalization)
- **Data:** MS-COCO val2017 (retrieval), CIFAR-100 (zero-shot baseline)
- **Metrics:** Recall@K, zero-shot top-1, per-modality collapse point

### Running
Open the notebook in Colab, set a GPU runtime, and `Run all`. 
Set the `PROJECT` path at the top to your own Drive folder.

View all files at the following link: [Google Drive](https://drive.google.com/drive/folders/11SGxu6YWcTnZWVbdF1KGFWwBRNj_rVAs?usp=drive_link). 
