# Welcome to the Bond Lab® wiki!

Bond Lab is open source analytics for the analysis of Mortgage-Backed and Asset-Backed Securities.  The Bond Lab software was written to support the analytics presented in my book _Investing in Mortgage-Backed and Asset Backed Securities Using R and Open Source Analytics.  Bond Lab is not **freeware**!  Bond Lab is is the property of Bond Lab Technologies, Inc. and is licensed under GPL 3.0.  You may not use the Bond Lab® registered trademark for commercial purposes.  Using Bond Lab without citation is a violation of Bond Lab® copyrights.  You may use Bond Lab® for personal, educational purposes.  For a commercial license contact glenn@bondlab.co 

[You can order a copy of the book here](http://www.wiley.com/WileyCDA/WileyTitle/productCd-1118944003.html)

![](http://media.wiley.com/product_data/coverImage300/03/11189440/1118944003.jpg)

## Inception of Bond Lab
Following the financial crisis there was a call on the part of the investment management industry through the structured finance industry group (SFIG) to create open source bond payment rules, commonly referred to as waterfalls.  Although well intentioned the proposal was misguided for the following reasons.

* The waterfall is only one of many elements which must come together for the analysis of mortgage-backed and asset-backed securities.  This was quickly pointed out be providers of commercial software.

* The proposal recommended Python and as a result the conversation pivoted from the viability of open source to one regarding the choice of programming language

# Bond Lab Valuation Framework
![](https://github.com/glennmschultz/BondLab/blob/master/vignettes/framework.png)
Source: Investing in Mortgage Backed and Asset Backed Securities, Financial Modeling Using R and Open Source Analytics.

# Bond Lab Classes

## Conversion Classes

Conversion classes are used to convert values passed to the investor into those values used in computation. Examples of conversion classes are: 

     PriceTypes - The PriceTypes class accepts price as a character input (either decimal (.) or 32nds (-) and  
     convert the character string to the following PriceDecimal (numeric), PriceBasis (numeric), Price32nds  
     (character), PriceDecimalString (character).
 
     CouponTypes - CouponTypes class accepts coupon as numeric decimal and converts the value to the following
     CouponBasis (numeric) and CouponDecimalString (character).

A conversion class can be identified by the trailing Types.

     

 