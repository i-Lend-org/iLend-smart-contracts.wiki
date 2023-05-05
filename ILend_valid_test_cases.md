{| class="wikitable"
!  !!  !! Project Name     : !! iLend !! Test Designed By: !!  !! Pass !!  !!  !! 
|-
|  ||  || Module Name    : || Web -Application  || Test Designed Date:  || 02/05/2023 || Fail ||  ||  || 
|-
|  ||  || Release Version  : || iLend  v1 || Test Executed By:  ||  || Total Test cases || 64 ||  || 
|-
|  ||  || Last Updted : || 02/05/2023 || Test Execution Date:  || 02/05/2023 || Launch Readiness ||  ||  || 
|-
| Pre-condition    :  Web URL , chrome Browser ||  ||  ||  ||  ||  ||  ||  ||  || 
|-
| Test Priority       :  ||  ||  ||  ||  ||  ||  ||  ||  || 
|-
| TC_No || Test Title || Test Summary || Precondirion || Test Steps || Test Data || Expected Result || Actual Result || Status || Post
|-
| TС_001 || Dashboard || "Check ""Deposit Balance"" Field on Dashboard page" || User on Dashboard Page, Connected to wallet with INJ, APE, USDT balances  || "1. Check ""Deposit Balance"" on ""Dashboard"" page.
|-
| 2. Click on ""USDT"" Asset 
|-
| 3. Click on ""Deposit"" button
|-
| 4, in ""Amount"" input fill 10
|-
| 5, click on ""Confirm"" button
|-
| 6. Confirm transaction in wallet
|-
| 7, Click on ""Dashboard"" button in header
|-
| 8,Check ""Deposit Balance"" on ""Dashboard"" page" ||  || """Deposit Balance"" increased on +10$" ||  || Active || 
|-
| TС_002 ||  || "Check ""Borrow Balance"" Field on Dashboard page" || User on Dashboard Page, Connected to wallet with INJ, APE, USDT balances. User has deposit (100 USDT) and borrow position (50 USDT) || "1. Check ""Borrow Balance"" on ""Dashboard"" page.
|-
| 2. Click on ""USDT"" Asset 
|-
| 3. Click on ""Repay"" button
|-
| 4, in ""Amount"" input fill 50
|-
| 5, click on ""Confirm"" button
|-
| 6. Confirm transaction in wallet
|-
| 7, Click on ""Dashboard"" button in header
|-
| 8,Check ""Borrow Balance"" on ""Dashboard"" page" ||  || """Borrow Balance"" decreased on +10$" ||  || Active || 
|-
| TС_003 ||  || "Check ""Assets Name"" on ""Dashboard"" page" || User on Dashboard Page, Connected to wallet with INJ, APE, USDT balances  || "1.Check INJ asset name
|-
| 2.Check APE asset name
|-
| 3.Check USDT asset name" ||  || "1. INJ
|-
| 2. APE
|-
| 3. USDT" ||  ||  || 
|-
| TС_004 ||  || "Check ""Deposit"" in ""Deposit Markets"" on ""Dashboard"" page" || User on Dashboard Page, Connected to wallet with INJ, APE, USDT balances  || "1. Check ""Deposit"" ""Deposit"" in ""Deposit Markets"" on ""Dashboard"" page.
|-
| 2. Click on ""USDT"" Asset 
|-
| 3. Click on ""Deposit"" button
|-
| 4. in ""Amount"" input fill 10
|-
| 5. click on ""Confirm"" button
|-
| 6. Confirm transaction in wallet
|-
| 7. Click on ""Dashboard"" button in header
|-
| 8. Check ""Deposit"" ""Deposit"" in ""Deposit Markets"" on ""Dashboard"" page" ||  || """Deposit"" increased on +10$" ||  || Active || 
|-
| TС_005 ||  || "Check ""Borrow"" in ""Borrow Markets"" on ""Dashboard"" page" || User on Dashboard Page, Connected to wallet with INJ, APE, USDT balances. User has deposit (100 USDT) and borrow position (50 USDT) || "1. Check ""Borrow""  in ""Borrow Markets"" on ""Dashboard"" page.
|-
| 2. Click on ""USDT"" Asset 
|-
| 3. Click on ""Repay"" button
|-
| 4. in ""Amount"" input fill 50
|-
| 5. click on ""Confirm"" button
|-
| 6. Confirm transaction in wallet
|-
| 7. Click on ""Dashboard"" button in header
|-
| 8. Check ""Borrow""  in ""Borrow Markets"" on ""Dashboard"" page." ||  || """Borrow"" in ""Borrow Markets"" decreased on +10$" ||  ||  || 
|-
| TС_006 || Asset page || "Check ""Asset Name"" Field on ""Asset page"" page" ||  || "1.Check INJ asset name on asset page
|-
| 2.Check APE asset name on asset page
|-
| 3.Check USDT asset name on asset page" ||  || "1. INJ Injective
|-
| 2. APE Ape Coin
|-
| 3. USDT Tether" ||  ||  || 
|-
| TС_007 || Deposit valid data || "Make Deposit for ""INJ"" asset" || User on Dashboard Page, Connected to wallet with INJ, APE, USDT balances  || "1. Click on ""INJ"" Asset 
|-
| 2. Click on ""Deposit"" button
|-
| 3. in ""Amount"" input fill 10
|-
| 4. click on ""Confirm"" button
|-
| 5. Confirm transaction in wallet
|-
| " ||  || """Deposit Balance"" increased on +10 INJ" ||  ||  || 
|-
| TС_008 ||  || "Make Deposit for ""APE"" asset" || User on Dashboard Page, Connected to wallet with INJ, APE, USDT balances  || "1. Click on ""APE"" Asset 
|-
| 2. Click on ""Deposit"" button
|-
| 3. in ""Amount"" input fill 10
|-
| 4. click on ""Confirm"" button
|-
| 5. Confirm transaction in wallet
|-
| " ||  || """Deposit Balance"" increased on +10 APE" ||  ||  || 
|-
| TС_009 ||  || "Make Deposit for ""USDT"" asset" || User on Dashboard Page, Connected to wallet with INJ, APE, USDT balances  || "1. Click on ""USDT"" Asset 
|-
| 2. Click on ""Deposit"" button
|-
| 3. in ""Amount"" input fill 10
|-
| 4. click on ""Confirm"" button
|-
| 5. Confirm transaction in wallet
|-
| " ||  || """Deposit Balance"" increased on +10 USDT" ||  ||  || 
|-
| TС_010 ||  || "Make Deposit, fill minimum in ""Amount"" Field" || User on Dashboard Page, Connected to wallet with INJ, APE, USDT balances  || "1. Click on ""USDT"" Asset 
|-
| 2. Click on ""Deposit"" button
|-
| 3. in ""Amount"" input fill [0,01]
|-
| 4. click on ""Confirm"" button
|-
| 5. Confirm transaction in wallet
|-
| " ||  || """Deposit Balance"" increased on +0,01 USDT" ||  ||  || 
|-
| TС_011 ||  || "Make Deposit, fill maximum as posible in ""Amount"" Field" || User on Dashboard Page, Connected to wallet with INJ, APE, USDT balances  || "1. Click on ""INJ"" Asset 
|-
| 2. Click on ""Deposit"" button
|-
| 3. in ""Amount"" input fill [max your wallet balance]
|-
| 4. click on ""Confirm"" button
|-
| 5. Confirm transaction in wallet
|-
| " ||  || """Deposit Balance"" increased on +[max your wallet balance] INJ" ||  ||  || 
|-
| TС_012 ||  || "Check ""Available to Deposit"" Field on ""Deposit"" Pop Up" || User on Dashboard Page, Connected to wallet with INJ, APE, USDT balances  || "1. Click on ""APE"" Asset 
|-
| 2. Click on ""Deposit"" button
|-
| 3. Check ""Available to deposit"" filed
|-
| " ||  || available to deposit == your  APE balance in wallet ||  ||  || 
|-
| TС_013 || Deposit Invalid Data || "Make Deposit, fill more than user has on wallet in ""Amount"" Field" || User on Dashboard Page, Connected to wallet with INJ, APE, USDT balances  || "1. Click on ""INJ"" Asset 
|-
| 2. Click on ""Deposit"" button
|-
| 3. in ""Amount"" input fill [more than user has on wallet balance]
|-
| 4. click on ""Confirm"" button
|-
| " ||  || "User sees error message ""Amount should be equal or less then [your wallet balance]"", ""Confirm"" button disabled" ||  ||  || 
|-
| TС_014 ||  || "Make Deposit, leave ""Amount"" Field empty" || User on Dashboard Page, Connected to wallet with INJ, APE, USDT balances  || "1. Click on ""INJ"" Asset 
|-
| 2. Click on ""Deposit"" button
|-
| 3. Leave ""Amount"" input empty
|-
| 4. click on ""Confirm"" button
|-
| " ||  || """Confirm"" button disabled" ||  ||  || 
|-
| TС_015 ||  || "Make Deposit, fill symbols (abc, !@#) in ""Amount"" Field" || User on Dashboard Page, Connected to wallet with INJ, APE, USDT balances  || "1. Click on ""INJ"" Asset 
|-
| 2. Click on ""Deposit"" button
|-
| 3. in ""Amount"" input fill symbols (abc ! @ # ur etc.)
|-
| " ||  || User can fill only digits ||  ||  || 
|-
| TС_016 ||  || "Make Deposit, fill more than number of decimals after point  in ""Amount"" Field" || User on Dashboard Page, Connected to wallet with INJ, APE, USDT balances  || "1. Click on ""USDT"" Asset 
|-
| 2. Click on ""Deposit"" button
|-
| 3. in ""Amount"" input fill [0,0000001]
|-
| 4. click on ""Confirm"" button
|-
| 5. Confirm transaction in wallet" || "for APE is 18 decimals
|-
| for INJ 
|-
| for USDT is 6 decimals" || Transaction failed  ||  ||  || 
|-
| TС_017 || Redeem valid Data || "Make Redeem, for ""INJ"" Asset" || User on Dashboard Page, Connected to wallet with INJ, APE, USDT balances. User has deposit (100 INJ) || "1. Click on ""INJ"" Asset 
|-
| 2. Click on ""Reedem"" button
|-
| 3. in ""Amount"" input fill [50]
|-
| 4. click on ""Confirm"" button
|-
| 5. Confirm transaction in wallet" ||  || "Transaction success
|-
| Deposit balance == 50,00 INJ
|-
| Available to redeem == 50,00 INJ" ||  ||  || 
|-
| TС_018 ||  || "Make Redeem, for ""APE"" Asset" || User on Dashboard Page, Connected to wallet with INJ, APE, USDT balances. User has deposit (100 APE) || "1. Click on ""APE"" Asset 
|-
| 2. Click on ""Reedem"" button
|-
| 3. in ""Amount"" input fill [50]
|-
| 4. click on ""Confirm"" button
|-
| 5. Confirm transaction in wallet" ||  || "Transaction success
|-
| Deposit balance == 50,00 APE
|-
| Available to redeem == 50,00 APE" ||  ||  || 
|-
| TС_019 ||  || "Make Redeem, for ""USDT"" Asset" || User on Dashboard Page, Connected to wallet with INJ, APE, USDT balances. User has deposit (100 USDT) || "1. Click on ""USDT"" Asset 
|-
| 2. Click on ""Reedem"" button
|-
| 3. in ""Amount"" input fill [50]
|-
| 4. click on ""Confirm"" button
|-
| 5. Confirm transaction in wallet" ||  || "Transaction success
|-
| Deposit balance == 50,00 USDT
|-
| Available to redeem == 50,00 USDT" ||  ||  || 
|-
| TС_020 ||  || "Make Redeem, fill minimum in ""Amount"" Field" || User on Dashboard Page, Connected to wallet with INJ, APE, USDT balances. User has deposit (100 USDT) || "1. Click on ""USDT"" Asset 
|-
| 2. Click on ""Reedem"" button
|-
| 3. in ""Amount"" input fill [0,01]
|-
| 4. click on ""Confirm"" button
|-
| 5. Confirm transaction in wallet" ||  || "Transaction success
|-
| Deposit balance == 99,99 USDT
|-
| Available to redeem == 99,99 USDT" ||  ||  || 
|-
| TС_021 ||  || "Make Redeem, fill max as posible in ""Amount"" Field" || User on Dashboard Page, Connected to wallet with INJ, APE, USDT balances. User has deposit (100 USDT) || "1. Click on ""USDT"" Asset 
|-
| 2. Click on ""Reedem"" button
|-
| 3. in ""Amount"" input fill [100]
|-
| 4. click on ""Confirm"" button
|-
| 5. Confirm transaction in wallet" ||  || "Transaction success
|-
| Deposit balance == 0,00 USDT
|-
| Available to redeem == 0,00 USDT" ||  ||  || 
|-
| TС_022 ||  || "Make Redeem, fill max as posible in ""Amount"" Field, User has borrow position" || User on Dashboard Page, Connected to wallet with INJ, APE, USDT balances. User has deposit (100 USDT) and borrow position (60 USDT) || "1. Click on ""USDT"" Asset 
|-
| 2. Click on ""Reedem"" button
|-
| 3. in ""Amount"" input fill max as posible [Available to redeem = 25]
|-
| 4. click on ""Confirm"" button
|-
| 5. Confirm transaction in wallet" ||  || "Transaction success
|-
| Deposit balance == 75 USDT
|-
| Available to redeem == 0,00 USDT" ||  ||  || 
|-
| TС_023 ||  || "Check ""Available to redeem"" Field on ""Redeem"" Pop Up" || User on Dashboard Page, Connected to wallet with INJ, APE, USDT balances. User has deposit (100 USDT) and borrow position (60 USDT) || "1. Click on ""USDT"" Asset 
|-
| 2. Click on ""Reedem"" button
|-
| 
|-
| " ||  || Available to reedem == 25 ||  ||  || 
|-
| TС_024 || Redeem Invalid Data || "Make Redeem, fill more than user has Available to redeem in ""Amount"" Field" || User on Dashboard Page, Connected to wallet with INJ, APE, USDT balances. User has deposit (100 USDT) || "1. Click on ""USDT"" Asset 
|-
| 2. Click on ""Reedem"" button
|-
| 3. in ""Amount"" input fill more than ""Available to reedem [101]
|-
| 4. click on ""Confirm"" button
|-
| " ||  || "User sees error message ""Amount should be equal or less then [your wallet balance]"", ""Confirm"" button disabled" ||  ||  || 
|-
| TС_025 ||  || "Make Redeem, leave ""Amount"" Field empty" || User on Dashboard Page, Connected to wallet with INJ, APE, USDT balances. User has deposit (100 USDT) || "1. Click on ""USDT"" Asset 
|-
| 2. Click on ""Reedem"" button
|-
| 3. Leave ""Amount"" input empty
|-
| 4. click on ""Confirm"" button
|-
| " ||  || """Confirm"" button disabled" ||  ||  || 
|-
| TС_026 ||  || "Make Redeem, fill symbols (abc, !@#) in ""Amount"" Field" || User on Dashboard Page, Connected to wallet with INJ, APE, USDT balances. User has deposit (100 USDT) || "1. Click on ""USDT"" Asset 
|-
| 2. Click on ""Reedem"" button
|-
| 3. in ""Amount"" input fill symbols (abc ! @ # ur etc.)
|-
| " ||  || User can fill only digits ||  ||  || 
|-
| TС_027 ||  || Make Redeem more than platform can || User on Dashboard Page, Connected to wallet with INJ, APE, USDT balances. User has deposit (100 USDT), another User make borrow for 60 USDT || "1. Click on ""USDT"" Asset 
|-
| 2. Click on ""Reedem"" button
|-
| 3. in ""Amount"" input fill more than ""Available to reedem [100]
|-
| 4. click on ""Confirm"" button
|-
| " ||  || "User can't make reedem and see error message """"" ||  ||  || 
|-
| TС_028 || Borrow valid data || "Make Borrow for ""INJ"" asset" || User on Dashboard Page, Connected to wallet with INJ, APE, USDT balances. User has deposit (100 INJ) || "1. Click on ""INJ"" Asset 
|-
| 2. Click on ""Borrow"" button
|-
| 3. in ""Amount"" input fill [50]
|-
| 4. click on ""Confirm"" button
|-
| 5. Confirm transaction in wallet" ||  || Transaction success ||  ||  || 
|-
| TС_029 ||  || "Make Borrow for ""APE"" asset" || User on Dashboard Page, Connected to wallet with INJ, APE, USDT balances. User has deposit (100 APE) || "1. Click on ""APE"" Asset 
|-
| 2. Click on ""Borrow"" button
|-
| 3. in ""Amount"" input fill [50]
|-
| 4. click on ""Confirm"" button
|-
| 5. Confirm transaction in wallet" ||  || Transaction success ||  ||  || 
|-
| TС_030 ||  || "Make Borrow for ""USDT"" asset" || User on Dashboard Page, Connected to wallet with INJ, APE, USDT balances. User has deposit (100 USDT) || "1. Click on ""USDT"" Asset 
|-
| 2. Click on ""Borrow"" button
|-
| 3. in ""Amount"" input fill [50]
|-
| 4. click on ""Confirm"" button
|-
| 5. Confirm transaction in wallet" ||  || Transaction success ||  ||  || 
|-
| TС_031 ||  || "Make Borrow, fill minimum in ""Amount"" Field" || User on Dashboard Page, Connected to wallet with INJ, APE, USDT balances. User has deposit (100 USDT) || "1. Click on ""USDT"" Asset 
|-
| 2. Click on ""Borrow"" button
|-
| 3. in ""Amount"" input fill [0,01]
|-
| 4. click on ""Confirm"" button
|-
| 5. Confirm transaction in wallet" ||  || Transaction success ||  ||  || 
|-
| TС_032 ||  || "Make Borrow, fill maximum as posible in ""Amount"" Field" || User on Dashboard Page, Connected to wallet with INJ, APE, USDT balances. User has deposit (100 USDT) || "1. Click on ""USDT"" Asset 
|-
| 2. Click on ""Borrow"" button
|-
| 3. in ""Amount"" input fill [Available to borrow (80)]
|-
| 4. click on ""Confirm"" button
|-
| 5. Confirm transaction in wallet" ||  || Transaction success ||  ||  || 
|-
| TС_033 ||  || "Check ""Available to borrow"" Field on ""borrow"" Pop Up" || User on Dashboard Page, Connected to wallet with INJ, APE, USDT balances. User has deposit (100 USDT) || "1. Click on ""USDT"" Asset 
|-
| 2. Click on ""Borrow"" button
|-
| 3. Check Available to borrow filed" ||  || Available to borrow ~ 80 USDT ||  ||  || 
|-
| TС_034 || Borrow Invalid Data || "Make Borrow, fill more than user has Available to borrow in ""Amount"" Field" || User on Dashboard Page, Connected to wallet with INJ, APE, USDT balances. User has deposit (100 USDT) || "1. Click on ""USDT"" Asset 
|-
| 2. Click on ""Borrow"" button
|-
| 3. in ""Amount"" input fill more than [Available to borrow (81)]
|-
| 4. click on ""Confirm"" button
|-
| " ||  || "User sees error message ""Amount should be equal or less then [Available to borrow]"", ""Confirm"" button disabled" ||  ||  || 
|-
| TС_035 ||  || "Make Borrow, leave ""Amount"" Field empty" || User on Dashboard Page, Connected to wallet with INJ, APE, USDT balances. User has deposit (100 USDT) || "1. Click on ""USDT"" Asset 
|-
| 2. Click on ""Borrow"" button
|-
| 3. leave ""Amount"" input empty
|-
| 4. Click on ""Confirm"" button
|-
| 
|-
| " ||  || Confirm button disabled ||  ||  || 
|-
| TС_036 ||  || "Make Borrow, fill symbols (abc, !@#) in ""Amount"" Field" || User on Dashboard Page, Connected to wallet with INJ, APE, USDT balances. User has deposit (100 USDT) || "1. Click on ""USDT"" Asset 
|-
| 2. Click on ""Borrow"" button
|-
| 3. in ""Amount"" input fill symbols (abc ! @ # ur etc.)
|-
| " ||  || User can fill only digits ||  ||  || 
|-
| TС_037 ||  || Make Borrow more than platform can || User on Dashboard Page, Connected to wallet with INJ, APE, USDT balances. User has deposit (100 USDT), INJ asset hasn't any depositors || "1. Click on ""INJ"" Asset 
|-
| 2. Click on ""Borrow"" button
|-
| 3. in ""Amount"" input fill [Available to borrow (8)]
|-
| 4. Click on ""Confirm"" button
|-
| 
|-
| " ||  || User sees error message, ||  ||  || 
|-
| TС_038 || Repay valid Data || "Make Repay, for ""INJ"" Asset" || User on Dashboard Page, Connected to wallet with INJ, APE, USDT balances. User has deposit (100 USDT) and borrow position (50 USDT) || "1. Click on ""INJ"" Asset 
|-
| 2. Click on ""Repay"" button
|-
| 3. in ""Amount"" input fill 30
|-
| 4. Click on ""Confirm"" button
|-
| 
|-
| " ||  || Transaction succsess ||  ||  || 
|-
| TС_039 ||  || "Make Repay, for ""APE"" Asset" || User on Dashboard Page, Connected to wallet with INJ, APE, USDT balances. User has deposit (100 USDT) and borrow position (50 USDT) || "1. Click on ""APE"" Asset 
|-
| 2. Click on ""Repay"" button
|-
| 3. in ""Amount"" input fill 30
|-
| 4. Click on ""Confirm"" button
|-
| 
|-
| " ||  || Transaction succsess ||  ||  || 
|-
| TС_040 ||  || "Make Repay, for ""USDT"" Asset" || User on Dashboard Page, Connected to wallet with INJ, APE, USDT balances. User has deposit (100 USDT) and borrow position (50 USDT) || "1. Click on ""USDT"" Asset 
|-
| 2. Click on ""Repay"" button
|-
| 3. in ""Amount"" input fill 30
|-
| 4. Click on ""Confirm"" button
|-
| 
|-
| " ||  || Transaction succsess ||  ||  || 
|-
| TС_041 ||  || "Make Repay, fill minimum in ""Amount"" Field" || User on Dashboard Page, Connected to wallet with INJ, APE, USDT balances. User has deposit (100 USDT) and borrow position (50 USDT) || "1. Click on ""USDT"" Asset 
|-
| 2. Click on ""Repay"" button
|-
| 3. in ""Amount"" input fill 0,01
|-
| 4. Click on ""Confirm"" button
|-
| 
|-
| " ||  || Transaction succsess ||  ||  || 
|-
| TС_042 ||  || "Make Repay, fill max as posible in ""Amount"" Field" || User on Dashboard Page, Connected to wallet with INJ, APE, USDT balances. User has deposit (100 USDT) and borrow position (50 USDT) || "1. Click on ""USDT"" Asset 
|-
| 2. Click on ""Repay"" button
|-
| 3. in ""Amount"" input fill [Borrowed amount + Accumulated interest] 
|-
| 4. Click on ""Confirm"" button
|-
| 
|-
| " ||  || Transaction succsess ||  ||  || 
|-
| TС_043 ||  || "Check ""Borrowed amount"" Field on ""Repay"" Pop Up" || User on Dashboard Page, Connected to wallet with INJ, APE, USDT balances. User has deposit (100 USDT) and borrow position (50 USDT) || "1. Click on ""USDT"" Asset 
|-
| 2. Click on ""Repay"" button
|-
| 3. Check ""Borrowed amount"" filed
|-
| 
|-
| " ||  || "Check ""Borrowed amount"" filed == 50" ||  ||  || 
|-
| TС_044 ||  || "Check ""Accumulated interest"" Field on ""Repay"" Pop Up" || User on Dashboard Page, Connected to wallet with INJ, APE, USDT balances. User has deposit (100 USDT) and borrow position (50 USDT) || "1. Click on ""USDT"" Asset 
|-
| 2. Click on ""Repay"" button
|-
| 3. Check ""Accumulated interest:"" filed
|-
| 
|-
| " ||  ||  ||  ||  || 
|-
| TС_045 || Repay Invalid Data || "Make Repay, fill more than user owe in ""Amount"" Field" || User on Dashboard Page, Connected to wallet with INJ, APE, USDT balances. User has deposit (100 USDT) and borrow position (50 USDT) || "1. Click on ""USDT"" Asset 
|-
| 2. Click on ""Repay"" button
|-
| 3. in ""Amount"" input fill more than [Borrowed amount + Accumulated interest] 
|-
| 4. Click on ""Confirm"" button
|-
| 
|-
| " ||  || "User sees error message ""Amount should be equal or less then [Borrowed amount + Accumulated interest]"", ""Confirm"" button disabled" ||  ||  || 
|-
| TС_046 ||  || "Make Repay, leave ""Amount"" Field empty" || User on Dashboard Page, Connected to wallet with INJ, APE, USDT balances. User has deposit (100 USDT) and borrow position (50 USDT) || "1. Click on ""USDT"" Asset 
|-
| 2. Click on ""Borrow"" button
|-
| 3. leave ""Amount"" input empty
|-
| 4. Click on ""Confirm"" button
|-
| 
|-
| " ||  || Confirm button disabled ||  ||  || 
|-
| TС_047 ||  || "Make Repay, fill symbols (abc, !@#) in ""Amount"" Field" || User on Dashboard Page, Connected to wallet with INJ, APE, USDT balances. User has deposit (100 USDT) and borrow position (50 USDT) || "1. Click on ""USDT"" Asset 
|-
| 2. Click on ""Borrow"" button
|-
| 3. in ""Amount"" input fill symbols (abc ! @ # ur etc.)
|-
| " ||  || User can fill only digits ||  ||  || 
|}
