Dubai Community Pharmacy Billing System
An interactive web-based pharmacy point-of-sale and billing application built with Python, Gradio, Pandas, and Matplotlib. Designed for a Dubai community pharmacy workflow, it supports UAE health insurance coverage rules, 5% UAE VAT calculation, itemized receipt generation, and real-time spending visualizations.

Features
Patient & Insurance Management: Start orders using a Patient / Emirates ID and select from major UAE health insurance providers or cash/uninsured billing.
UAE Insurance Coverage Rules: Automatically applies insurer coverage rates when the gross cart subtotal meets or exceeds AED 50.00:
Daman: 90%
GIG Gulf: 85%
Sukoon Insurance: 80%
ADNIC: 75%
Orient Insurance: 70%
None (Cash / Uninsured): 0%
Automated UAE Billing & 5% VAT: Calculates gross subtotal, insurer coverage, patient co-pay (max(0.0, subtotal - coverage)), 5% UAE VAT on the patient co-pay, and final payable total.
Input Validation & Error Handling: Validates non-empty patient IDs, item names, and positive finite numeric prices, surfacing clean UI alerts via gr.Error.
Receipt Generation & Payment Tracking: Generates an itemized text receipt with approval status based on whether payment has been marked as completed (Yes / No).
Interactive Data Visualization: Groups dispensed items using Pandas and renders a bar chart of spending per item using Matplotlib.

Tech Stack
Python 3 — Core logic and Object-Oriented Programming (PharmacyOrder base class and InsuredPharmacyOrder subclass)
Gradio (>=6,<7) — Interactive web interface, session state (gr.State), and event handling
Pandas — Cart aggregation and item-level grouping (DataFrame, groupby)
Matplotlib — Bar chart visualization of spending by item

Project Structure
├── CommunityPharmacyBillingApp.ipynb   # Main Jupyter Notebook containing setup, OOP models, UI callbacks, and Gradio app
└── README.md                           # Project documentation

Installation & Setup
Clone the repository:
git clone https://github.com/<your-username>/<your-repo-name>.git
cd <your-repo-name>
Install dependencies:
pip install "gradio>=6,<7" pandas matplotlib
Run the notebook: Open CommunityPharmacyBillingApp.ipynb in Jupyter Notebook, JupyterLab, or VS Code and run all cells. The Gradio interface will launch locally at:
http://127.0.0.1:7860

Usage Workflow
Start an Order: Enter a Patient / Emirates ID (e.g., EID-7841), choose a UAE Insurance Provider, and click Start order.
Add Dispensed Items: Enter the Medicine / Item name and Price in AED, then click Add item to populate the live cart table.
Complete Payment & Generate Bill: Select Yes or No under Payment completed?, then click Show bill to view the itemized receipt and item-wise spending bar chart.
