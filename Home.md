# Welcome to the Bond Lab R® version wiki!

Bond Lab is open source analytics for the analysis of Mortgage-Backed and Asset-Backed Securities.  The Bond Lab software was written to support the analytics presented in my book _Investing in Mortgage-Backed and Asset Backed Securities Using R and Open Source Analytics_
 
http://www.amazon.com/Investing-Mortgage-Backed-Asset-Backed-Securities-Website/dp/1118944003?ie=UTF8&keywords=investing%20in%20mortgage-backed%20and%20asset-backed%20securities%20financial%20modeling%20with%20r%20and%20open%20source%20analytics&qid=1464638633&ref_=sr_1_1&s=books&sr=1-1

## Inception of Bond Lab

Following the financial crisis the structure finance industry group called for open source waterfalls (bond payment rules).  However, the waterfall is but one of many elements which must come together to 

Bond Lab Master versus the Bond Lab X branch.  Please develop on the Bond Lab X branch.  The Bond Lab master is the prototype of Bond Lab used for the book _Investing in Mortgage Backed and Asset Backed Securities_.  The primary differences are in the class definitions of MBSDetails, and REMIC related classes.  The Bond Lab X classes include more definitions (slots).  In addition, the REMIC analytics and waterfall logic has been taken our of Bond Lab X.  The plan is to refactor the waterfall using data.tree.  Ultimately, the plan is to merge Bond Lab X into Bond Lab.