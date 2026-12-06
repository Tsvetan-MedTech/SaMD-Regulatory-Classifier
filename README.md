# samd_classifier.py
# SaMD Regulatory Classifier (EU MDR 2017/745)

An automated Python tool for preliminary regulatory risk classification of **Software as a Medical Device (SaMD)** under **Rule 11 of Annex VIII (EU MDR 2017/745)** and **ISO 14971** risk management principles, with structured JSON export.

## Key Features
- **Rule 11 Risk Classification:** Evaluates intended medical purpose (`diagnosis` vs. `monitoring`) and clinical risk score to assign **Class I**, **Class IIa**, or **Class IIb**.
- **Automated JSON Reporting:** Exports evaluation results to `samd_results.json` for audit trails and regulatory documentation.
- **Clean Architecture:** Modular Python implementation with standardized input validation.

## How to Run
```bash
python samd_classifier.py
```

## Author
**Tsvetan** — MedTech & Regulatory Compliance Enthusiast | Python Developer


import json

def classify_samd(device_name, intended_purpose, risk_score):
    print(f"--- Performing EU MDR Rule 11 evaluation for: {device_name} ---")

    if intended_purpose.lower().strip() == "diagnosis" and risk_score > 5:
        classification = "Class IIb - High Risk Software. Clinical evaluation required."
    elif intended_purpose.lower().strip() == "diagnosis":
        classification = "Class IIa - Medium Risk Software. Notified Body assessment required."
    else:
        classification = "Class I - Low Risk Software. Self-certification applicable."

    return {
        "device_name": device_name,
        "intended_purpose": intended_purpose,
        "risk_score": risk_score,
        "classification": classification
    }

results = [
    classify_samd("CardioScan AI", "diagnosis", 8),
    classify_samd("Wellness Tracker", "monitoring", 3)
]

for item in results:
    print(f"Result for {item['device_name']}: {item['classification']}")

with open("samd_results.json", "w", encoding="utf-8") as file:
    json.dump(results, file, ensure_ascii=False, indent=4)

print("Results successfully saved to samd_results.json.")
