Hybrid Approach


### **Phase 1: Foundation & Core Data Structure (Week 1-2)**
**Goal:** Build the backbone of your application. No payments yet, just the models and authentication.

*   **1.1. Project Setup & Basic Config**
    *   Set up your Django project and virtual environment.
    *   Create these core apps: `users`, `bills`, `payments`, `core`.

*   **1.2. User Model & Authentication**
    *   Create a custom `Student` model extending Django's User model.
    *   **Crucial Fields:** `student_id` (unique), `level`, `department`, `phone_number`.
    *   Implement login/logout and user registration where students can create their profile.

*   **1.3. Bill & Payment Core Models**
    *   `Bill` Model: `name`, `description`, `amount`, `due_date`, `created_by` (ForeignKey to User), `is_active`.
    *   `Payment` Model: This is the heart of the system. It should have:
        *   `student` (ForeignKey to Student)
        *   `bill` (ForeignKey to Bill)
        *   `amount_paid`
        *   `payment_method` (Choices: ['paystack', 'bank_transfer'])
        *   `status` (Choices: ['pending', 'verified', 'failed'])
        *   `paystack_reference` (CharField, blank=True) // For online payments
        *   `bank_payment_reference` (CharField, blank=True) // The unique code for bank transfers
        *   `receipt_image` (ImageField, blank=True) // For bank transfer receipts
        *   `date_reported` (Auto-filled when student reports payment)
        *   `date_verified` (When leader confirms it)

### **Phase 2: The Manual (Bank Transfer) Flow (Week 2-3)**
**Goal:** Implement and test the complete manual payment workflow. This is your Minimum Viable Product (MVP).

*   **2.1. Student Dashboard**
    *   A page where students see their pending bills.
    *   A "Pay via Bank Transfer" button that leads to a payment reporting form.

*   **2.2. Bank Transfer Payment Reporting**
    *   Create a form where the student:
        1.  Selects the bill they're paying for.
        2.  Enters the **exact amount** they paid.
        3.  Enters a **Bank Payment Reference Code** (e.g., `DPT/PHY/2024/12345`). **This is critical for automation later.**
        4.  Uploads a screenshot of their transaction receipt.
    *   Submitting this form creates a `Payment` record with `status='pending'`.

*   **2.3. Class Leader's Verification Dashboard**
    *   A protected view only for class leaders/admin.
    *   Shows a list of all `pending` payments, with the student's info, the reference code, and the receipt image.
    *   Provides two buttons next to each pending payment: **"Verify"** and **"Reject"**.
    *   Clicking "Verify" updates the payment `status` to `'verified'` and stamps the `date_verified`.

*   **2.4. Basic Status Updates**
    *   On the student dashboard, they can see the status of their reported payments: "Pending Verification", "Verified", or "Rejected".

### **Phase 3: Integration of Paystack (Week 4)**
**Goal:** Add the automated online payment option, reducing the manual verification load.

*   **3.1. Paystack Setup**
    *   Create a Paystack account and get your API keys (Test mode first!).
    *   Install the Paystack Python library or use `requests` to work with their API.

*   **3.2. Online Payment Flow**
    *   On the student dashboard, add a **"Pay Online"** button next to each bill.
    *   This button calls a view that:
        1.  Creates a `Payment` record with `payment_method='paystack'` and `status='pending'`.
        2.  Calls the Paystack API to initialize a transaction, passing a unique reference.
        3.  Redirects the student to the Paystack payment page.
    *   Set up a **webhook** or a simple callback URL that Paystack will call when the payment is successful. This callback view should automatically update the `Payment` record to `status='verified'`. **This is the automation that saves the class leader's time.**

### **Phase 4: Automation & Refinement (Week 5)**
**Goal:** Reduce manual work even further and improve the user experience.

*   **4.1. Automate Bank Reference Tracking (High Impact)**
    *   The system should generate a **unique, unguessable reference code** for each student-bill combination (e.g., `DPT-PHY-7X7A2B`).
    *   When a student selects "Pay via Bank Transfer," they are shown this code and instructed to use it as the transfer note.
    *   As the class leader, you can now simply **download the bank statement**, and the system could potentially match the references, semi-automating verification.

*   **4.2. Notification System**
    *   Send email notifications to students upon successful payment verification (both manual and online).
    *   Send email alerts to class leaders when new manual payments are reported.

*   **4.3. Reporting & Analytics**
    *   Build a simple report for the class leader: "Total Collected," "Total Pending," "List of Defaulters."

### **Phase 5: Deployment & Launch**
**Goal:** Go live with your system.

*   **5.1. Staging/Testing**
    *   Test everything end-to-end with a small group of friends.
    *   Test both Paystack (using test cards) and the manual bank transfer flow.

*   **5.2. Deployment**
    *   Choose a platform (e.g., Heroku, PythonAnywhere, Railway).
    *   Set up your production environment, environment variables (for secret keys!), and a production database (PostgreSQL).

*   **5.3. Launch & Onboarding**
    *   Roll it out to your class/department.
    *   Be prepared for support requests.

---

### **Critical Success Factors & Hard Truths**

1.  **The Class Leader is Still a Critical Point of Failure:** Until you fully automate bank reference matching, the leader must manually verify transfers. Design the verification dashboard to be as efficient as possible.
2.  **Data Integrity is Everything:** Your `Payment` model must be rock-solid. Log everything. A payment should never be lost or double-counted.
3.  **Start with a Small Scope:** Launch for a single bill or a single class before rolling it out to the entire department.
4.  **Security:** Never log sensitive bank details. Use Django's built-in security features.
