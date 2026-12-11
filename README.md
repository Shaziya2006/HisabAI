# HisabAI – Smart Bookkeeping for Indian Businesses

**Speak. Record. Understand Your Business.**

HisabAI is a web-based smart bookkeeping application designed to help small businesses and shop owners manage their daily financial transactions easily. It allows users to record sales and expenses, calculate profit or loss, estimate GST, and maintain transaction history.

The application also includes multilingual voice bookkeeping, allowing users to record transactions using voice input in English, Hindi, and Kannada.

## 🌐 Live Demo

[**Visit HisabAI – Live Application**](https://hisabartificialintelligence.netlify.app/)

## 📌 Problem Statement

Small shop owners and local businesses often maintain financial records manually using notebooks or spreadsheets. This process can be time-consuming and may lead to missing entries, calculation errors, and difficulty tracking financial performance.

HisabAI addresses this problem by providing a simple digital bookkeeping solution with automated financial calculations and voice-based transaction entry.

## 🎯 Objectives

- Provide secure user authentication.
- Record daily sales and expenses.
- Store and retrieve transactions using a cloud database.
- Automatically calculate total sales, expenses, and profit or loss.
- Estimate output GST, input GST, and net GST.
- Support multilingual voice-based transaction entry.
- Allow users to filter, delete, and export transaction records.
- Provide spoken financial summaries.

## ✨ Key Features

### 1. User Authentication
- User sign-up and login.
- Authentication using Supabase.
- User-specific transaction records.

### 2. Smart Dashboard
- Displays total sales.
- Displays total expenses.
- Calculates profit or loss.
- Shows estimated GST summaries.
- Updates financial values based on transactions.

### 3. Transaction Management
- Add sales and expense transactions.
- Enter amount, description, date, GST rate, and payment method.
- Validate transaction details before saving.
- View and delete saved transactions.

### 4. Multilingual Voice Bookkeeping
- Voice input in English, Hindi, and Kannada.
- Extracts transaction amounts using regular expressions.
- Classifies transactions using keyword-based rules.
- Displays recognized transaction details for confirmation.

### 5. Financial Reports
- Output GST summary.
- Input GST summary.
- Net GST estimate.
- Total transaction count.
- Spoken financial reports using speech synthesis.

### 6. CSV Export
- Download transaction records in CSV format.
- Supports offline record keeping and spreadsheet analysis.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Webpage structure |
| CSS3 | User interface styling and responsive design |
| JavaScript | Application logic, validation, and financial calculations |
| Supabase | Authentication and cloud database |
| Web Speech API | Speech recognition and speech synthesis |
| Regular Expressions (Regex) | Extract transaction amounts from speech |
| Netlify | Web application deployment |

## ⚙️ System Workflow

1. User creates an account or logs in.
2. The application retrieves the user's transaction records from Supabase.
3. User enters a transaction manually or through voice input.
4. Transaction details are validated and confirmed.
5. The transaction is saved to the cloud database.
6. Dashboard values are recalculated.
7. User can view, filter, delete, export, or listen to financial reports.

## 🧮 Financial Calculations

### Profit or Loss

Profit = Total Sales − Total Expenses

### GST Calculation

GST Amount = Transaction Amount × GST Rate / 100

### Net GST Estimate

Net GST = Output GST − Input GST

**Note:** GST values are estimates for bookkeeping purposes and are not intended to replace official GST calculations, statutory tax filing, or professional accounting advice.

## 🗣️ Voice Bookkeeping Examples

| Voice Input | Parser Result |
|---|---|
| "Today I sold goods for 500 rupees" | ₹500 – Sale |
| "I spent 250 rupees on rent" | ₹250 – Expense |
| "ಖರ್ಚು 300 ರೂಪಾಯಿ" | ₹300 – Expense |

The voice parser uses predefined rules, regular expressions, and keyword matching. It is a rule-based implementation rather than a trained machine learning model.

## 🏗️ System Architecture

The application follows a web-based client-server architecture.

- **Frontend:** HTML, CSS, and JavaScript run in the browser.
- **Backend Services:** Supabase provides authentication and cloud database functionality.
- **Speech Processing:** Browser Web Speech APIs handle voice recognition and speech output.
- **Deployment:** Netlify hosts the web application.

## 📊 Sample Output

| Dashboard Metric | Sample Value |
|---|---:|
| Total Sales | ₹15,000 |
| Total Expenses | ₹2,000 |
| Profit | ₹13,000 |
| Net GST Estimate | ₹140 |

These values are based on sample transactions used to demonstrate the application.

## 🚀 Future Enhancements

- Advanced natural language processing for voice transactions.
- Invoice generation and management.
- Inventory management.
- Support for additional regional languages.
- Enhanced financial analytics and visual reports.
- Integration with formal GST reporting formats.
- Improved voice recognition accuracy across different accents.

## 🎓 Learning Outcomes

Through this project, we gained experience in:

- Developing a complete web application using HTML, CSS, and JavaScript.
- Integrating Supabase authentication and cloud database operations.
- Implementing financial calculations and data validation.
- Using JavaScript arrays, objects, `filter()`, and `reduce()`.
- Implementing voice recognition and speech synthesis.
- Using regular expressions and rule-based parsing.
- Applying design thinking to solve a real-world problem.
- Deploying a web application using Netlify.

## 👥 Team Members

- Sharan Kumar Baragali
- Shariq Ahmed H
- Shashank M
- Shayan D A
- Shaziya Banu K

## 📚 Academic Project

**Course:** Portfolio Building  
**Course Code:** B25CS0311  
**Semester:** 3rd Semester – B.Tech CSE  
**Institution:** REVA University, Bengaluru  
**Academic Year:** 2026–2027

---

*HisabAI – Speak. Record. Understand Your Business.*
