# HealthAI Suite - four small health tools in one Django app

Django + PostgreSQL (SQLite fallback), built to run in VS Code. You asked for four separate "healthcare AI" projects (Random-Forest autism screening, regression body-fat/diet, EfficientNetB3 diabetic-retinopathy detection, Keras/NLTK chatbot). I built them as **one project with shared sign-in** and four modules. Read the limits below: two of the four do **not** contain the trained model you named, on purpose.

| Module | What it does | What the "AI" part really is |
|---|---|---|
| **Autism screening** (`screening/`) | The standard AQ-10 questionnaire (adults 16+), score out of 10, cut-off 6, private history | **AQ-10 scoring is the validated part.** A scikit-learn Random Forest is supported but **no model is shipped**: train one with `python manage.py train_asd --csv your_data.csv` and it adds a probability beside the score. |
| **Body fat & diet** (`nutrition/`) | U.S. Navy body-fat estimate, BMI, Mifflin-St Jeor energy needs, calorie/macro targets with safety floors, an example day of meals (omnivore/vegetarian/vegan), history chart | The numbers come from published formulas. A scikit-learn regression is supported but **no model is shipped**: `python manage.py train_bodyfat --csv your_data.csv` adds a second estimate. |
| **Retina check** (`retina/`) | Upload a fundus photo (validated, EXIF stripped, sharpness/brightness checked), clinician review queue, clinician enters the 0-4 grade, patient sees it with plain-language meaning | **No deep-learning model is included and nothing is auto-diagnosed.** A hook (`retina/model_hook.py`) can load a Keras model you supply and show its suggestion to clinicians only. |
| **Health assistant** (`assistant/`) | Chat about ~20 topics (fever, cough, sleep, stress, diabetes, medicines, vaccines…), emergency detection, honest "I'm not sure" fallback, per-user history you can clear | TF-IDF + logistic regression (scikit-learn) over hand-written phrases. **Emergency phrases are caught by explicit rules before any ML.** |

## Run it
1. Python 3.11+ (PostgreSQL optional; SQLite is used if `POSTGRES_DB` is blank in `.env`).
2. In the VS Code terminal:
   ```
   python -m venv .venv
   .venv\Scripts\activate          (macOS/Linux: source .venv/bin/activate)
   pip install -r requirements.txt
   python scripts/setup_local.py --seed
   python manage.py runserver
   ```
3. Demo logins (password `demo12345`): `admin`, `clinician1`, `alice`, `bob`. Create your own account on the sign-in page (always a normal patient account; clinician/admin roles are granted in the Django admin).
4. `pytest` runs the tests.

## Honest limits - please read
- **You asked for Keras/TensorFlow and NLTK; they are not used.** They could not be installed where this was built, so nothing depending on them could be tested. scikit-learn, NumPy and Pillow are used instead. I did not ship code I could not run, except the small optional Keras hook in `retina/model_hook.py`, which is **untested** and says so.
- **No clinical models are included, and none were validated.** I had no real patient data, no labelled retinal images and no trained weights. Synthetic data is used in the tests only to prove the training pipelines work; the demo retinal pictures are drawn by code and are not real retinas. If you train a model on real data, it still needs proper clinical validation, regulatory review and local ethics/data-protection approval before anyone relies on it.
- **Not medical devices.** Nothing here diagnoses. The AQ-10 is a screen (it misses people and over-flags others); the Navy formula can be off by several percentage points; the diet plan is a generic template for healthy adults only (it is withheld for under-18s, over-80s, pregnancy/breastfeeding, medical conditions, an eating-disorder history, or an underweight BMI, and it never goes below 1,500/1,200 kcal or more than 25% under maintenance).
- **The chatbot is small.** About 200 hand-written phrases, 20 topics; on 42 phrases I wrote separately it classified at least 80% correctly (a small, friendly test - real users will phrase things differently and it will often answer "I'm not sure"). The emergency rules are keyword patterns and will miss unusual wording. It gives general information only, no doses and no diagnoses. It does not know your country's emergency number - the text says "your local emergency number".
- **Privacy:** results, measurements, chats and photos are tied to the account and deletable by the user; retina photos are not on a public URL (served only to the owner and clinicians) and are re-encoded to strip camera/GPS metadata. This is still sensitive health data: before real use you need HTTPS, encrypted storage and backups, access logging, a retention policy and compliance with your local law (HIPAA/GDPR/POPIA etc.). Not included: e-mail verification, rate-limiting of sign-ups, audit logs.
- **Retina images are stored on the server's disk** (`media/`); back that folder up with the database.
- Not tested on Windows. Set `DJANGO_DEBUG=False`, a real `DJANGO_SECRET_KEY` and HTTPS before exposing it. Migrations are generated at first setup rather than shipped.

## Layout
`accounts/` users · `screening/` AQ-10 + optional random forest · `nutrition/` calculators, diet plan, optional regression · `retina/` upload, quality checks, review queue · `assistant/` intents, classifier, chat · `core/` shared helpers, demo-data command · `tests/` 70 tests.
