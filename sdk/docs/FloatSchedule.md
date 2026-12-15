# Lusid.Sdk.Model.FloatSchedule
Schedule for floating rate coupon payments.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ScheduleType** | **string** | Available values: FixedSchedule, FloatSchedule, OptionalitySchedule, StepSchedule, Exercise, FxRateSchedule, FxLinkedNotionalSchedule, BondConversionSchedule, PikSchedule, CommodityCalendarSchedule, Invalid, CancelSchedule. | 
**StartDate** | **DateTimeOffset** | Date from which LUSID starts generating the payment schedule. | [optional] 
**MaturityDate** | **DateTimeOffset** | Last date of the payment generation schedule. May not necessarily be the maturity date  of the underlying instrument (e.g. in case the instrument has multiple payment schedules). | [optional] 
**FlowConventions** | [**FlowConventions**](FlowConventions.md) |  | [optional] 
**ConventionName** | [**FlowConventionName**](FlowConventionName.md) |  | [optional] 
**ExDividendDays** | **int?** | Optional. Number of calendar days in the ex-dividend period.  If the settlement date falls in the ex-dividend period then the coupon paid is zero and the accrued interest is negative.  If set, this must be a non-negative number.  If not set, or set to 0, then there is no ex-dividend period.                NOTE: This field is deprecated.  If you wish to set the ExDividendDays on a bond, please use the ExDividendConfiguration. | [optional] 
**IndexConventionName** | [**FlowConventionName**](FlowConventionName.md) |  | [optional] 
**IndexConventions** | [**IndexConvention**](IndexConvention.md) |  | [optional] 
**Notional** | **decimal** | Scaling factor, the quantity outstanding on which the rate will be paid. | [optional] 
**PaymentCurrency** | **string** | Payment currency. This does not have to be the same as the nominal bond or observation/reset currency. | 
**Spread** | **decimal** | Spread over floating rate given as a fraction. | [optional] 
**StubType** | **string** | When a payment schedule doesn&#39;t have regular payment intervals just because of the  first and/or last coupons of the schedule, we call those irregular coupons stubs.  This configuration specifies what type of stub is used when building the schedule  Supported values are:  None &#x3D; this is a regular payment schedule with no stubs. DO NOT use it with irregular schedules or you will get incorrect and unexpected behaviour.  ShortFront &#x3D; this is an irregular payment schedule where only the first coupon is irregular, and covers a payment period that is shorter than the regular payment period.  ShortBack &#x3D; this is an irregular payment schedule where only the last coupon is irregular, and covers a payment period that is shorter than the regular payment period.  LongFront &#x3D; this is an irregular payment schedule where only the first coupon is irregular, and covers a payment period that is longer than the regular payment period.  LongBack &#x3D; this is an irregular payment schedule where only the last coupon is irregular, and covers a payment period that is longer than the regular payment period.  Both &#x3D; this is an irregular payment schedule where both the first and the last coupons are irregular, and the length of these periods is calculated based on the first coupon payment date that should have been explicitly set. | [optional] 
**FirstCouponPayDate** | **DateTimeOffset?** | Optional. The date on which the first coupon is paid. Set this date for an irregular first coupon period.  When SecondPeriodStartDate is not set, the first coupon period ends on the roll grid date nearest to this date, so a business day adjusted pay date stands for the grid date it was adjusted from.  The regular coupon periods roll forward from there.  Without a roll convention the coupon periods roll on the day of the month of the maturity date, or of the start date for a back stub. A date more than ten days from that grid is the grid date itself. | [optional] 
**SecondPeriodStartDate** | **DateTimeOffset?** | Optional. The date on which the second coupon period starts. This is also the accrual end date of the first coupon period.  The regular coupon periods roll forward from the roll grid date nearest to this date, so a business day adjusted date stands for the grid date it was adjusted from.  When the last coupon period is not given, a LongBack stub type gives a long last period; any other stub type gives a short last period when the dates are not tenor aligned.  Without a roll convention the coupon periods roll on the day of the month of the maturity date, or of the start date for a back stub. A date more than ten days from that grid is the grid date itself. | [optional] 
**PenultimateCouponPayDate** | **DateTimeOffset?** | Optional. The date on which the penultimate coupon is paid. Set this date for an irregular last coupon period.  When LastPeriodStartDate is not set, the last coupon period starts on the roll grid date nearest to this date, so a business day adjusted pay date stands for the grid date it was adjusted from.  Without a roll convention the coupon periods roll on the day of the month of the maturity date, or of the start date for a back stub. A date more than ten days from that grid is the grid date itself. | [optional] 
**LastPeriodStartDate** | **DateTimeOffset?** | Optional. The date on which the last coupon period starts. This is also the accrual end date of the penultimate coupon period.  When the first coupon period is not given, the regular coupon periods roll backward from the roll grid date nearest to this date, so a business day adjusted date stands for the grid date it was adjusted from.  A LongFront stub type then gives a long first period; any other stub type gives a short first period when the dates are not tenor aligned.  Without a roll convention the coupon periods roll on the day of the month of the maturity date, or of the start date for a back stub. A date more than ten days from that grid is the grid date itself. | [optional] 
**ExDividendConfiguration** | [**ExDividendConfiguration**](ExDividendConfiguration.md) |  | [optional] 
**Compounding** | [**Compounding**](Compounding.md) |  | [optional] 
**ResetConvention** | **string** | Control how resets are generated relative to payment convention(s).    Default value: InAdvance. Available values: InAdvance, InArrears. | [optional] 
**UseAnnualisedDirectRates** | **bool** | Flag indicating whether to use daily updated annualised interest  rates for calculating the accrued interest. Defaults to false. | [optional] 
**CapRate** | **decimal?** | The maximum floating rate which a cashflow can accrue. | [optional] 
**FloorRate** | **decimal?** | The minimum floating rate which a cashflow can accrue. | [optional] 
**ScheduleId** | **string** | Optional: identifier for the Schedule. This is only used for Schedules on FlexibleDeposit instruments where the list of Schedules  on the instrument definition can be modified by upsert of a DepositRollEvent. | [optional] 
**CouponDayCountSource** | **string** | Optional. The day count the coupon amount is calculated on. Supported values are:  Index &#x3D; the day count of the index conventions. This is the default.  Flow &#x3D; the day count of the flow conventions. The accrued interest is calculated on it too, unless the flow conventions set an accrual day count.  The day count of the index conventions governs fixing, forward projection and compounding whichever is chosen. Available values: Index, Flow. | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

