*Economic research · Fourth report in the AI and cyber series · 3 December 2026*

# No Longer a Drill

Nobody has shown a broken key. But in one day the US government said AI discoveries “impact the security of some cryptography currently in use”, eight technology firms told the world to change its encryption “as soon as possible”, and one of the internet's largest networks cut two years off its own deadline. Trinidad and Tobago has not said a word.

Shane Dante Bideshi · Follows [“Borrowed Locks”](https://github.com/WeUpFR/Economic-Reports/blob/claude/inspiring-sagan-e017tz/Borrowed_Locks_Cryptography_Trinidad_Financial_System_2026-11-30.md) (30 November 2026)

![Target dates for ending reliance on RSA and elliptic-curve cryptography](charts/no-longer-a-drill/deadline-ruler.png)

*Target dates for ending reliance on RSA and elliptic-curve cryptography, as they stood on 3 December 2026. Cloudflare moved its own date from 2029 to 2027 that morning. No Trinidad and Tobago authority has published a date.*

- **0** (Shown in public): RSA or elliptic-curve keys anyone has published as broken. No paper, no code, no demonstration.
- **8 firms** (Told in private): Signed a joint call to move “as soon as possible”. One chief executive says they were briefed on something he cannot describe.
- **2 years** (Speed of reaction): Cut from Cloudflare's deadline in a day: fully off the old cryptography in 2027, not 2029.

*The short version*

## The locks have not been shown broken. Plan as if they will be.

Three days ago this series said nothing strong had been broken and gave about a one-in-ten chance of a mathematical surprise by 2032. \[1\] The first statement is still true in public. The second now looks too low. This report sets out what is known, what is being withheld, how fast the rest of the world is moving and how long Trinidad and Tobago would need.

- **No break has been published.** No one has released a factored RSA-2048 number, a recovered elliptic-curve key, code or a proof. Reuters “could not establish what was vulnerable or why”. \[2\]
- **The US government says discoveries exist.** On 2 December the National Security Agency said AI companies had disclosed “recent discoveries that impact the security of some cryptographic systems currently in use”, a “significant threat”. A joint statement the same day said they “do not present an immediate and widespread threat”. \[3, 4\]
- **The people who were briefed are acting.** Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI and Oracle jointly urged everyone to move to the new standards “as soon as possible”. \[5\] Cloudflare's chief executive wrote: “Yes, we were briefed on something. Yes, it's a big deal. No, we can't give you all the details yet”, and told people to “assume anything that uses RSA or Elliptic Curve cryptography” is affected. \[6, 2\]
- **The public has not been told what it is.** The one result that has been published, from Anthropic on 30 November, concerns the new standards and is nowhere near practical. Cloudflare's chief executive says the reassurance and the warning concern “two completely separate things”. \[7, 6\]
- **It probably does not need a quantum computer.** No official statement says so. But the warning came from AI companies, the joint statement never mentions quantum machines, and one respected practitioner reads the guidance as meaning 256-bit elliptic curves “are likely broken or significantly weaker than we thought”. \[8, 9\] If that is right there is no machine to wait for.
- **The world is moving in months, on paper.** Cloudflare will finish in 2027. Amazon is “accelerating”. Britain, Australia, Germany and Poland responded within a day. \[10, 11, 6\] But no government has changed a deadline, no browser or certificate authority has taken emergency action, and the financial industry has said almost nothing. \[12, 13\]
- **Trinidad and Tobago is at the starting line.** This report found no statement from the Central Bank, the national response team, the bankers' association or any local newspaper. Nobody is required to know which keys they hold. Section 5 estimates four to eight years at the country's usual pace.

> *Judgment*
>
> The author's reading is that at least one AI laboratory probably holds a result that seriously weakens elliptic-curve or RSA cryptography on ordinary computers, and that it is being held back while the largest firms prepare. That is a judgment from behaviour, not a fact. The practical conclusion does not depend on being right about it. The destination is the same either way, the suppliers have just shortened their own timetables, and Trinidad and Tobago's first three steps cost almost nothing. The country cannot finish before the danger arrives. It can decide this month what it protects first.

Scope: published sources read on 3 December 2026, up to about 2.30 pm UTC. Nothing was scanned or tested and no method of attack is described. Odds and time estimates are the author's judgments. Numbers in brackets link to the source list.

*01 · The record*

## Eighteen days: what happened

The sequence matters, because the reassurance and the alarm came from the same people two days apart and, by one participant's account, concern different things.

1.  **15–16 Nov: A rumour starts; Anthropic briefs cryptographers.** A post on X claims an AI laboratory has “cracked” the signature scheme used by Bitcoin. On 16 November Anthropic privately shares a set of results on lattice cryptography with outside experts. \[14, 7\]
2.  **25–27 Nov: A leading computer scientist says the labs are “sitting on” something.** Scott Aaronson writes that he is “virtually certain” the laboratories hold “one or more bombshells” in code-breaking, then says the one he knows about “will not lead to imminent danger”. \[15\]
3.  **26 Nov: The Bank of England names the risk.** Its scheduled stability report warns that frontier AI could be used to “exploit cryptographic vulnerabilities”. \[16\]
4.  **28–29 Nov: The rumour reaches the press and a review group appears.** The Guardian reports the rumours. A group of 21 cryptographers, the Cryptography Incident Review Group, becomes public. Elon Musk says of the RSA claim: “I've heard this from a few people.” \[17, 16\]
5.  **30 Nov: Anthropic publishes, and it is not about RSA.** Four papers describe a quantum attack on the mathematics under the new post-quantum standards. Anthropic's own abstract calls the method “galactic” and “not practical”. The review group agrees. \[18, 7\] Cybersecurity shares had jumped about 10% that day on the rumour. \[16\]
6.  **1 Dec: Reassurance.** Cloudflare publishes “Post-quantum cryptography is still safe”: “nothing indicates a practical threat”. Britain's cyber agency says its advice “remains unchanged”. \[19, 20\]
7.  **2 Dec, morning: The NSA tells national security systems to move “immediately”.** It cites “recent discoveries” disclosed by AI companies, plural, and issues a seven-page list of six immediate actions. \[3, 12\]
8.  **2 Dec: A second government statement lowers the temperature.** The White House cyber office, the NSA and the cyber agency jointly say the advances “do not present an immediate and widespread threat”, and that industry and government must “expeditiously upgrade our digital infrastructure”. \[4\] Reuters could not reconcile the two. \[2\]
9.  **2 Dec, late: Eight companies sign two sentences.** The joint statement gives no detail and no deadline. Cloudflare's chief executive adds: “Do not ignore this. Do not underestimate it … this is no longer a drill.” \[5, 6\]
10. **3 Dec: Governments respond, markets fall, Cloudflare moves its date.** Australia, Britain, Germany and Poland issue statements. Bitcoin falls about 12% to its lowest since September 2024. Cloudflare announces it will be fully off RSA and elliptic curves in 2027. \[6, 21, 10\]

Two details in that sequence carry most of the weight. The first is the plural. The NSA wrote of “discoveries” by “companies”, and Anthropic's lattice papers are a single result that everyone, including Anthropic, calls impractical. Cloudflare's chief executive said the reassurance and the warning concern “two completely separate things”. \[6\] The second is the order of events at Cloudflare itself: on Tuesday its researchers wrote that nothing indicated a practical threat, and on Thursday the company brought its whole programme forward by two years, citing “our own analysis of the risk over recent months” and the government statement. \[19, 10\]

*02 · The evidence*

## What is known, what is withheld, what is guessed

The honest position is uncomfortable. A small number of companies and governments know something they have decided the public should not yet know. Everyone else, including every small country, is reading their behaviour.

| Status                   | What                                                                                                                                                                                                                                      | Source                                                                                      |
|--------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------|
| **Published.**           | A quantum attack on the mathematics under the new standards (ML-KEM and ML-DSA). It would need a quantum computer with billions of error-corrected qubits and far more than 2¹⁰⁰⁰ operations. Not practical on any foreseeable machine.   | Anthropic's papers; the review group; Cloudflare; Britain's cyber agency. \[18, 7, 19, 20\] |
| **Stated, no detail.**   | AI companies have disclosed further “discoveries that impact the security of some cryptographic systems currently in use”. Which systems, which companies and what kind of attack are not stated.                                         | The NSA and the joint US statement. \[3, 4\]                                                |
| **Stated, no detail.**   | AI systems “can find weaknesses in some traditional asymmetric cryptography”.                                                                                                                                                             | Australia's signals agency, as reported. \[22\]                                             |
| **One insider's words.** | “Assume anything that uses RSA or Elliptic Curve cryptography.” “We have time before any potential techniques are released.” Asked whether RSA-2048 had been cracked: “There are things worse than that”, a reply later reported deleted. | Cloudflare's chief executive on X, as relayed by NBC, Reuters and others. \[6, 2, 12, 23\]  |
| **Expert inference.**    | 256-bit elliptic curves “are likely broken or significantly weaker than we thought”; the attack is classical; 3,072-bit RSA and 384-bit curves may serve as a stopgap.                                                                    | Filippo Valsorda, reading the NSA's list of algorithms to check for. \[9\]                  |
| **Counter-reading.**     | That list is simply every algorithm the NSA never approved for secret systems. It proves nothing new.                                                                                                                                     | Adam Back; The Record. \[24, 25\]                                                           |
| **Rumour.**              | That a laboratory has factored RSA-2048 or has a fast general factoring method. No laboratory has claimed it.                                                                                                                             | Social media; struck from one academic's blog. \[14, 15\]                                   |

### Why the behaviour says more than the words

Read alone, the official texts are mild. Three news desks made the same point: the guidance “does not say those algorithms have been broken or weakened”. \[25, 12\] Britain kept its deadlines and asked for a “measured approach”. Germany's cyber agency said a definitive assessment is “hardly possible at present”. \[26, 27\] One German outlet compared two “dramatic but content-free” warnings in a week to the boy who cried wolf. \[27\] And several of the signatories sell the cure.

Against that stand five things that are hard to explain as routine caution.

- The NSA chose the words “significant threat” and “immediately”, and for the first time accepted a mixed old-and-new key exchange it had long resisted. \[3, 9\]
- Eight rival companies, including the two leading AI laboratories, co-signed a statement late at night. \[5, 6\]
- A chief executive said in public that he had been briefed and could not say on what. \[6\]
- Cloudflare changed its reasoning about identity checks. It had planned to upgrade those second, “as long as it was done before anyone could break it. AI-accelerated research changed that.” \[10\]
- The joint government statement attributes the problem to AI models that can “solve some of the most complex and previously unsolved problems in the field of mathematics” and does not mention quantum computers. \[8\]

### The author's odds

These are judgments formed from the public record on 3 December. They will be wrong in some direction, and they should be revised the day anything is published.

| Proposition                                                                                                                           | Odds      | Why                                                                                                                                                                                      |
|---------------------------------------------------------------------------------------------------------------------------------------|-----------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| At least one laboratory holds an unpublished result that materially weakens elliptic-curve or RSA cryptography on ordinary computers. | About 75% | The plural in the NSA text, the separate briefing, and Cloudflare's reversal in two days.                                                                                                |
| The result bears mainly on 256-bit elliptic curves, with larger curves and larger RSA keys holding for now.                           | About 50% | One expert's reading of the NSA's list and of its stopgap advice. Contested.                                                                                                             |
| It is already usable by a well-funded organisation against a real 256-bit key.                                                        | About 30% | “No immediate and widespread threat” and “we have time” both argue against. The cost is unknown.                                                                                         |
| Technical details are published within six months.                                                                                    | About 60% | “Before any potential techniques are released” implies a release. Anthropic is cutting its standard disclosure window from 90 days to 30 for serious software flaws from January. \[28\] |
| A 256-bit elliptic-curve key is publicly broken by the end of 2027.                                                                   | About 40% | The product of the rows above, plus the pace of AI research.                                                                                                                             |
| A 2,048-bit RSA key is publicly broken by the end of 2027.                                                                            | About 15% | Nothing on the record points at RSA specifically, and the NSA still names 3,072-bit RSA as a stopgap.                                                                                    |

> #### Who knows, and who does not
>
> On the record, the people who have been told something are the US government, at least some of eight American companies, and by their own statements parts of the British, Australian and German cyber agencies. Two members of the US Congress have asked for a classified briefing because they have not. \[12\] Neither has the public, and nothing suggests any Caribbean central bank or government has.
>
> There is a defensible reason. Publishing a working method before the largest systems are changed would hand it to every attacker at once. But the arrangement has a cost that falls on places like Trinidad and Tobago: the organisations with the most resources get a head start measured in weeks or months, and those with the least are asked to act on trust. This report's advice is to accept that position and act anyway.

*03 · The consequences*

## What it means for money

The previous report explained that a payment system uses two families of lock. One shared-secret family, AES and its relatives, does the bulk scrambling. The other, RSA and elliptic curves, proves identity, agrees keys between strangers and signs instructions. \[1\] Everything said this week is about the second family. Nothing on the record touches the first.

| What                                             | Lock it relies on                                                                                    | If 256-bit curves fail                                                                                                                                                             | If RSA also fails                                                   |
|--------------------------------------------------|------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------|
| Online and mobile banking sessions               | A 256-bit curve to agree the session key; an RSA or curve certificate to prove the site is the bank. | Sessions that already mix in the new key exchange stay private. Recorded older sessions can be opened. A site's identity can be forged where its certificate uses a 256-bit curve. | Any site can be impersonated until certificates change.             |
| Chip cards, PINs, cash machines                  | Mostly the shared-secret family, checked by the issuing bank. \[29\]                                 | Little effect on ordinary online-approved payments.                                                                                                                                | The offline approval check on some cards weakens.                   |
| Bank-to-bank payment instructions and settlement | Digital signatures, RSA on comparable systems abroad, held in security modules. \[30\]               | Depends on what each system uses, which is not published locally.                                                                                                                  | An instruction's origin can no longer be proven by signature alone. |
| Private networks between institutions            | Curve or RSA key exchange and certificates.                                                          | Links that use 256-bit curves can be read or joined.                                                                                                                               | The same for the rest.                                              |
| Software updates and code signing                | RSA or curve signatures.                                                                             | Updates signed with 256-bit curve keys can be forged.                                                                                                                              | Any update can be forged. This is the route to everything else.     |
| Passkeys and security keys                       | A 256-bit curve.                                                                                     | The strongest login method in use today loses its basis.                                                                                                                           | No further effect.                                                  |
| Crypto-assets                                    | A 256-bit curve for every wallet.                                                                    | Coins whose public keys are visible can be taken. One analytics firm counts 7.1 million such bitcoins. \[31\]                                                                      | No further effect.                                                  |
| Stored records and backups                       | Mostly AES, with keys wrapped by RSA or curves.                                                      | Depends on how the keys are protected.                                                                                                                                             | The same.                                                           |

Three points follow for a bank or a central bank.

**The danger is forgery before it is eavesdropping.** Cloudflare's post is explicit that proving who you are talking to is now the urgent part. \[10\] For a payment system the question is whether a forged instruction or a forged software update would be accepted.

**Second checks that do not rely on these locks become valuable.** Call-back confirmation, transaction limits, reconciliation and a second approver are the controls that still work if a signature can be faked. Cloudflare's chief executive said he thought “traditional banks will be ok”, which is plausible for exactly this reason: banks do not rely on mathematics alone. \[6\]

**One piece of earlier advice in this series needs a caveat.** The first three reports urged login methods that cannot be phished, such as passkeys. That advice stands against today's attacks. But passkeys rest on a 256-bit curve, so they are part of what must be upgraded, and institutions adopting them now should confirm their supplier's plan.

> #### What is not in doubt
>
> AES, the SHA-2 hash family and the new standards the governments are pointing to. The eight firms and the US government are telling everyone to move *to* the lattice-based standards, three days after a paper attacking their mathematics, because that attack is so far from practical. The review group's advice is to choose the highest security level each system can bear, to combine old and new methods where possible, and to build systems so that an algorithm can be swapped quickly. It also wants more standards built on different mathematics, in case this one weakens too. \[7\]

*04 · The pace*

## How fast things are moving

There are two speeds in the record. The companies that were briefed are moving in months. The institutions that set the rules, and the industry this report cares about, have barely moved at all.

### The fast lane

Cloudflare began this work in 2016. Until this week its target for being fully off RSA and elliptic curves was 2029. On 3 December it said it would finish in 2027, with post-quantum certificates ready to issue in the first quarter and a requirement that its own critical suppliers follow. \[10\] Amazon said it is “accelerating our plans”. \[11\] Google's cloud network had already switched the new key exchange on by default in the autumn. \[32\] Thales, a large maker of the security modules banks keep keys in, says its new model ships this month with “limited stock”. \[33\]

Governments answered within a day. Britain's cyber agency advised “urgent action”. Australia's said organisations “now need to respond faster”. Poland's digital minister signed a recommendation for a national migration plan. \[26, 22, 6\] Markets moved the same morning.

**Figure: Markets marked down what rests on elliptic curves and marked up who sells the fix**  
Price moves on the morning of 3 December 2026, before US markets opened. Per cent.

![Markets marked down what rests on elliptic curves and marked up who sells the fix](charts/no-longer-a-drill/market-moves.png)

*Pre-market quotes at about 5.30 am New York time; Bitcoin and Ether as reported by Reuters later that morning. Other news moved prices that day, including expectations of higher interest rates, and Bitcoin had already fallen 23% in November. Sources: \[34, 21, 35\]*

One part of the change was already under way. Scrambling of web sessions with the new key exchange has spread quickly, almost entirely because browser and phone makers changed a default.

**Figure: Protection of web sessions has spread fast, because a few companies switched it on for everyone**  
Share of traffic through Cloudflare's network using post-quantum key exchange, and share of the servers behind it that support it. Per cent.

![Protection of web sessions has spread fast, because a few companies switched it on for everyone](charts/no-longer-a-drill/post-quantum-adoption.png)

*November 2026 covers the 1st to the 27th and is provisional; no figure for the days since the warnings has been published. The tracker's author notes that part of November's jump in the server line may reflect a change in how Cloudflare measures. All of this is key exchange, which keeps a session private. None of it is the identity side. Source: Cloudflare Radar figures compiled by TechnologyChecker, 29 November 2026. \[36\]*

### The slow lane

- **No deadline has changed.** The NSA's “immediately” binds only US national security systems. For everyone else the American dates are still 2030 and 2031 for the most important federal systems and 2035 overall, and Britain kept 2028, 2031 and 2035. \[12, 26\]
- **The web's gatekeepers have not acted.** This report's research found no emergency step by any browser maker, certificate authority, operating-system vendor or messaging service: no order to shorten certificate lifetimes, no mass reissue, no switching off of RSA. \[12\]
- **The identity side barely exists yet.** The standard for certificates that combine old and new signatures was finalised only in November. No publicly trusted post-quantum certificate can be bought today; the first are expected in 2027. \[37, 10\]
- **The hardware is scarce.** Only two lines of security module had been certified with the new algorithms by August, and this report's research found no certified model of the kind used for card payments. Certification typically trails the software by 12 to 18 months. \[38\]
- **Finance has said almost nothing.** One bank, HSBC, said it is “already implementing the measures recommended by the NSA”. No statement was found from Swift, Visa, Mastercard, the Federal Reserve, the European Central Bank, the BIS, or any maker of core-banking or settlement software. \[13\] A review in September found no published migration plan from any major supplier of bank account-processing software. \[39\]
- **Banks do not know their suppliers' plans.** In the European banking regulator's autumn survey, 73% of banks had no documented knowledge of their critical suppliers' timetables, and 8% had a working plan of their own. \[13\]

### How long these changes have taken before

The US standards body's own estimate, published in October before any of this, is that going from a finished standard to full use “can take 10 to 20 years”, and that this migration “will likely take at least that long”. \[40\] The record supports it.

**Figure: Past changes of cryptography took between two and thirty years**  
Years from the decision or the replacement existing to the old method being mostly gone.

![Past changes of cryptography took between two and thirty years](charts/no-longer-a-drill/past-migrations.png)

*Every one of these slipped at least once, except the year-2000 fix, which had a date that could not move. The fast ones had a small number of browser makers able to force the change. A month after the payment-card industry's 2018 deadline for retiring an old protocol version, 77% of websites still accepted it. Swift's change of message format is from search summaries, because its own site refused access. Sources: \[41, 42, 43, 44, 45\]*

Estimates for this migration in finance run from five to ten years for a whole financial system, to 5.6 years on average among Hong Kong banks that have a plan, half of which do not. \[46, 47\] The fastest regulator on record, Singapore's, proposes four years for critical systems and eight for everything. \[48\] This report's research found no bank, payment system or central bank anywhere that has finished changing its signatures, certificates and security-module keys.

### Why the attack side may not wait

The defence runs on procurement cycles. The research now runs on something faster. Anthropic briefed outside experts on its lattice result on 16 November and published it on the 30th. \[7\] Two factoring records fell sixteen days apart in September. \[1\] The laboratory that found the lattice attack says it is cutting its standard window for disclosing serious software flaws from 90 days to 30, because of “the speed at which AI is improving”. \[28\] The review group expects the lattice attack itself to “be improved in the near future”. \[7\] A practitioner's summary is the right planning assumption: “attacks only get better”. \[9\]

*05 · The estimate*

## How long Trinidad and Tobago will take

Nobody can answer this precisely, because nobody has published what the country's systems use. What can be done is to take each layer of the financial system, ask who has to act and what they are waiting for, and set that against how long comparable changes have taken here.

### Where it starts

The previous report scored the country's cryptographic resilience at about 1.7 out of 5. There is no requirement to list keys and certificates, no migration plan, no date, and no mention of the subject in the Central Bank's cybersecurity guideline. \[1\] This week changed nothing on the public record. Research for this report found no statement on the warnings from the national response team, the bankers' association, or the Trinidad Express and Guardian; the Central Bank's website could not be reached to check.

### The country's own record on large technology changes

**Figure: National technology and payment reforms have usually run for many years, and most are still open**  
Years elapsed from decision or start to completion, or to December 2026 where unfinished.

![National technology and payment reforms have usually run for many years, and most are still open](charts/no-longer-a-drill/national-track-record.png)

*Start dates: contactless rollout began 2021; instant-payment agreement signed September 2024 with a nine-month pilot planned; the IMF recommended a payments law in 2020; the government accounting system has been funded since 2016; the then finance minister said a government data centre had “been an idea since 2016”; the Central Bank adopted international standards for payment systems in October 2014 with a two-year target; the Electronic Transactions Act was passed in 2011 and is partly in force. Sources: \[49, 50, 51, 52, 53, 54, 55\]*

This is not a criticism peculiar to Trinidad and Tobago. Small states buy their systems, and the work happens when a supplier ships. A settlement-system upgrade at another small central bank using the same supplier as Trinidad and Tobago's clearing house was reported at about eleven months and US\$2.5 million once the contract was signed, a figure this report saw only in a search summary. The difficulty is everything before the contract.

### Layer by layer

| Layer                                                      | Who has to act                                             | What it is waiting for                                                                                 | Earliest, if treated as an emergency | Likely at the usual pace |
|------------------------------------------------------------|------------------------------------------------------------|--------------------------------------------------------------------------------------------------------|--------------------------------------|--------------------------|
| Customer web and app sessions (privacy)                    | Each bank and its web supplier.                            | Nothing. The software exists; often it is a setting or a service in front of the site. \[36, 32\]      | Weeks to mid-2027                    | 2027–2028                |
| Private links between banks, the Central Bank and Infolink | The Central Bank, Infolink and about a dozen institutions. | Nothing for the interim fix: shared secret keys added to existing links, a standard since 2020. \[56\] | Early 2027                           | 2028                     |
| Internal certificates and identity systems                 | Each institution.                                          | Software updates that already exist for most platforms; staff time.                                    | 2027–2028                            | 2029–2030                |
| Public website certificates                                | Certificate authorities and browser makers abroad.         | The first publicly trusted post-quantum certificates, expected in 2027. \[10\]                         | Late 2027                            | 2028–2029                |
| Swift                                                      | Swift, then each bank.                                     | A new Swift network release reported for 2027, with a 15-month changeover. \[57\]                      | Late 2028                            | 2029                     |
| Security modules holding keys                              | Each institution and its supplier.                         | Certified firmware or new hardware; stock is limited. \[38, 33\]                                       | 2028                                 | 2029–2031                |
| safe-tt, the clearing house and cheque clearing            | The Central Bank, Infolink and their software suppliers.   | A post-quantum release from the suppliers. This report found none announced.                           | 2029                                 | 2030–2033                |
| Banks' core systems and older applications                 | Each bank and its core supplier or foreign parent.         | Supplier roadmaps that have not been published. \[39\]                                                 | 2029–2030                            | 2031–2034                |
| Instant payments, digital identity, new government systems | The government and its contractors.                        | Only a sentence in the contract. They are not built yet. \[1\]                                         | Built in from day one                | Retrofitted in the 2030s |
| Cards, card terminals and cash machines                    | The card schemes.                                          | A standard that does not exist. The schemes see no threat before about 2040. \[1\]                     | Not before the 2030s                 | Late 2030s               |

**Figure: The quick layers can be done in 2027. The core cannot finish before 2029 even in an emergency.**  
Estimated completion for each layer of Trinidad and Tobago's financial system. The bar runs from the earliest emergency date to the likely date at the usual pace. Author's estimates.

![The quick layers can be done in 2027. The core cannot finish before 2029 even in an emergency.](charts/no-longer-a-drill/layer-estimate.png)

*The shaded period is the author's judgment, not a forecast by any source: it runs from the first date a technique might be published to the end of 2028. Cards are shown to 2036 but will take longer. Reference lines mark Cloudflare's new date and the US federal date for its most important systems. Sources for the inputs are in the table above.*

### The answer

**At the usual pace: four to eight years.** The links that matter most, the settlement system, the clearing house and the banks' core systems, land between 2030 and 2034. Cards and terminals come later still.

**As a declared emergency: about three years for the core.** That means 2029 for the settlement and clearing systems, and only if suppliers produce releases in 2027 and 2028. The quick layers, which cover most of what a customer touches, can be done during 2027.

**Either way it is slower than the risk.** Section 2 put the chance of a published break of a 256-bit elliptic-curve key by the end of 2027 at about 40%. Even the emergency timetable leaves the core systems on the old signatures through 2028.

That gap cannot be closed by moving faster. It has to be covered by protections that do not depend on the mathematics in question, and here the country's size helps. The whole interbank system is the Central Bank, eight commercial banks, one retail operator and a few other institutions. \[1\] A network that small can exchange secret keys in person and check large instructions by telephone. A system with ten thousand banks cannot.

> **Works whatever is broken**
>
> #### Protections that do not rest on RSA or elliptic curves
>
> - Shared secret keys on the links between institutions, delivered by hand. \[56\]
> - Call-back confirmation and a second approver for large transfers.
> - Limits on value and speed, so a forged instruction cannot empty an account in minutes.
> - Card payments approved online by the issuing bank, which uses the shared-secret family. \[29\]
> - Daily reconciliation that would catch an instruction nobody sent.
> - Signing software and firmware with hash-based signatures, a method that rests on different mathematics. \[40\]

> **Does not help**
>
> #### Things that feel like action and are not
>
> - Waiting for a regulator abroad to set a date for Trinidad and Tobago.
> - Buying “quantum” products. Britain's and America's agencies do not recommend quantum key distribution, which does not prove who is at the other end. \[58\]
> - Switching everything to the new algorithms in one step, before they are certified in the hardware that holds the keys.
> - Assuming the card schemes or Swift will cover the local systems they do not run.
> - Treating this as a technology project with no owner.

*06 · Actions*

## What to do, by week

The previous report listed eight actions and suggested dates in 2027. \[1\] Those dates are now too relaxed. The same actions are reordered here by when they can start. None of the first group needs a purchase.

### In the next seven days

1.  **Name one person in charge.** At the Central Bank, for the financial system as a whole, with authority to ask questions of every licensee and operator. The US government's first instruction to its own agencies in June was to name a migration lead within 30 days. \[1\]
2.  **Send the supplier letter.** One page, to every critical supplier: the makers of the settlement, clearing and card-switch software, the security-module vendors, Swift, core-banking suppliers, cloud and telecom providers. Ask what supports the new standards today, what will and when, and what they advise in the meantime. Share the answers across the sector. \[26, 39\]
3.  **Start the inventory with the NSA's own list.** Every institution records where it uses 256-bit elliptic curves, RSA below 3,072 bits and older key-exchange methods, for key agreement, signatures and certificates. A first pass at internet-facing and payment systems is a week's work, not a year's. \[9, 12\]
4.  **Agree the fallback for payments now.** The Central Bank, the banks and Infolink agree what they would do on the day a signature could no longer be trusted: call-back numbers, lower limits, who decides. It is far easier to agree before the day than on it.
5.  **Say something.** A short public statement from the Central Bank that it has seen the warnings, what it has asked institutions to do and that customers need do nothing yet. Silence is being filled by social media.

### By the end of January

6.  **Turn on what already exists.** The new key exchange on every bank website and app gateway, either in the bank's own servers or through a service in front of them that has it on by default. Retire protocol versions that cannot use it. \[10, 32\]
7.  **Put shared secret keys on the interbank links.** On the private connections between banks, the Central Bank and Infolink. For a dozen institutions this is a few key ceremonies. \[56\]
8.  **Check that updates can be delivered and trusted.** Every institution confirms it can patch its critical systems quickly, and asks suppliers how their updates are signed.
9.  **Write the requirement into every open contract.** Instant payments, digital identity, the data centre, the passport system, government accounting: support for the published standards and the ability to swap algorithms. The US agency warned this week that failing to do so at purchase “could create persistent vulnerabilities and require costly hardware replacement”. \[25\]

### During 2027

10. **Reissue internal certificates at larger sizes, then move them to the new algorithms.** The NSA names 3,072-bit RSA or 384-bit curves as an acceptable interim size for the roots of trust. \[9\] Automate renewal so that the next change is a setting.
11. **Order security-module upgrades early.** Stock is limited and certification is slow. An institution that waits for certainty will be at the back of a global queue. \[33, 38\]
12. **Set and publish a national timetable.** A plan from every institution by mid-2027; settlement, clearing and the largest banks by the end of 2029; everything else by 2032. Earlier than the dates this series suggested three days ago, and still later than the risk.
13. **Act with the region.** Several Caribbean central banks use the same payment-software supplier as Trinidad and Tobago's clearing house. One joint request for a post-quantum release carries more weight than five separate ones.

> #### For an ordinary customer
>
> Nothing on the record says anyone's bank account is at risk today, and the person who raised the loudest alarm also said he thought traditional banks would be fine. \[6\] Keep phones, browsers and banking apps updated, because that is how the new protections arrive. Treat any message that uses this story to hurry you into moving money as a fraud.

*07 · Method*

## Sources, method and limits

This report uses published sources read on 3 December 2026 up to about 2.30 pm UTC, before US markets opened. Two research passes were run by AI research agents under the author's direction, one on the events and one on migration, and the author opened the central documents directly: both Cloudflare posts, the joint industry statement, the review group's statement, and the NBC and Reuters reports. No system was scanned or tested.

**What could not be read at source.** The NSA's and the US cyber agency's websites refused automated access. The wording of the NSA press release and advisory is taken from five independent reports that agree with one another, and the joint statement's key sentences from Cloudflare's post, which quotes them. Posts on X by Cloudflare's chief executive were read through news reports; one reply (“There are things worse than that”) is reported as since deleted. Australia's and Germany's statements were read through news reports. The Central Bank of Trinidad and Tobago's website could not be reached, so its silence is unconfirmed.

**What is judgment.** Every probability in Section 2 and every date range in Section 5 is the author's estimate. The odds are inferred from how informed parties are behaving, which is weaker evidence than a published result and can be wrong in either direction. The completion estimates assume suppliers ship releases in 2027 and 2028; none has said it will.

**What changed from the previous report.** “Borrowed Locks”, three days ago, gave about 10% for a mathematical surprise by 2032 and suggested inventory deadlines in 2027. This report replaces both. It also adds a caveat to the series' earlier advice on passkeys.

**Interests.** Most of the firms urging migration sell services that help with it, and their shares rose on the warnings. The laboratories whose discoveries are at issue are the only ones who know what they are.

| Calculation                                | How it was done                                                                                                                                                                                                                                                                                                                                                 |
|--------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Odds of a public 256-bit break by end-2027 | About 75% that a result exists × roughly two-thirds that it bears on 256-bit curves × roughly 80% that it is published or reproduced within 13 months ≈ 40%. Each factor is a judgment.                                                                                                                                                                         |
| Years elapsed on national projects         | From the start dates in the figure note to completion, or to December 2026: contactless 2021 to December 2025; instant payments from September 2024; payments law from 2020; accounting system from 2016; data centre from 2016; payment-system standards from October 2014; Electronic Transactions Act from April 2011.                                       |
| Past migrations                            | Web certificates' hash function, late 2014 to February 2017; year-2000 work, about 1996 to 1999; Swift's message format, 2018 to November 2025; 1,024-bit RSA, 2005 to end-2013; old protocol versions, 2008 to 2020; the older card cipher, 2001 to Visa's 2031 date for ending new use; chip cards, mid-1990s to 97% of in-person card payments in late 2025. |
| Trinidad and Tobago estimate               | Usual pace: earliest supplier availability plus two to four years, the lag seen on the projects above. Emergency pace: supplier availability plus about a year, the time a comparable settlement-system upgrade took once contracted.                                                                                                                           |
| Swift                                      | Reported release in mid-2027 plus 15 months = late 2028.                                                                                                                                                                                                                                                                                                        |

### Sources

1.  Bideshi, S. D., “Borrowed Locks”, 30 November 2026 (third report in this series). [github.com](https://github.com/WeUpFR/Economic-Reports/blob/claude/inspiring-sagan-e017tz/Borrowed_Locks_Cryptography_Trinidad_Financial_System_2026-11-30.md)
2.  Reuters, “AI giants, tech companies urge organizations to adopt post-quantum cryptography ‘as soon as possible’”, 3 December 2026 (read on CBC News). [cbc.ca](https://www.cbc.ca/news/world/us-ai-tech-cryptography-joint-warning-9.7446062)
3.  US National Security Agency, press release and advisory “Immediate Actions to Push Toward Post-Quantum”, 2 December 2026, as quoted by Breaking Defense (the NSA's site refused automated access). [breakingdefense.com](https://breakingdefense.com/2026/12/nsa-urges-immediate-shift-to-post-quantum-encryption-for-national-security-systems/)
4.  Office of the National Cyber Director, NSA and CISA, “Joint Statement on Recent Advances in Cryptographic and Cybersecurity Capabilities”, 2 December 2026 (key sentences as quoted by Cloudflare and Breaking Defense). [cisa.gov](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities)
5.  Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI and Oracle, “Joint statement on transition to post-quantum cryptography”, 2 December 2026 (read on OpenAI's site). [openai.com](https://openai.com/index/joint-statement-post-quantum-cryptography/)
6.  NBC News, “‘Do not ignore this’: Tech giants issue urgent call to upgrade security over AI threat”, 3 December 2026. [nbcnews.com](https://www.nbcnews.com/tech/tech-news/tech-giants-statement-upgrade-encryption-ai-advances-anthropic-nsa-rcna612556)
7.  Cryptography Incident Review Group, “Initial Assessment of Anthropic's Findings on Lattice Cryptography”, 30 November 2026. [cirg.org](https://cirg.org/statements/1/)
8.  The Register, “NSA pushes post-quantum cryptography, but quantum computers not the cause”, 2 December 2026. [theregister.com](https://www.theregister.com/security/2026/12/02/nsa-pushes-post-quantum-cryptography-but-quantum-computers-not-the-cause/5314095)
9.  Valsorda, F., “What to Make of the NSA Advisory”, 2 December 2026. [words.filippo.io](https://words.filippo.io/nsa-advisory/)
10. Cloudflare, “Project Quantum Leap: Cloudflare will be fully post-quantum in 2027”, 3 December 2026. [blog.cloudflare.com](https://blog.cloudflare.com/project-quantum-leap/)
11. Amazon Web Services, “Accelerating the adoption of post-quantum cryptography”, 2 December 2026. [aws.amazon.com](https://aws.amazon.com/blogs/security/accelerating-the-adoption-of-post-quantum-cryptography/)
12. The Hacker News, “NSA urges immediate post-quantum transition”, 3 December 2026. [thehackernews.com](https://thehackernews.com/2026/12/nsa-urges-immediate-post-quantum.html)
13. CryptoSlate, “NSA's quantum security warning exposes a problem facing both banks and Bitcoin”, 3 December 2026 (reports the European Banking Authority's autumn survey and HSBC's comment). [cryptoslate.com](https://cryptoslate.com/nsas-quantum-security-warning-exposes-a-problem-facing-both-banks-and-bitcoin/)
14. BitcoinWorld, timeline of the AI encryption rumour (relaying Galaxy Digital), 29 November 2026. [bitcoinworld.co.in](https://bitcoinworld.co.in/ai-bitcoin-encryption-rumour-timeline/)
15. Aaronson, S., Shtetl-Optimized blog, posts of 25, 27 and 30 November and 2 December 2026. [scottaaronson.blog](https://scottaaronson.blog/)
16. Fortune, report on the RSA rumour and Anthropic's lattice papers, 1 December 2026. [fortune.com](https://fortune.com/2026/12/01/elon-musk-rsa-encryption-rumor-anthropic-claude-post-quantum-lattice-cryptography/)
17. CyberScoop, “Cryptographers form review group in the midst of rumors over encryption discoveries”, 29 November 2026. [cyberscoop.com](https://cyberscoop.com/cryptography-incident-review-group-ai-encryption-rumors/)
18. Anthropic, four papers on lattice cryptography with machine-checked proofs, 30 November 2026 (GitHub repository). [github.com](https://github.com/anthropics/formal-math/tree/main/lattices)
19. Cloudflare, “Post-quantum cryptography is still safe”, 1 December 2026. [blog.cloudflare.com](https://blog.cloudflare.com/pq-is-still-safe/)
20. UK National Cyber Security Centre, “NCSC statement on recent post-quantum cryptography research”, 1 December 2026. [ncsc.gov.uk](https://www.ncsc.gov.uk/news/ncsc-statement-on-recent-post-quantum-cryptography-research)
21. Reuters, “Crypto market value falls below \$2 trillion after Big Tech encryption warning”, 3 December 2026 (syndicated copy). [lufkindailynews.com](https://lufkindailynews.com/news_reuters/business/crypto-market-value-falls-below-2-trillion-after-big-tech-encryption-warning/article_54860cb3-0f82-5bea-a806-5f8352de9ce8.html)
22. Australian Signals Directorate, “AI and the future of cryptography”, 3 December 2026 (as reported by Sulat News; the agency's site refused access). [news.sulat.com](https://news.sulat.com/2026/12/03/asd-post-quantum-cryptography/)
23. Yahoo Finance, opinion column on the Bitcoin fall and the deleted reply, 3 December 2026. [finance.yahoo.com](https://finance.yahoo.com/markets/crypto/articles/bitcoin-crashed-over-ai-warning-123057006.html)
24. CoinDesk, “U.S. says AI discoveries affect cryptography in use. Is Bitcoin's math at risk?”, 3 December 2026. [coindesk.com](https://www.coindesk.com/tech/2026/12/03/u-s-says-ai-discoveries-affect-cryptography-in-use-is-bitcoin-s-math-at-risk)
25. The Record, report on the CISA, ONCD and NSA cryptography warnings, 2 December 2026, updated 3 December. [therecord.media](https://therecord.media/cisa-oncd-nsa-cryptography-warnings-quantum-resistance-guidance)
26. UK National Cyber Security Centre, “NCSC advises urgent action on migration to post-quantum cryptography”, 2 December 2026. [ncsc.gov.uk](https://www.ncsc.gov.uk/news/ncsc-advises-urgent-action-on-migration-to-post-quantum-cryptography)
27. heise online, “NSA warns of AI discoveries: Military urged to switch to post-quantum now”, 3 December 2026. [heise.de](https://www.heise.de/en/news/NSA-warns-of-AI-discoveries-Military-urged-to-switch-to-post-quantum-now-11547427.html)
28. Anthropic, post on coordinated vulnerability disclosure timelines, 2 December 2026. [anthropic.com](https://www.anthropic.com/research/coordinated-vulnerability-disclosure-timelines)
29. EMVCo, “Quantum computing and EMV chip: what's the threat?”, 3 June 2025. [emvco.com](https://www.emvco.com/knowledge-hub/quantum-computing-and-emv-chip-whats-the-threat/)
30. BIS Innovation Hub, Project Leap phase 2 report, 11 December 2025. [bis.org](https://www.bis.org/publ/othp107.htm)
31. crypto.news, report on SpaceX, the joint statement and exposed Bitcoin keys, 3 December 2026. [crypto.news](https://crypto.news/elon-musk-spacex-quantum-statement-bitcoin-security/)
32. Google Cloud, Load Balancing release notes (post-quantum key exchange enabled by default from autumn 2026), read 3 December 2026. [docs.cloud.google.com](https://docs.cloud.google.com/load-balancing/docs/release-notes)
33. CRN Asia, report on Thales's Luna 8 hardware security module, 2026. [crnasia.com](https://www.crnasia.com/news/2026/cybersecurity/thales-luna-8-thales-has-unveiled-luna-8-hsm)
34. StockAnalysis, “Bitcoin sinks, cybersecurity stocks jump” (pre-market report), 3 December 2026. [stockanalysis.com](https://stockanalysis.com/news/bitcoin-sinks-cybersecurity-stocks-jump-big-tech-encryption/)
35. CNBC, markets live updates, 2–3 December 2026 (read in summary; the site refused direct access). [cnbc.com](https://www.cnbc.com/2026/12/02/stock-market-today-live-updates.html)
36. TechnologyChecker, “Post-Quantum Encryption Stats 2026” (Cloudflare Radar figures), 29 November 2026. [technologychecker.io](https://technologychecker.io/blog/post-quantum-encryption-statistics)
37. IETF, Composite ML-DSA for X.509 (RFC 10073), November 2026. [datatracker.ietf.org](https://datatracker.ietf.org/doc/draft-ietf-lamps-pq-composite-sigs/)
38. Encryption Consulting, “Are Your HSMs PQC-Ready?”, 2026. [encryptionconsulting.com](https://www.encryptionconsulting.com/are-your-hsms-pqc-ready/)
39. CCG Catalyst, “Migration Is Mandatory. The Roadmap Is Silent.”, 30 September 2026. [ccgcatalyst.com](https://www.ccgcatalyst.com/thought-leadership/commentary/migration-is-mandatory-the-roadmap-is-silent/)
40. NIST IR 8547, “Transition to Post-Quantum Cryptography Standards”, final, October 2026. [nvlpubs.nist.gov](https://nvlpubs.nist.gov/nistpubs/ir/2026/NIST.IR.8547.pdf)
41. Mozilla Security Blog, “The end of SHA-1 on the public web”, 23 February 2017. [blog.mozilla.org](https://blog.mozilla.org/security/2017/02/23/the-end-of-sha-1-on-the-public-web/)
42. Mozilla wiki, “Dates for Phasing out MD5-based signatures and 1024-bit moduli”. [wiki.mozilla.org](https://wiki.mozilla.org/CA:MD5and1024)
43. SSL.com, “Deprecating Early TLS”. [ssl.com](https://www.ssl.com/article/deprecating-early-tls/)
44. Visa, Business News digest (migration from Triple DES to AES), October 2025. [visa.com](https://www.visa.com/en-us/resources/visa-merchant-business-news-digest)
45. EMVCo, Worldwide EMV Deployment Statistics, as of the fourth quarter of 2025. [emvco.com](https://www.emvco.com/about-us/worldwide-emv-deployment-statistics/)
46. Oliver Wyman, “Central banks need to get ready now for quantum computing”, November 2026. [oliverwyman.com](https://www.oliverwyman.com/our-expertise/insights/2026/nov/quantum-readiness-financial-system-risk.html)
47. Hong Kong Monetary Authority, speech by Carmen Chu, 27 July 2026. [hkma.gov.hk](https://www.hkma.gov.hk/eng/news-and-media/speeches/2026/07/20260727-1/)
48. Monetary Authority of Singapore, Consultation Paper P019-2026, “Quantum-Safe Migration Guidance and Timelines for the Financial Sector”, November 2026. [mas.gov.sg](https://www.mas.gov.sg/-/media/mas-media-library/publications/consultations/trpd/2026/p019-2026-november-2026-consultation-paper-on-quantumsafe-migration-guidance-and-timelines-for-the-f.pdf)
49. Central Bank of Trinidad and Tobago, Financial Stability Report 2025, November 2026. [central-bank.org.tt](https://www.central-bank.org.tt/wp-content/uploads/2026/11/financial-stability-report-2025-november-11-2026.pdf)
50. Central Bank of Trinidad and Tobago, Annual Report 2025. [papers.ttparliament.org](https://papers.ttparliament.org/wp-content/uploads/2026/04/CBTT-Annual-Report-2025.pdf)
51. Auditor General of Trinidad and Tobago, Report on the Public Accounts 2025, laid 24 April 2026. [papers.ttparliament.org](https://papers.ttparliament.org/wp-content/uploads/2026/04/Auditor-Generals-Report-2025-including-Volumes.pdf)
52. TTT News, report on the EU and CAF grant for an interoperability platform, e-identity programme and government data centre, February 2025. [ttt.live](https://www.ttt.live/?p=98425)
53. Central Bank of Trinidad and Tobago, “Adoption of CPSS-IOSCO Principles for Financial Market Infrastructures”. [central-bank.org.tt](https://www.central-bank.org.tt/wp-content/uploads/2024/11/Adoption-of-CPSS-IOSCO-Principles-for-Financial-Market-Infrastructures-by-the-Central-Bank-of-Trinidad-and-Tobago_1.pdf)
54. Central Bank of Trinidad and Tobago, “Improving the Payment System in Trinidad and Tobago”, presentation, 2021. [central-bank.org.tt](https://www.central-bank.org.tt/cbtt_storage/pdf/improving-payment-system-trinidad-tobago-presentation.pdf)
55. International Monetary Fund, Trinidad and Tobago: 2026 Article IV Consultation, Country Report 26/120, June 2026; and Financial System Stability Assessment, 2020. [imf.org](https://www.imf.org/-/media/files/publications/cr/2026/english/1ttoea2026001.pdf)
56. IETF, RFC 8784, “Mixing Preshared Keys in the Internet Key Exchange Protocol Version 2 for Post-quantum Security”, June 2020. [rfc-editor.org](https://www.rfc-editor.org/rfc/rfc8784)
57. The Quantum Insider, “Post-Quantum Cryptography Timelines”, 7 August 2026. [thequantuminsider.com](https://thequantuminsider.com/2026/08/07/post-quantum-cryptography-timelines/)
58. UK National Cyber Security Centre, “Quantum security technologies”, white paper. [ncsc.gov.uk](https://www.ncsc.gov.uk/whitepaper/quantum-security-technologies)

Economic research · Shane Dante Bideshi · 3 December 2026. Fourth report in a series that began with “Ready for machine-speed attackers?” (28–30 October 2026). It draws only on published sources, describes no method of attack and reports no technical weakness of any named system.
