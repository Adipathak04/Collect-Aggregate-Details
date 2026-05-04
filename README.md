retJson = json();

aggregateJsonArray = jsonget(inputJson,"aggregateJsonArray","jsonarray",jsonarray());
lineDetailsJson = jsonget(inputJson,"lineDetailsJson","json",json());
currentPriceDataJson = jsonget(inputJson,"currentPriceDataJson","json",json());
proposalDataJson = jsonget(inputJson,"proposalDataJson","json",json());
tierIndentationJson = jsonget(inputJson,"tierIndentationJson","json",json());
rowPricesJson = jsonget(inputJson,"rowPricesJson","json",json());
//currentTable = jsonget(inputJson,"currentTable","string","");
currentTable = jsonget(rowPricesJson,"currentTable","string","");
lvl1PriceTablesJson = jsonget(inputJson,"lvl1PriceTablesJson","json",json());

priceTableRowStr = stringbuilder();
tierPricesStr = stringbuilder();

TIER_END_MAX = 99999999;

tiersIndices = range(jsonarraysize(aggregateJsonArray));
implQuote = false;
licenseQuote = false;

//Bibin Sajeevan : 28 October 2025 : Aggregate Tier Prices - Start
typeOfAggregation = jsonget(currentPriceDataJson,"TypeOfAggregation","string","");
if(typeOfAggregation == "Aggregate Tiers Prices"){
    tierType = jsonget(currentPriceDataJson,"TypeOfTier","string","");
    multiplyFactor = integer(jsonget(currentPriceDataJson,"MultiplyFactor","float",1.0)); //Doing a float conversion to handle scientific notification
    qtyFactor = multiplyFactor;
    previousQtyFactor = jsonget(currentPriceDataJson,"previousQtyFactor","integer",1);
    oldQty = previousQtyFactor * 1.0;
    if(previousQtyFactor > 0){
        multiplyFactor = previousQtyFactor + multiplyFactor;
    }
    tierType = jsonget(currentPriceDataJson,"TypeOfTier","string","");
    lineTierType = tierType;
    tierSize = jsonarraysize(aggregateJsonArray);
    for tierIndex in tiersIndices{
        tierDetailJson = jsonarrayget(aggregateJsonArray,tierIndex,"json");
        tierDelimiter = " - ";
        tierStart = "";
        tierEnd = "";
        tierRowStr = stringbuilder();

        if(NOT isnull(jsonget(tierDetailJson,"ptdArr_tierStart_l_c"))){
            tierStart = jsonget(tierDetailJson,"ptdArr_tierStart_l_c","string","0");
        } 
        else{
            tierStart = jsonget(tierDetailJson,"TierStart","string","0");
        }
        if(NOT isnull(jsonget(tierDetailJson,"ptdArr_tierEnd_l_c"))){
            tierEnd = jsonget(tierDetailJson,"ptdArr_tierEnd_l_c","string","0");
        } 
        else{
            tierEnd = jsonget(tierDetailJson,"TierEnd","string","0");
        }

        if(tierEnd == "Over"){
            tierEnd = string(TIER_END_MAX);
        }

        tierQuantity = "0";
        fee = "n/a";
        implementation = "n/a";
        if(tierIndex == 0){
            fee = string(jsonget(tierDetailJson,"ptdArr_license_l_c","float",0.0));
            implementation = string(jsonget(tierDetailJson,"ptdArr_implementation_l_c","float",0.0));
            if(fee == "0.0"){
                fee = "n/a";
            }
            if(implementation == "0.0"){
                if(jsonget(tierDetailJson,"ptdArr_implementationPriceLabel_l_c","string","") <> ""){
                    implementation = jsonget(tierDetailJson,"ptdArr_implementationPriceLabel_l_c","string","");
                } 
                else{
                    implementation = "n/a";
                }
            }
            if(currentTable == "unitImplTable" OR currentTable == "annualUnitImplTable"){
                fee = implementation;
            }
        }

        if(atoi(tierStart) <= qtyFactor AND atoi(tierEnd) >= qtyFactor){ //QTCCPQ-2939
            tierQuantity = jsonget(lineDetailsJson,"_price_quantity","string","1");
        }

        //########################## Static Cum Graduated Tier ######################################
        if(lineTierType == "Static Cum Graduated Tier" AND tierType <> "Graduated Tier"){
            tierType = "Static Tier";
            if(multiplyFactor >= atoi(tierStart)){

                if(jsonget(tierDetailJson,"ptdArr_tierCalcMethod_l_c","string","") == "Flat Rate"){
                    tierType = "Static Tier";
                    if(jsonarraysize(aggregateJsonArray) > (tierIndex + 1)){
                        nextTierDetailJson = jsonarrayget(aggregateJsonArray,tierIndex + 1,"json");
                        if(jsonget(nextTierDetailJson,"ptdArr_tierCalcMethod_l_c","string","") == "Unit Rate"){
                            tierQuantity = "1";
                        }
                    }
                } 
                else{
                    tierType = "Graduated Tier";
                    remainingQty = multiplyFactor - (atoi(tierStart) - 1);
                    multiplyFactor = remainingQty;
                    tierQuantity = string(remainingQty);
                }
            }
        }
        //########################### Static Cum Graduated Tier ######################################

        if(tierType == "Graduated Tier"){
            includeBound = 0;
            if(tierStart <> "0"){
                includeBound = 1;
            }
            remainingQty = remainingQty - (atoi(tierEnd) - atoi(tierStart) + includeBound);
            if(remainingQty > 0){
                tierQuantity = string(atoi(tierEnd) - atoi(tierStart) + includeBound);
                multiplyFactor = remainingQty;
            } 
            else{
                tierQuantity = string(multiplyFactor);
                remainingQty = 0;
                multiplyFactor = 0;
            }
            if(oldQty > 0){
                oldQty = oldQty - atoi(tierQuantity);
                if(oldQty > 0){
                    tierQuantity = "0";
                } 
                else{
                    tierQuantity = string(integer(fabs(oldQty)));
                }
            }
        }


        tierRound = jsonget(tierDetailJson,"ptdArr_rounding_l_c","integer",0);
        unitFee = "0.0";
        if(jsonget(tierDetailJson,"ptdArr_discountedListPrice_l_c","float",0.0) == 0.0){
            //Updated : Bibin Sajeevan : 27 March 2026 : QTCCPQ-3960 : 7 Decimal Precision
            tierPrice = jsonget(tierDetailJson,"ptdArr_discountedUnitRate_l_c","float",0.0);
            if(tierPrice > -1 AND tierPrice < 1){
                unitFee = string(tierPrice);
            } 
            else{
                unitFee = string(round(tierPrice,tierRound));
            }
            //Updated : Bibin Sajeevan : 27 March 2026 : QTCCPQ-3960 : 7 Decimal Precision
        } 
        else{
            //Updated : Bibin Sajeevan : 27 March 2026 : QTCCPQ-3960 : 7 Decimal Precision
            tierPrice = jsonget(tierDetailJson,"ptdArr_discountedListPrice_l_c","float",0.0);
            if(tierPrice > -1 AND tierPrice < 1){
                unitFee = string(tierPrice);
            } 
            else{
                unitFee = string(round(tierPrice,tierRound));
            }
            //Updated : Bibin Sajeevan : 27 March 2026 : QTCCPQ-3960 : 7 Decimal Precision
        }

        monthly = "0.0";
        //Updated : Bibin Sajeevan : 27 March 2026 : QTCCPQ-3960 : 7 Decimal Precision
        if(atof(unitFee) > 1 AND atof(unitFee) < -1){
            monthly = string(round(atoi(tierQuantity) * atof(unitFee),2));
        } 
        else{
            monthly = string(atoi(tierQuantity) * atof(unitFee));
        }
        //Updated : Bibin Sajeevan : 27 March 2026 : QTCCPQ-3960 : 7 Decimal Precision
        tierCalc = jsonget(currentPriceDataJson,"TierCalc","string","");
        if(tierQuantity == "0"){
            tierQuantity = "-";
        }


        if(atoi(tierEnd) >= TIER_END_MAX){
            tierEnd = "Over";
        }
        if(tierEnd == "Over"){
            tierDelimiter = " and ";
        } 
        else{
            tierEnd = util.util_addComma(atoi(tierEnd));
        }

        if(unitFee == "-1.0"){
            unitFee = "Quote";
            monthly = "Quote";
        }
        if(fee == "-1.0"){
            fee = "Quote";
            licenseQuote = true;
        }
        if(implementation == "-1.0"){
            implementation = "Quote";
            implQuote = true;
        }

        priceLabel = jsonget(tierDetailJson,"ptdArr_priceLabel_l_c","string","");
        if(priceLabel <> "" AND priceLabel <> "Quote"){
            unitFee = priceLabel;
            monthly = priceLabel;
        }
        if(priceLabel == "Waived" OR priceLabel == "Included"){
            if(jsonget(tierDetailJson,"ptdArr_listPrice_l_c","float",0.0) == 0.0){
                //Updated : Bibin Sajeevan : 27 March 2026 : QTCCPQ-3960 : 7 Decimal Precision
                tierPrice = jsonget(tierDetailJson,"ptdArr_unitRate_l_c","float",0.0);
                if(tierPrice > -1 AND tierPrice < 1){
                    unitFee = string(tierPrice);
                } 
                else{
                    unitFee = string(round(tierPrice,tierRound));
                }
                //Updated : Bibin Sajeevan : 27 March 2026 : QTCCPQ-3960 : 7 Decimal Precision
            } 
            else{
                //Updated : Bibin Sajeevan : 27 March 2026 : QTCCPQ-3960 : 7 Decimal Precision
                tierPrice = jsonget(tierDetailJson,"ptdArr_listPrice_l_c","float",0.0);
                if(tierPrice > -1 AND tierPrice < 1){
                    unitFee = string(tierPrice);
                } 
                else{
                    unitFee = string(round(tierPrice,tierRound));
                }
                //Updated : Bibin Sajeevan : 27 March 2026 : QTCCPQ-3960 : 7 Decimal Precision
            }
            if(unitFee == "0.0"){
                unitFee = priceLabel;
            }
        }



        startIndent = jsonget(tierIndentationJson,string(len(tierStart)));
        //4479-Start
        if(NOT isnull(jsonget(currentPriceDataJson,"aggregateImplementationFee")) AND jsonget(currentPriceDataJson,"aggregateImplementationFeeLabel","string","") == ""){
            if(jsonget(currentPriceDataJson,"aggregateImplementationFee","float",0.0) == 0.0){
                if(tierIndex == 0){
                    implementation = "Waived";
                    fee = jsonget(currentPriceDataJson,"aggregateImplementationListAmount","string","0.0");
                }
            }
        }
        if(NOT isnull(jsonget(currentPriceDataJson,"aggregateLicenseFee")) AND jsonget(currentPriceDataJson,"aggregateLicenseFeeLabel","string","") == ""){
            if(jsonget(currentPriceDataJson,"aggregateLicenseFee","float",0.0) == 0.0){
                fee = "Waived";
            }
        }
        if(NOT isnull(jsonget(currentPriceDataJson,"aggregateNetAmount")) AND jsonget(currentPriceDataJson,"aggregateMonthlyFeeLabel","string","") == ""){
            if(jsonget(currentPriceDataJson,"aggregateNetAmount","float",0.0) == 0.0){
                monthly = "Waived";
            }
        }
        //4479-End
        sbappend(tierRowStr,"*_*",tierQuantity,"*_*",unitFee,"*_*",monthly,"*_*",fee,"*_*",implementation);


        tierDisplayName = "";
        if(jsonget(tierDetailJson,"ptdArr_additionalDataHeader_l_c","string","") == "Tier Display Name"){
            tierDisplayName = " " + jsonget(tierDetailJson,"ptdArr_additionalData_l_c","string","");
        }
        if(tierIndex == 0){
            if(tierSize == 1){
                sbappend(priceTableRowStr,sbtostring(tierRowStr));
            } 
            else{
                sbappend(tierPricesStr,"!_!",startIndent,util.util_addComma(atoi(tierStart)) + tierDelimiter + tierEnd,tierDisplayName,sbtostring(tierRowStr));
            }
        } 
        else{
            sbappend(tierPricesStr,"!_!",startIndent,util.util_addComma(atoi(tierStart)) + tierDelimiter + tierEnd,tierDisplayName,sbtostring(tierRowStr));
        }
    }
}
//Bibin Sajeevan : 28 October 2025 : Aggregate Tier Prices - End
else{
    tierSize = jsonarraysize(aggregateJsonArray);
    for tierIndex in tiersIndices{
        tierDetailJson = jsonarrayget(aggregateJsonArray,tierIndex,"json");
        quantity = 0;
        if(tierIndex == 0){
            quantity = jsonget(lineDetailsJson,"_price_quantity","integer",1);
        }
        //license = string(jsonget(tierDetailJson,"atdArr_license_l_c","float",0.0));
        //license = "0.0";
        license = string(jsonget(tierDetailJson,"ptdArr_license_l_c","float",0.0));
        implmentation = string(jsonget(tierDetailJson,"ptdArr_implementation_l_c","float",0.0));
        //unitFee = jsonget(tierDetailJson,"atdArr_displayFee_l_c","string","0.0");
        tierRound = jsonget(tierDetailJson,"ptdArr_rounding_l_c","integer",0);
        unitFee = "0.0";
        if(jsonget(tierDetailJson,"ptdArr_discountedListPrice_l_c","float",0.0) == 0.0){
            //Updated : Bibin Sajeevan : 27 March 2026 : QTCCPQ-3960 : 7 Decimal Precision
            tierPrice = jsonget(tierDetailJson,"ptdArr_discountedUnitRate_l_c","float",0.0);
            if(tierPrice > -1 AND tierPrice < 1){
                unitFee = string(tierPrice);
            } 
            else{
                unitFee = string(round(tierPrice,tierRound));
            }
            //Updated : Bibin Sajeevan : 27 March 2026 : QTCCPQ-3960 : 7 Decimal Precision
        } 
        else{
            //Updated : Bibin Sajeevan : 27 March 2026 : QTCCPQ-3960 : 7 Decimal Precision
            tierPrice = jsonget(tierDetailJson,"ptdArr_discountedListPrice_l_c","float",0.0);
            if(tierPrice > -1 AND tierPrice < 1){
                unitFee = string(tierPrice);
            } 
            else{
                unitFee = string(round(tierPrice,tierRound));
            }
            //Updated : Bibin Sajeevan : 27 March 2026 : QTCCPQ-3960 : 7 Decimal Precision
        }
        //unitFee = replace(replace(unitFee,"$",""),",","");
        monthly = "0.0";
        //Updated : 30 April 2026:  Bibin Sajeevan : QTCCPQ-5239 
        if(atof(unitFee) <> 0){
        //if(atof(unitFee) > 0){ 
            monthly = string(quantity * atof(unitFee));
        }
        //Updated : 30 April 2026:  Bibin Sajeevan : QTCCPQ-5239
        //if(jsonget(currentPriceDataJson,"IndividualMinApplying","boolean",false) AND tierIndex == 0){
        //monthly = jsonget(currentPriceDataJson,"totalOtherfeeNetAmountRollup","string","0.0");
        //if(jsonget(proposalDataJson,"DisplayType","string","") == "NPM"){
        //	unitFee = jsonget(currentPriceDataJson,"totalOtherfeeNetAmountRollup","string","0.0");
        //}
        //else{
        //	sbappend(priceTableRowStr," - Minimum Fee");
        //}
        //}
        tierEnd = jsonget(tierDetailJson,"ptdArr_tierEnd_l_c","string","");
        if(tierEnd == string(TIER_END_MAX)){
            tierEnd = "Over";
        }
        if(tierEnd == "Over"){
            tierDelimiter = " and ";
        } 
        else{
            tierEnd = util.util_addComma(atoi(tierEnd));
        }
        if(license == "0.0"){
            license = "n/a";
        }
        if(implmentation == "0.0"){
            if(jsonget(tierDetailJson,"ptdArr_implementationPriceLabel_l_c","string","") <> ""){
                implmentation = jsonget(tierDetailJson,"ptdArr_implementationPriceLabel_l_c","string","");
            } 
            else{
                implmentation = "n/a";
            }
        }
        if(unitFee == "-1.0"){
            unitFee = "Quote";
            monthly = "Quote";
        }
        if(license == "-1.0"){
            license = "Quote";
            licenseQuote = true;
        }
        if(implmentation == "-1.0"){
            implmentation = "Quote";
            implQuote = true;
        }
        if(tierIndex == 0){
            if(currentTable == "unitImplTable" OR currentTable == "annualUnitImplTable"){
                //license = string(atof(implmentation)/quantity);
                license = implmentation;
            }
            if(NOT isnull(jsonget(currentPriceDataJson,"aggregateImplementationFee")) AND jsonget(currentPriceDataJson,"aggregateImplementationFeeLabel","string","") == ""){
                if(jsonget(currentPriceDataJson,"aggregateImplementationFee","float",0.0) == 0.0){
                    implmentation = "Waived";
                    if(currentTable == "unitImplTable" OR currentTable == "annualUnitImplTable"){
                        license = jsonget(currentPriceDataJson,"aggregateImplementationListAmount","string","0.0");
                    }
                }
            }
            if(NOT isnull(jsonget(currentPriceDataJson,"aggregateLicenseFee")) AND jsonget(currentPriceDataJson,"aggregateLicenseFeeLabel","string","") == ""){
                if(jsonget(currentPriceDataJson,"aggregateLicenseFee","float",0.0) == 0.0){
                    license = "Waived";
                }
            }
            if(NOT isnull(jsonget(currentPriceDataJson,"aggregateNetAmount")) AND jsonget(currentPriceDataJson,"aggregateMonthlyFeeLabel","string","") == ""){
                if(jsonget(currentPriceDataJson,"aggregateNetAmount","float",0.0) == 0.0){
                    unitFee = jsonget(currentPriceDataJson,"aggregateListAmount","string","0.0");
                    monthly = "Waived";
                }
            }
            /*if(find(jsonget(proposalDataJson,"DisplayFormat","string",""),"<Current Tier End >") <>-1){
            	aggregatetier1 = replace(jsonget(proposalDataJson,"DisplayFormat","string",""),"<Current Tier End >",util.util_addComma(jsonget(tierDetailJson,"ptdArr_tierEnd_l_c","integer",0)));
            	sbappend(tierPricesStr,"!_!&#160;&#160;&#160;",aggregatetier1,"*_*",string(quantity),"*_*",unitFee,"*_*",monthly,"*_*",license,"*_*",implmentation);	
            }*/
            if(tierSize == 1){
                tierRowStr = stringbuilder();
                sbappend(tierRowStr,"*_*",string(quantity),"*_*",unitFee,"*_*",monthly,"*_*",license,"*_*",implmentation);
                sbappend(priceTableRowStr,sbtostring(tierRowStr));
            } 
            elif(find(jsonget(proposalDataJson,"DisplayFormat","string",""),"<Current Tier End>") <>-1){
                aggregatetier1 = replace(jsonget(proposalDataJson,"DisplayFormat","string",""),"<Current Tier End>",tierEnd);
                sbappend(tierPricesStr,"!_!&#160;&#160;&#160;",aggregatetier1,"*_*",string(quantity),"*_*",unitFee,"*_*",monthly,"*_*",license,"*_*",implmentation);
            } 
            else{
                //Updated : Bibin Sajeevan : 25 December 2025 : Tiers for Standard Aggregate SKU
                if(jsonget(lineDetailsJson,"_line_item_type") == "Standard Item"){
                    startIndent = jsonget(tierIndentationJson,string(len(jsonget(tierDetailJson,"ptdArr_tierStart_l_c","string","0"))));
                    tierDelimiter = " - ";
                    sbappend(tierPricesStr,"!_!",startIndent,util.util_addComma(jsonget(tierDetailJson,"ptdArr_tierStart_l_c","integer",0)) + tierDelimiter + tierEnd,"*_*",string(quantity),"*_*",unitFee,"*_*",monthly,"*_*",license,"*_*",implmentation);
                }
                //Updated : Bibin Sajeevan : 25 December 2025 : Tiers for Standard Aggregate SKU
                else{
                    sbappend(tierPricesStr,"!_!&#160;&#160;&#160;Base Monthly Processing (Up to ",tierEnd," ",jsonget(currentPriceDataJson,"uOM","string",""),")*_*",string(quantity),"*_*",unitFee,"*_*",monthly,"*_*",license,"*_*",implmentation);
                }
            }
        } 
        else{
            startIndent = jsonget(tierIndentationJson,string(len(jsonget(tierDetailJson,"ptdArr_tierStart_l_c","string","0"))));
            monthly = "0";
            if(NOT isnull(jsonget(currentPriceDataJson,"aggregateNetAmount")) AND jsonget(currentPriceDataJson,"aggregateMonthlyFeeLabel","string","") == ""){
                if(jsonget(currentPriceDataJson,"aggregateNetAmount","float",0.0) == 0.0){
                    monthly = "Waived";
                }
            }
            tierDelimiter = " - ";
            if(jsonget(tierDetailJson,"ptdArr_tierEnd_l_c","string","") == "Over"){
                tierDelimiter = " and ";
            }
            sbappend(tierPricesStr,"!_!",startIndent,util.util_addComma(jsonget(tierDetailJson,"ptdArr_tierStart_l_c","integer",0)) + tierDelimiter + tierEnd,"*_*","-","*_*",unitFee,"*_*",monthly,"*_*",license,"*_*",implmentation);
        }
    }
}

