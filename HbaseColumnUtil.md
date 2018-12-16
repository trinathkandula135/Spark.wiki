import org.apache.spark.sql.DataFrame
import scala.util.Try
import org.apache.spark.sql.functions._;
import scala.collection.mutable.ListBuffer

object DataFrameUtils extends Serializable {
  
var hBaseColumns = Map.empty[(String,String),String]
hBaseColumns += ( "d","RowTimestamp" ) -> "RowTimestamp"
hBaseColumns += ( "d","rxClaimId" ) -> "rxClaimId"
hBaseColumns += ( "d","rxClaimSequenceNumber" ) -> "rxClaimSequenceNumber"
hBaseColumns += ( "d","statusCode" ) -> "statusCode"
hBaseColumns += ( "d","claimProcessorCode" ) -> "claimProcessorCode"
hBaseColumns += ( "d","fillDate" ) -> "fillDate"
hBaseColumns += ( "d","submitDate" ) -> "submitDate"
hBaseColumns += ( "d","rowRankNumber" ) -> "rowRankNumber"
hBaseColumns += ( "d","refillNumber" ) -> "refillNumber"
hBaseColumns += ( "d","pharmacyId" ) -> "pharmacyId"
hBaseColumns += ( "d","clientCode" ) -> "clientCode"
hBaseColumns += ( "d","pharmacyNCPDP" ) -> "pharmacyNCPDP"
hBaseColumns += ( "d","NDC") -> "NDC" 
hBaseColumns += ( "d","prescriberNPI" ) -> "prescriberNPI"

//("carrierId","accountId","groupId","memberId","enterpriseMemberId","enterprisePersonId")
hBaseColumns += ( "d","carrierId" ) -> "member_1"
hBaseColumns += ( "d","accountId" ) -> "member_2"
hBaseColumns += ( "d","groupId" ) -> "member_3"
hBaseColumns += ( "d","enterprisePersonId" ) -> "member_6"
hBaseColumns += ( "d","enterpriseMemberId" ) -> "member_5"
hBaseColumns += ( "d","memberPlanCode" ) -> "pharmacyBenefitPlanCodes_1"
hBaseColumns += ( "d","groupPlanCode" ) -> "pharmacyBenefitPlanCodes_2"
hBaseColumns += ( "d","finalPlanCode" ) -> "pharmacyBenefitPlanCodes_3"
hBaseColumns += ( "d","CRT_REC_SYS_TMS") -> "CRT_REC_SYS_TMS"
hBaseColumns += ( "d","relatedClaimId") -> "getRelatedClaimDetails_1"
hBaseColumns += ( "d","relatedClaimReasonCode") -> "getRelatedClaimDetails_2"
//hBaseColumns += ( "d","CRT_REC_USR_NME") , Bytes.toBytes(s"$current_user"))
//pharmacyBenefitPlanCodes(memberPlanCode,groupPlanCode,finalPlanCode)
hBaseColumns += ( "r","prescriptionNumber") -> "prescriptionNumber"
hBaseColumns += ( "r","memberId") -> "member_4"
hBaseColumns += ( "r","pharmacyClaimMembership") -> "members"
hBaseColumns += ( "r","totalClaimCost") -> "totalClaimCost"
hBaseColumns += ( "r","ingredient") -> "ingredient"
hBaseColumns += ( "r","sychronizedClaimTotalClaimCost") -> "sychronizedClaimTotalClaimCost"   
hBaseColumns += ( "r","pharmacyProfessionalServiceFeeCost" ) -> "pharmacyProfessionalServiceFeeCost"

hBaseColumns += ( "j","pharmacyClaimIdentifier" ) -> "pharmacyClaimIdentifier"
hBaseColumns += ( "j","pharmacyClaimVersion" ) -> "pharmacyClaimVersion"
hBaseColumns += ( "j","pharmacyClaimPrescriber" ) -> "pharmacyClaimPrescriber"
hBaseColumns += ( "j","pharmacyClaimPayment" ) -> "pharmacyClaimPayment"
hBaseColumns += ( "j","pharmacyClaimBenefitPlan" ) -> "pharmacyBenefitPlan"
hBaseColumns += ( "j","coordinationofBenefit" ) -> "coordinationofBenefit"
hBaseColumns += ( "j","medicarePartDClaimVersion" ) -> "medicarePartDClaimVersion"
hBaseColumns += ( "j","manualSubmissionClaimVersion" ) -> "manualSubmissionClaimVersion"
hBaseColumns += ( "j","relatedPharmacyClaim" ) -> "relatedPharmacyClaim"
hBaseColumns += ( "j","memberResponsibleCost" ) -> "memberResponsibleCost"
hBaseColumns += ( "j","pharmacyMiscelleneousCost" ) -> "pharmacyMiscelleneousCost"
hBaseColumns += ( "j","sychronizedClaimMemberResponsibleCost" ) -> "sychronizedClaimMemberResponsibleCost"
hBaseColumns += ( "j","pharmacyClaimClarification" ) -> "pharmacyClaimClarification"
hBaseColumns += ( "j","pharmacyProvider" ) -> "pharmacyProvider"
hBaseColumns += ( "j","pharmacyNetwork" ) -> "pharmacyNetwork"
hBaseColumns += ( "j","pharmacySuperNetwork" ) -> "pharmacySuperNetwork"
hBaseColumns += ( "j","partialFillClaim" ) -> "partialFillClaim"
hBaseColumns += ( "j","pharmacyclaimpriorauthorization" ) -> "priorAuthorization"
hBaseColumns += ( "j","pharmacyClaimDrugList" ) -> "pharmacyClaimDrugList"
hBaseColumns += ( "j","prescribedProduct" ) -> "prescribedProduct"
hBaseColumns += ( "j","pharmacyClaimPrescriber" ) -> "pharmacyClaimPrescriber"
hBaseColumns += ( "j","pharmacyClaimPharmacist" ) -> "pharmacyClaimPharmacist"
hBaseColumns += ( "j","pharmacyClaimPharmaceuticalProduct" ) -> "pharmacyClaimPharmaceuticalProduct"
hBaseColumns += ( "j","pharmacyClaimCareFacility" ) -> "pharmacyClaimCareFacility"
hBaseColumns += ( "j","commercialAccumulatorContribution" ) -> "commercialAccumulatorContribution"
hBaseColumns += ( "j","medicareAccumulatorContribution" ) -> "medicareAccumulatorContribution"
hBaseColumns += ( "j","DURResponse" ) -> "DURResponse"
hBaseColumns += ( "j","memberPaymentReduction" ) -> "memberPaymentReduction"
hBaseColumns += ( "j","patientPayIncentive" ) -> "patientPayIncentive"
hBaseColumns += ( "j","pharmacyClaimSchedule" ) -> "pharmacyClaimSchedule"
hBaseColumns += ( "j","versionMessage" ) -> "versionMessage"
//pharmacyclaimpriorauthorization
}