
# Real-Time PII Defense  

🚀 A robust Python-based tool to automatically detect and redact **Personally Identifiable Information (PII)** from datasets.  

This project was built to identify and mask sensitive information while ensuring non-PII data is preserved correctly.  

---

## 📌 Features  
- Detects **Standalone PII**:  
  - Phone Numbers (10 digits)  
  - Aadhaar Numbers (12 digits)  
  - Passport Numbers (alphanumeric formats, e.g., P1234567)  
  - UPI IDs (e.g., user@upi, 9876543210@ybl)  

- Detects **Combinatorial PII** (only when two or more appear together):  
  - Full Name (first + last)  
  - Email Address  
  - Physical Address (street, city, pincode)  
  - Device ID / IP Address  

- Avoids **False Positives** (Non-PII):  
  - Standalone first/last names  
  - A single email without other context  
  - City/State/Pin alone  
  - Transaction IDs, Order IDs, Product details  

- Exports a **redacted dataset** with sensitive values replaced by `[REDACTED]`.  

---
---

## 📜 License

This project is licensed under the **MIT License** – free to use and modify.
