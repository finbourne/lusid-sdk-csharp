# Lusid.Sdk.Model.FundPartnerBalances
The capital balances of one register line, in the commitment currency, with what it paid outside the commitment in both currencies  and the cash it holds on account.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Committed** | **decimal** | The committed capital. | 
**UncalledCommitment** | **decimal** | The commitment not yet called. | 
**PaidIn** | **decimal** | The capital paid in. | 
**Returned** | **decimal** | The capital returned. | 
**Recallable** | **decimal** | The returned capital that may be recalled. | 
**Unfunded** | **decimal** | The unfunded capital. | 
**Funded** | **decimal** | The funded capital. | 
**OutstandingCalls** | **decimal?** | Capital called but not yet paid in, counting capital that was returned as recallable and has since been recalled. Omitted while a line that has had returned capital marked recallable has not been rebuilt with recalled capital as a balance, since the figure could then miss an unpaid recall. | [optional] 
**CallCredit** | **decimal** | The credit an equalisation kept against the line&#39;s future calls, less what later calls have drawn on it: a liability to the partner, not capital, until a call applies it. Zero when the line holds none. | [optional] 
**CallsOutsideCommitment** | **decimal** | The cumulative capital the partner has paid outside the commitment, in the commitment currency: the call components named outside it (by default equalisation interest and late-payment interest), counted when they are received. One total across every such component. It is neither paid-in capital nor a draw on the uncalled commitment, so it moves no other balance. Zero when the line has paid none. | [optional] 
**CallsOutsideCommitmentPortfolioCcy** | **decimal** | The capital the partner has paid outside the commitment, in the base currency of the portfolio that holds the register line: each receipt at the rate it was booked at, never re-translated at a later rate. Zero when the line has paid none. | [optional] 
**CashOnAccount** | **decimal** | Cash a pre-funded partner has paid on account and not yet had drawn against a call or a Default, in the commitment currency: a liability to the partner, never capital, and not part of any balance above. Stays with the line when its interest is transferred, until it is withdrawn. Zero when the line holds none. | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;
decimal committed = "committed";
decimal uncalledCommitment = "uncalledCommitment";
decimal paidIn = "paidIn";
decimal returned = "returned";
decimal recallable = "recallable";
decimal unfunded = "unfunded";
decimal funded = "funded";
decimal? callCredit = "example callCredit";decimal? callsOutsideCommitment = "example callsOutsideCommitment";decimal? callsOutsideCommitmentPortfolioCcy = "example callsOutsideCommitmentPortfolioCcy";decimal? cashOnAccount = "example cashOnAccount";

FundPartnerBalances fundPartnerBalancesInstance = new FundPartnerBalances(
    committed: committed,
    uncalledCommitment: uncalledCommitment,
    paidIn: paidIn,
    returned: returned,
    recallable: recallable,
    unfunded: unfunded,
    funded: funded,
    outstandingCalls: outstandingCalls,
    callCredit: callCredit,
    callsOutsideCommitment: callsOutsideCommitment,
    callsOutsideCommitmentPortfolioCcy: callsOutsideCommitmentPortfolioCcy,
    cashOnAccount: cashOnAccount);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
