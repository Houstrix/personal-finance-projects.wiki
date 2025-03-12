Welcome to the personal-finance-projects wiki!

Why: There's a lot of basic personal financial monitoring and analysis that I would like to do on a regular basis and I'm sensitive to sharing data with third party apps. From what I see with my friends and myself, many of us use spreadsheets with manual data input to do this. My goal with these projects is to create automated ways to do this without having to share my PII or passwords with a third party. 

Objective: This initial script takes pdf credit card statements and pulls the transaction data and categorizes the transactions. The output is in csv, which makes the data much easier to analyze.

Process: 
A little context about me - I have not coded or taken any coding classes. I used Claude to show me how to set up a simple environment to run scripts and then had Claude script for me. 

I started with a more general prompt about approach:
> Hi Claude, you're an expert personal finance analyst and you're also a senior level software developer. I would like to > create a way to easily analyze credit card spending data over multiple years. The goal of the analysis is to better > > > understand what categories of spending are the biggest and ultimately identify ways to save money. The data input for > > this analysis will be in the form on monthly credit card statements. We are sensitive to sharing PII, so as part of > > > this, please also extract the relevant data only. How would you approach this?

After prompting, refining and hitting the usage limits, I asked Claude to reformulate my prompt based on the iterative work we had done. This is the more specific prompt:

> I'd like to create a Python script that processes Chase credit card PDF statements and converts them into a structured CSV format that matches Chase's downloadable transaction data. The script should:
> 1. Read Chase credit card statement PDFs and extract all transactions
> 2. Handle multi-page PDFs correctly, ensuring no transactions are lost at page boundaries
> 3. Identify transaction types (Sales, Returns, Payments, Fees, Adjustments) based on their sections in the PDF
> 4. Apply custom categorization to transactions based on merchant descriptions
> 5. Output a CSV that can be validated against Chase's downloadable transaction data
> Transaction Types and Their Locations in the PDF:
> * Purchases appear under the 'PURCHASE' section
> * Returns appear under 'PAYMENTS AND OTHER CREDITS' (they are the non-payment items in this section)
> * Payments appear under 'PAYMENTS AND OTHER CREDITS' (identifiable by 'Payment' or 'PAYMENT' in the description)
> * Fees appear under 'FEES CHARGED' section
> * Adjustments appear under their own section
> Custom Categories to Implement:
> 1. FOOD_DINING (restaurants, cafes, coffee shops, etc.)
> 2. GROCERIES (Whole Foods, Safeway, specialty markets)
> 3. HOUSEHOLD_GOODS (Target, Amazon, Walgreens, CVS, home improvement stores)
> 4. WELLNESS (massages, spas, nail salons)
> 5. ACTIVITIES (gyms, fitness centers, recreational facilities)
> 6. SHOPPING (clothing, retail, department stores)
> 7. TRANSPORT (Uber, Lyft, public transit)
> 8. SUBSCRIPTIONS (Netflix, Hulu, Spotify, digital services)
> 9. HEALTH (medical services, pharmacies, clinics)
> 10. UTILITIES (bills, insurance, phone, internet)
> 11. TRAVEL (airlines, hotels, vacation rentals)
> I have both sample PDF statements and Chase's downloaded CSV for testing and validation. Let's build this step by step, focusing first on reliable PDF parsing and transaction extraction.

