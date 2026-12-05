# Medical Imaging AI Analysis for Rehabilitation — Companion Notebooks

Practice notebooks for the textbook **_Medical Imaging AI Analysis for Rehabilitation_** (1st edition, 2026; Wansuk Choi, Taeseok Choi, Seoyoon Heo, Yusung Jang et al.), published by the **Korean Society for Artificial Intelligence in Rehabilitation (KSAIR)** — [ksair.org](https://ksair.org).

Each chapter has one Google Colab notebook that reproduces the chapter's tables and figures from **real, openly licensed X-ray, CT and ultrasound images**. No installation is needed: click **Open in Colab** next to a chapter.

## Notebooks

| Ch | Chapter | Methods | Images | Run |
|---|---|---|---|---|
| 1 | Medical Images as Data: Modalities, Pixels and Windowing | DICOM header; HU windowing; bit depth and matrix (PSNR/SSIM) | NEMA CT sample; PneumoniaMNIST | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/y3korea/ksair-medical-imaging-ai-for-rehabilitation/blob/main/notebooks/Ch01_Medical_Images_as_Data_Modalities_Pixels_and_Windowing.ipynb) |
| 2 | Machine Learning and Deep Learning Fundamentals | Convolution by hand; logistic regression vs MLP; learning curves | PneumoniaMNIST | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/y3korea/ksair-medical-imaging-ai-for-rehabilitation/blob/main/notebooks/Ch02_Machine_Learning_and_Deep_Learning_Fundamentals.ipynb) |
| 3 | Image Preprocessing, Normalisation and Data Augmentation | Intensity normalisation; CLAHE; augmentation pitfalls | BreastMNIST | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/y3korea/ksair-medical-imaging-ai-for-rehabilitation/blob/main/notebooks/Ch03_Image_Preprocessing_Normalisation_and_Data_Augmentation.ipynb) |
| 4 | Image Classification: Fracture Detection | HOG + SVM vs pixels; bootstrap CI; ROC by body region | FracAtlas | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/y3korea/ksair-medical-imaging-ai-for-rehabilitation/blob/main/notebooks/Ch04_Image_Classification_Fracture_Detection.ipynb) |
| 5 | Image Segmentation and Overlap Metrics | Dice, IoU, Hausdorff; size effect; random-forest pixel segmentation | Muscle ultrasound | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/y3korea/ksair-medical-imaging-ai-for-rehabilitation/blob/main/notebooks/Ch05_Image_Segmentation_and_Overlap_Metrics.ipynb) |
| 6 | Musculoskeletal Alignment from Radiographs: Axes and Angles | Semi-automatic shaft axes; sensitivity analysis; ICC and Bland-Altman | FracAtlas knee AP (+ simulated landmarks) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/y3korea/ksair-medical-imaging-ai-for-rehabilitation/blob/main/notebooks/Ch06_Musculoskeletal_Alignment_from_Radiographs_Axes_and_Angles.ipynb) |
| 7 | Quantitative Muscle Ultrasound: Echo Intensity and Cross-Sectional Area | Echo intensity and area; AUROC; auto-vs-manual agreement | Muscle ultrasound | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/y3korea/ksair-medical-imaging-ai-for-rehabilitation/blob/main/notebooks/Ch07_Quantitative_Muscle_Ultrasound_Echo_Intensity_and_Cross_Sect.ipynb) |
| 8 | Gait and Motion Video Analysis with Pose Keypoints | Heel-strike detection; symmetry index; error propagation | Simulated keypoints | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/y3korea/ksair-medical-imaging-ai-for-rehabilitation/blob/main/notebooks/Ch08_Gait_and_Motion_Video_Analysis_with_Pose_Keypoints.ipynb) |
| 9 | Evaluating AI Performance: ROC, Confidence Intervals and Calibration | DeLong test; bootstrap CI; operating point; calibration | PneumoniaMNIST | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/y3korea/ksair-medical-imaging-ai-for-rehabilitation/blob/main/notebooks/Ch09_Evaluating_AI_Performance_ROC_Confidence_Intervals_and_Calib.ipynb) |
| 10 | Bias, Shortcuts, Generalisation and Explainability | Metadata shortcut; external validation; occlusion sensitivity | FracAtlas; PneumoniaMNIST; ChestMNIST | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/y3korea/ksair-medical-imaging-ai-for-rehabilitation/blob/main/notebooks/Ch10_Bias_Shortcuts_Generalisation_and_Explainability.ipynb) |
| 11 | Body Composition from CT and MRI: Muscle Area, Fat Infiltration and Fat Fraction | HU bands; skeletal muscle index; Dixon fat fraction | NEMA CT sample; MRI phantom | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/y3korea/ksair-medical-imaging-ai-for-rehabilitation/blob/main/notebooks/Ch11_Body_Composition_from_CT_and_MRI_Muscle_Area_Fat_Infiltratio.ipynb) |
| 12 | Transfer Learning and Foundation Models with Small Data | Pre-training on adult films; learning curves; linear probing | ChestMNIST; PneumoniaMNIST | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/y3korea/ksair-medical-imaging-ai-for-rehabilitation/blob/main/notebooks/Ch12_Transfer_Learning_and_Foundation_Models_with_Small_Data.ipynb) |
| 13 | Clinical Validation: Reader Studies, Automation Bias and Performance Monitoring | Multi-reader study; automation bias; drift monitoring (PSI) | PneumoniaMNIST; ChestMNIST (+ simulated readers) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/y3korea/ksair-medical-imaging-ai-for-rehabilitation/blob/main/notebooks/Ch13_Clinical_Validation_Reader_Studies_Automation_Bias_and_Perfo.ipynb) |
| 14 | Radiology Reports, Language Models and Structured Information | Rule-based extraction with negation; LLM schema and faithfulness check | Synthetic reports | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/y3korea/ksair-medical-imaging-ai-for-rehabilitation/blob/main/notebooks/Ch14_Radiology_Reports_Language_Models_and_Structured_Information.ipynb) |

