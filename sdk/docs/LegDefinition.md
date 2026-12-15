# Lusid.Sdk.Model.LegDefinition
Definition of the set of flow and index conventions along with other miscellaneous information required to generate an instrument leg.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ConventionName** | [**FlowConventionName**](FlowConventionName.md) |  | [optional] 
**Conventions** | [**FlowConventions**](FlowConventions.md) |  | [optional] 
**IndexConvention** | [**IndexConvention**](IndexConvention.md) |  | [optional] 
**IndexConventionName** | [**FlowConventionName**](FlowConventionName.md) |  | [optional] 
**NotionalExchangeType** | **string** | what type of notional exchange does the leg have    Supported string (enumeration) values are: [None, Initial, Final, Both]. | 
**PayReceive** | **string** | Is the leg to be paid or received    Supported string (enumeration) values are: [Pay, Receive]. | 
**RateOrSpread** | **decimal** | Is there either a fixed rate (non-zero) or spread to be paid over the value of the leg. | 
**ResetConvention** | **string** | Control how resets are generated relative to swap payment convention(s).    Supported string (enumeration) values are: [InAdvance, InArrears].  Defaults to \&quot;InAdvance\&quot; if not set. | [optional] 
**StubType** | **string** | If a stub is required should it be at the front or back of the leg.    Supported string (enumeration) values are: [None, ShortFront, ShortBack, LongBack, LongFront, Both]. | 
**Compounding** | [**Compounding**](Compounding.md) |  | [optional] 
**Amortisation** | [**StepSchedule**](StepSchedule.md) |  | [optional] 
**FirstRegularPaymentDate** | **DateTimeOffset?** | Optional payment date of the first regular coupon.  Must be greater than the StartDate.  If set, the regular coupon schedule will be built such that the first regular coupon  will end on this date. The start date of this coupon will be calculated as normal and  a stub coupon will be created from the StartDate to the start of the first regular coupon. | [optional] 
**FirstCouponType** | **string** | Optional coupon type setting for the first coupon, can be used with Stub coupons.  If set to \&quot;ProRata\&quot; (the default), the coupon year fraction is calculated as normal,  however if set to \&quot;Full\&quot; the year fraction is overwritten with the standard year fraction  for a regular ful\&quot; coupon. Note this does not use the day count convention but rather is defined  directly from the tenor (i.e. a quarterly leg will be set to 0.25).    Supported string (enumeration) values are: [ProRata, Full]. | [optional] 
**LastRegularPaymentDate** | **DateTimeOffset?** | Optional payment date of the last regular coupon.  Must be less than the Maturity date.  If set, the regular coupon schedule will be built up to this date and the final  coupon will be a stub between this date and the Maturity date. | [optional] 
**LastCouponType** | **string** | Optional coupon type setting for the last coupon, can be used with Stub coupons.  If set to \&quot;ProRata\&quot; (the default), the coupon year fraction is calculated as normal,  however if set to \&quot;Full\&quot; the year fraction is overwritten with the standard year fraction  for a regular ful\&quot; coupon. Note this does not use the day count convention but rather is defined  directly from the tenor (i.e. a quarterly leg will be set to 0.25).    Supported string (enumeration) values are: [ProRata, Full]. | [optional] 
**FxLinkedNotionalSchedule** | [**FxLinkedNotionalSchedule**](FxLinkedNotionalSchedule.md) |  | [optional] 
**IntermediateNotionalExchange** | **bool?** | Indicates whether there are intermediate notional exchanges. | [optional] 
**InitialExchangeAmount** | **decimal?** | The amount exchanged at the start of the leg, when NotionalExchangeType is Initial or Both.  Defaults to the notional. Coupons accrue on the notional regardless. Must be non-negative, and cannot be  set together with an FxLinkedNotionalSchedule. | [optional] 
**FinalExchangeAmount** | **decimal?** | The amount exchanged at maturity, when NotionalExchangeType is Final or Both.  Defaults to the notional. Coupons accrue on the notional regardless. Must be non-negative, and cannot be  set together with an FxLinkedNotionalSchedule. | [optional] 
**ZeroCoupon** | **bool?** | Marks a leg that accrues nothing and pays all its interest in one payment at maturity. A fixed zero-coupon  leg pays notional x ((1 + rateOrSpread)^t - 1), where t is the year fraction of the leg&#39;s accrual period  under its day count convention. A floating zero-coupon leg&#39;s cash flow is unchanged. Defaults to false.  Requires explicit conventions (not a conventionName) with paymentFrequency 1T and a day count other than OneOne,  no amortisation, FX-linked notional schedule, intermediate notional exchange or cash-flow overrides, and  firstCouponType and lastCouponType other than Full. Accepted only on the legs of an InterestRateSwap  and on a FixedLeg or FloatingLeg booked on its own. | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

FlowConventionName? conventionName = new FlowConventionName();

FlowConventions? conventions = new FlowConventions();

IndexConvention? indexConvention = new IndexConvention();

FlowConventionName? indexConventionName = new FlowConventionName();

string notionalExchangeType = "notionalExchangeType";
string payReceive = "payReceive";decimal rateOrSpread = "rateOrSpread";

string resetConvention = "example resetConvention";
string stubType = "stubType";
Compounding? compounding = new Compounding();

StepSchedule? amortisation = new StepSchedule();

string firstCouponType = "example firstCouponType";
string lastCouponType = "example lastCouponType";
FxLinkedNotionalSchedule? fxLinkedNotionalSchedule = new FxLinkedNotionalSchedule();

bool? intermediateNotionalExchange = //"True";
bool? zeroCoupon = //"True";

LegDefinition legDefinitionInstance = new LegDefinition(
    conventionName: conventionName,
    conventions: conventions,
    indexConvention: indexConvention,
    indexConventionName: indexConventionName,
    notionalExchangeType: notionalExchangeType,
    payReceive: payReceive,
    rateOrSpread: rateOrSpread,
    resetConvention: resetConvention,
    stubType: stubType,
    compounding: compounding,
    amortisation: amortisation,
    firstRegularPaymentDate: firstRegularPaymentDate,
    firstCouponType: firstCouponType,
    lastRegularPaymentDate: lastRegularPaymentDate,
    lastCouponType: lastCouponType,
    fxLinkedNotionalSchedule: fxLinkedNotionalSchedule,
    intermediateNotionalExchange: intermediateNotionalExchange,
    initialExchangeAmount: initialExchangeAmount,
    finalExchangeAmount: finalExchangeAmount,
    zeroCoupon: zeroCoupon);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
