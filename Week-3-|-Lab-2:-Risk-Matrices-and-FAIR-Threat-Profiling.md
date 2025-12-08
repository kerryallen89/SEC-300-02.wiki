# Risk Matrices, Lies, and Misconceptions

### Part 1 - Understanding Measurement

There are 3 examples below. For each example, use what you learned in today’s lectures to meet the following goals:

* Explain whether the example shown is a correct form of measurement
* Explain what scale of measurement is being utilized in the given example
* If the example shown is NOT a correct form of measurement, briefly explain how it is not properly conveying risk information

**Example 1:** 

<img width="473" height="257" alt="image" src="https://github.com/user-attachments/assets/4c35c8c1-b3b6-4383-b6dd-98e6c7818c71" />

1. Yes, this is a correct form of measurement as this is a standard risk matrix, which combines ordered likelihood and impact categories to produce an overall risk rating.

2. The scale of measurement being used in this risk matrix is Likelihood (“Very Likely” … “Very Unlikely”), Impact (“Negligible” … “Severe”) and the Resulting Ratings (“Low”, “Medium”, “High”, etc.)

**Example 2:**

<img width="484" height="295" alt="image" src="https://github.com/user-attachments/assets/5ed211cd-b0ca-4d8b-9963-b8574cfa06d8" />

1. Yes, this is a correct form of measurement, as this is a project-risk matrix. Similar to the matrix above, this measures likelihood and somewhat impact, but this also measures consequences for schedule and budget.

2. The scale of measurement being used is Likelihood levels (“Certain”, “Likely”, etc.) with percentage ranges being treated as likelihood categories, despite rough probability bands being given. It also measures Consequence Level (“Insignificant”, “Moderate”, etc.) which is based on the increasing effect on cost and schedule. Finally, it measures Overall Risk Rating (“Low”, “Medium”, etc.) as risk categories just like above.

**Example 3:**

<img width="545" height="282" alt="image" src="https://github.com/user-attachments/assets/a2bd95b0-4675-4c26-ab78-89e91dd98bd6" />

1. Yes, this is a form of measurement as this is the Common Vulnerability Scoring System (CVSS) severity mapping. Ranks a CVSS numerical score to qualitative severity ratings.

2. This measurement rank CVSS scores (0.0 → 10.0) which are numerical values and gives them corresponding labels (“None”, “Low”, etc.) depending on where that numerical falls. 

### Part 2 - Building Threat Profiles

Briefly research a known threat group then, using your new understanding of FAIR Threat Profiling, create a small table with the information broken down by threat capability, threat event frequency (go find statistics on frequency), Assets, Harm, etc. Doing this will teach you how to build a sound threat profile that will become increasingly relevant in your career from both a DFIR and Cybersecurity perspective.

Examples of Threat Groups to choose from:
* ALPHV (BlackCat Ransomware)
* Lapsus$
* Conti
* DarkSide
* Lazarus Group - **One I Picked!**

**Threat Profile - Lazarus Group**

|   |   |
|---|---|
|__Motive__| Financial gain to fund North Korea’s regime |
|__Primary Intent__| Monetary theft, data exfiltration, and disruptive cyberattacks |
|__Sponsorship__| North Korea via Reconnaissance General Bureau |
|__Preferred Target Characteristics__| High value assets, weak cybersecurity defense, and those with geopolitical relevance to North Korea |
|__Preferred Targets__| Financial Institutions, crypto, defense contractors, government bodies, and critical infrastructure |
|__Capability__| Advanced spearphishing, custom malware development, and evasion techniques |
|__Personal Risk Tolerance__| Willing to execute high-stakes operations despite facing international sanctions and attributions |
|__Concern For Collateral Damage__| Show low concern for collateral damage, were involved in large scale attacks such as WannaCry |

**FAIR Risk Factors**

 | __TCom__ | __TEF Min__ | __TEF ML__ | __TEF Max__ | __TCap Min__ | __TCap ML__ | __TCap Max__ |
 | :------- | :------- | :------- | :------- | :------- | :------- | :------- |
 | **Nation State** | **0.1** - (once every 10 years) | **1** - (once a year) | **10** - (around every 5 weeks) | **73** | **82** | **96** |

**Hints and Helpful Tips**

* For Threat Event Frequencies, find data on your chosen threat group. Can you find data on attributed attacks? Maybe you can find news of attacks 10 times a year, maybe 10 times a month? Determine an average, a minimum, and a maximum from this data. These will be estimates

* For Threat Capabilities, take a look at the tactics employed in any published breaches/attacks. Use your best judgment as to what levels of force, out of 100, your threat group is capable of employing against an asset. Do they have any instances of non-destructive attacks (1-10 TCap)? Do they have a history of destroying assets entirely (95-100 TCap)? This will help you determine your minimum, “most likely”, and maximum capability levels.

### Part 3 - Measurement and FAIR

Briefly, reflect on how you can combine the two topics of measurement and threat profiling together to perform real-world risk analysis utilizing the FAIR model. How does measurement play a role in FAIR? Why does FAIR work in this regard when other models don’t?

**FAIR combines measurement and threat profiling by turning qualitative scales (like likelihood and impact) into numeric estimates of event frequency and loss size for specific threat scenarios. Measurement enters through calibrated ranges for factors such as Threat Event Frequency, Threat Capability, and Loss Magnitude, which are then combined to produce a probability distribution of financial loss, instead of a simple “high/medium/low” label. FAIR works better than traditional matrices because its factors are defined quantitatively and tied to business impact, rather than one or the other. This allows for the results to be compared, aggregated, and used for defensible, cost‑benefit decisions.**
