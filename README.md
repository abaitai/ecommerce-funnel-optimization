**[Читать на русском](README-ru.md)**

# **E-Commerce Funnel Optimization & Revenue Opportunity Analysis**

[Open Jupyter Notebook with code and charts](notebooks/ecommerce-funnel-optimization.ipynb)

## **Table of Contents**

1. [Executive Summary](#1-executive-summary)
2. [Key Findings](#2-key-findings)
3. [Recommendations, Hypotheses & Revenue Opportunity](#3-recommendations-hypotheses--revenue-opportunity)
4. [Data Overview](#4-data-overview)
5. [Methodology](#5-methodology)
6. [Limitations](#6-limitations)
7. [Tech Stack](#7-tech-stack)

## 1. Executive Summary
This project analyzes user interaction logs across the retailer's digital channels (mobile app and website) from June 1 to June 20, 2024.

**Objectives:**
- Identify a high-volume user segment with the steepest conversion gap and pinpoint the funnel stage where the drop-off is most critical.
- Formulate hypotheses explaining the root causes of this conversion gap.
- Quantify the incremental revenue opportunity tied to improving conversion at this stage.

## 2. Key Findings

![Figure 1. User-Based Cumulative Funnel (June 1-20, 2024)](visuals/01-funnel-diagram.png)

**Funnel Observations:**
- **Overall Funnel Conversion:** As shown in Figure 1, 298,018 unique users viewed product detail pages (PDPs) between June 1 and June 20, 2024, with only 9.86% placing an order.
- **Primary Drop-off Point:** The steepest drop-off (70.24%) occurs at Step 1 (View-to-Cart). This is typical for e-commerce, as shoppers actively browse, compare options, and read reviews before committing to a purchase.

![Figure 2. User-Based Cumulative Funnel by Segment (June 1-20, 2024)](visuals/02-conversion-diagram.png)

**Table 1. Conversion Rate Gap (Authenticated vs. Unauthenticated Users) [^1]:**

|Device Type|Step 1: View-to-Cart|Step 2: Cart-to-Order|Overall Conversion: View-to-Order|
|---|---|---|---|
|**iOS**|2.53x|3.56x|9.02x|
|**Android**|2.71x|4.87x|13.16x|
|**Desktop**|**5.27x**|**20.92x**|**112.73x**|

**Segment-Level Funnel Observations:**
- **Authenticated users convert consistently across devices:** As shown in Figure 2, conversion rates for authenticated users remain relatively consistent across all device types at every stage of the funnel.
- **Unauthenticated Desktop is a major outlier:** Among unauthenticated users, Desktop exhibits the lowest conversion rate across every funnel stage, whereas unauthenticated mobile segments (iOS, Android) perform comparably to one another within each step.
- **Steepest gap on Desktop at Step 2:** As detailed in Table 1, unauthenticated Desktop conversion lags behind authenticated Desktop conversion by 5.27x at Step 1 (View-to-Cart), widening to a 20.92x gap at Step 2 (Cart-to-Order).

[^1]: Values indicate how many times lower the conversion rate is for unauthenticated users compared to authenticated users.

**Table 2. Funnel Volume & Absolute Drop-Off by Segment:**

|Segment|PDP Views|Orders Placed|Overall Conversion Rate|Absolute Drop-off|
|---|---|---|---|---|
|Authenticated Android Users|127,187|16,575|13.03%|110,612|
|Authenticated iOS Users|81,663|10,832|13.26%|70,831|
|**Unauthenticated Desktop Users**|55,246|62|**0.11%**|**55,184**|
|Authenticated Desktop Users|17,481|2,167|12.40%|15,314|
|Unauthenticated Android Users|13,988|138|0.99%|13,850|
|Unauthenticated iOS Users|11,806|174|1.47%|11,632|

**Segment Prioritization Based on Absolute Drop-off:**

As shown in Table 2, authenticated Android users account for the largest absolute drop-off from PDP view to order placed, at 110,612 users. However, this segment converts at 13.03%, virtually matching authenticated iOS users (13.26%). Therefore, this high drop-off volume is a function of segment size rather than funnel friction.

Authenticated iOS users rank second in absolute drop-off (70,831 users), which is similarly driven by segment size alongside a 13.26% conversion rate.

Among unauthenticated Desktop users, 55,184 users failed to place an order - ranking third in absolute drop-off. Their overall conversion rate is just 0.11% - nearly an order of magnitude lower than unauthenticated Android (0.99%) and unauthenticated iOS (1.47%) users.

Consequently, unauthenticated Desktop users were prioritized for further investigation not because they represent the highest absolute drop-off, but because they combine substantial segment size with the steepest conversion gap.

## 3. Recommendations, Hypotheses & Revenue Opportunity
**Strategic Recommendations:**
- **Prioritize the unauthenticated Desktop experience**, as it combines a large segment size with severe conversion friction.
- **Target Cart-to-Order (Step 2) over View-to-Cart (Step 1)**. The 5.27x conversion gap at View-to-Cart is largely expected: Desktop attracts higher shares of cold, top-of-funnel search traffic (SEO/SEM) using larger screens to compare specifications, read reviews, and check in-store availability, whereas mobile app users are inherently higher-intent shoppers who have already installed the app. By contrast, the 20.92x gap at Cart-to-Order signals critical checkout friction - unauthenticated users have already demonstrated clear purchase intent by adding an item to their cart, yet fail to convert (or log in and shift into the authenticated segment).

**Hypotheses:**
1. **Forced Authentication Friction:** When unauthenticated desktop users attempt to proceed to checkout, a mandatory login/sign-up prompt blocks them. Friction from waiting for SMS verification codes - or SMS delivery failures - drives cart abandonment.
- **Proposed Solution (A/B test):** Introduce a guest checkout flow that allows users to place orders without logging in, while automatically provisioning an account for them in the background post-purchase.
2. **Cart State Persistence Bug:** On desktop web, cart state for unauthenticated users fails to persist properly when navigating across pages or browser tabs. When users attempt to proceed to checkout, their cart clears, causing them to drop off.
- **Proposed Solution (QA Audit):** Reproduce the guest checkout flow in Incognito/Private mode across core customer browsers (e.g., Yandex Browser, Chrome, Safari) by adding an item, navigating to the cart, and initiating checkout. If the cart clears, file a high-priority bug with engineering.

**Estimated Revenue Opportunity:**
- **3.56M RUB (~$40K USD)**[^2] in recoverable revenue over 20 days.

[^2]: See Section 5 ([Methodology](#5-methodology)), items 11-12, for full calculation details.

## 4. Data Overview

[View full dataset documentation](dataset-description.pdf)

- **Source:** [DANO 2024 - SM Lab: Online Sales Funnel](https://dano.hse.ru/data2024)
- **Dataset:** `sm_small_random.csv`
- **Raw Dimensions:** 996,899 rows × 18 columns
- **Date Range:** June 1-21, 2024
- **Granularity:** Product detail page (PDP) view

**Table 3. Data Quality Checks:**

|Check|Finding|Action Taken|
|---|---|---|
|**Duplicate Events**|4 rows|Dropped exact duplicate rows.|
|**Incomplete Day**|June 21, 2024|Excluded partial-day data from analysis.|
|**Funnel Integrity**|0 violations|Confirmed zero orders occurred without a prior add-to-cart event.|
|**Outlier Activity**|0.13% of users|Sensitivity analysis showed excluding high-frequency users shifts overall conversion by only 0.05 percentage points. Retained in the dataset.|

## 5. Methodology

1. **Funnel Scope:** User-based cumulative funnel spanning June 1-20, 2024 (inclusive).
2. **Funnel Steps:**
    1. PDP view (`event_id`)
    2. Add to cart (`add_to_cart_flag`)
    3. Order placed (`create_order_flag`)
3. **Aggregation Logic:** Data is aggregated at the unique user level (`user_id`). A user is credited with reaching a step if they triggered the corresponding event flag at least once during the 20-day window. This approach captures overall user conversion for the period and prevents repeat actions by high-frequency users from skewing conversion rates.
4. **Overall Conversion Rate Formula:** `(Unique users who ordered / Unique users who viewed a PDP) × 100%`
5. **Step-to-Step Conversion Rate Formula:** `(Unique users at current step / Unique users at previous step) × 100%`
6. **Definitions:**
    1. This project uses "overall conversion" rather than "end-to-end conversion" because the dataset is scoped to internal product data only, excluding external marketing or CRM/financial data.
    2. A "user" within a segment is defined as a unique "user–device pair"[^3].
7. **Outlier Definition:** Users generating >21 PDP views within a single active user-day.
8. **Outlier Threshold Rationale (>21 views):** Percentile distribution analysis revealed that 99.9% of active user-days contain ≤21 PDP views. This threshold was established as the upper bound for normal user activity.
9. **Segmentation Dimensions:**
    1. Device type (`device_type`: Android, iOS, Desktop).
    2. Authentication state (`user_is_authorized`: `1` = authenticated, `0` = unauthenticated).
    3. Cross-segmentation (`device_type` × `user_is_authorized`).
    4. Audited user transitions across authentication states and devices.
10. **Prioritization Framework:** Segments are evaluated simultaneously across conversion rate, segment size, and absolute drop-off - recognizing that a low conversion rate alone does not guarantee the highest potential business impact.
11. **Revenue Opportunity Formula:** `(Projected segment orders − Actual segment orders) × Average Revenue Per Paying User (ARPPU)`[^4]
12. **Projected Orders Benchmark:** Under a conservative scenario, the 0.99% overall conversion rate of unauthenticated Android users was used as the target benchmark. This represents a realistic minimum viable baseline upon removing Desktop friction, intentionally leaving out the higher 1.47% benchmark set by unauthenticated iOS users.

[^3]: See Section 6 ([Limitations](#6-limitations)), item 3, for details.  
[^4]: See Section 6 ([Limitations](#6-limitations)), item 4, for details.

## 6. Limitations
1. **Short Observation Window:** A 20-day window is too short to capture seasonality or long-term behavioral trends.
2. **No Session-Level Data:** Without `session_id` or timestamps (`create_timestamp`) for mid- and lower-funnel events (add to cart, order placed), it is impossible to reconstruct intra-session user paths or build a traditional session-based funnel.
3. **Segment Overlap:** Grouping by `user_id`, `user_is_authorized`, and `device_type` without session IDs allows a single user to appear in multiple segments, slightly inflating user counts. Validation showed 3,517 users (~1.18%) toggled authentication states and 5,955 (~2%) used multiple devices. Consequently, unauthenticated conversion rates may be slightly understated (as users who log in at checkout convert under the authenticated segment).
4. **No Order-Level Granularity:** Without an `order_id`, Average Order Value (AOV) could not be calculated directly to estimate revenue opportunity. Average Revenue Per Paying User (ARPPU) was used as a proxy instead.
5. **Observational Data Only:** Findings are correlational and require controlled A/B experimentation - or more granular behavioral data - to establish causality.
6. **Unknown Sampling Method:** The data source does not specify how `sm_small_random.csv` was sampled, leaving uncertainty around how accurately it represents user behavior across the retailer's digital channels.

## 7. Tech Stack
`SQL` `DuckDB` `Python` `pandas` `Plotly` `Matplotlib` `seaborn` `gdown` `Jupyter Notebook`
