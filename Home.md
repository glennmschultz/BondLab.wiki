# Welcome to the Bond Lab R® version wiki!

Bond Lab is open source analytics for the analysis of Mortgage-Backed and Asset-Backed Securities.  The Bond Lab software was written to support the analytics presented in my book _Investing in Mortgage-Backed and Asset Backed Securities Using R and Open Source Analytics_
 
http://www.amazon.com/Investing-Mortgage-Backed-Asset-Backed-Securities-Website/dp/1118944003?ie=UTF8&keywords=investing%20in%20mortgage-backed%20and%20asset-backed%20securities%20financial%20modeling%20with%20r%20and%20open%20source%20analytics&qid=1464638633&ref_=sr_1_1&s=books&sr=1-1

## Inception of Bond Lab
Following the financial crisis there was a call on the part of the investment management industry through the structured finance industry group (SIFMA) to create open source bond payment rules, commonly referred to as waterfalls.  Although well intentioned the proposal was misguided for the following reasons.

* The waterfall is only one of many elements which must come together for the analysis of mortgage-backed and asset-backed securities.  This was quickly pointed out be providers of commercial software.

* The proposal recommended Python and as a result the conversation pivoted from the viability of open source to one regarding the choice of programming language

## Bond Lab Master versus the Bond Lab X branch.  

Please develop on the Bond Lab X branch.  The Bond Lab master is the prototype of Bond Lab used for the book _Investing in Mortgage Backed and Asset Backed Securities_.  The primary differences are in the class definitions of MBSDetails, and REMIC related classes.  The Bond Lab X classes include more definitions (slots).  In addition, the REMIC analytics and waterfall logic has been taken out of Bond Lab X.  The plan is to refactor the waterfall using data.tree.  Ultimately, Bond Lab will be merged to Bond Lab X and BondLabX will be merged back into BondLab.