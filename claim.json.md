{
    "pharmacyClaim": {
        "fillDate": "2017-09-30",
        "refillNumber": "00",
        "prescriptionNumber": "111180983650",
        "pharmacyNPIId": "1679500490",
        "claimProcessorCode": "xxxx",
        "pharmacyClaimIdentifier": {
            "identifierContextCode": "RxClaim",
            "component1": "173055000164004"
        },
        "pharmacyClaimVersion": {
            "rxClaimSequenceNumber": 998,
            "categoryCode": "Blank",
            "versionTimestamp": "2017-11-01 13:54:28",
            "versionReasonCode": "B1",
            "publishedTimestamp": "2017-11-01 13:54:28",
            "claimOriginationCode": "4",
            "statusCode": "R",
            "responseStatusCode": "R",
            "submitDate": "2017-11-01",
            "maintenanceSourceCode": "M",
            "compoundClaimFlag": "N",
            "prescriptionWrittenDate": "2017-09-09",
            "dispenseAsWrittenCode": "0",
            "dispensedDaysSupplyQuantity": 10,
            "dispensedQuantity": 20,
            "reimbursementCode": "P",
            "placeOfServiceCode": "01",
            "patientResidenceCode": "04",
            "pcn": "2100000",
            "bin": "610623",
            "cobClaimCode": "01",
            "pharmacyNetwork": {
                "contextCode": "RxClaim",
                "component1": "PTMDRW"
            },
            "pharmacySuperNetwork": {
                "identifierContextCode": "RxClaim",
                "pharmacySuperNetworkId": "MDRET"
            },
            "payment": {
                "contextCode": "RxClaim",
                "paymentId": 0
            },
            "pharmacyProvider": {
                "contextCode": "NCPDP",
                "pharmacyId": "1000621"
            },
            "member": [
                {
                    "contextCode": "ENT_PRSN",
                    "personIdentifier": 138795
                },
                {
                    "contextCode": "ENT_MBR",
                    "mdmMemberIdentier": "[]"
                },
                {
                    "contextCode": "CAGM",
                    "component1": "NM8030",
                    "component2": "H01844",
                    "component3": "0101",
                    "component4": "D0107168001"
                }
            ],
            "priorAuthorization": [
                {
                    "contextCode": "RxClaim",
                    "component1": "87775",
                    "priorAuthorizationCategoryCode": "Submitted"
                }
            ],
            "pharmacyBenefitPlan": [
                {
                    "contextCode": "RxClaim",
                    "pharmacyBenefitPlanCode": "QA87775SPD",
                    "planCategoryCode": "OVRD1",
                    "planEffectiveDate": "2017-01-01",
                    "planOverrideReasonCode": "3"
                },
                {
                    "contextCode": "RxClaim",
                    "pharmacyBenefitPlanCode": "QA87775LTC",
                    "planCategoryCode": "FINAL",
                    "planEffectiveDate": "2017-01-01"
                }
            ],
            "drugList": [
                {
                    "identifierContextCode": "RxClaim",
                    "drugListId": "DX_P_ATOP",
                    "drugListTypeCode": "PLANGPI"
                },
                {
                    "identifierContextCode": "RxClaim",
                    "drugListId": "D17_3317T4",
                    "drugListTypeCode": "PREFRDNDC"
                }
            ],
            "pharmaceuticalProduct": {
                "productId": "00187510001",
                "contextCode": "NDC"
            },
            "prescriber": {
                "contextCode": "NPI",
                "prescriberId": "1013900851"
            },
            "pharmacyClaimVersionMessage": [
                {
                    "categoryCode": "Reject",
                    "messageCode": [
                        "75"
                    ]
                }
            ],
            "commercialAccumulatorContribution": {
                "individualDeductibleAccumAppliedAmount": 0,
                "individualOOPMaxAccumAccumAppliedAmount": 0,
                "individualBenefitMaxAccumAppliedAmount": 0,
                "individualLifetimeMaxAccumAppliedAmount": 0,
                "familyDeductibleAccumAppliedAmount": 0,
                "familyOOPMaxAccumAccumAppliedAmount": 0,
                "familyBenefitMaxAccumAppliedAmount": 0,
                "familyLifetimeMaxAccumAppliedAmount": 0
            },
            "medicarePartDClaimVersion": {
                "lowIncomeCostSharingSubsidyCode": "Unknown"
            },
            "manualSubmissionClaimVersion": {
                "proratedDaysSupplyQuantity": 0,
                "proratedDispensedQuantity": 0
            },
            "prescribedProduct": {
                "prescriptionOriginCode": "1",
                "authorizedNumberRefillCount": "0",
                "prescriptionWrittenDate": "2017-09-09"
            },
            "synchronizedClaimTotalClaimCost": {
                "responseIngredientCostAmount": 0,
                "responseDispensingFeeAmount": 0,
                "responseFlatSalesTaxAmount": 0,
                "responsePercentSalesTaxAmount": 0,
                "responseIncentiveFeeAmount": 0,
                "responseOtherPayerAmount": 0,
                "responseTotalOtherAmount": 0,
                "responseDueAmount": 0
            },
            "memberPaymentReduction": [
                {
                    "paymentReductionAmount": 0,
                    "paymentReductionTypeCode": "S"
                },
                {
                    "paymentReductionAmount": 0,
                    "paymentReductionTypeCode": "S"
                },
                {
                    "paymentReductionAmount": 0,
                    "paymentReductionTypeCode": "S"
                },
                {
                    "paymentReductionAmount": 0,
                    "paymentReductionTypeCode": "S"
                }
            ],
            "pharmacyClaimSchedule": [
                {
                    "identifierContextCode": "RxClaim",
                    "scheduleId": "PTD_C138",
                    "scheduleTypeCode": "Price",
                    "scheduleCategoryCode": "Client",
                    "scheduleSequenceNumber": 0
                },
                {
                    "identifierContextCode": "RxClaim",
                    "scheduleId": "PTWS023933",
                    "scheduleTypeCode": "PatientPay",
                    "scheduleCategoryCode": "Client",
                    "scheduleSequenceNumber": 0
                },
                {
                    "identifierContextCode": "RxClaim",
                    "scheduleId": "PTD_C138",
                    "scheduleTypeCode": "Price",
                    "scheduleCategoryCode": "Pharmacy",
                    "scheduleSequenceNumber": 0
                },
                {
                    "identifierContextCode": "RxClaim",
                    "scheduleId": "PTDTAX",
                    "scheduleTypeCode": "Tax",
                    "scheduleCategoryCode": "Pharmacy",
                    "scheduleSequenceNumber": 0
                },
                {
                    "identifierContextCode": "RxClaim",
                    "scheduleId": "PTWS023933",
                    "scheduleTypeCode": "PatientPay",
                    "scheduleCategoryCode": "Pharmacy",
                    "scheduleSequenceNumber": 130,
                    "patientPayScheduleTableId": "PTWT000005290"
                },
                {
                    "identifierContextCode": "RxClaim",
                    "scheduleId": "PTDAWP-15.00B",
                    "scheduleTypeCode": "DrugCost",
                    "scheduleCategoryCode": "Pharmacy",
                    "scheduleSequenceNumber": 10
                },
                {
                    "identifierContextCode": "RxClaim",
                    "scheduleId": "PTDAWP-15.00B",
                    "scheduleTypeCode": "DrugCostComparison",
                    "scheduleCategoryCode": "Pharmacy",
                    "scheduleSequenceNumber": 20
                }
            ],
            "ingredient": [
                {
                    "ingredientNumber": 1,
                    "productIdQualifierCode": "03",
                    "productId": "00187510001",
                    "submitted": {
                        "ingredientCostAmount": 100,
                        "ingredientCostBasisCode": "00"
                    },
                    "ingredientFlags": {
                        "formularyDrugStatusCode": "G"
                    },
                    "formulary": {
                        "formularyTierNumber": 4,
                        "finalFormularyTierNumber": 4
                    }
                }
            ],
            "pharmacyClaimClarification": "21",
            "totalClaimCost": {
                "submitted": {
                    "dispensingFeeAmount": 0,
                    "flatSalesTaxAmount": 0,
                    "percentSalesTaxAmount": 0,
                    "submittedProfessionalServiceFeeAmount": 0,
                    "incentiveFeeAmount": 0,
                    "dueAmount": 100,
                    "usualAndCustomaryAmount": 100
                },
                "calculated": {
                    "ingredientCostAmount": 100,
                    "dispensingFeeAmount": 1,
                    "flatSalesTaxAmount": 0,
                    "percentSalesTaxAmount": 0,
                    "incentiveFeeAmount": 0,
                    "totalOtherAmount": 0,
                    "otherPayerAmount": 0,
                    "withholdAmount": 0,
                    "dueAmount": 51
                },
                "reimbursement": {
                    "ingredientCostAmount": 100,
                    "dispensingFeeAmount": 0,
                    "flatSalesTaxAmount": 0,
                    "percentSalesTaxAmount": 0,
                    "incentiveFeeAmount": 0,
                    "totalOtherAmount": 0,
                    "otherPayerAmount": 0,
                    "withholdAmount": 0,
                    "dueAmount": 50,
                    "reimbursementFinalPriceTypeCode": "U"
                },
                "client": {
                    "ingredientCostAmount": 0,
                    "dispensingFeeAmount": 0,
                    "flatSalesTaxAmount": 0,
                    "incentiveFeeAmount": 0,
                    "totalOtherAmount": 0,
                    "otherPayerAmount": 0,
                    "withholdAmount": 0,
                    "dueAmount": 0,
                    "clientFinalPriceTypeCode": "U"
                },
                "sponsorGroup": {
                    "ingredientCostAmount": 0,
                    "dispensingFeeAmount": 0,
                    "flatSalesTaxAmount": 0,
                    "percentSalesTaxAmount": 0,
                    "incentiveFeeAmount": 0,
                    "totalOtherAmount": 0,
                    "otherPayerAmount": 0,
                    "withholdAmount": 0,
                    "dueAmount": 0,
                    "sponsorGroupFinalPriceTypeCode": "U"
                },
                "response": {
                    "ingredientCostAmount": 0,
                    "dispensingFeeAmount": 0,
                    "flatSalesTaxAmount": 0,
                    "percentSalesTaxAmount": 0,
                    "incentiveFeeAmount": 0,
                    "totalOtherAmount": 0,
                    "otherPayerAmount": 0,
                    "dueAmount": 0
                }
            },
            "patientPayIncentive": {
                "calculatedIncentiveAmount": 0
            },
            "memberResponsibleCost": {
                "calculated": {
                    "totalMemberCopayAmount": 50,
                    "flatMemberCopayAmount": 0,
                    "percentMemberCopayAmount": 0,
                    "memberDeductibleAmount": 0,
                    "memberOverCapAmount": 0,
                    "totalMemberProductSelectionAmount": 0,
                    "memberProcessorFeeAmount": 0,
                    "coverageGapAmount": 0,
                    "memberSalesTaxAmount": 0,
                    "totalMemberPayAmount": 50,
                    "calculatedMemberProductSelectionBrandDrugAmount": 0,
                    "calculatedMemberProductSelectionBrandNonPrefferredAmount": 0,
                    "calculatedAdditionalMemberPay1Amount": 0,
                    "calculatedAdditionalMemberPay2Amount": 0
                },
                "actual": {
                    "totalMemberCopayAmount": 0,
                    "flatMemberCopayAmount": 0,
                    "percentMemberCopayAmount": 0,
                    "memberDeductibleAmount": 0,
                    "memberOverCapAmount": 0,
                    "totalMemberProductSelectionAmount": 0,
                    "memberProcessorFeeAmount": 0,
                    "coverageGapAmount": 0,
                    "memberSalesTaxAmount": 0,
                    "totalMemberPayAmount": 50,
                    "actualMemberProductSelectionBrandDrugAmount": 0,
                    "actualMemberProductSelectionBrandNonPreferredAmount": 0,
                    "actualAdditionalMemberPay1Amount": 0,
                    "actualAdditionalMemberPay2Amount": 0,
                    "actualMemberOverCopayMaximumAmount": 0
                },
                "client": {
                    "totalMemberCopayAmount": 0,
                    "flatMemberCopayAmount": 0,
                    "percentMemberCopayAmount": 0,
                    "memberDeductibleAmount": 0,
                    "memberOverCapAmount": 0,
                    "totalMemberProductSelectionAmount": 0,
                    "memberProcessorFeeAmount": 0,
                    "coverageGapAmount": 0,
                    "memberSalesTaxAmount": 0,
                    "totalMemberPayAmount": 0
                },
                "sponsorGroup": {
                    "totalMemberCopayAmount": 0,
                    "flatMemberCopayAmount": 0,
                    "percentMemberCopayAmount": 0,
                    "memberDeductibleAmount": 0,
                    "memberOverCapAmount": 0,
                    "totalMemberProductSelectionAmount": 0,
                    "memberProcessorFeeAmount": 0,
                    "coverageGapAmount": 0,
                    "memberSalesTaxAmount": 0,
                    "totalMemberPayAmount": 0
                },
                "response": {
                    "totalMemberCopayAmount": 0,
                    "flatMemberCopayAmount": 0,
                    "percentMemberCopayAmount": 0,
                    "memberDeductibleAmount": 0,
                    "memberOverCapAmount": 0,
                    "totalMemberProductSelectionAmount": 0,
                    "memberProcessorFeeAmount": 0,
                    "coverageGapAmount": 0,
                    "memberSalesTaxAmount": 0,
                    "totalMemberPayAmount": 0,
                    "responseMemberProductSelectionBrandDrugAmount": 0,
                    "responseMemberProductSelectionBrandNonPrefferredAmount": 0,
                    "responseAdditionalMemberPay1Amount": 0,
                    "responseAdditionalMemberPay2Amount": 0
                }
            }
        }
    }
}