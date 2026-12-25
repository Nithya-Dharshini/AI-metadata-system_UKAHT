# UKAHT Image Filtering System :

Automated description and search for the UK Antarctic Heritage Trust (UKAHT) photo archive.

## Table of Contents
  * [Preview](#preview)
  * [Overview](#overview)
  * [Motivation & Goal](#motivation--goal)
  * [Technical Aspect](#technical-aspect)
  * [Installation](#installation)
  * [Run (Linux and macOS)](#run-linux-and-macos)
  * [Deployment on AWS (Cloud)](#deployment-on-aws-cloud)
  * [Directory Tree](#directory-tree)
  * [Bug / Feature Request](#bug--feature-request)
  * [Technologies Used](#technologies-used)
  * [Team](#team)
  * [License](#license)
  * [Credits](#credits)

## Preview
Archive photos are pixelated in these screenshots to keep them confidential.

### Home
Search the archive in plain English, browse by base, or see the latest uploads.

![Home page](docs/figures/homepage.jpg)

### Search
Results for “penguin”, ranked by match score, with filters for scene type, people, quality, date, duplicates and tags.

![Search page](docs/figures/search-example.jpg)

### Image details
The AI caption and tags for one photo, with camera metadata, quality scores, similar images and the original download.

![Image details page](docs/figures/image-details.jpg)

### Review queue
Staff confirm or correct AI tags, with uncertain images flagged. A second tab handles duplicates.

![Review queue page](docs/figures/review.jpg)

### Upload
Drag and drop new photos, which the AI pipeline can process automatically.

![Upload page](docs/figures/upload.jpg)

### Dataset statistics
An overview of the collection, metadata coverage and human corrections, downloadable as CSV or PDF.

![Dataset statistics page](docs/figures/stats.jpg)

## Overview
An image search web app (Angular, Express, MySQL) with a Python pipeline (PyTorch, Transformers, OpenCV, scikit-learn) that tags, describes, quality-scores, de-duplicates and ranks archive photos for human review. It uses pretrained CLIP and Florence-2 models to process 1,007 of 1,009 UKAHT archive photos, with 107 hand-labelled images used to calibrate and evaluate it. Florence-2 was chosen over BLIP for captions because its term corroboration was far higher (0.747 vs 0.209), while CLIP handles search and vocabulary tagging.

## Motivation & Goal
The archive holds photos of three historic British Antarctic bases, taken between 2009 and 2024. Camera metadata is nearly complete (94.5% have a capture date), but nothing records what a photo shows.

**Goal:** make the archive searchable by content, generate the missing descriptions automatically, and show how far each generated label can be trusted.

## Technical Aspect
1. **Ingest:** build an image inventory and extract EXIF metadata.
2. **Embed:** encode each image with CLIP (`openai/clip-vit-base-patch32`).
3. **Describe:** generate captions with Florence-2 (`microsoft/Florence-2-base`).
4. **Assess:** group near-duplicates and score sharpness and exposure.
5. **Tag:** assign terms from a controlled vocabulary of 176 terms using CLIP similarity thresholds.
6. **Score uncertainty:** flag images that need human review.
7. **Serve:** load results into MySQL and expose them through a REST API, a CLIP search service and an Angular interface. Human corrections override generated values.

### Evaluation

| Measure | Value |
|---|---|
| Client terms covered | 76 of 81 |
| Agreement between two annotators (mean Cohen's kappa) | 0.843 |
| Cross-validated mean F1, before and after threshold calibration | 0.434 to 0.482 |
| Uncertainty score against observed error | rho 0.335, p = 0.0003 |
| Term corroboration, Florence-2 vs BLIP | 0.747 vs 0.209 |

Florence-2 captions are much longer than BLIP's (about 88 words vs 9), which gives them more chances to mention a term.

### Known limitations
* The condition facet reaches only 0.489 annotator agreement.
* Four structure terms cannot be assigned without site maps.
* The committed outputs use image IDs generated randomly, so outputs from separate runs cannot be joined. `build_inventory.py` has the fix, but every stage must be re-run to apply it.

## Installation
Requirements: Python 3.13, Node.js 20, Angular CLI 17, MySQL 8.4.

```bash
git clone <repository-url>
cd <repository-folder>

# Python pipeline
cd pipeline
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
pip install pytest python-dotenv
cd ..

# API and web interface
(cd backend && npm install)
(cd frontend && npm install)
```

CLIP and Florence-2 download on first use (about 2 GB).

## Run (Linux and macOS)

### 1. Configure
Create `backend/.env`:

```bash
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_mysql_password
DB_NAME=ukaht
PORT=3000
```

The Python scripts in `pipeline/` read environment variables from the shell, so export them in each terminal that runs Python (or add them to `~/.bashrc` or `~/.zshrc`):

```bash
export DB_HOST=localhost
export DB_USER=root
export DB_PASSWORD='your_mysql_password'
export DB_NAME=ukaht
```

To use your local API, set `apiUrl` in `frontend/environments/environment.ts` to `http://localhost:3000/api`. It currently points to the deployed AWS instance.

### 2. Run the pipeline
Put the images in `pipeline/data/images/`, then run these in order:

```bash
cd pipeline
source .venv/bin/activate
export PYTHONPATH=src

python -m ukaht.ingest.build_inventory
python -m ukaht.ingest.extract_exif
python -m ukaht.tagging.clip_pipeline
python -m ukaht.enrich.florence_pipeline
python -m ukaht.assess.duplicate_img
python -m ukaht.assess.clip_cluster --threshold 0.92 \
    --quality-csv outputs/quality_scores.csv
python -m ukaht.assess.img_quality --cluster-csv outputs/clip_clusters.csv
python -m ukaht.tagging.classify_vocabulary
python -m ukaht.uncertainty.score \
    --index outputs/clip_index.csv \
    --embeddings outputs/clip_embeddings.npy \
    --quality outputs/quality_scores.csv \
    --descriptions outputs/florence_descriptions.csv \
    --annotations ../data/ground_truth/reference.csv \
    --thresholds config/vocabulary_thresholds.json \
    --weights measured \
    --output outputs
```

The last step needs the hand-labelled reference set, which is not in the repository.

### 3. Load the database
From the repository root:

```bash
mysql -u root -p < db/SQL/schema.sql
mysql -u root -p ukaht < db/SQL/add_uncertainty_columns.sql
cd pipeline
PYTHONPATH=src python -m ukaht.db.load_pipeline_outputs
```

### 4. Start the application
Use three terminals, each starting at the repository root:

```bash
# Terminal 1: search service
cd pipeline && source .venv/bin/activate
PYTHONPATH=src python -m ukaht.api.search_server

# Terminal 2: API
cd backend && npm start

# Terminal 3: web interface
cd frontend && npm start
```

Open `http://localhost:4200`.

### Tests
```bash
cd pipeline
PYTHONPATH=src python -m pytest tests/ -q
```

## Deployment on AWS (Cloud)
The system is deployed on Amazon Web Services in three tiers.

| Part | AWS service |
|---|---|
| Angular static build | S3, served through CloudFront |
| REST API, search service, queue worker | One EC2 instance |
| Metadata and embeddings | RDS (MySQL) |
| Photographs | Private S3 storage, accessed through time-limited signed URLs |
| Upload processing queue | SQS |

**Request flow:** CloudFront sends `/api` requests to EC2 and everything else to the frontend build, returning the app's entry page for unknown paths.

**Upload flow:** the browser uploads directly to S3 using a signed URL and then notifies the API, which records the image and adds a message to SQS. The worker processes it.

### Deployment steps
The AWS resources were set up in the console, so there is no infrastructure code in this repository.

1. Create the RDS MySQL database and load the two files in `db/SQL/`.
2. Create a private S3 bucket for photos and an SQS queue.
3. On EC2, install the project and set `DB_HOST`, `DB_USER`, `DB_PASSWORD`, `DB_NAME`, `STORAGE_TYPE=s3`, `AWS_REGION`, `AWS_BUCKET_NAME`, `SQS_QUEUE_URL` and `CORS_ORIGIN`. Give the instance an IAM role with access to the bucket and queue.
4. Fetch the RDS certificate bundle:
   ```bash
   curl -O https://truststore.pki.rds.amazonaws.com/global-bundle.pem
   ```
5. Keep these three processes running on EC2:
   ```bash
   (cd backend && npm start)
   (cd pipeline && PYTHONPATH=src python -m ukaht.api.search_server)
   (cd pipeline && PYTHONPATH=src python -m ukaht.worker.sqs_worker)
   ```
6. Set `apiUrl` in `frontend/environments/environment.ts`, run `npm run build` in `frontend/`, upload the build to S3 and configure CloudFront.

Horizontal scaling of workers was designed but not implemented.

## Directory Tree
```
├── pipeline/              offline processing
│   ├── src/ukaht/
│   │   ├── ingest/        inventory, EXIF, single-image encoding
│   │   ├── enrich/        Florence-2 descriptions
│   │   ├── assess/        quality scoring, duplicate detection
│   │   ├── tagging/       CLIP, vocabulary, calibration, evaluation
│   │   ├── uncertainty/   uncertainty scoring and validation
│   │   ├── db/            loading outputs into MySQL
│   │   ├── api/           search service
│   │   └── worker/        queue worker for uploads
│   ├── config/            model settings, thresholds
│   ├── outputs/
│   ├── tests/
│   └── requirements.txt
├── backend/               Express REST API
├── frontend/              Angular interface
├── db/                    schema and setup notes
├── evaluation/            evaluation code and results
├── docs/                  vocabulary and technical write-up
├── .github/workflows/     CI checks
└── README.md
```

## Bug / Feature Request
Open an issue in this repository. For a bug, include the search query or action, what you expected and what happened. Do not attach archive images or credentials.

## Technologies Used
| Area | Tools |
|---|---|
| Models | CLIP, Florence-2 (BLIP for comparison) |
| Pipeline | Python, PyTorch, Transformers, OpenCV, pandas, NumPy, scikit-learn, SciPy, Flask |
| Backend | Node.js, Express, MySQL |
| Frontend | Angular 17, TypeScript |
| Cloud | AWS S3, CloudFront, EC2, RDS, SQS |

## Team
MSc Data Science group project, University of Bristol, 2026. **Team 27:**
* Yash Pravin Ghorpade
* Saisha Prashant Hiray
* Ruthreshwaramurthy Pandian
* Nithya Dharshini Uthayasankar

## License
No licence file is currently included, so no permission to reuse this code is granted here. The photo archive is confidential and is not part of this repository.

## Credits
**Dataset:** photo archive of the UK Antarctic Heritage Trust (confidential, not distributed).

**Research papers:**
* Radford et al. (2021). *Learning Transferable Visual Models From Natural Language Supervision* (CLIP). ICML.
* Xiao et al. (2024). *Florence-2: Advancing a Unified Representation for a Variety of Vision Tasks*. CVPR.
* Li et al. (2022). *BLIP: Bootstrapping Language-Image Pre-training for Unified Vision-Language Understanding and Generation*. ICML.
