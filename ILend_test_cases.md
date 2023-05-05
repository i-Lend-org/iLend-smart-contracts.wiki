| Unnamed: 0 | Unnamed: 1 | Project Name     : | iLend | Test Designed By: | Unnamed: 5 | Pass | Unnamed: 7 | Unnamed: 8 | Unnamed: 9 |
|---|---|---|---|---|---|---|---|---|---|
| nan | nan | Module Name    : | Web -Application  | Test Designed Date:  | 2023-05-02 00:00:00 | Fail | nan | nan | nan |
| nan | nan | Release Version  : | iLend  v1 | Test Executed By:  | nan | Total Test cases | 64 | nan | nan |
| nan | nan | Last Updted : | 2023-05-02 00:00:00 | Test Execution Date:  | 2023-05-02 00:00:00 | Launch Readiness | nan | nan | nan |
| Pre-condition    :  Web URL , chrome Browser | nan | nan | nan | nan | nan | nan | nan | nan | nan |
| Test Priority       :  | nan | nan | nan | nan | nan | nan | nan | nan | nan |
| TC_No | Test Title | Test Summary | Precondirion | Test Steps | Test Data | Expected Result | Actual Result | Status | Post |
| TС_001 | Dashboard | Check "Deposit Balance" Field on Dashboard page | User on Dashboard Page, Connected to wallet with INJ, APE, USDT balances  | 1. Check "Deposit Balance" on "Dashboard" page.
2. Click on "USDT" Asset 
3. Click on "Deposit" button
4, in "Amount" input fill 10
5, click on "Confirm" button
6. Confirm transaction in wallet
7, Click on "Dashboard" button in header
8,Check "Deposit Balance" on "Dashboard" page | nan | "Deposit Balance" increased on +10$ | nan | Active | nan |
| TС_002 | nan | Check "Borrow Balance" Field on Dashboard page | User on Dashboard Page, Connected to wallet with INJ, APE, USDT balances. User has deposit (100 USDT) and borrow position (50 USDT) | 1. Check "Borrow Balance" on "Dashboard" page.
2. Click on "USDT" Asset 
3. Click on "Repay" button
4, in "Amount" input fill 50
5, click on "Confirm" button
6. Confirm transaction in wallet
7, Click on "Dashboard" button in header
8,Check "Borrow Balance" on "Dashboard" page | nan | "Borrow Balance" decreased on +10$ | nan | Active | nan |
| TС_003 | nan | Check "Assets Name" on "Dashboard" page | User on Dashboard Page, Connected to wallet with INJ, APE, USDT balances  | 1.Check INJ asset name
2.Check APE asset name
3.Check USDT asset name | nan | 1. INJ
2. APE
3. USDT | nan | nan | nan |
| TС_004 | nan | Check "Deposit" in "Deposit Markets" on "Dashboard" page | User on Dashboard Page, Connected to wallet with INJ, APE, USDT balances  | 1. Check "Deposit" "Deposit" in "Deposit Markets" on "Dashboard" page.
2. Click on "USDT" Asset 
3. Click on "Deposit" button
4. in "Amount" input fill 10
5. click on "Confirm" button
6. Confirm transaction in wallet
7. Click on "Dashboard" button in header
8. Check "Deposit" "Deposit" in "Deposit Markets" on "Dashboard" page | nan | "Deposit" increased on +10$ | nan | Active | nan |
| TС_005 | nan | Check "Borrow" in "Borrow Markets" on "Dashboard" page | User on Dashboard Page, Connected to wallet with INJ, APE, USDT balances. User has deposit (100 USDT) and borrow position (50 USDT) | 1. Check "Borrow"  in "Borrow Markets" on "Dashboard" page.
2. Click on "USDT" Asset 
3. Click on "Repay" button
4. in "Amount" input fill 50
5. click on "Confirm" button
6. Confirm transaction in wallet
7. Click on "Dashboard" button in header
8. Check "Borrow"  in "Borrow Markets" on "Dashboard" page. | nan | "Borrow" in "Borrow Markets" decreased on +10$ | nan | nan | nan |
| TС_006 | Asset page | Check "Asset Name" Field on "Asset page" page | nan | 1.Check INJ asset name on asset page
2.Check APE asset name on asset page
3.Check USDT asset name on asset page | nan | 1. INJ Injective
2. APE Ape Coin
3. USDT Tether | nan | nan | nan |
| TС_007 | Deposit valid data | Make Deposit for "INJ" asset | User on Dashboard Page, Connected to wallet with INJ, APE, USDT balances  | 1. Click on "INJ" Asset 
2. Click on "Deposit" button
3. in "Amount" input fill 10
4. click on "Confirm" button
5. Confirm transaction in wallet
 | nan | "Deposit Balance" increased on +10 INJ | nan | nan | nan |