## How to use

1. Click **Open in Colab** for the chapter you want. You need a Google account.
2. In Colab, choose **File → Save a copy in Drive** so that your changes are kept.
3. Choose **Runtime → Run all**. On first use each notebook downloads the images it needs into a `data/` folder (MedMNIST files from Zenodo, and a 46 MB bundle of the FracAtlas and ultrasound subsets plus a 4 MB gallery of six radiographs from this repository). If Colab warns that the notebook was not authored by Google, review it and choose **Run anyway**.
4. Tables (CSV) and figures (PNG, 300 dpi) are written to `outputs/` in the Colab file panel. Download them before the session ends; Colab resets idle sessions.
5. A fixed seed (`SEED = 2026`) gives the same numbers as the book.

The notebooks are saved with their outputs, so you can compare your results with the book before running them.

### Running locally (optional)

```bash
git clone https://github.com/y3korea/ksair-medical-imaging-ai-for-rehabilitation.git
cd ksair-medical-imaging-ai-for-rehabilitation
python -m pip install -r requirements.txt jupyter
jupyter lab notebooks/
```

## Image sources and licences

Every image used comes from a dataset released under the **Creative Commons Attribution 4.0 (CC BY 4.0)** licence, is distributed with an open-source library, or is simulated. Cite the original datasets when you reuse them:

| Dataset | Modality | Licence | Citation |
|---|---|---|---|
| MedMNIST v2 / MedMNIST+ (PneumoniaMNIST, BreastMNIST, ChestMNIST) | Chest X-ray, breast ultrasound | CC BY 4.0 | Yang J, et al. Sci Data. 2023;10:41. doi:10.1038/s41597-022-01721-8; data doi:10.5281/zenodo.10519652 |
| FracAtlas | Musculoskeletal X-ray | CC BY 4.0 | Abedeen I, et al. Sci Data. 2023;10:521. doi:10.1038/s41597-023-02432-4; data doi:10.6084/m9.figshare.22363012 |
| Transverse muscle ultrasound (Polito–Radboud) | Muscle ultrasound | CC BY 4.0 (code MIT) | Marzola F, et al. Comput Biol Med. 2021;135:104623. doi:10.1016/j.compbiomed.2021.104623; data doi:10.17632/3jykz7wz8d.1 |
| NEMA CT sample (`CT_small.dcm`) | CT | Distributed with pydicom | pydicom test data |

**`data/b3_bundle.tar.part00`–`part12`** and **`data/b3_gallery.tar.part00`–`part01`** contain derivatives made for this book: FracAtlas images padded to square and resized to 128 × 128 (all fractured images plus 1,000 randomly chosen non-fractured ones), ten full-resolution FracAtlas radiographs (four in the bundle, six in the gallery) with the COCO fracture annotations, one transverse ultrasound image per subject with its manual mask resized to 252 × 240, and the subject-level grey-level table distributed with the ultrasound dataset. They are shared under CC BY 4.0 with attribution to the original authors listed above. The notebooks verify the bundle's SHA-256 checksum and fall back to the original sources if it is unavailable.

Images are used for teaching only. They are not diagnostic examples, and nothing in this repository is a medical device.

## About the results

- Results describe these public teaching datasets. They are small, sometimes low-resolution (28–128 pixels) and drawn from specific populations; they must **not** be cited as clinical performance of any method.
- Sections that use simulated data (landmarks for HKA and Cobb angles, gait keypoints, reader scores, the MRI phantom, radiology reports) are labelled *simulated* in the notebooks and in the book.
- Never upload identifiable patient images to Colab or to this repository.

## Versions

| Book | Notebook release |
|---|---|
| 1st edition (2026) | `v1.0` |

Corrections after publication are listed in the [releases](https://github.com/y3korea/ksair-medical-imaging-ai-for-rehabilitation/releases). The notebooks are tested automatically every month on GitHub Actions.

## Reporting problems

Open an [issue](https://github.com/y3korea/ksair-medical-imaging-ai-for-rehabilitation/issues) with the chapter number, the cell that failed and the error message.

## Licence and citation

- Code in this repository: MIT Licence (see `LICENSE`).
- Image data: CC BY 4.0, owned by the original dataset authors (see the table above).
- The text of the book is protected by copyright and is not part of this repository.
- To cite the notebooks, use the **Cite this repository** button (from `CITATION.cff`).
