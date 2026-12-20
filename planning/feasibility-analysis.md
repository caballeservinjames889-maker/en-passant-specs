# Feasibility Analysis

TITLE: Development of a Web-based En Passant Atlas: a visual chess-learning journal using Next.js for beginner players and school chess clubs
TEAM: To confirm before launch

## Items

```csv
# Best tested NPV: Conservative + Conventional Tech ramp PHP -8547317; Accelerated PHP -9478779; neither pays back by Year10.
# Required Default full-salary baseline retained: NPV PHP -9705490; no payback within the 10-year horizon.
# Balanced 8% NPV PHP -9742238; Growth-Oriented 14% PHP -9823229; Aggressive 20% PHP -9916688; no added hires justified.
# Stress tests: 25% slower adoption PHP -9732324; price 20% lower PHP -9726957; launch one year later PHP -9724184; no payback.
# Lean 2-person NPV PHP -7595112; larger 4-person NPV PHP -13155989; staffing is unconfirmed and materially changes feasibility.
# Most sensitive assumption: staffing and full salaries from Year4; the provisional 25 paid learners cannot cover 3 roles.
# Inflow is conditional: 25 paid learner accounts x PHP 59/month from Year2, growing 5%; subscriptions remain outside the MVP.
# Official prices: bnrs.dti.gov.ph/faq, vercel.com/pricing, supabase.com/pricing, paymongo.com/en/pricing; FX, LGU, legal and payroll/tax estimates need local verification.
Type,Category,Item,Description,Value per Year,From Year,Thru Year,Stable,Staff
Inflow,Core Inflows,Subscription revenue: Recurring fees paid by customers.,"Hypothetical post-pilot: 25 learner accounts x PHP 59/month; approval required beyond MVP",17700,2,10,No,
Outflow,"Taxes, Insurance, and Other Fees","Taxes, duties, and licenses: Cost due to regulatory agencies.","DTI national fee PHP 2030 plus provisional PHP 15000 local startup permit allowance",17030,0,0,Yes,
Outflow,"Taxes, Insurance, and Other Fees","Taxes, duties, and licenses: Cost due to regulatory agencies.","Barangay and mayor permit renewals plus local business tax reserve; confirm LGU",15000,1,10,Yes,
Outflow,"Taxes, Insurance, and Other Fees","Taxes, duties, and licenses: Cost due to regulatory agencies.","DTI national-scope business name renewal plus documentary stamp allowance",2030,5,5,Yes,
Outflow,Professional Services,Legal,"One-time BIR registration and privacy/legal setup allowance; confirm with operator",20000,0,0,Yes,
Outflow,Professional Services,Others,"Annual bookkeeping, tax filing and compliance support",12000,1,10,Yes,
Outflow,Personnel Services,Honoraria,"3 assumed members x PHP 10000/month; stopgap through Year3 only",360000,1,3,No,
Outflow,Operating Expenses,Others: Other maintenance and operating expenses.,"Vercel Pro from Year2: USD 20/month x PHP 60/USD",14400,2,10,Yes,
Outflow,Operating Expenses,Others: Other maintenance and operating expenses.,"Supabase Pro from Year2: USD 25/month x PHP 60/USD",18000,2,10,Yes,
Outflow,Operating Expenses,Advertising: Cost incurred for promotion and market of products/services and other associated expenses.,"Low-cost social and chess-community promotion; PHP 2000/month",24000,1,10,No,
Outflow,Communication Expenses,Internet subscription,"Remote-work internet allowance: 3 assumed members x PHP 1000/month",36000,1,10,Yes,
Outflow,Communication Expenses,Telephone and mobile,"Mobile allowance: 3 assumed members x PHP 500/month",18000,1,10,Yes,
Outflow,Financial Expenses,Bank charges,"PayMongo GCash: 2.23% fee plus 12% VAT on fee; about 2.50% of receipts",442.5,2,10,No,
Outflow,Operating Expenses,Others: Other maintenance and operating expenses.,"Provisional employer SSS, PhilHealth, Pag-IBIG and 13th-month reserve for 3 roles",326463,4,10,Yes,
Outflow,Labor and Wages,Labor and wages [salary item: list its Staff; leave Value per Year empty],"Full STAFF rate PHP 66000/month from Year4",,4,10,Yes,Business Lead
Outflow,Labor and Wages,Labor and wages [salary item: list its Staff; leave Value per Year empty],"Full STAFF rate PHP 54000/month from Year4",,4,10,Yes,Technical Lead
Outflow,Labor and Wages,Labor and wages [salary item: list its Staff; leave Value per Year empty],"Full STAFF rate PHP 31705/month from Year4",,4,10,Yes,Web Developer
Outflow,Equipment and Machinery,ICT equipment: Broad category of equipment for computing and networking.,"Replace 3 team laptops at PHP 40000 each",120000,4,4,Yes,
Outflow,Equipment and Machinery,ICT equipment: Broad category of equipment for computing and networking.,"Replace 3 team laptops at PHP 40000 each",120000,8,8,Yes,
```
