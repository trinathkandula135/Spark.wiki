{
  "pharmacyClaim": {
    "fillDate": "2014-12-21",
    "refillNumber": "00",
    "prescriptionNumber": "549384102018",
	
    "claimProcessorCode": "PT",
    "pharmacyClaimIdentifier": {
      "identifierContextCode": "RxClaim",
      "identifierComponentId1": "181002099399004"
    },
    "pharmacyClaimVersion": {
      "rxClaimSequenceNumber": 998,
      "categoryCode": "P",
      "versionTimestamp": "2018-04-10 05:50:58",
      "versionReasonCode": "99",
      "publishedTimestamp": "2018-04-10 12:21:24",
      "claimOriginationCode": "P",
      "statusCode": "X",
      "responseStatusCode": "P",
      "submitDate": "2018-04-10",
      "maintenanceSourceCode": "M",
      "compoundClaimFlag": "N",
      "prescriptionWrittenDate": "2010-01-01",
      "dispenseAsWrittenCode": "0",
      "dispensedDaysSupplyQuantity": 30,
      "dispensedQuantity": 60,
      "reimbursementCode": "M",
      "placeOfServiceCode": "00",
      "patientResidenceCode": "00",
      "pcn": "MOHATEST",
      "bin": "999999",
      "cobClaimCode": "01",
      "payment": {
        "contextCode": "RxClaim",
        "paymentId": 0
      },
      "pharmacyProvider": {
        "contextCode": "NCPDP",
        "pharmacyId": "9999930"
      },
      "client": [
        {
          "contextCode": "CLNTCD",
          "componentiD1": "CLEARSTONE"
        },
        {
          "contextCode": "CAMMCLNT"
        }
      ],
      "member": [
        {
          "contextCode": "ENT_PRSN"
        },
        {
          "contextCode": "ENT_MBR"
        },
        {
          "contextCode": "CAGM",
          "component1": "ERP25",
          "component2": "IAPDP",
          "component3": "GP53935A",
          "component4": "ME54049AM410201"
        }
      ],
      "pharmacyBenefitPlan": [
        {
          "identifierContextCode": "RxClaim",
          "pharmacyBenefitPlanCode": "PL53645410",
          "planCategoryCode": "FINAL",
          "planEffectiveDate": "2005-01-01"
        }
      ],
      "drugList": [
        {
          "identifierContextCode": "RxClaim",
          "drugListId": "FWP1614",
          "drugListTypeCode": "PREFRDPRD"
        }
      ],
      "pharmaceuticalProduct": {
        "productId": "00378120001",
        "contextCode": "NDC"
      },
      "prescriber": {
        "identifierContextCode": "UNK"
      },
      "pharmacyClaimVersionMessage": [
        {
          "categoryCode": "Paid",
          "messageCode": "D7TROOPCAT",
          "messageText": "CATASTROPHIC COPAY APPLIES"
        }
      ],
      "commercialAccumulatorContribution": {
        "individualDeductibleAccumAppliedAmount": 99999.99,
        "individualOOPMaxAccumAppliedAmount": 9999999.99,
        "individualBenefitMaxAccumAppliedAmount": 0,
        "individualLifetimeMaxAccumAppliedAmount": 9999999.99,
        "familyDeductibleAccumAppliedAmount": 99999.99,
        "familyOOPMaxAccumAppliedAmount": 9999999.99,
        "familyBenefitMaxAccumAppliedAmount": 0,
        "familyLifetimeMaxAccumAppliedAmount": 9999999.99
      },
      "medicareAccumulatorContribution": [
        {
          "trOOPDeductiblePhaseAccumAppliedAmount": 0,
          "trOOPInitialCoveragePhaseAccumAppliedAmount": 0,
          "trOOPCoverageGapPhaseAccumAppliedAmount": 0,
          "trOOPCatastrophicPhaseAccumAppliedAmount": 2.55,
          "drugSpendDeductiblePhaseAccumAppliedAmount": 0,
          "drugSpendInitialCoveragePhaseAccumAppliedAmount": 0,
          "drugSpendCoverageGapPhaseAccumAppliedAmount": 0,
          "drugSpendCatastrophicPhaseAccumAppliedAmount": 15.03,
          "licsDrugSpendDeductibleAmount": 0,
          "planPayDeductiblePhaseAmount": 0,
          "planPayInitialCoveragePhaseAmount": 0,
          "planPayCoverageGapPhaseAmount": 0,
          "planPayCatastrophicPhaseAmount": 12.48,
          "coverageGapPhaseEligibleDiscountAmount": 0,
          "coverageGapPhaseActualDiscountAmount": 0
        }
      ],
      "medicarePartDClaimVersion": {
        "coveredPlanPayAmount": 12.48,
        "originalCoveredPlanPayAmount": 0,
        "lowIncomeCostSharingSubsidyCode": "Unknown",
        "lowIncomeCostSharingAmount": 0,
        "cobBenefitPlanPhaseCode": "04",
        "copayCategoryCode": "0"
      },
      "manualSubmissionClaimVersion": {
        "proratedDaysSupplyQuantity": 0,
        "proratedDispensedQuantity": 0
      },
      "prescribedProduct": {
        "prescriptionOriginCode": "1",
        "authorizedNumberRefillCount": "0",
        "prescriptionWrittenDate": "2010-01-01"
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
          "scheduleId": "PTMDAWP25",
          "scheduleTypeCode": "DrugCostComparison",
          "scheduleCategoryCode": "SponsorGroup",
          "scheduleSequenceNumber": 20
        },
        {
          "identifierContextCode": "RxClaim",
          "scheduleId": "PTMD25",
          "scheduleTypeCode": "DrugCost",
          "scheduleCategoryCode": "SponsorGroup",
          "scheduleSequenceNumber": 10
        },
        {
          "identifierContextCode": "RxClaim",
          "scheduleId": "PTWS008998",
          "scheduleTypeCode": "PatientPay",
          "scheduleCategoryCode": "SponsorGroup",
          "patientPayScheduleTableId": "PTWT000011436"
        },
        {
          "identifierContextCode": "RxClaim",
          "scheduleId": "PTMD058",
          "scheduleTypeCode": "Price",
          "scheduleCategoryCode": "SponsorGroup",
          "scheduleSequenceNumber": 50,
          "priceTableId": "PTMD058PNY"
        },
        {
          "identifierContextCode": "RxClaim",
          "scheduleId": "PTWC005136",
          "scheduleTypeCode": "Copay",
          "scheduleCategoryCode": "SponsorGroup",
          "scheduleSequenceNumber": 1
        },
        {
          "identifierContextCode": "RxClaim",
          "scheduleId": "PTMD058",
          "scheduleTypeCode": "Price",
          "scheduleCategoryCode": "Client",
          "scheduleSequenceNumber": 50,
          "priceTableId": "PTMD058PNY"
        },
        {
          "identifierContextCode": "RxClaim",
          "scheduleId": "PTDTAX",
          "scheduleTypeCode": "Tax",
          "scheduleCategoryCode": "Client",
          "scheduleSequenceNumber": 0
        },
        {
          "identifierContextCode": "RxClaim",
          "scheduleId": "PTWS008998",
          "scheduleTypeCode": "PatientPay",
          "scheduleCategoryCode": "Client",
          "scheduleSequenceNumber": 550,
          "priceTableId": "PTWT000011436"
        },
        {
          "identifierContextCode": "RxClaim",
          "scheduleId": "PTMD25",
          "scheduleTypeCode": "DrugCost",
          "scheduleCategoryCode": "Client",
          "scheduleSequenceNumber": 10
        },
        {
          "identifierContextCode": "RxClaim",
          "scheduleId": "PTMDAWP25",
          "scheduleTypeCode": "DrugCostComparison",
          "scheduleCategoryCode": "Client",
          "scheduleSequenceNumber": 20
        },
        {
          "identifierContextCode": "RxClaim",
          "scheduleId": "PTMD058",
          "scheduleTypeCode": "Price",
          "scheduleCategoryCode": "Pharmacy",
          "scheduleSequenceNumber": 50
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
          "scheduleId": "PTWS008998",
          "scheduleTypeCode": "PatientPay",
          "scheduleCategoryCode": "Pharmacy",
          "scheduleSequenceNumber": 550,
          "patientPayScheduleTableId": "PTWT000011436"
        },
        {
          "identifierContextCode": "RxClaim",
          "scheduleId": "PTMD25",
          "scheduleTypeCode": "DrugCost",
          "scheduleCategoryCode": "Pharmacy",
          "scheduleSequenceNumber": 10
        },
        {
          "identifierContextCode": "RxClaim",
          "scheduleId": "PTMDAWP25",
          "scheduleTypeCode": "DrugCostComparison",
          "scheduleCategoryCode": "Pharmacy",
          "scheduleSequenceNumber": 20
        },
        {
          "identifierContextCode": "RxClaim",
          "scheduleId": "PTWC005136",
          "scheduleTypeCode": "Copay",
          "scheduleCategoryCode": "Pharmacy",
          "scheduleSequenceNumber": 1
        },
        {
          "identifierContextCode": "RxClaim",
          "scheduleId": "PTWC005136",
          "scheduleTypeCode": "Copay",
          "scheduleCategoryCode": "Client",
          "scheduleSequenceNumber": 1
        }
      ],
      "ingredient": [
        {
          "ingredientNumber": 1,
          "productIdQualifierCode": "03",
          "productId": "00378120001",
          "submitted": {
            "ingredientCostAmount": 7400,
            "ingredientCostBasisCode": "00"
          },
          "reimbursement": {
            "unitCostAmount": 0.223,
            "unitCostSourceCode": "P",
            "unitCostTypeCode": "MACMEDCARE"
          },
          "client": {
            "unitCostAmount": 0.223,
            "unitCostSourceCode": "P",
            "unitCostTypeCode": "MACMEDCARE"
          },
          "sponsorGroup": {
            "unitCostAmount": 0.223,
            "unitCostSourceCode": "P",
            "unitCostTypeCode": "MACMEDCARE"
          },
          "ingredientFlags": {
            "drugCoverageStatusCode": "C",
            "formularyDrugStatusCode": "C"
          },
          "formulary": {
            "formularyTierNumber": 0,
            "finalFormularyTierNumber": 0
          }
        }
      ],
      "totalClaimCost": {
        "submitted": {
          "dispensingFeeAmount": 0,
          "flatSalesTaxAmount": 0,
          "percentSalesTaxAmount": 0,
          "submittedProfessionalServiceFeeAmount": 0,
          "incentiveFeeAmount": 0,
          "dueAmount": 7400,
          "usualAndCustomaryAmount": 7400
        },
        "calculated": {
          "ingredientCostAmount": 13.38,
          "dispensingFeeAmount": 1.65,
          "flatSalesTaxAmount": 0,
          "percentSalesTaxAmount": 0,
          "incentiveFeeAmount": 0,
          "totalOtherAmount": 0,
          "otherPayerAmount": 0,
          "withholdAmount": 0,
          "dueAmount": 7.03
        },
        "reimbursement": {
          "ingredientCostAmount": 13.38,
          "dispensingFeeAmount": 1.65,
          "flatSalesTaxAmount": 0,
          "percentSalesTaxAmount": 0,
          "incentiveFeeAmount": 0,
          "totalOtherAmount": 0,
          "otherPayerAmount": 0,
          "withholdAmount": 0,
          "dueAmount": 12.48,
          "reimbursementFinalPriceTypeCode": "MACMEDCARE"
        },
        "client": {
          "ingredientCostAmount": 13.38,
          "dispensingFeeAmount": 1.65,
          "flatSalesTaxAmount": 0,
          "incentiveFeeAmount": 0,
          "totalOtherAmount": 0,
          "otherPayerAmount": 0,
          "withholdAmount": 0,
          "dueAmount": 12.48,
          "clientFinalPriceTypeCode": "MACMEDCARE"
        },
        "sponsorGroup": {
          "ingredientCostAmount": 13.38,
          "dispensingFeeAmount": 1.65,
          "flatSalesTaxAmount": 0,
          "percentSalesTaxAmount": 0,
          "incentiveFeeAmount": 0,
          "totalOtherAmount": 0,
          "otherPayerAmount": 0,
          "withholdAmount": 0,
          "dueAmount": 12.48,
          "sponsorGroupFinalPriceTypeCode": "MACMEDCARE"
        },
        "response": {
          "ingredientCostAmount": 13.38,
          "dispensingFeeAmount": 1.65,
          "flatSalesTaxAmount": 0,
          "percentSalesTaxAmount": 0,
          "incentiveFeeAmount": 0,
          "totalOtherAmount": 0,
          "otherPayerAmount": 0,
          "dueAmount": 12.48
        }
      },
      "patientPayIncentive": {
        "calculatedIncentiveAmount": 0
      },
      "memberResponsibleCost": {
        "calculated": {
          "totalMemberCopayAmount": 8,
          "flatMemberCopayAmount": 8,
          "percentMemberCopayAmount": 0,
          "memberDeductibleAmount": 0,
          "memberOverCapAmount": 0,
          "totalMemberProductSelectionAmount": 0,
          "memberProcessorFeeAmount": 0,
          "coverageGapAmount": 0,
          "memberSalesTaxAmount": 0,
          "totalMemberPayAmount": 8,
          "calculatedMemberProductSelectionBrandDrugAmount": 0,
          "calculatedMemberProductSelectionBrandNonPrefferredAmount": 0,
          "calculatedAdditionalMemberPay1Amount": 0,
          "calculatedAdditionalMemberPay2Amount": 0
        },
        "actual": {
          "totalMemberCopayAmount": 2.55,
          "flatMemberCopayAmount": 2.55,
          "percentMemberCopayAmount": 0,
          "memberDeductibleAmount": 0,
          "memberOverCapAmount": 0,
          "totalMemberProductSelectionAmount": 0,
          "memberProcessorFeeAmount": 0,
          "coverageGapAmount": 0,
          "memberSalesTaxAmount": 0,
          "totalMemberPayAmount": 2.55,
          "actualMemberProductSelectionBrandDrugAmount": 0,
          "actualMemberProductSelectionBrandNonPreferredAmount": 0,
          "actualAdditionalMemberPay1Amount": 0,
          "actualAdditionalMemberPay2Amount": 0,
          "actualMemberOverCopayMaximumAmount": 0
        },
        "client": {
          "totalMemberCopayAmount": 2.55,
          "flatMemberCopayAmount": 2.55,
          "percentMemberCopayAmount": 0,
          "memberDeductibleAmount": 0,
          "memberOverCapAmount": 0,
          "totalMemberProductSelectionAmount": 0,
          "memberProcessorFeeAmount": 0,
          "coverageGapAmount": 0,
          "memberSalesTaxAmount": 0,
          "totalMemberPayAmount": 2.55
        },
        "sponsorGroup": {
          "totalMemberCopayAmount": 2.55,
          "flatMemberCopayAmount": 2.55,
          "percentMemberCopayAmount": 0,
          "memberDeductibleAmount": 0,
          "memberOverCapAmount": 0,
          "totalMemberProductSelectionAmount": 0,
          "memberProcessorFeeAmount": 0,
          "coverageGapAmount": 0,
          "memberSalesTaxAmount": 0,
          "totalMemberPayAmount": 2.55
        },
        "response": {
          "totalMemberCopayAmount": 2.55,
          "flatMemberCopayAmount": 2.55,
          "percentMemberCopayAmount": 0,
          "memberDeductibleAmount": 0,
          "memberOverCapAmount": 0,
          "totalMemberProductSelectionAmount": 0,
          "memberProcessorFeeAmount": 0,
          "coverageGapAmount": 0,
          "memberSalesTaxAmount": 0,
          "totalMemberPayAmount": 2.55,
          "responseMemberProductSelectionBrandDrugAmount": 0,
          "responseMemberProductSelectionBrandNonPrefferredAmount": 0,
          "responseAdditionalMemberPay1Amount": 0,
          "responseAdditionalMemberPay2Amount": 0
        }
      }
    }
  }
}