FlowConventions? flowConventions = new FlowConventions();

FlowConventionName? conventionName = new FlowConventionName();

FlowConventionName? indexConventionName = new FlowConventionName();

IndexConvention? indexConventions = new IndexConvention();
decimal? notional = "example notional";
string paymentCurrency = "paymentCurrency";decimal? spread = "example spread";
string stubType = "example stubType";
ExDividendConfiguration? exDividendConfiguration = new ExDividendConfiguration();

Compounding? compounding = new Compounding();

string resetConvention = "example resetConvention";
bool useAnnualisedDirectRates = //"True";
string scheduleId = "example scheduleId";
string couponDayCountSource = "example couponDayCountSource";

FloatSchedule floatScheduleInstance = new FloatSchedule(
    startDate: startDate,
    maturityDate: maturityDate,
    flowConventions: flowConventions,
    conventionName: conventionName,
    exDividendDays: exDividendDays,
    indexConventionName: indexConventionName,
    indexConventions: indexConventions,
    notional: notional,
    paymentCurrency: paymentCurrency,
    spread: spread,
    stubType: stubType,
    firstCouponPayDate: firstCouponPayDate,
    secondPeriodStartDate: secondPeriodStartDate,
    penultimateCouponPayDate: penultimateCouponPayDate,
    lastPeriodStartDate: lastPeriodStartDate,
    exDividendConfiguration: exDividendConfiguration,
    compounding: compounding,
    resetConvention: resetConvention,
    useAnnualisedDirectRates: useAnnualisedDirectRates,
    capRate: capRate,
    floorRate: floorRate,
    scheduleId: scheduleId,
    couponDayCountSource: couponDayCountSource);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