jsonput(rowPricesJson,"monthlyTotal",jsonget(currentPriceDataJson,"aggregateNetAmount","float",0.0));
jsonput(rowPricesJson,"listTotal",jsonget(currentPriceDataJson,"aggregateListAmount","float",0.0));
//Included below logic to consider the Annual total for Aggregation. - Chandu.P - 3/30/2026
jsonput(rowPricesJson,"annualTotal",jsonget(currentPriceDataJson,"aggregateAnnualNetAmount","float",0.0));
//Updated : 13 February 2026 : Bibin Sajeevan : Discount Assumption Prices
//Added : Bibin Sajeevan : 06 April 2026 : Discount Assumption Annual Price
jsonput(rowPricesJson,"annualListTotal",jsonget(currentPriceDataJson,"aggregateAnnualListAmount","float",0.0));
//Added : Bibin Sajeevan : 06 April 2026 : Discount Assumption Annual Price
if(NOT licenseQuote){
    jsonput(rowPricesJson,"licenseListTotal",jsonget(currentPriceDataJson,"aggregateLicenseListAmount","float",0.0));
    jsonput(rowPricesJson,"licenseTotal",jsonget(currentPriceDataJson,"aggregateLicenseFee","float",0.0));
}
if(NOT implQuote){
    jsonput(rowPricesJson,"implListTotal",jsonget(currentPriceDataJson,"aggregateImplementationListAmount","float",0.0));
    jsonput(rowPricesJson,"implTotal",jsonget(currentPriceDataJson,"aggregateImplementationFee","float",0.0));
    //jsonput(rowPricesJson,"listTotal",jsonget(currentPriceDataJson,"aggregateListAmount","float",0.0));
}
//Updated : 13 February 2026 : Bibin Sajeevan : Discount Assumption Prices
if(NOT isnull(jsonget(currentPriceDataJson,"aggregatePlusMinNetAmount"))){
    jsonput(rowPricesJson,"monthlyTotal",jsonget(rowPricesJson,"monthlyTotal","float",0.0) - jsonget(currentPriceDataJson,"aggregatePlusMinNetAmount","float",0.0));
    jsonput(rowPricesJson,"listTotal",jsonget(rowPricesJson,"listTotal","float",0.0) - jsonget(currentPriceDataJson,"aggregatePlusMinListAmount","float",0.0));
}

if(NOT isnull(jsonget(currentPriceDataJson,"aggrProdSkuNumber"))){
    aggregatedProductsSKUStr = replace(jsonget(currentPriceDataJson,"aggrProdSkuNumber","string",""),",","",1);
    aggregatedProductsSKUStr = "[\"" + replace(aggregatedProductsSKUStr,",","\",\"") + "\"]";
    jsonput(lvl1PriceTablesJson,"aggregatedProductsSKU",jsonarray(aggregatedProductsSKUStr));
}

jsonput(retJson,"tierPricesStr",sbtostring(tierPricesStr));
jsonput(retJson,"priceTableRowStr",sbtostring(priceTableRowStr));
jsonput(retJson,"rowPricesJson",rowPricesJson);
jsonput(retJson,"lvl1PriceTablesJson",lvl1PriceTablesJson);

return retJson;