| TС_008 | nan | Make Deposit for "APE" asset | User on Dashboard Page, Connected to wallet with INJ, APE, USDT balances  | 1. Click on "APE" Asset 
2. Click on "Deposit" button
3. in "Amount" input fill 10
4. click on "Confirm" button
5. Confirm transaction in wallet
 | nan | "Deposit Balance" increased on +10 APE | nan | nan | nan |
| TС_009 | nan | Make Deposit for "USDT" asset | User on Dashboard Page, Connected to wallet with INJ, APE, USDT balances  | 1. Click on "USDT" Asset 
2. Click on "Deposit" button
3. in "Amount" input fill 10
4. click on "Confirm" button
5. Confirm transaction in wallet
 | nan | "Deposit Balance" increased on +10 USDT | nan | nan | nan |
| TС_010 | nan | Make Deposit, fill minimum in "Amount" Field | User on Dashboard Page, Connected to wallet with INJ, APE, USDT balances  | 1. Click on "USDT" Asset 
2. Click on "Deposit" button
3. in "Amount" input fill [0,01]
4. click on "Confirm" button
5. Confirm transaction in wallet
 | nan | "Deposit Balance" increased on +0,01 USDT | nan | nan | nan |
| TС_011 | nan | Make Deposit, fill maximum as posible in "Amount" Field | User on Dashboard Page, Connected to wallet with INJ, APE, USDT balances  | 1. Click on "INJ" Asset 
2. Click on "Deposit" button
3. in "Amount" input fill [max your wallet balance]
4. click on "Confirm" button
5. Confirm transaction in wallet
 | nan | "Deposit Balance" increased on +[max your wallet balance] INJ | nan | nan | nan |
| TС_012 | nan | Check "Available to Deposit" Field on "Deposit" Pop Up | User on Dashboard Page, Connected to wallet with INJ, APE, USDT balances  | 1. Click on "APE" Asset 
2. Click on "Deposit" button
3. Check "Available to deposit" filed
 | nan | available to deposit == your  APE balance in wallet | nan | nan | nan |
| TС_013 | Deposit Invalid Data | Make Deposit, fill more than user has on wallet in "Amount" Field | User on Dashboard Page, Connected to wallet with INJ, APE, USDT balances  | 1. Click on "INJ" Asset 
2. Click on "Deposit" button
3. in "Amount" input fill [more than user has on wallet balance]
4. click on "Confirm" button
 | nan | User sees error message "Amount should be equal or less then [your wallet balance]", "Confirm" button disabled | nan | nan | nan |
| TС_014 | nan | Make Deposit, leave "Amount" Field empty | User on Dashboard Page, Connected to wallet with INJ, APE, USDT balances  | 1. Click on "INJ" Asset 
2. Click on "Deposit" button
3. Leave "Amount" input empty
4. click on "Confirm" button
 | nan | "Confirm" button disabled | nan | nan | nan |
