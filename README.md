# Certificate Generator

Generate personalised PDF certificates in bulk from an Excel sheet, using **pandas** for the data work and **ReportLab** for the PDF rendering.

Feed it a spreadsheet of students, and it drops one branded certificate per row into an output folder — name, course, level, date and a unique certificate ID all positioned on your own template image.

---

## What this project covers

This is a hands-on project that ties together three skills:

1. **Practical data analysis** — handling missing values, reformatting dates, fixing inconsistent text
2. **Core Python** — functions, `for` loops, `enumerate()`, string concatenation
3. **Third-party libraries** — `reportlab` for programmatic PDF generation

---

## Requirements

```bash
pip install reportlab pandas openpyxl
```

| Library | Why |
|---|---|
| `pandas` | Read the Excel file, clean the data, iterate rows |
| `reportlab` | Draw text onto a canvas and save it as a PDF |
| `openpyxl` | Backend engine pandas uses for `.xlsx` files |

The notebook was written for **Google Colab** and mounts Google Drive. See [Running locally](#running-locally) if you'd rather not use Drive.

---

## Project structure

```
Certificate Generator/
├── dataset.xlsx                 # Student records
├── certificate_template.jpg     # Background image (A4 landscape)
├── fonts/
│   ├── Lora-Bold.ttf
│   └── Lora-Regular.ttf
└── certificates/                # Generated PDFs land here
```

Create the `certificates/` folder before running — ReportLab will not create it for you.

---

## The dataset

`dataset.xlsx` has four columns:

| Name | Course | CourseLevel | Date |
|---|---|---|---|
| Christy Cunningham | Python | Beginner | 2023-09-10 |
| Douglas Tucker | PYTHON | MASTER | 2023-09-11 |
| Travis Walters | Java | Intermediate | 2023-09-12 |

It is deliberately messy. Three problems to solve before generating anything:

1. **Missing values** — two rows are half-empty (`NaN`, `NaT`, `-`)
2. **Inconsistent casing** — `Python` vs `PYTHON`, `Master` vs `MASTER`
3. **Wrong date format** — pandas reads dates as `yyyy-mm-dd` timestamps; certificates need `dd/mm/yyyy`

---

## How it works

### 1. Clean the data

```python
df = df.dropna()                                        # 13 rows → 11 rows
df['FormattedDate'] = df['Date'].dt.strftime("%d/%m/%Y") # timestamp → "10/09/2023"
df = df.drop("Date", axis=1)                             # drop the old column
df['Course'] = df['Course'].str.capitalize()             # PYTHON → Python
df['CourseLevel'] = df['CourseLevel'].str.capitalize()   # MASTER → Master
```

`.str.capitalize()` broadcasts across every row at once — no loop needed.

### 2. Register the fonts

ReportLab can't use a `.ttf` until you register it:

```python
pdfmetrics.registerFont(TTFont('Lora-Bold', fonts_path + "/Lora-Bold.ttf"))
pdfmetrics.registerFont(TTFont('Lora-Regular', fonts_path + "/Lora-Regular.ttf"))
```

### 3. Build the certificate function

`certificate_generator(name, courseName, courseLevel, date)` takes four inputs and:

- creates an A4 landscape canvas
- draws the template image across the full page
- finds the page centre and positions each text block relative to it
- stamps a unique **Cert ID** derived from the current Unix timestamp
- saves as `Name-Course-Level.pdf`

```python
cert_id = " Cert ID: " + str(pd.Timestamp.now().timestamp()).replace('.', '')
```

### 4. Loop through every row

```python
for index, x in df.iterrows():
    certificate_generator(x['Name'], x['Course'], x['CourseLevel'], x['FormattedDate'])

print(str(len(df)) + " certificates generated successfully.")
```

`df.iterrows()` hands back each row so one function call produces one certificate.

---

## Output

```
certificates/
├── Christy Cunningham-Python-Beginner.pdf
├── Douglas Tucker-Python-Master.pdf
├── Travis Walters-Java-Intermediate.pdf
└── ... (11 total)
```

---

## Running locally

The notebook uses Colab-specific paths. To run it on your own machine, replace:

```python
from google.colab import drive
drive.mount('/content/drive')

df = pd.read_excel("/content/drive/MyDrive/Certificate Generator/dataset.xlsx")
```

with:

```python
df = pd.read_excel("dataset.xlsx")
```

and update `fonts_path`, `template` and the output path in `certificate_generator()` to relative paths.

---

## Notes and gotchas

- **Text positions are template-specific.** The `center_y - 46`, `center_x + 190` offsets are tuned to one background image. Swap the template and you'll need to retune them.
- **`dropna()` is aggressive** — it removes a row if *any* column is empty. If you only care about missing names, use `df.dropna(subset=['Name'])` instead.
- **`.capitalize()` lowercases the rest of the string**, so `AI & Machine Learning` becomes `Ai & machine learning`. Use `.str.title()` if you want each word capitalised.
- **Cert IDs are timestamp-based**, so they're unique in practice but not cryptographically random. For anything that needs verification, store the IDs in a lookup table.

---

## Ideas to extend it

- Email each certificate to the student automatically
- Add a QR code linking to a public verification page
- Log every generated ID to a CSV or database
- Wrap it in a Streamlit or Gradio app so non-technical staff can upload a sheet and download a zip
- Support multiple templates, chosen per course

---

## Reference

[pandas IO tools](https://pandas.pydata.org/docs/user_guide/io.html) — reading data from Excel, CSV, JSON, SQL and more.

