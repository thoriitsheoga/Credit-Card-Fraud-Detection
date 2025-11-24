# Credit Card Fraud Detection
Fraud is a multi-billion dollar menace for most if not all businesses, across various industries. In 2024 alone, over 1.03 trillion dollars was lost to different online scams globally. Hence it is up to businesses to ensure that their businesses are safe by building fraud detection systems that spot and stop suspicious behaviour in real time without disrupting legitimate transactions.Here are some common fraud types across key industries:

- **Finance and banking**: Credit card fraud, identity theft, account takeover, and Authorised Push Payment (APP) fraud
- **eCommerce**: Chargeback fraud, transaction payment fraud, account takeovers, refund fraud
- **Healthcare**: Prescription drug fraud, medical identity fraud, medical billing fraud, and insurance fraud.
- **Telecommunications**: Subscription fraud, SIM card cloning

# Goals of Fraud Detection Model

Type of Fraud to Detect: Credit Card Fraud

Type Of ML used: Supervised and Unsupervised Learning

Mitigation Techniques: 

Algorithms: 

- Supervised Hybrid:XGBoost
- Unsupervised Hybrid: Autoencoders+ Isolation Forest

# Proposed Architecture
    Raw Transaction Data
        │
        ▼
Random Forest Feature Selection
        │
        ▼
Autoencoder → AE latent features
        │
        ▼
Isolation Forest → anomaly score
        │
        ▼
Feature Augmentation → [RF features + AE latent + IsoF score]
        │
        ▼
SMOTE (training set only)
        │
        ▼
XGBoost → Supervised classification → Fraud probability
