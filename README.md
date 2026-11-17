# SaMD-Regulatory-Classifier
Python-based automated software tool for EU MDR Rule 11 medical device classification and risk assessment (ISO 14971).

# SaMD Regulatory Classification & Risk Assessment Tool (EU MDR 2017/745)
# Author: Tsvetan

def classify_samd(intended_purpose, risk_score):
    print("--- Running EU MDR Rule 11 Evaluation ---")

    
    if intended_purpose == "diagnosis" and risk_score > 5:
        return "Class IIb - High Risk Software. Clinical evaluation required."
    elif intended_purpose == "diagnosis":
        return "Class IIa - Medium Risk Software. Notified Body assessment required."
    else:
        return "Class I - Low Risk Software. Self-certification applicable."

# Example test cases for demonstration
device_1 = classify_samd("diagnosis", 8)
print("Result for CardioScan AI: " + device_1)

device_2 = classify_samd("monitoring", 3)
print("Result for Wellness Tracker: " + device_2)
