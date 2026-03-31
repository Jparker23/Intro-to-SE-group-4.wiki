## Sprint 3 Meeting #1:

Date: 2/25/2026 
Format: In-person meeting 
Attendees: Madalyn, Jack, AJ

Topics Discussed:

What we need to have completed by thursday/friday, setting up Django, configuring authorization, building our database, and building a basic skeleton page. 

Agreed skeleton pages we need to build: 

Madee will do: 
- login
- Home
- account

Jack will do: 
- Seller page (consumer facing) 
- seller page (seller inventory)
- search results

AJ will do: 
- product
- search
- comparison page
- checkout
- cart 
- order history
- product categories


Commerce Decision: 
Amplify 
- Will be a Music store 


***



## Sprint 3 Meeting #2:

Date: 3/2/2026 
Format: Virtual Meeting 
Attendees: Madalyn, AJ

Topics Discussed:

Madee will do: 
- Cart, Checkout, Order creation


AJ will do: 
-Compare, Returns


***



## Sprint 3 Meeting #3: 

Date: 3/3/2026
Format: Lab Meeting 
Attendees: Jack, AJ, Madalyn

Topics Discussed:

Madee will do: Buyer- must assign github tasks to yourself
Jack will do: Seller - must assign github tasks to yourself
AJ will do: Admin- must assign github tasks to yourself

MUST be done by 3/17/25: Account creation done, accounts must be approved or denied by admin, admin has list of approved or denied users but not pending users, login must be done, authorization is on every API call and every page, can make some "get" requests, but has to be signed in and type admin. Admin class has to be done fully, sellers should be able to edit (should require admin approval when seller tries to edit name, description, or picture) products (stock and price doesn't require admin approval), remove or hide products, and create new products. Order history does need to take a freeze of order items when the items are processed. Buyer: search for products, click product and bring up product page, then can be added to shopping cart, can see cart from anywhere: only logged in buyer cart can be seen. Can go to purchase screen with billing, shipping, subtotal, taxes, fees, and final price, with a confirm purchase button. Get started on order and transactions. 

Only simple bug fixes by 24th, 24th-28th will just be paperwork. 



***


## Sprint 3 Meeting #4:

Date: 3/17/2026 
Format: Lab Meeting
Attendees: Madalyn, Jack

Topics Discussed:

Madee will: Complete orders and expanding the database to handle incoming orders.
Jack will: Create a script to seed data into the database, use playwright to create test cases. 
AJ will: Begin working on the return class and submit admin 


MUST be done by 3/24/25: Order, refunds, and compare are required. Item Update & Deletion Requirements: 1. No Redirect Actions: The system must NOT create a redirect when performing these updates: Enable/disable visibility (orbit_int) or Update stock quantity
2. Redirect-Based Updates: For all other item edits: A new item record must be created, The original item must: Set to redirect_int and reference the new (updated) item. 3. Soft Deletes:  Items are not permanently deleted. Instead: Set deleted_at (datetime field). This marks the item as soft deleted but it is not permanently wiped from the DB. The tax rate can be 10%. New database tables must be added to handle orders, possibly a fee table on different items. URLS need to be fixed. (Jack also has this information in our discord chat under “lab-notes”)


Orbit_int = controls visibility (no redirect behavior)


redirect_int = points to updated item (default NULL)


deleted_at = timestamp for soft deletion (default NULL)

***


## Sprint 3 Meeting #5:

Date: 3/24/2026 
Format: Lab meeting 
Attendees: Madalyn, Jack

Topics Discussed:

Madee will do: 
- The SRS 

Jack will do: 
- Seller: needs to get a form of payment from orders
- The test plan document

AJ will do: 
- Admin and returns

* One thing can be dropped (unfinished) and not be docked when being graded: Compare for buyers (already complete), returns for sellers, or payout for sellers. 
* All base code needs to be done by Friday, the 27th, the  and paper work needs to be worked on until Tuesday, the 31st. 
* By March 31st: local version needs to be done, testing document has to be done/near full completion, multiple tests need to be written per user story.
* Assign your self issues in github and when you commit add that issue in the description. Go back to the issue and mark it as completed. This is a proper workflow documentation. Commit messages need to be descriptive.

Software Test Plan- 2.2: 
These types of testing need to be done:
1. Unit Testing (pytest)- EVERYONE will create their own unit tests in pytest.
3. System Testing (Jack has started this with playwright. They already have auth, buyer, and seller testing currently).


## Sprint 3 Meeting #6:

Date: 3/31/2026 
Format: Lab meeting 
Attendees: Madalyn, AJ 

Topics Discussed:

- Testing Demos will be done in class (make sure you test on a computer that is NOT your computer) this will be done on the last week of class. 

Jack will do: 
- If there are any bugs just place them on bug triage for sprint 3.


* Sprint 3 due by Good Monday, 4/6/26. 
* Once main is stable, don't try to add anything to it. 
* Prepping for Sprint 4: Finish the web app, bonus requirements (4 in total): 2 are given to us (one will be a RSS feed), the other 2 can be petitioned by us (even if its already been done!)
* Test plan document (security testing is required, CI testing has to be fully functional) and SRS will need to be redone. 
* High level design document will need to be redone as well, grading will be HARSHER, half a page to one page per question MINIMUM! Cite meeting minutes or discussions that have been had. Talk about site owners, buyers, and sellers. 
