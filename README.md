# Generative AI Literacy Training Improves Intelligence Analysts' Discrimination of Real and AI-Generated Images

This repository contains the replication materials for the paper. It includes the code and de-identified data needed to reproduce the analyses.

## Data and Stimuli

- The 50 AI-generated images used as stimuli are included in `data/images_ai_generated/`.
- The 47 real-photograph stimuli are not redistributed here for copyright reasons. Their filenames are listed in `data/image_metadata.csv` (rows with `fake == 0`).
- Open and run the Jupyter notebook `Analyst_Image_Detection.ipynb`.

## Data Files

### 1. Trial Responses (`data/trial_responses.csv`)
Image-level judgments from 32 intelligence analysts. Each row is one trial. Columns: hashed `user_id`, `video` (image filename), `guess_fake`, `guess_real`, `guess`, `seen`, `viewing_order`, `time_created`, `participant_comment`, `experiment_group`.

### 2. Image Metadata (`data/image_metadata.csv`)
Per-image metadata: `filename`, `fake` (1 = AI-generated, 0 = real), `pose_category`, `group`.

### 3. Paired Images (`data/paired_images.csv`)
Real–fake stimulus pairing structure used for pair-accuracy and stimulus-level analyses.

### 4. Image Covariates (`data/image_covariates_cv.csv`)
Computer-vision-derived image features for the stimulus set.

### 5. Participant Background Survey (`data/participant_background_survey.csv`)
Pre-study background survey responses: hashed `user_id`, `forensics_exp`, `media_formats`, `gen_ai_frequency`, `ai_image_count`.

### 6. Analyst Comments
- `data/analyst_comments_all.csv` — all 365 comments from 24 analysts.
- `data/analyst_comments_coded.csv` — LLM-coded with the artifact taxonomy from Kamali et al. (2024).
- `data/analyst_comments_paired.csv` — subset from the 11 analysts with both pre- and post-training comments.

## Reproducing the Analyses

```bash
git clone https://github.com/negarkamali/analyst-image-detection.git
cd analyst-image-detection
pip install -r requirements.txt
jupyter notebook Analyst_Image_Detection.ipynb
```

All analyses read directly from the `data/` subfolder.

## Ethics

This study was determined exempt from Northwestern University's IRB. All participants provided informed consent. All identifiers in this repository are hashed (no names, emails, IP addresses, or other PII).

## Citation

If you use this dataset or code, please cite:

```bibtex
@inproceedings{kamali2026analyst,
  author = {Negar Kamali and Candice Rockell Gerstner and Jessica Hullman and Matthew Groh},
  title  = {Generative AI Literacy Training Improves Intelligence Analysts' Discrimination of Real and AI-Generated Images},
  year   = {2026}
}
```