| TС_015 | nan | Make Deposit, fill symbols (abc, !@#) in "Amount" Field | User on Dashboard Page, Connected to wallet with INJ, APE, USDT balances  | 1. Click on "INJ" Asset 
2. Click on "Deposit" button
3. in "Amount" input fill symbols (abc ! @ # ur etc.)
 | nan | User can fill only digits | nan | nan | nan |
| TС_016 | nan | Make Deposit, fill more than number of decimals after point  in "Amount" Field | User on Dashboard Page, Connected to wallet with INJ, APE, USDT balances  | 1. Click on "USDT" Asset 
2. Click on "Deposit" button
3. in "Amount" input fill [0,0000001]
4. click on "Confirm" button
5. Confirm transaction in wallet | for APE is 18 decimals
for INJ 
for USDT is 6 decimals | Transaction failed  | nan | nan | nan |
| TС_017 | Redeem valid Data | Make Redeem, for "INJ" Asset | User on Dashboard Page, Connected to wallet with INJ, APE, USDT balances. User has deposit (100 INJ) | 1. Click on "INJ" Asset 
2. Click on "Reedem" button
3. in "Amount" input fill [50]
4. click on "Confirm" button
5. Confirm transaction in wallet | nan | Transaction success
Deposit balance == 50,00 INJ
Available to redeem == 50,00 INJ | nan | nan | nan |
| TС_018 | nan | Make Redeem, for "APE" Asset | User on Dashboard Page, Connected to wallet with INJ, APE, USDT balances. User has deposit (100 APE) | 1. Click on "APE" Asset 
2. Click on "Reedem" button
3. in "Amount" input fill [50]
4. click on "Confirm" button
5. Confirm transaction in wallet | nan | Transaction success
Deposit balance == 50,00 APE
Available to redeem == 50,00 APE | nan | nan | nan |
| TС_019 | nan | Make Redeem, for "USDT" Asset | User on Dashboard Page, Connected to wallet with INJ, APE, USDT balances. User has deposit (100 USDT) | 1. Click on "USDT" Asset 
2. Click on "Reedem" button
3. in "Amount" input fill [50]
4. click on "Confirm" button
5. Confirm transaction in wallet | nan | Transaction success
Deposit balance == 50,00 USDT
Available to redeem == 50,00 USDT | nan | nan | nan |
| TС_020 | nan | Make Redeem, fill minimum in "Amount" Field | User on Dashboard Page, Connected to wallet with INJ, APE, USDT balances. User has deposit (100 USDT) | 1. Click on "USDT" Asset 
2. Click on "Reedem" button
3. in "Amount" input fill [0,01]
4. click on "Confirm" button
5. Confirm transaction in wallet | nan | Transaction success
Deposit balance == 99,99 USDT
Available to redeem == 99,99 USDT | nan | nan | nan |
| TС_021 | nan | Make Redeem, fill max as posible in "Amount" Field | User on Dashboard Page, Connected to wallet with INJ, APE, USDT balances. User has deposit (100 USDT) | 1. Click on "USDT" Asset 
2. Click on "Reedem" button
3. in "Amount" input fill [100]
4. click on "Confirm" button
5. Confirm transaction in wallet | nan | Transaction success
Deposit balance == 0,00 USDT
Available to redeem == 0,00 USDT | nan | nan | nan |
| TС_022 | nan | Make Redeem, fill max as posible in "Amount" Field, User has borrow position | User on Dashboard Page, Connected to wallet with INJ, APE, USDT balances. User has deposit (100 USDT) and borrow position (60 USDT) | 1. Click on "USDT" Asset 
2. Click on "Reedem" button
3. in "Amount" input fill max as posible [Available to redeem = 25]
4. click on "Confirm" button
5. Confirm transaction in wallet | nan | Transaction success
Deposit balance == 75 USDT
Available to redeem == 0,00 USDT | nan | nan | nan |
| TС_023 | nan | Check "Available to redeem" Field on "Redeem" Pop Up | User on Dashboard Page, Connected to wallet with INJ, APE, USDT balances. User has deposit (100 USDT) and borrow position (60 USDT) | 1. Click on "USDT" Asset 
2. Click on "Reedem" button

 | nan | Available to reedem == 25 | nan | nan | nan |
| TС_024 | Redeem Invalid Data | Make Redeem, fill more than user has Available to redeem in "Amount" Field | User on Dashboard Page, Connected to wallet with INJ, APE, USDT balances. User has deposit (100 USDT) | 1. Click on "USDT" Asset 
2. Click on "Reedem" button
3. in "Amount" input fill more than "Available to reedem [101]
4. click on "Confirm" button
 | nan | User sees error message "Amount should be equal or less then [your wallet balance]", "Confirm" button disabled | nan | nan | nan |
| TС_025 | nan | Make Redeem, leave "Amount" Field empty | User on Dashboard Page, Connected to wallet with INJ, APE, USDT balances. User has deposit (100 USDT) | 1. Click on "USDT" Asset 
2. Click on "Reedem" button
3. Leave "Amount" input empty
4. click on "Confirm" button
 | nan | "Confirm" button disabled | nan | nan | nan |
| TС_026 | nan | Make Redeem, fill symbols (abc, !@#) in "Amount" Field | User on Dashboard Page, Connected to wallet with INJ, APE, USDT balances. User has deposit (100 USDT) | 1. Click on "USDT" Asset 
2. Click on "Reedem" button
3. in "Amount" input fill symbols (abc ! @ # ur etc.)
 | nan | User can fill only digits | nan | nan | nan |
| TС_027 | nan | Make Redeem more than platform can | User on Dashboard Page, Connected to wallet with INJ, APE, USDT balances. User has deposit (100 USDT), another User make borrow for 60 USDT | 1. Click on "USDT" Asset 
2. Click on "Reedem" button
3. in "Amount" input fill more than "Available to reedem [100]
4. click on "Confirm" button
 | nan | User can't make reedem and see error message "" | nan | nan | nan |
| TС_028 | Borrow valid data | Make Borrow for "INJ" asset | User on Dashboard Page, Connected to wallet with INJ, APE, USDT balances. User has deposit (100 INJ) | 1. Click on "INJ" Asset 
2. Click on "Borrow" button
3. in "Amount" input fill [50]
4. click on "Confirm" button
5. Confirm transaction in wallet | nan | Transaction success | nan | nan | nan |
| TС_029 | nan | Make Borrow for "APE" asset | User on Dashboard Page, Connected to wallet with INJ, APE, USDT balances. User has deposit (100 APE) | 1. Click on "APE" Asset 
2. Click on "Borrow" button
3. in "Amount" input fill [50]
4. click on "Confirm" button
5. Confirm transaction in wallet | nan | Transaction success | nan | nan | nan |
| TС_030 | nan | Make Borrow for "USDT" asset | User on Dashboard Page, Connected to wallet with INJ, APE, USDT balances. User has deposit (100 USDT) | 1. Click on "USDT" Asset 
2. Click on "Borrow" button
3. in "Amount" input fill [50]
4. click on "Confirm" button
5. Confirm transaction in wallet | nan | Transaction success | nan | nan | nan |
| TС_031 | nan | Make Borrow, fill minimum in "Amount" Field | User on Dashboard Page, Connected to wallet with INJ, APE, USDT balances. User has deposit (100 USDT) | 1. Click on "USDT" Asset 
2. Click on "Borrow" button
3. in "Amount" input fill [0,01]
4. click on "Confirm" button
5. Confirm transaction in wallet | nan | Transaction success | nan | nan | nan |
| TС_032 | nan | Make Borrow, fill maximum as posible in "Amount" Field | User on Dashboard Page, Connected to wallet with INJ, APE, USDT balances. User has deposit (100 USDT) | 1. Click on "USDT" Asset 
2. Click on "Borrow" button
3. in "Amount" input fill [Available to borrow (80)]
4. click on "Confirm" button
5. Confirm transaction in wallet | nan | Transaction success | nan | nan | nan |
| TС_033 | nan | Check "Available to borrow" Field on "borrow" Pop Up | User on Dashboard Page, Connected to wallet with INJ, APE, USDT balances. User has deposit (100 USDT) | 1. Click on "USDT" Asset 
2. Click on "Borrow" button
3. Check Available to borrow filed | nan | Available to borrow ~ 80 USDT | nan | nan | nan |
| TС_034 | Borrow Invalid Data | Make Borrow, fill more than user has Available to borrow in "Amount" Field | User on Dashboard Page, Connected to wallet with INJ, APE, USDT balances. User has deposit (100 USDT) | 1. Click on "USDT" Asset 
2. Click on "Borrow" button
3. in "Amount" input fill more than [Available to borrow (81)]
4. click on "Confirm" button
 | nan | User sees error message "Amount should be equal or less then [Available to borrow]", "Confirm" button disabled | nan | nan | nan |
| TС_035 | nan | Make Borrow, leave "Amount" Field empty | User on Dashboard Page, Connected to wallet with INJ, APE, USDT balances. User has deposit (100 USDT) | 1. Click on "USDT" Asset 
2. Click on "Borrow" button
3. leave "Amount" input empty
4. Click on "Confirm" button

 | nan | Confirm button disabled | nan | nan | nan |
| TС_036 | nan | Make Borrow, fill symbols (abc, !@#) in "Amount" Field | User on Dashboard Page, Connected to wallet with INJ, APE, USDT balances. User has deposit (100 USDT) | 1. Click on "USDT" Asset 
2. Click on "Borrow" button
3. in "Amount" input fill symbols (abc ! @ # ur etc.)
 | nan | User can fill only digits | nan | nan | nan |
| TС_037 | nan | Make Borrow more than platform can | User on Dashboard Page, Connected to wallet with INJ, APE, USDT balances. User has deposit (100 USDT), INJ asset hasn't any depositors | 1. Click on "INJ" Asset 
2. Click on "Borrow" button
3. in "Amount" input fill [Available to borrow (8)]
4. Click on "Confirm" button

 | nan | User sees error message, | nan | nan | nan |
| TС_038 | Repay valid Data | Make Repay, for "INJ" Asset | User on Dashboard Page, Connected to wallet with INJ, APE, USDT balances. User has deposit (100 USDT) and borrow position (50 USDT) | 1. Click on "INJ" Asset 
2. Click on "Repay" button
3. in "Amount" input fill 30
4. Click on "Confirm" button

 | nan | Transaction succsess | nan | nan | nan |
| TС_039 | nan | Make Repay, for "APE" Asset | User on Dashboard Page, Connected to wallet with INJ, APE, USDT balances. User has deposit (100 USDT) and borrow position (50 USDT) | 1. Click on "APE" Asset 
2. Click on "Repay" button
3. in "Amount" input fill 30
4. Click on "Confirm" button

 | nan | Transaction succsess | nan | nan | nan |
| TС_040 | nan | Make Repay, for "USDT" Asset | User on Dashboard Page, Connected to wallet with INJ, APE, USDT balances. User has deposit (100 USDT) and borrow position (50 USDT) | 1. Click on "USDT" Asset 
2. Click on "Repay" button
3. in "Amount" input fill 30
4. Click on "Confirm" button

 | nan | Transaction succsess | nan | nan | nan |
| TС_041 | nan | Make Repay, fill minimum in "Amount" Field | User on Dashboard Page, Connected to wallet with INJ, APE, USDT balances. User has deposit (100 USDT) and borrow position (50 USDT) | 1. Click on "USDT" Asset 
2. Click on "Repay" button
3. in "Amount" input fill 0,01
4. Click on "Confirm" button

 | nan | Transaction succsess | nan | nan | nan |
| TС_042 | nan | Make Repay, fill max as posible in "Amount" Field | User on Dashboard Page, Connected to wallet with INJ, APE, USDT balances. User has deposit (100 USDT) and borrow position (50 USDT) | 1. Click on "USDT" Asset 
2. Click on "Repay" button
3. in "Amount" input fill [Borrowed amount + Accumulated interest] 
4. Click on "Confirm" button

 | nan | Transaction succsess | nan | nan | nan |
| TС_043 | nan | Check "Borrowed amount" Field on "Repay" Pop Up | User on Dashboard Page, Connected to wallet with INJ, APE, USDT balances. User has deposit (100 USDT) and borrow position (50 USDT) | 1. Click on "USDT" Asset 
2. Click on "Repay" button
3. Check "Borrowed amount" filed

 | nan | Check "Borrowed amount" filed == 50 | nan | nan | nan |
| TС_044 | nan | Check "Accumulated interest" Field on "Repay" Pop Up | User on Dashboard Page, Connected to wallet with INJ, APE, USDT balances. User has deposit (100 USDT) and borrow position (50 USDT) | 1. Click on "USDT" Asset 
2. Click on "Repay" button
3. Check "Accumulated interest:" filed

 | nan | nan | nan | nan | nan |
| TС_045 | Repay Invalid Data | Make Repay, fill more than user owe in "Amount" Field | User on Dashboard Page, Connected to wallet with INJ, APE, USDT balances. User has deposit (100 USDT) and borrow position (50 USDT) | 1. Click on "USDT" Asset 
2. Click on "Repay" button
3. in "Amount" input fill more than [Borrowed amount + Accumulated interest] 
4. Click on "Confirm" button

 | nan | User sees error message "Amount should be equal or less then [Borrowed amount + Accumulated interest]", "Confirm" button disabled | nan | nan | nan |
| TС_046 | nan | Make Repay, leave "Amount" Field empty | User on Dashboard Page, Connected to wallet with INJ, APE, USDT balances. User has deposit (100 USDT) and borrow position (50 USDT) | 1. Click on "USDT" Asset 
2. Click on "Borrow" button
3. leave "Amount" input empty
4. Click on "Confirm" button

 | nan | Confirm button disabled | nan | nan | nan |
| TС_047 | nan | Make Repay, fill symbols (abc, !@#) in "Amount" Field | User on Dashboard Page, Connected to wallet with INJ, APE, USDT balances. User has deposit (100 USDT) and borrow position (50 USDT) | 1. Click on "USDT" Asset 
2. Click on "Borrow" button
3. in "Amount" input fill symbols (abc ! @ # ur etc.)
 | nan | User can fill only digits | nan | nan | nan |
