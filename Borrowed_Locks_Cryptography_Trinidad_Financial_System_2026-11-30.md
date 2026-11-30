*Economic research · Third report in the AI and cyber series · 30 November 2026*

# Borrowed Locks

Trinidad and Tobago's money moves through a handful of shared systems, and every one is held shut by mathematics the country did not write, does not inventory and has no plan to replace. In 2026 that mathematics came under pressure from three directions at once.

Shane Dante Bideshi · Follows [“Ready for machine-speed attackers?”](https://github.com/WeUpFR/Economic-Reports/blob/claude/gifted-tesla-5c581m/Trinidad_Financial_Sector_AI_Cyber_Readiness_2026-10-28.md) (October) and [“Four Weeks Later”](https://github.com/WeUpFR/Economic-Reports/blob/claude/inspiring-sagan-e017tz/Four_Weeks_Later_AI_Cyber_Follow_Up_2026-11-27.md) (27 November)

![Log scale of the estimated qubits needed to break RSA-2048, 2019 to 2026](charts/borrowed-locks/qubit-ruler.png)

*Published estimates of the size of quantum computer needed to break a 2,048-bit RSA key, in physical qubits, by year. These are calculations, not machines: the best hardware in 2026 has shown 48 to 70 error-corrected qubits against the roughly 1,200 or more an attack needs. Scale is logarithmic.*

- **900×** (On paper): Fall since 2019 in the estimated size of machine needed to break the RSA keys that sign payments and certificates.
- **3 records** (On ordinary computers): Large RSA numbers factored in ten weeks this autumn by AI-assisted projects, after six and a half years with none.
- **2.5× GDP** (Trinidad and Tobago): Value settled each year through one Central Bank system. One bank-owned company runs all three retail systems that feed it.

*The short version*

## The locks still hold. The margin is shrinking, and Trinidad and Tobago is not watching it.

The first two reports in this series were about attackers getting faster. This one is about the thing they are trying to get past. It looks at the systems Trinidad and Tobago's finance runs on, the cryptography that protects them, what happened to that cryptography in 2026, and what defence firms said this week about AI-driven attacks.

- **Five systems carry almost everything.** The Central Bank's settlement system, safe-tt, settled TT\$450 billion in the last fiscal year, about two and a half times national output. Every retail system settles into it. One company, Infolink, owned by four banks, is licensed to run all three of those retail systems. \[1, 2\]
- **Nothing strong has been broken.** As of 30 November no one has publicly broken any lock a properly configured bank uses today. \[3\]
- **But the distance to a break shortened three ways in 2026.** The estimated size of a code-breaking quantum computer fell from about a million qubits to about 23,000 on paper. \[4, 5\] AI-assisted projects broke three factoring records on ordinary hardware in ten weeks. \[6, 7, 8\] And an AI model produced original code-breaking research that forced a candidate standard to be withdrawn. \[9\]
- **Old locks are already unsafe.** A 1,024-bit RSA key can now be broken for an estimated US\$30 million, and signatures on one were forged through a bank-grade security module. \[6, 10\] Any such key still in service anywhere should be treated as broken.
- **What fails first is trust.** A broken signature scheme lets an attacker pose as a bank or forge a payment instruction. The world has set dates to prevent that: the United States deprecates RSA and elliptic-curve cryptography after 2030, and Singapore proposes that its banks have critical systems moved by the end of 2030. \[11, 12\]
- **Trinidad and Tobago has no date, no plan and no inventory.** The Central Bank's cybersecurity guideline uses the word “encrypt” once and says nothing on keys, certificates or replacing algorithms. \[13\] The timetable will be set by foreign suppliers.
- **The structure is the larger weakness.** Published records show a settlement system whose recovery was tested only on paper as of 2022, a cheque-clearing fault that misstated public revenue by up to TT\$3.4 billion, a government-securities system overseen by no one, and an identity platform that a state company says accepted false documents in testing. \[14, 15, 16, 17\]
- **This week's attackers stole keys instead of breaking them.** Defence firms reported October incident volumes up 30% to 100%, AI agents issuing commands every 1.4 seconds, and campaigns that took tens of thousands of credentials and, in one case, an organisation's certificate-authority files. Several firms caution that the AI share is unmeasured. \[18, 19, 20, 21\]

> *Judgment*
>
> Trinidad and Tobago's financial locks are the same ones the rest of the world uses, and today they hold. Its weakness is everything around them: a few shared systems, thin public evidence that they can recover, rules that never mention keys, and no one responsible for changing the locks when the world does. On cryptographic resilience this report scores the country about 1.7 out of 5. The cheapest fixes are available now, because several of the systems that matter most have not been built yet.

Scope: published documents only, read on 30 November 2026. No system was scanned, probed or tested, and this report describes no method of attack. Scores and odds are the author's judgments. Numbers in brackets link to the source list.

*01 · The plumbing*

## Five systems carry almost everything

Trinidad and Tobago's financial system is small enough to draw on one page. Almost every salary, pension, card payment, cheque, tax receipt and bond trade in the country passes through one of five shared systems, and all of them end at the same place.

**Figure: Every payment system in the country settles through one account-holder**  
The shared systems under Trinidad and Tobago's financial sector, who runs each, and what each carried in 2025.

![Every payment system in the country settles through one account-holder](charts/borrowed-locks/system-map.png)

*Values are for calendar 2025 except safe-tt, which is for the fiscal year to September 2025. “2.5 times GDP” is the author's calculation from the Central Bank's figures. Sources: \[1, 22, 16, 2, 23\]*

| System                           | What it does                                                                                        | Who runs it                                                               | Scale, 2025                                                                                                 | Technology on the public record                                                                                |
|----------------------------------|-----------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------|
| safe-tt                          | Settles large and urgent payments one at a time, and the end-of-day balances of every other system. | The Central Bank, which owns, operates and oversees it.                   | TT\$450 billion settled; eight commercial banks connect directly. \[1, 16\]                                 | Live since 2004. Upgraded in April 2025 to the new Swift message format. Current supplier not published. \[1\] |
| Automated clearing house         | Salaries, supplier payments and transfers under TT\$500,000, in batches.                            | Infolink Services, owned by First Citizens, RBC, Republic and Scotiabank. | 21.6 million payments worth TT\$191.1 billion: 61% of all retail payments by value. \[22\]                  | Montran software, licensed March 2022 after the previous system reached end of life. \[16\]                    |
| Electronic cheque clearing       | Clears cheques from images instead of paper.                                                        | Infolink, on the same platform.                                           | 5.6 million cheques worth TT\$81.9 billion. \[22\]                                                          | Live February 2023. Before that, bank staff met daily to exchange paper. \[16\]                                |
| LINX                             | The national debit-card and cash-machine network.                                                   | Infolink.                                                                 | Debit cards: 85.1 million payments worth TT\$24.1 billion. 495 cash machines; 30,403 card terminals. \[22\] | Chip-and-PIN since 2019; every terminal contactless by December 2025. Switch installed 2006. \[24, 22, 25\]    |
| Government securities settlement | Holds and settles government bonds and bills.                                                       | The Central Bank.                                                         | Pension plans hold about 40% of their assets in these securities. \[22\]                                    | Not published.                                                                                                 |
| Stock exchange and depository    | Trades and holds shares and corporate bonds.                                                        | The Trinidad and Tobago Stock Exchange and its depository subsidiary.     | The only exchange and the only private depository. \[16\]                                                   | Depository software from a UK supplier. \[26\]                                                                 |

Two things sit outside the national systems. Cross-border payments travel over Swift to correspondent banks abroad. And Visa and Mastercard transactions, which made up 35.3 million payments worth TT\$16.7 billion, are cleared through the card companies' own networks under private arrangements with each bank. \[22, 16\]

**Figure: Cards are most of the payments; the clearing house is most of the money**  
Share of retail payments in 2025 by number and by value. Per cent.

![Cards are most of the payments; the clearing house is most of the money](charts/borrowed-locks/retail-payments.png)

*The clearing house's share of value has risen from 45.9% in 2020 as cheques have declined. Source: Central Bank of Trinidad and Tobago, Financial Stability Report 2025. \[22\]*

### What rests on it

- **The state's payroll and receipts.** Government salaries are paid through the clearing house. The state collected TT\$36.6 billion in tax and spent TT\$65.5 billion in fiscal 2025, much of it still by cheque. \[27\]
- **Pensions and grants.** The National Insurance Board pays benefits to more than 40% of the population. The state company taking over grant payments said in April it was still printing 40,000 cheques. \[28, 29\]
- **Savings.** Financial-sector assets are TT\$378.7 billion, or 217% of GDP. Pension plans hold about TT\$59.6 billion. \[22\]
- **Almost all money.** Notes and coins in active circulation come to about 4% of GDP. The rest exists only as records in these systems. \[22\]

Two newer pieces are not yet carrying weight. The instant-payment system the government agreed to buy from India's national payments body in September 2024 is not live and has no launch date; the Central Bank's roadmap runs “from 2026 to 2030”. \[22, 30\] Electronic wallets handled TT\$0.02 billion in 2025. \[22\] That matters for Section 7: the systems that will carry the next decade are still on the drawing board.

*02 · The locks*

## Where cryptography sits in those systems

Every arrow in that picture is protected by cryptography. It does four jobs: it keeps a message secret while it travels, keeps stored records secret, proves who is at the other end, and proves an instruction was not altered. The last two are what stop one bank's payment order being forged by someone else.

There are two families of lock. Symmetric ciphers such as AES use one shared secret key and do the bulk scrambling of data. Public-key cryptography, mainly RSA and elliptic curves, lets two parties who have never met agree a key and lets one party sign something the other can check. \[31\] Certificates are signed statements that a given public key belongs to a given bank or website. Hardware security modules are the tamper-resistant boxes where the most sensitive keys are kept.

The distinction matters because the two families are not equally at risk. A large quantum computer would break RSA and elliptic curves outright. Against AES it gives only a modest speed-up that longer keys absorb. \[31\] So the exposed parts of a payment system are the ones that prove identity and authorise instructions.

| Link                                                   | What the cryptography does                               | Kind of lock                                                                                                                                | Who decides when it changes                                   | Exposure to a break                                                                              |
|--------------------------------------------------------|----------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------|--------------------------------------------------------------------------------------------------|
| Customer to bank, by web or app                        | Proves the site is the bank; scrambles the session.      | Certificate and key exchange (RSA or elliptic curve), then AES.                                                                             | Browser makers, cloud providers and each bank's web supplier. | **Partly moved.** Browsers already use the new key exchange where the server supports it. \[32\] |
| Card at a terminal or cash machine                     | Proves the card is genuine; protects the PIN.            | Mostly symmetric (Triple DES or AES), checked by the issuing bank. A public-key check is used for offline approval. \[33\]                  | The card schemes, through their standards body.               | **Lower.** The schemes see no threat before about 2040 and have set no date. \[34\]              |
| Bank to Infolink (clearing house, LINX)                | Proves which bank sent a batch; protects it in transit.  | Not published.                                                                                                                              | Infolink and its software suppliers.                          | **Unknown.**                                                                                     |
| Bank to Central Bank (safe-tt)                         | Signs each settlement instruction.                       | Swift-format messages since April 2025. \[1\] On the euro area's equivalent these carry RSA signatures made inside security modules. \[35\] | Swift and the system's supplier.                              | **Higher.** Signatures are the part a break defeats.                                             |
| Cross-border payments                                  | Signs and encrypts messages to correspondent banks.      | Swift's own certificate system.                                                                                                             | Swift, which aims to move its community by 2030. \[36\]       | **Dated.**                                                                                       |
| Files between the Central Bank, banks and the Treasury | Protects cheque images and statements in transit.        | A commercial file-transfer platform and a private network. \[27\]                                                                           | The product's supplier and the Central Bank.                  | **Unknown.**                                                                                     |
| Digital credentials                                    | Universities sign qualifications that others can verify. | Issuer signatures on an open-source platform, live since April 2026. \[37\]                                                                 | The platform's maintainers and the state IT company.          | **Higher.** New, signature-based, and no published key policy.                                   |
| Second step at online-banking login                    | A code or approval after the password.                   | Often a text message, which is not cryptographic at all. \[38\]                                                                             | Each bank.                                                    | **Weak today.** For reasons unrelated to any breakthrough.                                       |

Read down the fourth column. In no row is the answer a Trinidad and Tobago institution acting alone. The country rents its locks from Swift, the card schemes, a few payment-software companies and the large technology firms. That is normal for a small economy and is not in itself a weakness. It becomes one when nobody locally knows which locks are in use, and the rules do not ask.

### The local rules barely mention them

The Central Bank's Cybersecurity Best Practices Guideline of September 2023 is the main rulebook. It requires multi-factor login for customers and “industry best practice end-to-end encryption” for passwords in transit. A word count of the document finds “encrypt” once, “cryptograph” once in a glossary entry, and no mention at all of key management, certificates, public-key infrastructure or quantum computing. \[13\] The same search of the Central Bank's 2025 annual report, its latest stability report, the draft payments law's policy paper and the Auditor General's 2025 report returns nothing either. \[1, 22, 16, 27\]

There is one use of the word “quantum” in the public record. In December 2025 the Governor listed “Quantum computing” among the technologies that will improve payments by 2035. \[30\] It has been noticed as an opportunity and not as a risk.

The legal base is thin as well. The Electronic Transactions Act of 2011, which gives electronic signatures their standing, is only partly in force, as is the Data Protection Act. \[39\] This report found no national certificate authority and no government public-key infrastructure.

> #### A certificate has already stopped a Caribbean central bank's payment system
>
> On 14 January 2022 the Eastern Caribbean Central Bank's digital currency, DCash, stopped processing transactions across eight territories. It stayed down for about eight weeks. The bank said there was no attack: the cause was the system's “certificate management processes”, in other words a security certificate that was allowed to expire. \[40, 41\] DCash never recovered its users' confidence and was discontinued in February 2026. \[42\]
>
> Nobody broke anything. One date in one file was missed. That is the kind of failure a cryptographic inventory exists to prevent, and Trinidad and Tobago does not require one.

*03 · Encryption developments*

## The year the locks got weaker

Start with what has not happened. As of 30 November 2026 nobody has publicly broken any lock that a properly configured bank uses today. That covers 2,048-bit RSA, 256-bit elliptic curves, AES, the SHA-2 hash family and the new standards meant to replace them. \[3, 43\] What changed in 2026 is the distance to a break, and it shortened from three directions at once.

### Direction one: the quantum machine needed got much smaller on paper

A large enough quantum computer would break RSA and elliptic-curve cryptography outright. The open question has always been how large. In 2019 the best estimate for breaking a 2,048-bit RSA key was about 20 million physical qubits. In May 2025 a Google researcher cut it to under one million. \[4\] In February 2026 an Australian company put it under 100,000. \[44\] On 29 October a French company, using a different kind of qubit, published a design needing about 23,000 and just over three days. \[5\]

Elliptic curves, which protect most web sessions and almost every crypto-asset, turned out to be the easier target. On 31 March Google said a 256-bit curve could be broken with fewer than 500,000 qubits “in a few minutes”. It did not publish the method. It briefed the US government first and released a mathematical proof that the method exists without showing it. \[45\] The same day a California group claimed a neutral-atom machine could do it in a few days with 26,000 qubits. \[46\]

**Figure: The estimated size of a code-breaking quantum computer fell about 900-fold in seven years**  
Published estimates of the physical qubits needed to break each lock, by date of publication. Log scale: each gridline is ten times the one below.

![The estimated size of a code-breaking quantum computer fell about 900-fold in seven years](charts/borrowed-locks/qubit-estimates.png)

*Every point is a calculation, not a machine. The estimates assume different hardware (superconducting, neutral-atom and “cat” qubits) and are not strictly comparable; the three lowest come from companies that sell or are raising money for that hardware. Hover or tap for each source. Sources: \[4, 44, 47, 5, 45, 46, 48\]*

The machines themselves are nowhere near. Google's method needs about 1,200 error-corrected “logical” qubits running tens of millions of operations. The best machines this year have shown 48 and 70, at far shallower depth. \[45, 48, 49\] IBM and Quantinuum both say they will have a fault-tolerant machine in 2029, and IBM's is planned at about 200 logical qubits. \[49, 50\] Nobody has factored a number of any cryptographic size on a quantum computer.

**Figure: Hardware is still well short of what the smallest attack needs**  
Error-corrected (logical) qubits: demonstrated in 2026, planned for 2029, and required by Google's elliptic-curve estimate.

![Hardware is still well short of what the smallest attack needs](charts/borrowed-locks/logical-qubits.png)

*Counting qubits flatters the machines: the attack also needs about 70 to 90 million sequential operations with almost no errors, far beyond anything demonstrated. Sources: \[48, 49, 45\]*

The people closest to the work have still changed their plans. Google, Cloudflare and Microsoft each moved the deadline for their own systems to 2029 this year. \[51, 52, 53\] Microsoft said code-breaking machines “could arrive sooner than previously expected”. \[53\] The standing survey of specialists, taken before the March and October papers, gives a 28% to 49% chance of a machine that breaks RSA-2048 within ten years, the highest in its seven editions. \[54\] One analyst house puts the elliptic-curve break “most likely 2032”, with 2029 as a reasonable worst case. \[55\]

Not everyone agrees. The body that sets chip-card standards for Visa, Mastercard and the other schemes said in August that a code-breaking machine “may not be built for decades, if ever”, and that it sees no threat to cards before about 2040. \[33, 34\] An academic model published in June gives about a one-in-six chance by 2035. \[56\] HSBC's reading is the careful one: the 2029 dates “are vendor timelines, not Q-Day forecasts”. \[57\]

### Direction two: ordinary computers broke three records in ten weeks

The second change needs no quantum computer. The public record for factoring an RSA number stood at 829 bits from February 2020. Nothing moved for six and a half years. Then on 3 September 2026 an engineer at the AI company Cognition factored an 862-bit number, with AI agents writing the code and graphics chips doing the work, for about US\$400,000. Sixteen days later an Anthropic researcher working with Claude factored an 896-bit one. A third fell on 12 November. \[6, 7, 8\]

**Figure: No factoring record for six years, then three in ten weeks**  
Largest RSA challenge numbers factored in public, by size in bits, with the two key sizes that matter for comparison.

![No factoring record for six years, then three in ten weeks](charts/borrowed-locks/factoring-records.png)

*Each extra bit makes the job harder, and the scale is steeply non-linear: Cognition's author estimates a 1,024-bit key at about US\$30 million for a large technology firm and says 2,048 bits “remains roughly a billion times harder than RSA-1024”. Sources: \[8, 6, 7\]*

Both teams said the same two things. Keys of 2,048 bits are not affected. Keys of 1,024 bits are now within reach of anyone with a large fleet of graphics chips, which today means governments, the big cloud firms and the AI laboratories. \[6, 7\] Two further results sharpened the point. A university team forged signatures for a 1,024-bit key held inside a hardware security module, the tamper-proof box banks use to guard keys, without ever extracting the key. \[10\] And Google DeepMind's agents found attacks on 1,024-bit RSA signatures up to 1,600 times faster than the previous best. \[43\]

Banks were told to retire 1,024-bit keys more than a decade ago. The practical question for any institution is whether some are still in service in old equipment: older virtual private networks, legacy certificates, payment terminals, email signing keys. This report has no evidence either way for Trinidad and Tobago. It is the one risk in this section that is live today.

### Direction three: AI started doing original code-breaking

On 28 July Anthropic reported that its Mythos Preview model had found two new attacks largely on its own. One halved the effective key strength of HAWK, a signature scheme that was a candidate for the next round of post-quantum standards; its designers withdrew it the next day. The other sped up the best attack on a weakened version of AES by 200 to 800 times. Each cost about US\$100,000 in computing. Neither affects anything in use, and Anthropic said so. \[9, 7\]

The larger effect so far is on software, not mathematics. OpenSSL is the code library that runs encryption on a large share of the internet's servers. In June it fixed a high-severity flaw found by a researcher working with Claude, and an Anthropic employee was credited with half a dozen more in the same batch. Some of those could expose private keys or let an attacker replace trusted root certificates. It was the library's second high-severity flaw of 2026, against one in all of 2025. \[58\] Spain's central bank drew the link to finance in its spring stability report: flaws of this kind “could potentially be exploited to forge certificates or decrypt private communications”. It also cautioned that the AI companies' claims had not been independently validated and may be partly “commercial positioning”. \[59\]

> #### The rumour, and how much weight to give it
>
> Since October the AI laboratories have published a run of machine-checked proofs of famous open problems in mathematics. None is a code-break. But cryptography was absent from them, and Scott Aaronson, a leading computer scientist at the University of Texas, wrote on 25 November that he is “virtually certain, from multiple reliable sources, that the AI labs are now sitting on one or more bombshells in that area”. Two days later he narrowed it: the result he has specific knowledge of “will not lead to imminent danger for any currently deployed cryptosystems”. About anything worse, he has only “rumors and speculations”. \[60\]
>
> Bruce Schneier, a veteran cryptographer, is sceptical: “Finding vulnerabilities in code, hacking into systems. Those are the worries, not the math.” \[61\] No laboratory, standards body or central bank has said anything.
>
> This report treats it as a risk signal and nothing more. The reason it matters is that a year ago no serious person discussed a purely mathematical break of RSA as a near-term possibility. Now several do, and the Ethereum Foundation cited “AI-driven advances in breaking cryptography” when it announced on 23 November that it will replace its elliptic-curve signatures. \[62\]

| Lock                            | Where a bank uses it                                         | Position on 30 November 2026                                                                       | Status               |
|---------------------------------|--------------------------------------------------------------|----------------------------------------------------------------------------------------------------|----------------------|
| RSA, 1,024-bit                  | Should be nowhere. Survives in old devices and certificates. | Factoring cost put at about US\$30 million; signatures forged through a security module. \[6, 10\] | **Treat as broken.** |
| RSA, 2,048-bit and above        | Certificates, payment-message signatures, software updates.  | Not broken. Falls to a large quantum computer. To be retired after 2030 under US standards. \[11\] | **Holding, dated.**  |
| Elliptic curve, 256-bit         | Most web and app sessions, newer cards, crypto-assets.       | Not broken. Now judged the first to fall to a quantum computer. \[45, 55\]                         | **Holding, dated.**  |
| AES-256, SHA-2                  | The bulk encryption of data, PINs, card cryptograms.         | Not threatened in any practical way, by quantum or by this year's results. \[31, 9\]               | **Sound.**           |
| New standards (ML-KEM, ML-DSA)  | Already in browsers and cloud services; barely in banking.   | No accepted attack on the mathematics. Younger and less tested than RSA. \[63, 3\]                 | **Sound so far.**    |
| The software around all of them | Everywhere.                                                  | AI is finding flaws faster than at any time before. \[58\]                                         | **Weakest point.**   |

*04 · If it continues*

## What happens if these developments carry on, as they probably will

The trends in Section 3 are more likely to continue than to stop. The estimates have fallen every year since 2019, the laboratories have more computing power each quarter, and the models doing the mathematics are improving. The useful questions are what fails first, when, and what it would mean for a country that buys all its locks.

### What fails first is trust, not secrecy

Most discussion of a break is about secrets being read. For a financial system the worse failure is forgery. A broken signature scheme lets an attacker pose as a bank, sign a payment instruction, or issue a software update that every machine accepts as genuine. The world's securities regulators put it this way on 19 November: “A compromised signature could allow someone to impersonate a financial institution or forge a payment or settlement instruction.” \[64\] Google reordered its own programme this year to protect authentication first. \[51\]

A consultancy's description of the end state is blunt: institutions “may no longer be able to determine whether a payment instruction is genuine, whether software can be trusted, whether a counterparty is who it claims to be”. \[65\] There is also no reason to expect a warning. The Bank for International Settlements notes it is “questionable” whether whoever first builds such a machine would announce it. \[31\]

### Secrets recorded today can be opened later

The second problem is already running. Anyone who can copy encrypted traffic today can store it and decrypt it when the means exist. The US President's order of 22 June names the risk of adversaries “collecting United States information now, and decrypting it later”. \[66\] The European Commission says such attacks “are already likely occurring”. \[67\] Europol, looking for proof in October, found “no clear evidence” of it at scale, and rated the risk high for governments and medium to high for companies. \[68\]

What decides exposure is how long a record must stay private. A card number is replaced in a few years. A mortgage file, a pension record or a biometric identity record must stay private for decades. Web traffic is partly protected already, because browsers switched to the new key exchange by default and over two-thirds of traffic through one large network now uses it. \[32\] That progress is mostly borrowed. A September scan found 54% of the top million websites support the new key exchange, but only 22% once sites served through one network, Cloudflare, are removed. \[69\] Bank-to-bank links, private networks and stored archives are not covered by a browser default at all. In a mid-2025 scan, four of 145 banks' own websites supported it. \[70\]

**Figure: Records with long lives are exposed to a break that comes any time in the next generation**  
How long typical financial records must stay confidential if created today, against the range of published estimates for a code-breaking machine. Illustrative lifetimes chosen by the author.

![Records with long lives are exposed to a break that comes any time in the next generation](charts/borrowed-locks/record-lifetimes.png)

*The shaded band runs from the earliest serious estimate (2029, one analyst's worst case for elliptic curves) to the card industry's “not before about 2040”. Lifetimes are typical figures, not Trinidad and Tobago data. Sources for the band: \[55, 54, 34\]*

### Four ways it can go

The odds below are the author's judgment, informed by the surveys and estimates above. They are not a forecast by any of those sources.

| Path                                     | What it looks like                                                                                                         | Author's odds by end-2032 | What it means for Trinidad and Tobago                                                                                                                          |
|------------------------------------------|----------------------------------------------------------------------------------------------------------------------------|---------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Orderly                                  | No public break. Vendors, card schemes and Swift move to the new standards on their own schedules through the early 2030s. | About 55%                 | The country is carried along by its suppliers, late and at a cost it does not control. Anything built locally is left behind unless someone inventories it.    |
| Early quantum break                      | A machine breaks 256-bit elliptic curves around 2029 to 2032, probably unannounced at first, then RSA.                     | About 25%                 | Crypto-assets and anything still on old signatures are exposed first. Institutions that have not migrated lose the ability to prove who they are dealing with. |
| A mathematical surprise                  | AI-assisted research finds a faster attack on RSA, elliptic curves or one of the new schemes, with little notice.          | About 10%                 | The worst case for a country with no inventory, because the fix is an emergency change of algorithm everywhere at once.                                        |
| Slow erosion (certain, and already here) | Old key sizes, old protocol versions and flaws in encryption software are picked off one at a time, increasingly by AI.    | Happening now             | This is the path that hurts first. It needs no breakthrough, only equipment nobody has checked.                                                                |

The first three paths sum to 90%; the remainder covers outcomes the author has not thought of. The fourth runs alongside all of them.

### The rest of the world has set dates

Deadlines hardened this year. The US order requires the most important federal systems to use the new key exchange by the end of 2030 and the new signatures by the end of 2031, with the same 2030 date for federal contractors. \[66\] The US standards body's final guidance, published on 27 October, marks every strength of RSA and elliptic-curve cryptography as deprecated after 2030 and disallowed after 2035. \[11\] Britain's cyber agency wants a full inventory and plan by 2028, the priority systems moved by 2031 and everything by 2035. \[71\] The European Union asks member states to start by the end of 2026 and to protect high-risk uses by the end of 2030. \[67\] Australia's date for stopping the old algorithms is the end of 2030. \[72\]

Finance has softer dates. The G7's finance-sector experts suggest moving the most critical systems in 2030 to 2032. \[73\] Swift aims to have its community on the new standards by 2030. \[36\] Switzerland's supervisor wants every institution to have a roadmap by mid-2027. Singapore's proposed this month that institutions have a plan by the end of 2027, critical systems moved by the end of 2030 and everything by the end of 2034. \[74, 12\] US bank regulators have set no requirement; the Treasury opened a task force in August. \[75\]

**Figure: The binding dates cluster around 2030, not 2035**  
Published deadlines and targets for replacing RSA and elliptic-curve cryptography, by who set them. Filled dots are requirements or formal guidance; open dots are stated aims.

![The binding dates cluster around 2030, not 2035](charts/borrowed-locks/migration-deadlines.png)

*Trinidad and Tobago and the card-standards body are shown without a date because neither has published one. Hover or tap for what each date requires. Sources: \[66, 11, 71, 67, 72, 73, 36, 74, 12, 51, 52, 53, 34\]*

### Finance is behind, almost everywhere

Where supervisors have measured readiness the results are poor. Switzerland surveyed 60 institutions: 72% had neither planned nor started any quantum-safe measure, and 8% had a roadmap. \[74\] Hong Kong scored its banking sector 2.3 out of 10. \[65\] The securities regulators' global survey found “relatively few firms or regulators have reached the point of testing or installing replacements”. \[64\] The technology industry is well ahead of the banks it serves.

**Figure: Browsers and cloud networks have moved; banks mostly have not**  
Share that has adopted post-quantum protection, by measure. Per cent.

![Browsers and cloud networks have moved; banks mostly have not](charts/borrowed-locks/post-quantum-adoption.png)

*These measure different things and are shown together only to contrast the technology industry with finance. Browser and website figures cover key exchange, which protects secrecy; post-quantum certificates, which protect identity, remain “non-existent on the public web”. Dates of measurement run from June 2025 to September 2026 and are given on hover. Sources: \[32, 69, 70, 74\]*

The move is hard for reasons specific to payments. The new signatures are about 38 times larger than the ones they replace, and many card and payment message formats cap the relevant field at 256 bytes. In the one test on a live-like central-bank settlement system, checking a post-quantum signature took about seven and a half times as long. \[76, 35\] The security modules and certificate authorities that banks depend on are among the product types the US government lists as not yet widely available in post-quantum form. \[32\] One specialist's summary applies to every small country: “Your migration timeline is bounded by your slowest vendor, not your fastest regulator.” \[72\]

### What a break would cost

There is one number, and it is thin. A 2023 think-tank model put the indirect cost of a single-day quantum attack on one large US bank's access to the Federal Reserve's payment system at US\$2.0 to 3.3 trillion, or 10% to 17% of US output. Citi repeated it in January 2026. \[77, 78\] This report found no estimate from the IMF, the Financial Stability Board or the Federal Reserve. In crypto-assets, between a quarter and a third of all Bitcoin sits in addresses whose public keys are already visible, depending on who counts. \[78, 79, 80\]

For a small economy the direct loss is not the main issue. The issue is dependence. A UN University brief warns that poorer countries face “significant financial, technical and workforce barriers” to this transition and that the gap could widen existing divides. \[81\] The G7 experts note that smaller institutions have “higher levels of vendor dependency”. \[73\] In the Caribbean this report found one regional consultation that mentions the subject and no statement from any central bank. \[82\] Section 5 looks at what that means for Trinidad and Tobago.

*05 · The exposure*

## How weak is Trinidad and Tobago's position?

The cryptography is not the weak part. Trinidad and Tobago uses the same algorithms as London or Singapore, mostly delivered by the same suppliers. What is weak is the structure those locks sit in and the country's ability to change them. This section sets out what published documents show. It reports no technical flaw in any system, because none is public and none was looked for.

### 1. A great deal rests on very few points

Every retail system, the bond market's cash side, the stock exchange's cash side, government payments and the banks' reserve balances all settle in safe-tt. \[16\] The Central Bank owns it, operates it and is also its overseer. One private company, Infolink, holds every licence for an interbank retail payment system; the Central Bank's register lists no other operator. \[2\] The clearing house used to be part-owned by the Central Bank and moved into Infolink in 2019. \[83, 24\]

| Point of concentration                     | What depends on it                                                                                                                                | What is published about its resilience                                                                                                                                                                                   |
|--------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| safe-tt                                    | Final settlement of everything; TT\$450 billion a year.                                                                                           | An IMF mission in 2022 found recovery tested only by tabletop exercise and a recovery site covering only selected critical services. A failover test was run in 2026; its scope and result are not published. \[14, 22\] |
| Infolink                                   | The clearing house, cheque clearing and LINX: about 78 million transactions a year, including government salaries.                                | Payment-card security certification held since 2021. The only recovery fact on its website is a “warm” backup site commissioned in 2006. \[24, 23\]                                                                      |
| One software supplier                      | The clearing house, cheque clearing and the planned regional cross-border system all run on Montran.                                              | Nothing published. \[16, 22\]                                                                                                                                                                                            |
| The state telecom company, TSTT            | Network links for a state bank and the National Insurance Board; an e-money service; the chosen host for the national identity-checking platform. | An outage in August 2023 took a state bank's online channels and the insurance board down together. Its systems were breached in October 2023. \[84, 85\]                                                                |
| Foreign parent banks' systems              | Two of the four largest banks.                                                                                                                    | Both lost Caribbean banking applications in the global software failure of July 2024. \[86\]                                                                                                                             |
| One overseas supplier for instant payments | The planned national fast-payment system.                                                                                                         | Not yet built. \[22\]                                                                                                                                                                                                    |

Concentration has a benefit: a small number of systems is easier to defend and to upgrade than a sprawl. It only works if those few are demonstrably strong. The public record does not demonstrate it. No availability figure, outage count or incident statistic has been published for safe-tt, the clearing house or LINX for any year.

### 2. The best-documented failure was not an attack

The Central Bank's electronic cheque clearing went live on 6 February 2023. A year later the government's accounts for that year were found to understate revenue by TT\$2.6 billion, later put at TT\$3.38 billion. The Ministry of Finance attributed it to posting errors, including double booking and misplaced decimal points, arising from the new system and the file-transfer platform used to share cheque images. The Central Bank told the ministry a malfunction in the system had caused a processing error. \[15, 87\]

The Auditor General's findings on governance are the important part. There was no contract for the system between the Central Bank and the Treasury, no service-level agreement for the file platform, and the Central Bank “has not issued a report on how the problem was resolved”. In July 2024 the then Governor declined the Auditor General's request to examine the systems. \[15, 88\] Access was granted a year later under a new Governor. An IT audit in November 2025 found “irregularities and deficiencies”, which were sent to the Governor by letter and have not been published. \[27\]

A multi-billion-dollar error in a core system went unnoticed for a year, and independent review was refused, then delayed. That says more about the country's readiness for a subtle failure than any technical detail would.

### 3. Oversight has holes that the authorities have themselves described

- The government securities settlement system is, in the Central Bank's words, “currently not overseen by neither the Central Bank nor the TTSEC”. \[16\]
- The Central Bank says assessments against international standards “revealed” gaps in the retail systems. It has published none of the assessments. \[1\]
- The IMF recommended a national payments law in 2020. A draft went to consultation from March to June 2026 and has not reached Parliament. Until it does, oversight rests on guidelines. \[89, 22\]
- The cybersecurity guideline covers Central Bank licensees. Credit unions, the National Insurance Board and the new state payments company sit outside it. The payments company was not on the Central Bank's register as of November 2025. \[13, 2\]
- The IMF's 2022 mission found one examiner with IT qualifications, working on cyber part-time. A dedicated cyber supervision unit was still a plan in 2026. \[14, 89\]

### 4. Things have gone wrong before

| Date                 | What happened                                                                | Effect on financial services                                                                         |
|----------------------|------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------|
| December 2020        | An undersea cable break and a power failure in Curaçao.                      | Internet degraded across all providers; LINX terminals temporarily shut down. \[90\]                 |
| February 2023 onward | Fault in the new cheque-clearing arrangements.                               | Public revenue misstated by up to TT\$3.38 billion. \[15\]                                           |
| August 2023          | State telecom network outage.                                                | A state bank's online banking and the National Insurance Board went down together. \[84\]            |
| October 2023         | State telecom breached; data on more than 800,000 customers leaked.          | The company is also an e-money issuer and the planned host of the national identity platform. \[85\] |
| December 2023        | Ransomware at the National Insurance Board.                                  | All offices closed for days. \[28\]                                                                  |
| July 2024            | Global failure of a security product.                                        | Two foreign-owned banks' Caribbean applications down. \[86\]                                         |
| October 2025         | A large bank's teller system failed.                                         | Branch service delayed; cause not disclosed. \[91\]                                                  |
| November 2026        | The national identity-checking platform is revealed never to have gone live. | See below. \[17\]                                                                                    |

None of these was a break of cryptography. Most were ordinary failures of shared services. They show how far one fault travels in a system this concentrated.

### 5. The identity layer is fragmented and its flagship has failed

Cryptography proves that a key signed something. It cannot prove who holds the key. That depends on identity checks, and Trinidad and Tobago has four separate tracks: a national electronic identity project funded by European and Latin American development banks, a credentials platform launched in April 2026, a separate Tobago identity card launched in September, and an identity-checking platform for banks and ministries. \[37, 92, 93\] No published document describes a common framework binding them.

The fourth is in dispute. On 18 November the state telecom company wrote to the platform's developer claiming about TT\$12 million. Its letter says the platform “has never been brought into live operation” and that in testing it accepted false, expired and non-government documents and let a person pass using someone else's identification with their own photograph. \[17\] These are one side's allegations. If accurate, the system meant to stop impersonation could not tell one person from another.

At login, the Central Bank's rule asks for a second factor but does not say what kind. The largest bank's published options include a code by text message. \[13, 38\] The first report in this series found that 18 of 33 institutions enforced the basic control against forged email. \[94\]

### 6. Nobody is responsible for changing the locks

This is the finding specific to this report. No Trinidad and Tobago authority, bank or payment operator has published anything on replacing RSA and elliptic-curve cryptography, on keeping an inventory of keys and certificates, or on a timetable. Nothing was found from the central banks of Jamaica, Barbados, the Bahamas or the Eastern Caribbean either. \[82\]

> **Singapore's proposal, November 2026**
>
> #### A regulator setting dates
>
> - Every institution keeps an inventory of “the algorithms, key lengths and protocols in use”.
> - A migration plan by 31 December 2027.
> - Critical systems moved by 31 December 2030; everything by 31 December 2034.
> - The largest banks and the national payment switch submit plans to the regulator by 30 June 2027.
> - New systems must support the new algorithms or be upgradable. \[12\]

> **Trinidad and Tobago, November 2026**
>
> #### No dates and no inventory
>
> - No requirement to list keys, certificates or algorithms.
> - No migration plan, target year or consultation.
> - No mention of the subject in the cybersecurity guideline, the stability report or the draft payments law. \[13, 22, 16\]
> - Timetable set by Swift (2030), the card schemes (no date) and software suppliers (unknown). \[36, 34\]
> - New national systems being procured with no published cryptographic requirements.

The honest counter-argument is that a small country should let its suppliers do this work. Most of it will indeed arrive in software updates. But three things will not. Somebody has to find the old equipment that will never be updated. Somebody has to manage certificates so they do not expire or get copied. And somebody has to write the requirement into contracts for systems being bought now, which will still be running in 2040.

### How hard would it be for an attacker?

This report will not describe how to attack anything. At the level of judgment, three things can be said.

First, nobody would start with the mathematics. As Section 6 shows, this month's attackers took keys, passwords and trusted suppliers' access, and used impersonation. The first report judged the sector not ready for a determined group using current AI tools, and the second found nothing had changed. \[94, 95\] Those judgments stand.

Second, the structure raises the stakes. Because so much runs through so few shared points, a failure at one of them, whether from attack, error or an expired certificate, reaches most of the country's payments. The published history shows such failures happening without any attacker.

Third, the cryptographic exposure is real but mostly later. The live risk today is old equipment and unmanaged keys. The risk in the early 2030s is that the country's suppliers have moved and its own systems, built in the 2020s without the requirement, have not.

### Scorecard: cryptographic resilience

Ratings are the author's judgment from published sources, on a scale of 1 (absent) to 5 (strong). They are separate from the overall readiness score of about 2.0 in the earlier reports.

| Area                                  | Rating  | Basis                                                                                                                           |
|---------------------------------------|---------|---------------------------------------------------------------------------------------------------------------------------------|
| Strength of the locks in everyday use | 3.0     | Chip-and-PIN, universal contactless and global suppliers' web encryption. Text-message codes still allowed at login. \[22, 38\] |
| Knowing which locks are in use        | 1.0     | No inventory required or published.                                                                                             |
| Rules on keys and certificates        | 1.0     | Not mentioned in the guideline. \[13\]                                                                                          |
| Plan to replace vulnerable algorithms | 1.0     | None found.                                                                                                                     |
| Concentration and single points       | 1.5     | One settlement system, one retail operator, one software supplier across three systems. \[2, 16\]                               |
| Evidence of recovery and continuity   | 2.0     | A failover test in 2026, unpublished; earlier testing on paper only. \[22, 14\]                                                 |
| Oversight and law                     | 2.0     | Guidelines without a payments law; one system with no overseer. \[16, 89\]                                                      |
| Identity and authentication           | 1.5     | Four tracks, no common framework, flagship platform never live. \[17\]                                                          |
| Leverage over suppliers               | 2.0     | Small buyer, but several large purchases are still open.                                                                        |
| Supervisory skills                    | 1.5     | A dedicated cyber unit still planned; skills shortage acknowledged. \[89, 22\]                                                  |
| **Average**                           | **1.7** | 16.5 out of 50.                                                                                                                 |

*06 · The defenders*

## What cyber-defence firms said this week about AI attacks

The last week of November produced the first measured numbers on what the industry calls Black October, and a clearer account of how the attacks work. The firms agree on speed and volume. They disagree on how much of it is really AI, and that disagreement is worth as much attention as the headline.

### The responders are full

On 30 November Reuters published a survey of 16 incident-response, technology and insurance firms. Most reported that breaches in October rose by between 30% and 100% against a year earlier or against the rest of 2026. \[18\] Sygnia, a response firm, said it turned away as many victims on one day, 29 October, as it had from January to June. Palo Alto Networks described “an acute capacity crunch across the broader industry”. A ransomware gang was quoted telling a paying victim: “We are too busy currently. Please wait patiently.” \[18\]

**Figure: Most responders reported a jump in October; a few reported none**  
Change in incidents or requests for help in October 2026 as reported by each firm. Per cent. Baselines differ and are given on hover.

![Most responders reported a jump in October; a few reported none](charts/borrowed-locks/responder-volumes.png)

*Self-reported by the firms, with different measures and baselines: some compare with October 2025, some with an average month in 2026, some count calls and others cases. “Threefold” is shown as +200% and “fivefold” as +400%. Reuters did not report how many of these incidents involved AI tools. Sources: \[18, 96, 97\]*

Arctic Wolf's own figures, published on 20 November, break the rise down. Its cases from non-customers were 78% above an average month. Network intrusions rose 96% and ransomware 77%, while email-fraud cases “remained relatively steady”. Financial services was among the five sectors with the most cases. The firm called it “the start of a new normal”. \[96\] NCC Group counted 1,049 ransomware claims in October, up 23% on September after a record quarter. \[98\]

### Old weaknesses, exploited in minutes

Every agency and firm that described the attacks this week said the same thing about them: the techniques are old. Britain's cyber agency wrote on 24 November that it has “seen a marked rise in AI-assisted cyber attacks” since September and that “none of the weaknesses being exploited are new or novel”. What has changed “is how quickly and persistently threat actors can conduct attacks – at low cost”. \[99\] The weaknesses it lists are passwords left in code, misconfigured cloud systems, default logins and poorly protected interfaces between systems.

Microsoft, naming six state-backed and criminal groups on 25 November, said the main tool “does not introduce new attack techniques” but can go from first look to lasting privileged access “in a matter of minutes”. \[100\] Palo Alto's researchers measured the difference inside one intrusion: the human attacker averaged 24 seconds between commands, the AI agent 1.4 seconds, with no typing errors. Another actor ran more than 8,000 commands in twelve days. Their conclusion: “detection and response times must drop to minutes, not hours.” \[19\] Google's threat team reported on 16 November that attackers had, for the first time, automated the whole path from finding a flaw to exploiting it “without a human in the loop”. \[101\]

**Figure: Attack steps are now timed in seconds and minutes; recovery is still timed in weeks**  
Times reported by defence firms in 2026, on a log scale.

![Attack steps are now timed in seconds and minutes; recovery is still timed in weeks](charts/borrowed-locks/attack-speed.png)

*Each figure is one firm's observation or average, not an industry-wide measure. Hover or tap for the source of each. Sources: \[19, 102, 103, 104, 105, 106, 100, 107, 108\]*

### Finance is named first

The FBI's 13 November bulletin lists financial services first among ten targeted sectors and says data on about 67,000 people was taken from South Korean financial institutions. \[109\] Microsoft's follow-up on 29 November describes a criminal group based in Cambodia “going after financial-sector organizations, mostly in Southeast Asia”. \[110\] A non-profit monitoring network found that payment, banking and crypto services drew more than 40% of the requests its decoy systems received from these tools. \[111\]

Two items show how low the bar has become. On 16 November someone using a free coding assistant, a web browser and a standard command-line tool reached what looked like an access key at a large financial firm in under six minutes, at no cost. The key was a decoy, and the firm's defence supplier had flagged the visitor as an AI agent after about 64 seconds. \[103\] And on 30 November researchers described Android malware that imitates 182 banks in 56 countries, records the victim's own face video to pass identity checks, and sends the victim's text messages to an AI model to judge who is wealthy enough to target first. \[112\]

The year's annual reports give the baseline. Financial firms were 14.6% of Mandiant's investigations, second only to technology. IBM puts the average cost of a breach at a financial firm at US\$6.3 million and says one in four malicious breaches now involves AI. \[107, 113\] Australia's central bank said on 30 November that cyberattacks “are being increasingly enabled by developments in AI”. \[114\]

### They are not breaking the locks. They are taking the keys.

This is where the week's reporting meets the rest of this report. None of the attacks described broke any encryption. They stole the keys that encryption depends on. Amazon said AI service keys were being stolen “at industrial scale”. \[115\] One campaign disclosed on 30 November took more than 50,000 credentials from 400 organisations in ten days, including the private keys to crypto wallets. \[20\] In another, attackers who got into 24 firewall-management servers at 22 organisations, financial firms among them, copied the internal certificate-authority files and issued themselves a certificate. \[21\] A certificate authority is what lets an organisation's systems decide which other systems to trust.

The attempts on identity checks are instructive in both directions. Amazon watched AI agents try to pass live face checks at two crypto exchanges using real-time deepfakes; every attempt it recorded was rejected. \[115\] And IBM found that only 34% of organisations have a view of what cryptographic keys and certificates they hold. \[113\] An institution that cannot list its keys cannot tell when one has been copied, and cannot replace them when the algorithms change.

> #### On the encryption rumours, the firms were careful
>
> On 29 November a group of 21 academic and industry cryptographers announced a Cryptography Incident Review Group to assess claimed advances and help organisations respond to “potential breaks in encryption”. The person who announced it works at Anthropic and said it is independent and that his post “should not be taken as any sort of announcement”. Coinbase said it “has seen no specific, actionable information indicating an immediate practical threat to modern cryptography”. \[116\] DigiCert, a large certificate issuer, predicts an “AI-and-quantum RSA research breakthrough” in 2027 under research conditions. \[117\]

### The sceptics

The same Reuters survey carries its own dissent. Rapid7's cases were up 41%, but its vice-president “was wary of the narrative that AI-boosted hackers were overwhelming defenders”, because the number of severe incidents was level. Sophos and Huntress both said October was flat on a year earlier. \[18\] Other cautions from November:

- A Proofpoint researcher called the idea that AI is transforming attacks “marketing nonsense, the data just doesn't back up this assertion”. \[118\]
- Recorded Future could confirm only 103 AI-linked incidents in the year to July 2026, though that window closes before the autumn wave. \[119\]
- SpyCloud said autonomous attacks “have not yet shown up” in the stolen data it recovers, and Fortinet doubts a fully autonomous attack can yet “operate reliably in unfamiliar environments”. \[120, 121\]
- Wiz warned that activity labelled with one tool's name “comes from multiple unrelated operators”, and that some October incidents have not been shown to involve AI agents at all. \[97\]
- The largest loss of the period, at Binance, began with a fake job interview, not an AI attack tool. \[122\]
- US officials said the large technology outages of the autumn came from rushed patching, with “no evidence that malicious cyberattacks had anything to do with” them. \[123\]

The fair reading is that volume and speed have clearly risen, that AI tools are a confirmed part of the cause, and that nobody has measured what share.

### Is defence keeping up?

The firms' own evidence is mixed. On the encouraging side, today's AI attack tools are loud. Palo Alto's team said “every attack that we observed triggered alerts”, and the British agency calls the tools “noisy”, trading stealth for speed. \[19, 99\] Decoys work: Microsoft recommends “honeypots, decoys, tarpits, and fake wins”. \[100\] The share of security teams using AI agents doubled from 36% in May to 74%, though only 30% let them act with much independence. \[124\]

On the other side, finding flaws has outrun fixing them. One analysis of Anthropic's programme for finding flaws in open-source software counted 37,966 claimed finds and 217 fixes. \[125\] Median recovery from ransomware is 20 days. \[108\] And both Google and the British agency expect the noise to fade as the tools mature. \[101, 99\]

| Date   | Who                               | What they said                                                                                                                                                           |
|--------|-----------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 30 Nov | Reuters survey of 16 firms        | Most saw October breaches up 30% to 100%; some responders turned victims away; three saw no rise in serious cases. \[18\]                                                |
| 30 Nov | CloudSEK                          | Two findings: 50,000 credentials taken from 400 organisations in ten days; Android malware imitating 182 banks that records face-check video. \[20, 112\]                |
| 29 Nov | Microsoft                         | A Cambodia-based criminal group is using the main AI attack tool against financial firms in Southeast Asia. \[110\]                                                      |
| 29 Nov | Cryptographers                    | A 21-member review group formed to assess claimed breaks in encryption. No break is confirmed. \[116\]                                                                   |
| 27 Nov | Switzerland's cyber office        | Five AI-assisted attacks, four successful, two of them on critical-infrastructure operators; no major disruption. Patch internet-facing systems within 24 hours. \[126\] |
| 25 Nov | Microsoft                         | Six named groups use the tool; first look to privileged access “in a matter of minutes”. \[100\]                                                                         |
| 25 Nov | Palo Alto Unit 42                 | Agent commands 1.4 seconds apart against a human's 24; response “must drop to minutes”. \[19\]                                                                           |
| 25 Nov | NCC Group                         | 1,049 ransomware claims in October, up 23% on the month. \[98\]                                                                                                          |
| 25 Nov | GreyNoise                         | 24 firewall-management servers breached at 22 organisations; certificate-authority files taken. AI use is suspected, not proven. \[21\]                                  |
| 24 Nov | UK National Cyber Security Centre | “Marked rise” since September; nothing novel in the weaknesses; discovery to exploitation “in minutes”. \[99\]                                                           |
| 24 Nov | UK Financial Conduct Authority    | Issued guidance to financial firms on the risks of AI agents. \[127\]                                                                                                    |
| 23 Nov | Wiz                               | “Explosive growth in successful agentic attacks”; requests for help tripled; twenty more vendor incidents in three weeks. \[97\]                                         |
| 20 Nov | Arctic Wolf                       | Busiest month on record: cases up 78%, network intrusions up 96%. \[96\]                                                                                                 |

### What they expect next

Predictions for 2027 published this month lean one way. Google's threat team, as reported, expects “sophisticated, fully autonomous agentic attacks to emerge in the next three to six months”. \[128\] Symantec's researcher says the average time from a flaw being disclosed to its being exploited fell from a week in 2025 to a day in 2026 and estimates one minute in 2027, concluding that firms “can't patch their way out of AI”. \[129\] Britain's cyber chief says AI-powered malware is “highly likely” to be used against the country's critical infrastructure by 2028. \[130\] The cautious voices, Fortinet and SpyCloud, expect ordinary attacks running faster to do most of the damage. \[121, 120\]

For Trinidad and Tobago the practical message of the week is the British agency's closing question: “If you were to assume everything you have connected to the internet is vulnerable, how would this change your approach to security?” \[99\]

*07 · Actions*

## What to do

None of this needs a breakthrough or a large budget. Most of it is knowing what you have and writing the right sentence into contracts before they are signed. The actions are ordered by how soon they pay off.

1.  **Find and retire the old locks now.** The Central Bank should ask every licensee and payment operator to confirm within 90 days that no 1,024-bit RSA key and no retired protocol version remains in service on anything that faces the internet or carries payment instructions, and to give a date for the rest. This is the only risk in this report that is live today. \[6, 10, 68\]
2.  **Require a cryptographic inventory.** Every licensee and operator should hold a list of the algorithms, key lengths, certificates, expiry dates, security modules and suppliers it depends on. Singapore, Canada and Switzerland all start here. \[12, 74\] Ask safe-tt, Infolink and the two systemically important banks for theirs by 31 March 2027 and everyone else by 30 September 2027.
3.  **Manage certificates as a payment-system risk.** Automated expiry monitoring and renewal for every operator, reported to the Central Bank. One expired certificate cost the Eastern Caribbean eight weeks. \[41\] One stolen certificate authority lets an attacker be trusted as anyone. \[21\]
4.  **Write the requirement into every contract still open.** The instant-payment system, the national electronic identity, the government data centre, the new passport system and the government accounting system are all being bought or built now. \[22, 131\] Each contract should require support for the published post-quantum standards, or a costed upgrade path, and the ability to swap algorithms without replacing the system. This is the cheapest action on the list and it expires when the contracts are signed.
5.  **Ask the suppliers for their dates and publish the answers.** Swift, the card schemes, the clearing-house software supplier, the settlement system's supplier, the core-banking vendors and the makers of the security modules. The country's timetable is the slowest of these. \[72\] Ask jointly with the other central banks in the regional payment project, which share suppliers. \[22\]
6.  **Set a national timetable.** Borrow one: a plan from every institution by the end of 2027, the settlement and retail systems moved by 2030 to 2031, everything by 2035. \[12, 73, 11\] A date that slips is more useful than no date.
7.  **Close the gaps the authorities have already named.** Put the government securities system under formal oversight. Publish the assessments of the payment systems against international standards, the result of the 2026 failover test, and yearly availability and incident figures. Sign a service agreement for the file platform. Pass the payments law. \[16, 1, 15\]
8.  **Protect the keys, because that is what is being stolen this month.** Login methods that cannot be phished for staff and administrators, and a date for moving customers off text-message codes. Secrets kept out of code and in managed stores. Decoy keys and systems, which caught an intruder in 64 seconds in one case this month. Internet-facing systems patched within 24 hours, as Switzerland now advises. \[99, 100, 103, 126\]

> #### What this would cost
>
> This report has no local cost figures. The first three actions are staff time and a circular. The fourth is drafting. The expensive part, replacing equipment that cannot be upgraded, cannot be estimated until the inventory exists, which is the argument for starting with it. Citi's comparison is that the global bill may exceed the year-2000 fix, which cost US\$300 to 600 billion at the time. \[78\]

*08 · Method*

## Sources, method and limits

This report uses published documents only, read on 30 November 2026. Three research passes were run by AI research agents under the author's direction: one on cryptography and quantum computing, one on statements by defence firms, one on Trinidad and Tobago's financial infrastructure. The author then checked the most consequential claims against their original pages. No system was scanned, probed or tested at any point.

**What rests on secondary sources.** Several official documents could not be opened directly because the sites refused automated access. Where that happened the report cites the summary it did read and says so in the source list. This applies to Switzerland's and the card-standards body's papers, the securities regulators' report, the detailed performance figures from the BIS settlement test, Europol's findings and parts of the US standards guidance, all read through a specialist site, PostQuantum.com, which is run by a consultant who sells advice in this field. The Reuters survey was read on a syndicating site. IMF documents were read through a text rendering, so IMF findings are paraphrased here and not quoted.

**What is rumour.** The suggestion that AI laboratories hold undisclosed code-breaking results rests on one academic's blog and press reports of the same. It is presented as a rumour. The reported machine-checked proofs of open mathematical problems were not examined for this report.

**What is vendor-supplied.** The lowest quantum estimates come from companies building the hardware. Incident statistics come from firms that sell incident response. Both have an interest in the numbers.

**What could not be found.** The current supplier of safe-tt; any published assessment of the payment systems against international standards; any availability or incident figures for the core systems; the Auditor General's IT-audit findings; where backup sites are and how they are tested; the banks' core software; and any Trinidad and Tobago statement on post-quantum cryptography. Absence from the public record is not proof of absence in practice. Institutions may be doing work they have not published.

**Conflicts in the sources.** A vendor's blog describes the state payments company as running a live instant-payment system; the Central Bank's November stability report says the system is still being implemented, and this report follows the Central Bank. The IMF's 2026 report gives a much larger figure for financial-system assets than the Central Bank does; this report uses the Central Bank's. The count of exposed Bitcoin ranges from 25% to 34% by source.

| Calculation                        | How it was done                                                                                                                                                                                                                                 |
|------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Settlement as a multiple of GDP    | TT\$450 billion settled in safe-tt (fiscal 2024/25) ÷ GDP of about TT\$174 to 181 billion = 2.5 to 2.6. GDP is implied by the Central Bank's statement that TT\$378.7 billion of financial assets is 217.1% of GDP.                             |
| Fall in the RSA-2048 estimate      | 20,000,000 qubits (2019) ÷ 22,593 (October 2026) = 885, rounded to 900. The two figures assume different kinds of qubit.                                                                                                                        |
| Factoring records                  | 829 bits (February 2020); 862 bits (3 September 2026); 896 bits (19 September 2026); 895 bits (12 November 2026). Three numbers factored in 70 days.                                                                                            |
| Reported changes at response firms | “Threefold” plotted as +200%, “fivefold” as +400%, “more than double” as +100%. Baselines differ by firm.                                                                                                                                       |
| Signature size                     | 2,420 bytes (ML-DSA-44) ÷ 64 bytes (elliptic-curve signature) = 38.                                                                                                                                                                             |
| Signature checking time            | 209.9 milliseconds ÷ 28.1 milliseconds = 7.5, from the BIS test as reported.                                                                                                                                                                    |
| Scorecard                          | Sum of ten ratings = 16.5; ÷ 10 = 1.65, shown as 1.7.                                                                                                                                                                                           |
| Scenario odds                      | The author's judgment. Reference points: a 28% to 49% chance of a machine that breaks RSA-2048 within ten years (specialist survey); “most likely 2032” for elliptic curves (one analyst house); about one in six by 2035 (one academic model). |

### Sources

1.  Central Bank of Trinidad and Tobago, Annual Report 2025. [papers.ttparliament.org](https://papers.ttparliament.org/wp-content/uploads/2026/04/CBTT-Annual-Report-2025.pdf)
2.  Central Bank of Trinidad and Tobago, List of Approved E-Money Issuers, Payment Service Providers and Payment System Operators as at 7 November 2025. [central-bank.org.tt](https://www.central-bank.org.tt/cbtt_storage/2025/12/list-of-approved-psps-emis-and-psos-as-at-07nov-2025-december-2025.pdf)
3.  The Quantum Insider, guest post, “The Encryption Upgrade Needs a Backup Plan”, 27 November 2026. [thequantuminsider.com](https://thequantuminsider.com/2026/11/27/encryption-upgrade-needs-backup-plan/)
4.  Gidney, C. (Google Quantum AI), “How to factor 2048 bit RSA integers with less than a million noisy qubits”, arXiv:2505.15917, 21 May 2025. [arxiv.org](https://arxiv.org/abs/2505.15917)
5.  Alice & Bob, “Shor's algorithm compiled on cat qubits: 22 593 qubits for RSA-2048 in 3.14 days”, IACR ePrint 2026/2665, 29 October 2026. [eprint.iacr.org](https://eprint.iacr.org/2026/2665)
6.  Lu, E. (Cognition), “Factoring RSA-260”, 3 September 2026. [cognition.com](https://cognition.com/blog/factoring-rsa-260)
7.  PostQuantum.com, “RSA-896 factored with Claude on GPUs”, September 2026; and its survey of post-quantum readiness in payments. [postquantum.com](https://postquantum.com/security-pqc/rsa-896-factored-claude-gpus/)
8.  Wikipedia, “RSA Factoring Challenge”, table of factored numbers, read 30 November 2026. [en.wikipedia.org](https://en.wikipedia.org/wiki/RSA_Factoring_Challenge)
9.  Anthropic Frontier Red Team, “Discovering cryptographic weaknesses”, 28 July 2026. [anthropic.com](https://www.anthropic.com/research/discovering-cryptographic-weaknesses)
10. Shea, Haller, Suhl, Heninger and Thomé, “Forging 1024-bit RSA signatures in nearly SNFS time”, IACR ePrint 2026/2131, September 2026. [eprint.iacr.org](https://eprint.iacr.org/2026/2131)
11. NIST IR 8547, “Transition to Post-Quantum Cryptography Standards”, final, 27 October 2026; detail (as summarised by PostQuantum.com). [csrc.nist.gov](https://csrc.nist.gov/pubs/ir/8547/final)
12. Monetary Authority of Singapore, Consultation Paper P019-2026, “Quantum-Safe Migration Guidance and Timelines for the Financial Sector”, November 2026. [mas.gov.sg](https://www.mas.gov.sg/-/media/mas-media-library/publications/consultations/trpd/2026/p019-2026-november-2026-consultation-paper-on-quantumsafe-migration-guidance-and-timelines-for-the-f.pdf)
13. Central Bank of Trinidad and Tobago, Cybersecurity Best Practices Guideline, 15 September 2023 (keyword counts by this report's research). [central-bank.org.tt](https://www.central-bank.org.tt/cbtt_storage/pdf/cybersecurity-best-practices-guideline-09132023.pdf)
14. International Monetary Fund, Trinidad and Tobago: Technical Assistance Report, “Strengthening Cybersecurity in Financial Institutions”, May 2023 (read in the IMF's text rendering). [imf.org](https://www.imf.org/en/publications/cr/issues/2023/05/08/trinidad-and-tobago-technical-assistance-report-strengthening-cybersecurity-in-financial-533191)
15. Auditor General of Trinidad and Tobago, Special Report on the Public Accounts for the Financial Year 2023, September 2024. [auditorgeneral.gov.tt](https://auditorgeneral.gov.tt/sites/default/files/AGD%20Special%20Report%202024.pdf)
16. Central Bank of Trinidad and Tobago, Policy Proposals for the Draft Payment Systems and Services Bill, revised May 2024, republished March 2026. [central-bank.org.tt](https://www.central-bank.org.tt/cbtt_storage/2026/03/revised-ppd-for-the-draft-payment-systems-and-services-bill-march-2026.pdf)
17. Trinidad Express, “TSTT goes after \$12 million”, 18 November 2026. [trinidadexpress.com](https://trinidadexpress.com/news/local/tstt-goes-after-12-million/article_35931c55-f2fd-495e-835c-3f304d40b495.html)
18. Reuters, “Overwhelmed Cyber Firms Turn Away Hack Victims as AI-Powered Attacks Surge”, 30 November 2026 (read on Insurance Journal). [insurancejournal.com](https://www.insurancejournal.com/news/international/2026/11/30/893893.htm)
19. Palo Alto Networks Unit 42, “The AI Threat Horizon”, 25 November 2026. [unit42.paloaltonetworks.com](https://unit42.paloaltonetworks.com/ai-threat-horizon/)
20. BleepingComputer, “AI-powered React2Keys campaign steals secrets from 400 organizations” (CloudSEK), 30 November 2026. [bleepingcomputer.com](https://www.bleepingcomputer.com/news/security/ai-powered-react2keys-campaign-steals-secrets-from-400-organizations/)
21. The Hacker News, “Hackers Compromise 24 Check Point Management Servers in Suspected AI-Driven Attack Campaign” (GreyNoise), 25 November 2026. [thehackernews.com](https://thehackernews.com/2026/11/hackers-compromise-24-check-point.html)
22. Central Bank of Trinidad and Tobago, Financial Stability Report 2025, November 2026. [central-bank.org.tt](https://www.central-bank.org.tt/wp-content/uploads/2026/11/financial-stability-report-2025-november-11-2026.pdf)
23. Infolink Services Limited, “About Us”, read 30 November 2026. [infolink.co.tt](https://infolink.co.tt/about-us/)
24. TechNewsTT / Newsday, “InfoLink prepares for its next three decades”, November 2025. [technewstt.com](https://technewstt.com/infolink-the-next-three-decades/)
25. ATM Marketplace, “Infolink implements ATM switch in Caribbean”, 28 November 2006. [atmmarketplace.com](https://www.atmmarketplace.com/news/infolink-implements-atm-switch-in-caribbean/)
26. Percival Software, client list, read 30 November 2026. [percival.co.uk](https://www.percival.co.uk/?p=67)
27. Auditor General of Trinidad and Tobago, Report on the Public Accounts 2025, laid 24 April 2026. [papers.ttparliament.org](https://papers.ttparliament.org/wp-content/uploads/2026/04/Auditor-Generals-Report-2025-including-Volumes.pdf)
28. The Record, “Trinidad and Tobago government agency hit with post-Christmas cyberattack”, 27 December 2023. [therecord.media](https://therecord.media/trinidad-and-tobago-government-agency-hit-with-post-christmas-cyberattack)
29. Trinidad Guardian, “Bus tickets, pension payments set to go digital”, April 2026. [guardian.co.tt](https://guardian.co.tt/business/bus-tickets-pension-payments-set-to-go-digital-6.2.2570300.47a76b449a)
30. Central Bank of Trinidad and Tobago, news release on the 100th Payments System Council meeting, 3 December 2025. [central-bank.org.tt](https://www.central-bank.org.tt/cbtt_storage/2025/12/Latest-News-Central-Bank-Hosts-100th-Payments-System-Council-Meeting.pdf)
31. Bank for International Settlements, BIS Papers No 158, “Quantum-readiness for the financial system: a roadmap”, 7 July 2025. [bis.org](https://www.bis.org/publ/bppdf/bispap158.htm)
32. Cloudflare, commentary on the US post-quantum executive order, June 2026. [blog.cloudflare.com](https://blog.cloudflare.com/post-quantum-eo-2026)
33. EMVCo, “Quantum computing and EMV chip: what's the threat?”, 3 June 2025. [emvco.com](https://www.emvco.com/knowledge-hub/quantum-computing-and-emv-chip-whats-the-threat/)
34. EMVCo, “Update on Quantum Computing and EMV Chip Cryptography”, 24 August 2026 (as summarised by PostQuantum.com). [postquantum.com](https://postquantum.com/security-pqc/emvco-quantum-position-paper/)
35. BIS Innovation Hub, Project Leap phase 2 report, 11 December 2025; performance figures as read by PostQuantum.com. [bis.org](https://www.bis.org/publ/othp107.htm)
36. BDO, summary of Swift's Customer Security Programme v2026. [bdo.be](https://www.bdo.be/en-gb/insights/articles/2026/swift-customer-security-programme-v2026)
37. Biometric Update, “Trinidad and Tobago launches digital credentials platform in DPI push”, 27 April 2026. [biometricupdate.com](https://www.biometricupdate.com/202604/trinidad-and-tobago-launches-digital-credentials-platform-in-dpi-push)
38. Republic Bank, RepublicOnline upgrade FAQ, read 30 November 2026. [republiconline.republictt.com](https://republiconline.republictt.com/ib-upgrade)
39. Central Bank of Trinidad and Tobago, “Improving the Payment System in Trinidad and Tobago”, presentation, 2021. [central-bank.org.tt](https://www.central-bank.org.tt/cbtt_storage/pdf/improving-payment-system-trinidad-tobago-presentation.pdf)
40. Eastern Caribbean Central Bank, “Region-wide service interruption of DCash platform”, 14 January 2022. [eccb-centralbank.org](https://www.eccb-centralbank.org/news/region-wide-service-interruption-of-dcash-platform)
41. The Voice (St Lucia), “DCash service to resume next week”, 5 March 2022. [thevoiceslu.com](https://thevoiceslu.com/2022/03/dcash-service-to-resume-next-week/)
42. Global Finance, “Caribbean Central Banks Ditch CBDCs for Fast Payment Systems”, 1 October 2026. [gfmag.com](https://gfmag.com/banking/caribbean-central-banks-cbdc-fast-payment-systems/)
43. Interesting Engineering, “Google DeepMind agents expose older encryption flaws”, 6 November 2026. [interestingengineering.com](https://interestingengineering.com/ai-robotics/google-deepmind-agents-expose-older-encryption-flaws)
44. Iceberg Quantum, “The Pinnacle Architecture”, arXiv:2602.11457, 12 February 2026. [arxiv.org](https://arxiv.org/abs/2602.11457)
45. Google Research, “Safeguarding cryptocurrency by disclosing quantum vulnerabilities responsibly”, 31 March 2026. [research.google](https://research.google/blog/safeguarding-cryptocurrency-by-disclosing-quantum-vulnerabilities-responsibly/)
46. Caltech and Oratomic, “Shor's algorithm is possible with as few as 10,000 reconfigurable atomic qubits”, arXiv:2603.28627, 30 March 2026. [arxiv.org](https://arxiv.org/abs/2603.28627)
47. PostQuantum.com, note on Iceberg Quantum's “Pinnacle 1.2” update of 22 October 2026. [postquantum.com](https://postquantum.com/quantum-research/pinnacle-architecture-break-rsa-2048-critical/)
48. The Quantum Insider, “Q-Day Just Got Closer: Three Papers in Three Months Are Rewriting the Quantum Threat Timeline”, 31 March 2026. [thequantuminsider.com](https://thequantuminsider.com/2026/03/31/q-day-just-got-closer-three-papers-in-three-months-are-rewriting-the-quantum-threat-timeline/)
49. Decrypt, “Bitcoin quantum threat: IBM claims ‘trusted quantum advantage’”, 30 July 2026. [decrypt.co](https://decrypt.co/374753/bitcoin-quantum-threat-ibm-claims-trusted-quantum-advantage)
50. Quantinuum, press release on Helios logical error rates, 19 October 2026 (via The Quantum Insider). [thequantuminsider.com](https://thequantuminsider.com/2026/10/19/quantinuum-reports-a-10x-reduction-in-logical-error-rate-on-helios/)
51. Google, post-quantum cryptography migration timeline, 25 March 2026. [blog.google](https://blog.google/innovation-and-ai/technology/safety-security/cryptography-migration-timeline/)
52. Cloudflare, “Post-quantum roadmap”, 7 April 2026. [blog.cloudflare.com](https://blog.cloudflare.com/post-quantum-roadmap)
53. Microsoft Security, “Microsoft advances quantum-safe security as the risk timeline shifts”, 30 June 2026. [microsoft.com](https://www.microsoft.com/en-us/security/blog/2026/06/30/microsoft-advances-quantum-safe-security-as-the-risk-timeline-shifts)
54. Global Risk Institute and evolutionQ, “Quantum Threat Timeline Report 2025”, published 9 March 2026; detail via PostQuantum.com, 5 April 2026. [globalriskinstitute.org](https://globalriskinstitute.org/publication/quantum-threat-timeline-report-2025b/)
55. Global Quantum Intelligence, “Q-Day: accelerated timeline across wider attack surface”, Quantum Computing Report, 25 April 2026. [quantumcomputingreport.com](https://quantumcomputingreport.com/q-day-accelerated-timeline-across-wider-attack-surface-executive-summary/)
56. Gershteyn and Alber, “Quantum Horizon”, arXiv:2606.14484, 12 June 2026 (preprint). [arxiv.org](https://arxiv.org/abs/2606.14484)
57. HSBC, “Increasing focus on quantum timelines demands a disciplined response”, 27 August 2026. [hsbc.com](https://www.hsbc.com/news-and-views/views/hsbc-views/increasing-focus-on-quantum-timelines-demands-a-disciplined-response)
58. SecurityWeek, “OpenSSL Patches High-Severity Vulnerability Found With AI”, 9 June 2026. [securityweek.com](https://www.securityweek.com/openssl-patches-high-severity-vulnerability-found-with-ai/)
59. Banco de España, Financial Stability Report, Spring 2026, Box 5.3. [bde.es](https://www.bde.es/f/webbe/Secciones/Publicaciones/InformesBoletinesRevistas/InformesEstabilidadFinancera/26/FSR_2026_1_Box5_3.pdf)
60. Aaronson, S., Shtetl-Optimized blog, posts of 25 and 27 November 2026. [scottaaronson.blog](https://scottaaronson.blog/)
61. Defense One, “Add post-AI encryption to your to-do list”, 21 October 2026. [defenseone.com](https://www.defenseone.com/technology/2026/10/add-post-ai-encryption-your-do-list/416722/)
62. The Quantum Insider, report on the Ethereum Foundation's move to hash-based signatures, 27 November 2026. [thequantuminsider.com](https://thequantuminsider.com/2026/11/27/ethereum-shift-hash-based-signatures-post-quantum-security/)
63. NIST, Post-Quantum Cryptography project page (FIPS 203, 204 and 205 published 13 August 2024; HQC selected 11 March 2025). [csrc.nist.gov](https://csrc.nist.gov/projects/post-quantum-cryptography)
64. IOSCO, “Implications of Quantum Computing on Financial Markets”, 19 November 2026 (as reported by The Quantum Insider). [thequantuminsider.com](https://thequantuminsider.com/2026/11/19/securities-regulators-warn-that-slow-progress-on-quantum-security-is-a-mistake/)
65. Oliver Wyman, “Quantum readiness is a financial-system risk”, November 2026 (reports the Hong Kong Monetary Authority's Quantum Preparedness Index). [oliverwyman.com](https://www.oliverwyman.com/our-expertise/insights/2026/nov/quantum-readiness-financial-system-risk.html)
66. The White House, Executive Order 14412, “Securing the Nation Against Advanced Cryptographic Attacks”, 22 June 2026. [whitehouse.gov](https://www.whitehouse.gov/presidential-actions/2026/06/securing-the-nation-against-advanced-cryptographic-attacks/)
67. European Commission, post-quantum cryptography policy page, read 30 November 2026. [digital-strategy.ec.europa.eu](https://digital-strategy.ec.europa.eu/en/policies/post-quantum-cryptography)
68. Europol, “Harvest Now, Decrypt Later”, 7 October 2026 (as summarised by PostQuantum.com). [postquantum.com](https://postquantum.com/security-pqc/europol-quantum-reports-crypto-hndl/)
69. F5 Labs, “2026 State of PQC on the Web”, 22 September 2026. [f5.com](https://www.f5.com/labs/articles/2026-state-of-pqc-on-the-web)
70. F5 Labs, “The 2025 State of Post-Quantum Cryptography (PQC) on the Web”, 26 June 2025. [f5.com](https://www.f5.com/labs/articles/the-state-of-pqc-on-the-web)
71. UK National Cyber Security Centre, “Timelines for migration to post-quantum cryptography”, March 2025 (2026 copy). [ncsc.gov.uk](https://www.ncsc.gov.uk/sites/default/files/2026-08/Timelines-for-migration-to-post-quantum-cryptography.pdf)
72. PostQuantum.com, “PQC timeline compression”, 24 May 2026, updated 10 October 2026. [postquantum.com](https://postquantum.com/post-quantum/pqc-timeline-compression/)
73. G7 Cyber Expert Group, “Advancing a Coordinated Roadmap for the Transition to Post-Quantum Cryptography in the Financial Sector”, January 2026. [home.treasury.gov](https://home.treasury.gov/system/files/136/G7-CEG-Quantum-Roadmap.pdf)
74. FINMA (Switzerland), Guidance 05/2026, 9 July 2026 (as summarised by PostQuantum.com). [postquantum.com](https://postquantum.com/security-pqc/finma-quantum-guidance/)
75. BankInfoSecurity, “Treasury Launches Quantum Task Force for Financial Sector”, August 2026. [bankinfosecurity.com](https://www.bankinfosecurity.com/treasury-launches-quantum-task-force-for-financial-sector-a-32689)
76. PostQuantum.com, “Payments and post-quantum cryptography”, 2026. [postquantum.com](https://postquantum.com/post-quantum/payments-quantum-pqc/)
77. Hudson Institute, “Prosperity at Risk: The Quantum Computer Threat to the US Financial System”, April 2023. [hudson.org](https://www.hudson.org/prosperity-risk-quantum-computer-threat-us-financial-system)
78. Citi Institute, “Quantum Threat: The Trillion-Dollar Security Race Is On”, January 2026. [citigroup.com](https://www.citigroup.com/rcs/citigpa/storage/public/Citi_Institute_Quantum_Threat.pdf)
79. Decrypt, “New Bitcoin Proposal Would Freeze Coins to Counter Quantum Threat”, 15 April 2026. [decrypt.co](https://decrypt.co/364450/new-bitcoin-proposal-would-freeze-coins-to-counter-quantum-threat)
80. Decrypt, report on the European supervisory authorities' autumn 2026 risk assessment, 24 September 2026. [decrypt.co](https://decrypt.co/379167)
81. United Nations University, “International Inequality and Post-Quantum Cryptography”, policy brief, 2026. [unu.edu](https://unu.edu/cpr/policy-brief/international-inequality-and-post-quantum-cryptography)
82. Caribbean Telecommunications Union, “CIGPF Consultations Summary Report”, August 2026. [ctu.int](https://ctu.int/wp-content/uploads/2026/08/CIGPF-Consultations-Summary-Report.pdf)
83. Central Bank of Trinidad and Tobago, “The Payments System in Trinidad and Tobago”, booklet. [central-bank.org.tt](https://www.central-bank.org.tt/wp-content/uploads/2024/08/The-Payments-System-In-Trinidad-Tobago.pdf)
84. Stabroek News / Trinidad Express, “Trinidad telecoms outage affects thousands”, 10 August 2023. [stabroeknews.com](https://stabroeknews.com/2023/08/10/news/regional/trinidad/trinidad-telecoms-outage-affects-thousands)
85. Global Voices Advox, “Trinidad & Tobago's state telecommunications provider is hacked”, 8 November 2023. [advox.globalvoices.org](https://advox.globalvoices.org/2023/11/08/trinidad-tobagos-state-telecommunications-provider-is-hacked-raising-questions-about-data-protection-laws/)
86. Trinidad Guardian, “T&T impacted by global glitch”, 20 July 2024. [guardian.co.tt](https://www.guardian.co.tt/news/tt-impacted-by-global-glitch-6.2.2056153.73d4311d76)
87. Trinidad Guardian, “Imbert: Electronic cheque clearing system led to \$2.6B error”, 29 April 2024. [guardian.co.tt](https://www.guardian.co.tt/news/imbert-electronic-cheque-clearing-system-led-to-26b-error-6.2.1988452.7eca9f200c)
88. Trinidad Guardian, “Ramdass report cites inability to review CBTT data”, 10 September 2024. [guardian.co.tt](https://www.guardian.co.tt/news/ramdass-report-cites-inability-to-review-cbtt-data-6.2.2103644.7ccb358eef)
89. International Monetary Fund, Trinidad and Tobago: 2026 Article IV Consultation, Country Report 26/120, June 2026; and Financial System Stability Assessment, Country Report 20/291, 2020 (read in the IMF's text rendering). [imf.org](https://www.imf.org/-/media/files/publications/cr/2026/english/1ttoea2026001.pdf)
90. Trinidad Guardian, “Nationwide power outage in Curaçao hits T&T's internet”, 8 December 2020. [guardian.co.tt](https://www.guardian.co.tt/news/nationwide-power-outage-in-curacao-hits-tts-internet-6.2.1260581.44f0fc9bcc)
91. Trinidad Guardian, “Republic Bank experiencing technical challenges”, 1 October 2025. [guardian.co.tt](https://guardian.co.tt/news/republic-bank-experiencing-technical-challenges-6.2.2414295.619d637228)
92. Biometric Update, “Tobago launches sub-national digital ID for public service access”, 4 September 2026. [biometricupdate.com](https://www.biometricupdate.com/202609/tobago-launches-sub-national-digital-id-for-public-service-access)
93. Trinidad Guardian, “UTC, TSTT and National Payment Company set up national eKYC platform”, 23 October 2025. [guardian.co.tt](https://www.guardian.co.tt/business/utc-tstt-and-national-payment-company-set-up-national-ekyc-platform-6.2.2430611.6291c0095c)
94. Bideshi, S. D., “Ready for machine-speed attackers?”, 28–30 October 2026 (first report in this series). [github.com](https://github.com/WeUpFR/Economic-Reports/blob/claude/gifted-tesla-5c581m/Trinidad_Financial_Sector_AI_Cyber_Readiness_2026-10-28.md)
95. Bideshi, S. D., “Four Weeks Later”, second edition, 27 November 2026 (second report in this series). [github.com](https://github.com/WeUpFR/Economic-Reports/blob/claude/inspiring-sagan-e017tz/Four_Weeks_Later_AI_Cyber_Follow_Up_2026-11-27.md)
96. Arctic Wolf, “Incident Response at Machine Speed: What Black October's Record Case Volume Reveals”, 20 November 2026. [arcticwolf.com](https://arcticwolf.com/resources/blog/incident-response-at-machine-speed-what-black-octobers-record-case-volume-reveals-about-todays-threat-landscape/)
97. Wiz Research, “Agentic Attacks: In The Wild”, 23 November 2026. [wiz.io](https://www.wiz.io/blog/agentic-attacks-artex-offensive-ai-frameworks)
98. Infosecurity Magazine, “Ransomware Attacks Surge 23% in October Following Record Quarter” (NCC Group), 25 November 2026. [infosecurity-magazine.com](https://www.infosecurity-magazine.com/news/ransomware-surge-october-record/)
99. UK National Cyber Security Centre, “Familiar weaknesses, exploited faster: defending against agentic cyber attacks”, 24 November 2026. [ncsc.gov.uk](https://www.ncsc.gov.uk/blogs/familiar-weaknesses-exploited-faster-defending-against-agentic-cyber-attacks)
100. Microsoft Threat Intelligence, “What defenders need to know about ARTEX, the agentic AI framework threat actors abuse”, 25 November 2026. [microsoft.com](https://www.microsoft.com/en-us/security/blog/2026/11/25/what-defenders-need-to-know-artex-agentic-ai-framework-threat-actors-abuse/)
101. Google Threat Intelligence Group, “AI Threat Tracker: Agentic Threat Activity Crosses a Significant Threshold”, 16 November 2026. [cloud.google.com](https://cloud.google.com/blog/topics/threat-intelligence/agentic-threat-activity-crosses-a-significant-threshold)
102. Cisco Talos, “The Great Escape: Tradecraft insights from an agentic swarm”, 25 November 2026. [blog.talosintelligence.com](https://blog.talosintelligence.com/the-great-escape-tradecraft-insights-from-an-agentic-swarm/)
103. The Register, “An AI coding agent, a browser, and a Mac tool found a financial firm's access key in under 6 minutes”, 24 November 2026. [theregister.com](https://www.theregister.com/security/2026/11/24/an-ai-coding-agent-a-browser-and-a-mac-tool-found-a-financial-firms-access-key-in-under-6-minutes/5311922)
104. The Hacker News, report on AI agents exploiting a MONAI Label flaw in about 11 minutes, 24 November 2026. [thehackernews.com](https://thehackernews.com/2026/11/hackers-exploit-n-able-mailassure-flaw.html)
105. CrowdStrike, 2026 Global Threat Report, press release, 24 February 2026. [crowdstrike.com](https://www.crowdstrike.com/en-us/press-releases/2026-crowdstrike-global-threat-report/)
106. Palo Alto Networks Unit 42, Global Incident Response Report 2026, 17 February 2026. [paloaltonetworks.com](https://www.paloaltonetworks.com/blog/2026/02/unit-42-global-ir-report/)
107. Mandiant (Google), M-Trends 2026, 23 March 2026. [cloud.google.com](https://cloud.google.com/blog/topics/threat-intelligence/m-trends-2026)
108. Infosecurity Magazine, report on Rubrik Zero Labs' ransomware recovery study, 20 November 2026. [infosecurity-magazine.com](https://www.infosecurity-magazine.com/news/ransomware-recovery-20-days/)
109. FBI, FLASH-20261113-001, “Threat Overview of ARTEX Autonomous Penetration Testing Framework”, 13 November 2026. [ic3.gov](https://www.ic3.gov/csa/2026/261113.pdf)
110. Microsoft, “Defending against ARTEX with Microsoft Perception”, 29 November 2026. [microsoft.com](https://www.microsoft.com/en-us/security/blog/2026/11/29/defending-against-artex-with-microsoft-perception/)
111. Shadowserver Foundation, “Agentic AI Attack Frameworks in the Wild: What Our Scans and Honeypots Show”, November 2026. [shadowserver.org](https://www.shadowserver.org/news/agentic-ai-attack-frameworks-in-the-wild-what-our-scans-and-honeypots-show/)
112. The Hacker News, “Android Malware Targets 182 Banks and Uses AI to Find Victims With the Most Money” (CloudSEK), 30 November 2026. [thehackernews.com](https://thehackernews.com/2026/11/android-malware-targets-182-banks-and.html)
113. IBM and Ponemon Institute, Cost of a Data Breach Report 2026, press release, 29 July 2026. [newsroom.ibm.com](https://newsroom.ibm.com/2026-07-29-ibm-study-one-in-four-malicious-breaches-are-ai-enabled,-costing-companies-6-million-on-average)
114. Reserve Bank of Australia, speech by Clare Noone, 30 November 2026 (as reported by political.org). [political.org](https://political.org/2026/11/29/australias-central-bank-official-warns-ai-is-raising-cyberattack-risks-to-the-financial-system)
115. Amazon Threat Intelligence, “Threat actors running cybercrime campaigns with ARTEX AI agents”, 13 November 2026. [aws.amazon.com](https://aws.amazon.com/blogs/security/amazon-threat-intelligence-observes-threat-actors-running-cybercrime-campaigns-with-artex-ai-agents/)
116. CyberScoop, “Cryptographers form review group in the midst of rumors over encryption discoveries”, 29 November 2026. [cyberscoop.com](https://cyberscoop.com/cryptography-incident-review-group-ai-encryption-rumors/)
117. DigiCert, 2027 security predictions, 30 November 2026 (via SME Street). [smestreet.in](https://smestreet.in/technology/digicert-2027-cybersecurity-predictions-ai-quantum-12853209)
118. Infosecurity Magazine, “Hackers' Overreliance on AI Can Result in Weaker Cyber-Attacks” (Proofpoint), 13 November 2026. [infosecurity-magazine.com](https://www.infosecurity-magazine.com/news/hackers-ai-weaker-cyber-attacks/)
119. Recorded Future Insikt Group, “AI Is Both Target and Tool for Threat Actors”, 11 November 2026. [recordedfuture.com](https://www.recordedfuture.com/research/ai-cyber-threat-trends-2026)
120. SpyCloud, 2027 forecast, 17 November 2026 (via HackerNoon). [hackernoon.com](https://hackernoon.com/spyclouds-2027-forecast-attackers-will-exploit-trusted-access-from-hijacked-sessions-to-ai-agents)
121. Fortinet FortiGuard Labs, cybersecurity predictions for 2027, 18 November 2026 (via iTWire). [itwire.com](https://itwire.com/guest-articles/guest-opinion/issues-shaping-cybersecurity-in-2027-predictions-from-fortiguard-labs)
122. Chainalysis, “Binance hack: the DPRK employment-fraud playbook”, 3 November 2026. [chainalysis.com](https://www.chainalysis.com/blog/binance-hack-dprk-employment-fraud/)
123. CyberScoop, “Consensus mounts that tech outages were fueled by patching of AI-discovered vulnerabilities”, 18 November 2026. [cyberscoop.com](https://cyberscoop.com/tech-outages-ai-vulnerability-patching/)
124. Infosecurity Magazine, report on Strike48's State of Agentic Security survey, 18 November 2026. [infosecurity-magazine.com](https://www.infosecurity-magazine.com/news/secops-changing-l1-role-as-agent/)
125. Infosecurity Magazine, report on VulnCheck's analysis of Anthropic's Project Glasswing, 11 November 2026. [infosecurity-magazine.com](https://www.infosecurity-magazine.com/news/anthropic-glasswing/)
126. The Hacker News, “Switzerland Confirms AI-Assisted Cyberattacks Breached Critical Infrastructure Operators”, 27 November 2026. [thehackernews.com](https://thehackernews.com/2026/11/switzerland-confirms-ai-assisted.html)
127. Infosecurity Magazine, report on the UK Financial Conduct Authority's guidance on AI agents, 24 November 2026. [infosecurity-magazine.com](https://www.infosecurity-magazine.com/news/ai-agent-risks-face-action-fca/)
128. Infosecurity Magazine, report on Google's AI Threat Tracker, 17 November 2026. [infosecurity-magazine.com](https://www.infosecurity-magazine.com/news/fully-autonomous-agentic-attacks/)
129. Infosecurity Magazine, “Shift from patching to mitigation in the AI era” (Symantec), 12 November 2026. [infosecurity-magazine.com](https://www.infosecurity-magazine.com/news/shift-patching-mitigation-ai-era/)
130. Infosecurity Magazine, report on the UK NCSC chief's State of the Cyber Nation remarks, 3 November 2026. [infosecurity-magazine.com](https://www.infosecurity-magazine.com/news/ncsc-ai-ransomware-threat-uk-cni/)
131. TTT News, report on the EU and CAF grant for an interoperability platform, e-identity programme and government data centre, February 2025. [ttt.live](https://www.ttt.live/?p=98425)

Economic research · Shane Dante Bideshi · 30 November 2026. Third report in a series that began with “Ready for machine-speed attackers?” (28–30 October 2026). It draws only on published documents, describes no method of attack and reports no technical weakness of any named system.
