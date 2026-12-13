# mary-bird-perkins-breach-analysis
Mary Bird Perkins Cancer Center, in Baton Rouge, Louisiana, was one of many healthcare clients affected by a breach of its vendor, Unlimited Technology Systems, LLC, a practice management and revenue cycle software to thousands of client and specialty providers. The damage cascades across every client affecting over 3.8 millions individuals. 
Table of Contents
1. Overview
3. Attack Timeline
5. What Went Wrong
7. Third-Party Vendor Risk
9. Key Questions for Analysts
11. Recommendations
13. Key Takeaways
Overview
Mary Bird Perkins Cancer Center, a nonprofit cancer care organization in Baton Rouge, Louisiana, was one of many healthcare clients affected by a breach at its vendor, Unlimited Technology Systems, LLC. Unlimited provides practice management and revenue cycle software to roughly 4,500 clinics and 6,500 specialty providers and processes over $70B in net healthcare charges annually. When a vendor that size is breached, the damage cascades across every client. HHS OCR lists 3,803,750 individuals affected; the Texas AG report puts the total at 3,836,316, including 277,364 Texans. Mary Bird Perkins' patient count was never broken out.
This is my second case study. Where UCHealth showcased dwell time, an attacker sneaking for four months to take 129,000 records, this one showcases access level. Here, an unauthorized actor pulled millions of records in five days. Access, not stealth, was the damage multiplier.
Attack Timeline
* Oct 5–10, 2025: Unauthorized actor accessed files and may have obtained copies. Five days.
* Oct 19, 2025: Unlimited detected unauthorized activity in its commercial datacenter, nine days after access ended. It hired a forensic firm and notified law enforcement.
* July 1, 2026: Notification samples provided to authorities.
* July 20–21, 2026: Letters began, roughly nine months after discovery. Mary Bird Perkins posted a substitute notice July 21, 2026 for people without usable mailing addresses. Kroll identity monitoring offered, two years free.
No ransomware or extortion group claimed the attack, and the perpetrators have not been identified.
What Went Wrong
The vendor had excessive, unfettered access. Exposed data included names, SSNs, dates of birth, contact and demographic information, health insurance and patient balance details, medical information such as MRNs, dates of service, and diagnosis info, and scanned documents including driver's licenses, insurance cards, and intake forms. Full medical records, imaging, and financial account data were not taken, but the exposure was still broad enough to fuel identity theft for years.
A scheduling function does not need SSNs. A billing function does not need scanned licenses. The data was over-collected and over-shared by design.
Third-Party Vendor Risk
I have spent 18 years in healthcare vendor management, working with LIM vendors, and I verify licenses rather than trusting they are active. Expiration alerts fire at 8 days, 4 days, the day before, and the day of. I already think in access timeframes and data relevance, so this case reads to me as a control design failure, not a mystery.
The missing piece is a go-between between hospital data and vendor: least privilege, data minimization, and segmentation.
Key Questions for Analysts
* What data does each vendor function actually need, and what is it being given?
* How quickly is vendor access revoked when a clinical purpose ends?
* Does the hospital hold its own copy of records, or does the vendor hold the only live one?
* How is vendor access logged and audited, trust but verify?
Recommendations
1. Data minimization: Scope vendor access to the minimum fields per function.
3. Time-bound access: Access expires when the purpose ends. Appointment done, canceled, or changed means revoke.
5. Point-in-time snapshot archiving: The hospital keeps the record; the vendor gets a snapshot copy, then access is revoked, with logging.
7. Vendor auditing: Periodic verification of vendor controls, the way credentialing verifies licenses.
Key Takeaways
One vendor breach exposed nearly 3.8 million people across thousands of clinics. The fix is not better detection nine days late. It is granting less access, for less time, to less data, and verifying it continuously.
