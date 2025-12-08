# Week 4 Lecture - Measurement and Analysis with FAIR

### Learning Goals

* Reviewing objections to quantifying risk as a measurable quantity

* Addressing factors for measurement

* Discuss how to avoid bias in the estimation process

* Reviewing Practical Examples

### Reducing Uncertainty

* Offering measurements as a range allows you to accurately give some measurement rather than a single point of estimation
  * I’ll be home between 9 and 10:30 vs I’ll be home at 9:45

* Important Factors to Measurement
  * Bounds - least amount and maximum amount
  * Spread - Example, upper bound may be 3x higher than lower

* Program Evaluation and Review Technique:

<img width="1465" height="175" alt="image" src="https://github.com/user-attachments/assets/04a7f418-98f2-4f91-b9de-828cbba884bd" />

### Modified Curves - Tell Your story

* More confidence in minimum value than others:

<img width="583" height="217" alt="image" src="https://github.com/user-attachments/assets/27f7e2ae-7466-4683-afa2-4bcd0211a440" />

* More confidence in maximum value than others:

<img width="665" height="255" alt="image" src="https://github.com/user-attachments/assets/6bf16194-d328-4845-ba31-0efb4c8f703d" />

### Working with Small Sets

* Even a single data point brings you miles away from an IDK report

* Example: Considering a policy for Cyber Insurance
  * How much money can we lose through cyber events?
  * Determine Single Loss Event vs Annualized Loss Event
  * Build permutations of attacker combinations to tell a story

<img width="1450" height="479" alt="image" src="https://github.com/user-attachments/assets/3836f76c-63b9-48ec-821e-8b47e0ccd9f7" />

### Calibration

* Method for gauging and improving an individual’s ability to estimate effectively

* Quick: Pick another person in the class, how tall do you think they are?
  * Did you remember to use a range…?
  * Practice this all the time with the cost of your grocery cart, when you say you’ll return, when your flight will arrive, etc.

### Equivalent Bet Test

* You have the chance to win $1000 in one of two ways
  * Bet on whether your range contains the correct answer for a question
  * Spin this wheel where you win 90% of the time
* One of 3 Things Can Occur:
  * Estimator bets on their range, meaning they are more than 90% confident in their range!
  * Estimator picks the wheel, meaning they are less than 90% confident in their range
  * Estimator cannot decide, meaning they have exactly 90% confidence

<img width="496" height="431" alt="image" src="https://github.com/user-attachments/assets/af75a104-e932-4fe7-a9df-f2a99812b31b" />

### Anchoring

* Coming up with what is believed to be the ‘right’ followed by offering a buffer on either side

* Leads to ranges that are FAR too narrow
  * Leading cause of inaccurate estimates

* Example: Estimating how long it takes to mow your lawn
  * You think 40 min, range may be 30-50 min

### “What If I Don’t Know?”

* It’s rare, but sometimes you may just need to say “I don’t know” when facilitating estimates

* Try picking absurd minimum and maximum values, therefore having some type of range

* Example: How many cups of coffee did your team drink today?
  * A: I have no clue!
  * B: Could it be 10?
  * A: Could be…
  * B: Could it be 100?
  * A: Yeah, maybe…
  * B: Could it be 1000?
  * A: Definitely not!

* Continue until you reach that point of indecision between estimates and wheel spins!

<img width="835" height="316" alt="image" src="https://github.com/user-attachments/assets/84ae871c-d779-4304-abc8-fd4d15060361" />

## Analysis Process - Tools, Models, Reviews, and Abstractions

### Tool Requirements

* Plenty of FAIR usage can be nomenclature-based, no need for quantitative tools

* Quantitative approaches require tooling, either commercial or Open-Source
  * We have access to commercial tools for this course

* Some orgs opt to create their own in-house tools
  * Monte Carlo, OpenPERT, etc.

### Applying the FAIR Model

* "Rubik’s Cube” approach

* To begin: A problem to solve, a scenario to analyze

* Key to ensure the scenario analyzed is framed properly
  * Many questions asked are not framed to be properly risk assessed, this is our first step

<img width="1042" height="201" alt="image" src="https://github.com/user-attachments/assets/7066f450-c5ac-46be-bff4-e1611358ec97" />

### Scenario Building

* Compartmentalize:
  * Asset at risk
  * Threat community
  * Threat Type
  * Effect

* Treat as a “Measure twice, cut once” methodology

### Asset at Risk

* Most of the time, multiple assets are involved
  * Lost/Stolen laptop - Both the device and data within are individual assets
  * Plaintext Passwords - Both the password and the system/service they apply to are individual assets

* Point of Attack/Container (Malicious/Benign)

### Threat Communities

* Who or what is the threat?
  * Human, animal, mechanical, natural?

* Can be more complex than it seems
  * Ex: “ Should we have a lockscreen  password on our endpoints?”

* Consider which threats have a reasonable expectation of reaching the target

* Each additional TCom will increase the number of analyses to be performed

### Threat Type

* Be clear on the nature of the threat action
  * Malicious, human error, process failure, natural, etc.

* Impact can differ between types

* Talk about relevancy

### Effect

* Nature of the loss event, its effect on the asset
  * For us, CIA triad is useful

* Classification can be tricky and can often involve multiple effects
  * Missing laptop = lack of availability, data within = compromised confidentiality

* Again, relevancy is key

### Example Scenario Table

<img width="992" height="786" alt="image" src="https://github.com/user-attachments/assets/ae4e7046-56e7-479b-826a-e345708310ad" />

### Tying it up with FAIR Factors

* Asset under Analysis
  * Understanding vulnerability of an asset based on location/controls
  * Good source of frequency data
  * Comprisal of threat communities

* Threat Community
  * Dictates TEF
  * Helps with relevancy

* Threat Type
  * Understand TEF
  * Understand loss magnitude

* Effect
  * Frequency/Magnitude

### Estimations and PERT

* Use aforementioned measurement techniques (calibrated PERT values) for each of our factors

<img width="1789" height="339" alt="image" src="https://github.com/user-attachments/assets/e1508512-8e34-4e9a-ab08-441414d19c30" />

* **_DOCUMENT EVERY RATIONALE!_**

### Quantified Loss Tables

<img width="1654" height="469" alt="image" src="https://github.com/user-attachments/assets/f116dfa1-9987-4204-8a37-4a24460728d6" />

### Monte Carlo Results

<img width="1520" height="773" alt="image" src="https://github.com/user-attachments/assets/af83ff7f-81ef-4139-89c4-2f8855811c32" />








