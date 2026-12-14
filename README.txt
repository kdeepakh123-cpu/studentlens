StudentLens — Student Performance Analysis Dashboard

Included files:
- index.html — dashboard layout
- style.css — responsive styling
- app.js — interactive charts, subject gap analysis, filters, table and CSV export
- StudentsPerformance.csv — dataset file (add the original Kaggle CSV before deployment)

Dataset: Students Performance in Exams by spscientist
https://www.kaggle.com/datasets/spscientist/students-performance-in-exams

IMPORTANT: Download StudentsPerformance.csv from the Kaggle dataset and place it beside index.html before deploying. The dashboard reads this local CSV file.

Deploy to Vercel:
1. Extract the ZIP.
2. Add StudentsPerformance.csv to the StudentLens folder.
3. Upload these files to a GitHub repository.
4. Import the repository in Vercel. Choose Other framework; leave build command blank and deploy the root directory.

Chart.js and Google Fonts load from CDNs, so an internet connection is required.
