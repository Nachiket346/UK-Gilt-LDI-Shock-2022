Objective
This is a simulated project that models the UK Gilt LDI liquidity crisis of 2022, demonstrating how a rapid rise in long-dated gilt yields translated into margin calls, forced deleveraging, and a funding liquidity spiral for leveraged pension strategies.
The analysis explicitly distinguishes market risk from funding liquidity risk and quantifies the stabilizing impact of the Bank of England’s temporary gilt purchase intervention.

Process

## Model Assumptions

| Parameter          | Value    | Rationale                                                                                          |
|---------------------|----------|------------------------------------------------------------------------------------------------------|
| Duration            | 30 years | Reflects long-dated gilt exposure typical of LDI hedging instruments used to match long-term pension liabilities |
| Leverage            | 8x       | Illustrative leverage ratio, chosen to demonstrate how modest capital outlay can create outsized exposure to yield moves — not fitted to any specific fund's actual position |
| Margin threshold    | −3%      | Illustrative collateral trigger level, marking the point at which a leveraged position requires additional cash to be posted |

Note:These parameters are illustrative, chosen to clearly demonstrate the mechanism (yield shock → collateral breach → margin call → forced selling → liquidity spiral), rather than fitted to actual historical fund-level data. Real LDI leverage ratios and collateral thresholds varied significantly across pension funds during the 2022 crisis.

Baseline Market Regime:
Long-dated gilt yields are stable at ~2.0%.
Leveraged LDI portfolios experience negligible losses.
No margin calls are triggered.

Fiscal Shock & Yield Repricing:
Yields increase sharply from 2.0% → 3.8%.
Leveraged losses grow non-linearly due to duration and leverage.
Liquidity stress emerges as collateral values decline.

Margin Call Activation:
At ~3.8% yields, collateral thresholds are breached.
Margin calls are triggered, requiring immediate cash.
Liquidity-stressed yields rise further due to forced selling.

Liquidity Spiral Formation:
Gilt sales to meet margin calls push yields higher.
Funding liquidity constraints amplify market stress.
Losses stabilize in percentage terms but liquidity deteriorates.

BoE Intervention & Stabilization:
Central bank purchases cap long-end yields.
Market functioning is restored.
Further loss amplification is prevented despite unchanged fundamentals.

Tech Stack:Python,Pandas,NumPy,Matplotlib,Jupyter Notebook.

Results

Simulated Stress Path

| Day | Gilt Yield (%) | Leveraged Loss (%) | Margin Call | Liquidity-Stressed Yield (%) | BoE-Stabilized Yield (%) |
| --- | -------------- | ------------------ | ----------- | ---------------------------- | ------------------------ |
| 0–6 | 2.0            | 0.00               | No          | 2.0                          | 2.00                     |
| 7   | 2.6            | −1.44              | No          | 2.6                          | 2.60                     |
| 8   | 3.2            | −2.88              | No          | 3.2                          | 3.20                     |
| 9   | 3.8            | −4.32              | **Yes**     | 4.0                          | 4.00                     |
| 10  | 3.8            | −4.32              | Yes         | 4.2                          | **3.90**                 |
| 11  | 3.8            | −4.32              | Yes         | 4.4                          | **3.85**                 |
| 12  | 3.8            | −4.32              | Yes         | 4.6                          | **3.83**                 |
| 13  | 3.8            | −4.32              | Yes         | 4.8                          | **3.81**                 |
| 14  | 3.8            | −4.32              | Yes         | 5.0                          | **3.81**                 |

Intepretation:
Margin calls are triggered at ~3.8% long-dated yields.
Liquidity stress pushes yields from 3.8% → 5.0% in the absence of intervention.
BoE intervention caps yields near ~3.8–3.9%, preventing further escalation.
Peak leveraged losses stabilize at ~−4.3%, but liquidity conditions diverge sharply.
Demonstrates that loss stabilization ≠ liquidity stabilization.
Central bank action truncates the liquidity spiral without improving underlying fiscal or inflation fundamentals.


Future Enhancements:
Introduce dynamic leverage reduction rules.
Model cash buffer depletion explicitly.
Add reverse stress testing to identify breakpoints.
Extend to inflation-linked gilt (index-linked) exposure.
Incorporate market impact functions for forced selling.
Simulate cross-asset contagion (credit spreads, FX).

Key Takeaways:
The 2022 gilt episode was a funding liquidity crisis, not a solvency event.
Leveraged LDI strategies failed due to insufficient cash buffers, not flawed hedging logic.
VaR and Expected Shortfall cannot capture margin-driven liquidity spirals.
Gilts remained tradable — but not liquid at margin-call speed.
Central bank intervention was required to break a self-reinforcing liquidity loop.
Liquidity risk materializes through timing, thresholds, and feedback — not just price moves.
