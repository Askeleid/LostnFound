# LostnFound

**An AI-assisted lost-and-found platform for university communities.**

LostnFound is a Django web application that helps university students report lost and found belongings, submit claims, and discover potentially matching items. It combines image and text embeddings to suggest relevant matches, while user feedback helps refine the ranking process.

## Features

- **Lost and found reports:** Create item listings with descriptions, categories, locations, dates, and images.
- **Claim management:** Submit claims for found items. Item owners can approve or reject pending claims.
- **Notifications:** Receive in-app notifications and email notifications for relevant claim events.
- **AI-powered matching:** Discover potentially related lost and found items using image and text similarity.
- **Feedback-aware ranking:** Incorporate accepted match feedback into category-specific image/text weighting.
- **Dataset export:** Allow staff members to export reviewed match records as CSV data for future model development.

## Technology Stack

| Area | Technologies |
|---|---|
| Backend | Python, Django 5.2 |
| Database | PostgreSQL |
| Image processing | Pillow, PyTorch, torchvision |
| Image embeddings | EfficientNet-B0 |
| Text embeddings | Sentence Transformers, all-MiniLM-L6-v2 |
| Similarity computation | NumPy |
| Static files | WhiteNoise |

## AI-Powered Matching

LostnFound uses a multimodal matching pipeline to compare lost and found item reports.

### 1. Embedding generation

Each item can be represented using two types of embeddings:

- **Image embeddings:** EfficientNet-B0 extracts visual features from uploaded item images.
- **Text embeddings:** all-MiniLM-L6-v2 encodes the item's title, description, and location into a semantic vector.

Both models are loaded from local model files.

### 2. Similarity calculation

The system computes cosine similarity between the image and text embeddings of candidate items.

The matching score combines these similarity values using a category-specific weighting factor:

\[
S = \alpha S_{\text{image}} + (1-\alpha)S_{\text{text}}
\]

Additional boosts are applied when items share a category or have matching location information. The final score is capped at 1.0.

### 3. Feedback-aware weighting

Users can mark suggested matches as helpful or not helpful.

The system uses accepted match records to calculate category-specific image and text weights through `get_learned_alpha()`. When fewer than 10 accepted matches are available for a category, it uses an equal weighting of 0.5.

This is a feedback-informed heuristic, not a separately trained ranking model.

### 4. Dataset generation

Staff members can export reviewed match records as CSV files. The exported data includes similarity scores, matching features, and feedback labels, providing a starting point for future ranking-model experiments.

Reviewed match scores are preserved during subsequent matching updates, while pending matches can be updated.

## Data Models

| Model | Responsibility |
|---|---|
| `Profile` | Extends Django's user model with additional profile information and a trust score. |
| `Category` | Stores item categories. |
| `Item` | Stores lost and found listings, including metadata and embeddings. |
| `Claim` | Manages item claims and their approval or rejection lifecycle. |
| `ItemMatch` | Stores candidate matches, similarity scores, matching features, and user feedback. |
| `Notification` | Stores in-app notifications. |

## Getting Started

### Prerequisites

- Python 3.10
- PostgreSQL
- Git

### 1. Clone the repository

```bash
git clone https://github.com/Askeleid/LostnFound.git
cd LostnFound
```

### 2. Create a virtual environment

**Windows (PowerShell):**

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

**Linux/macOS:**

```bash
python -m venv venv
source venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Configure environment variables

Create a `.env` file in the project root:

```env
SECRET_KEY=your-generated-django-secret-key
DEBUG=True
ALLOWED_HOSTS=localhost,127.0.0.1

DB_NAME=lostfound_db
DB_USER=postgres
DB_PASSWORD=your-postgresql-password
DB_HOST=127.0.0.1
DB_PORT=5432
```

Generate a Django secret key with:

```bash
python -c "from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())"
```

Create the PostgreSQL database specified in your environment configuration before running migrations.

**Important:** Never commit your `.env` file or expose your secret key and database credentials.

### 5. Apply database migrations

```bash
python manage.py migrate
```

### 6. Create an administrator account

```bash
python manage.py createsuperuser
```

### 7. Start the development server

```bash
python manage.py runserver
```

Open `http://127.0.0.1:8000/` in your browser.

## Project Structure

```text
LostnFound/
├── core/
│   ├── migrations/
│   ├── templates/
│   ├── utils/
│   │   ├── embeddings.py
│   │   └── matching.py
│   ├── models.py
│   ├── forms.py
│   ├── views.py
│   └── urls.py
├── lostfound/
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
├── models/
│   ├── efficientnet_b0.pth
│   └── all-MiniLM-L6-v2/
├── manage.py
├── requirements.txt
└── README.md
```

## Current Limitations and Future Work

The current matching system uses embedding similarity and feedback-informed heuristic weighting. Several areas remain open for further development:

- Fine-tuning a dedicated ranking model using reviewed match data.
- Developing a more comprehensive trust and moderation system.
- Improving location matching through semantic representations.
- Evaluating matching performance across different item categories and data conditions.

## License

This project is licensed under the [MIT License](LICENSE).