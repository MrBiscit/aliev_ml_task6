# Task 6 report

Student ID:24072666
Variant: 2

## Part A — Who will leave?

1. Columns used, and every column left out with its reason: Used: city, plan, contract, age, tenure_months, monthly_fee_tg, data_used_gb, support_calls_90d, late_payments_12m, outages_90d (plus log/ratio versions of tenure, fee and data). Left out: `days_since_last_login`. in the train file it is counted up to the 15 Sept export, after the 90 days, so people who already left look inactive (CV precision 0.93 with it, about 0.56 without) and on 1 Sept nobody has left yet. `customer_id` - only an identifier.
2. My estimate of precision at 10 %, and how I got it: fold-to-fold std is 0.04. random picks give 0.148. I got it by 5-fold stratified CV repeated 4 times. Taking the top 10 % of each held-out fold, for the average rank of logistic regression, gradient boosting and random forest. It can be trusted because the leaking column is gone and every score is on customers the model did not see. The test has only 400 picks, so about +-0.025 of pure noise remains.
3. One limit of my model: the model learned from one snapshot, from 1 June to summer; if September through November differs (prices, season, competitors) the ranking can be worse, and CV on train cannot show that. 

## Part B — Customer types, and records to check

1. What I did to the columns before clustering, and why: Dropped `customer_id` and `account_number` (identifiers), `monthly_spend_tg` (almost a straight line of the usage columns, so it counts usage twice, and it is the column the faults corrupt) and `topups_per_month` (noisy, just follows spend). Clustered standardised `data_gb`, `voice_min`, `roaming_days` with K-means, centres fitted without the 40 faulty rows.
2. How I chose the number of groups, and one line per group: Silhouette is highest at k=4 (0.70; k=3 0.62, k=5 0.65), 4 groups are stable under bootstrap (ARI about 1.0), k=5 only cuts the roamers by roaming days. Log-features and a Gaussian mixture give the same groups (ARI 0.99). Groups: data-heavy (~700: 40 GB, 150 min); roamers (~390: 20 GB, 350 min, 9 roaming days); voice-heavy (~610: 8 GB, 900 min); light users (~295: 4 GB, 130 min, spend ~3,100 tg).
3. How I decided which records are suspicious: Spend follows about 1,470 + 150*GB + 6*minutes + 224*roaming_days within +-255 tg. A robust (Huber) fit leaves exactly 40 rows 10-19 robust SDs away from it; the next row is only 3.2, a clear gap, so those 40 are listed.

## Part C — Support messages

1. My estimate of macro-F1, and how I got it: Macro-F1 is about 0.836 in CV, std 0.004. Obtained by 5-fold CV (identical texts always in the same fold, 3 seeds) for TF-IDF sentence-level 1-2-grams + logistic regression. First I removed the `Ref KZ-xx, desk xx` line: alone it gives macro-F1 0.99 on train, but on test it agrees with the message text only 22.5 % of the time (chance level), so keeping it would show 0.99 in CV and fail on test. About 7 % of tickets have no topic sentence and about 25 % mix two topics, so about 0.83 is close to the ceiling.
2. The words my model relies on most for each topic, and what that told me: account - "registered twice by mistake", number, the app; billing - payment, refund the last payment, price, month; device - router, modem, sim, phone; network - signal, keeps dropping, cannot reach any website. It told me that the topic sits in one or two topic sentences while the shared filler sentences carry nothing, and that the desk code was a shortcut, not a signal.
