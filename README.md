Word Count: 3481 words

(Please note that this word count includes the tables on stakeholder analysis and ethical framework (theories and clauses) analysis, since these count towards the report's core content).

# Coursework 2
# 1. Introduction
In this report, we conduct an ethical review with an analysis of three ethical issues unique to MuseScore.com, and by extension, its parent company Muse Group. Each issue is first scrutinised with respect to the platform's background and broader industry context, then followed by reflection on ethical dilemmas contained in the analysis of stakeholders and ethical frameworks (theories and clauses) for each issue. The report concludes with an overarching reflection and issue-specific recommendations.

## 1.1 MuseScore and Muse Group
MuseScore Studio is a free and open-source software (FOSS) music notation tool, allowing composers to compose, arrange, and engrave sheet music. Its development is financially supported by the commercial subscription-based platform MuseScore.com, where users can view, upload or sell, and download or purchase music scores. MuseScore.com advertises itself as the "largest free sheet music catalog", offering a digital repository and social network for sheet music. While MuseScore Studio targets composers, MuseScore.com targets any user searching for sheet music online, whether musicians, students, or educators. Both MuseScore.com (the platform) and MuseScore Studio (the FOSS tool) were acquired in 2017 by Muse Group (formerly Ultimate Guitar), which has since aggressively expanded, acquiring Audacity (2021) and Hal Leonard (2023).

This background offers many ethical complexities. Despite the technical acclaim of MuseScore Studio, MuseScore.com faces criticism for predatory monetisation and design. Muse Group’s management of FOSS assets (including Audacity) raises concerns regarding the commercialisation of open-source communities. The intended purpose of democratising music notation creation and distribution also brings the duty to manage user-generated intellectual property.
 
# 2. Muse Group - Stewardship or "Profiting from Openness"?
## 2.1 Acquisitions: Helping Open-Source or Aggressive Vertical Integration?
From a [press release](https://web.archive.org/web/20180226164533/https://blog.musescore.com/post/171048786232/ultimate-guitar-welcomes-musescore) by MuseScore in 2018, a [comment](https://news.ycombinator.com/item?id=25825533) on Y Combinator by the Chief Executive Officer (CEO) of Muse Group in 2021, and [comments](https://github.com/Xmader/musescore-downloader/issues/5) on GitHub by the then Director of Strategy of MuseScore in 2020, Muse Group has positioned its 2017 acquisition of MuseScore as saving MuseScore.com from imminent shutdown due to copyright infringement (copyrighted works being available for free download).\[1]\[2]\[3] This intervention by Muse Group, then Ultimate Guitar, facilitated licensing deals with music publishers both major and independent, allowing royalties to be collected and distributed to rights holders. While public domain works continue to have no download restrictions, MuseScore.com now requires account registration.

Besides legitimising MuseScore.com, the CEO revealed that post-acquisition MuseScore's full-time team grew 7 times. A [video](https://www.youtube.com/watch?v=Qct6LKbneKQ) on the design process behind MuseScore Studio 4 by Martin Keary, the Vice President of Product at Muse Group, claims that the codebase for MuseScore Studio pre-acquisition had "massive technical debt" from over a decade of piecemeal commits by volunteers.[4] The hiring of a full-time team made larger design overhauls possible. 

However, it is notable that the acquisition of MuseScore gave Ultimate Guitar a combined 300 million annual visitors, over 40 million accounts, and 3 million tabs and compositions.\[14] The subsequent acquisition of Audacity (which was not at risk of copyright shutdown like MuseScore.com) added audio editing to Muse Group's portfolio. Such FOSS acquisitions contribute to Muse Group's expanding empire in the freemium sheet music arranging space as shown below.

| Product | Description | Model | Source | Year |
| --- | --- | --- | --- | --- |
| Ultimate Guitar | Sheet-sharing platform for guitarists created by Eugeny Naidenov, CEO of Muse Group | Proprietary | Launched | 1998 |
| Agile Partners | Software: SteadyTune, AmpKit | Proprietary | Acquired | 2013 |
| Tonebridge | Mobile app for guitar pedal virtual effects | Proprietary | Launched | 2016 |
| MuseScore Studio | Desktop music notation program since 2002 | Open-source | Acquired | 2017 |
| MuseScore.com | Score-sharing platform since 2010 with freemium mobile app | Proprietary | Acquired | 2017 |
| Audacity | Desktop audio editor since 2000 | Open-source | Acquired | 2021 |
| StaffPad | Music notation mobile app | Proprietary | Acquired | 2021 |
| MuseHub | 1. Online marketplace for apps, plugins and sound libraries, 2. Desktop app bundled with MuseScore Studio and Audacity as a downloader | Proprietary | Launched | 2022 |
| Audio.com | Cloud storage provider linked to Audacity and MuseScore Studio | Proprietary | Launched | 2022 |
| Hal Leonard | World's largest print music publisher founded since 1947, including software: Noteflight, Sheet Music Plus | Proprietary | Acquired | 2023 |

## 2.2 Blurring the Boundaries Between FOSS and Commercial Interests
When a user visits the official sites for MuseScore Studio or Audacity, the download page shows a button, "Free Download" or "Download Audacity 3.7.5" respectively, with visually de-emphasised text beneath stating "Download without MuseHub". Clicking the primary buttons installs the desktop application MuseHub, an app store, instead of the standalone FOSS apps. Once MuseHub is installed, the user has to create a MuseHub account and then manually search for "MuseScore Studio" or "Audacity" to install them from within the commercial store. 

<img src="./Images/download_options.png" alt="Download pages for MuseScore Studio and Audacity" width="100%"/>

<img src="./Images/musehub.png" alt="Journey with MuseHub Installer and Downloading MuseScore Studio within MuseHub" width="100%"/>

While this bundling initially appears as a convenient strategy to install a storefront on users' desktops, the aforementioned video reveals a nuanced technical justification. The overhaul of the playback system in MuseScore Studio 4 relied on the Staffpad team (acquired by Muse Group in 2021) recording new orchestral sounds and building new sampler technology. This proprietary technology is ported into MuseScore as the plug-in "Muse Sounds" in the form of free and paid sound packs in MuseHub. This suggests that the bundling of FOSS with MuseHub is a workaround to provide the closed-source playback utility, not just bloatware.

By framing MuseHub as the only path to professional-grade playback in MuseScore Studio, Muse Group conflates an essential utility with a commercial marketplace. A counterargument to this restriction of choice would be that a savvy user can avoid MuseHub (and thus Muse Sounds) entirely by using an older, albeit less capable, version of the software. Given the GPL license, despite the community giving up control to Muse Group, the community has gained a permanently improved asset which remains forkable post-acquisition. 

The use of proprietary technology from StaffPad (a paid app) to create the playback engine for MuseScore (free) counters the "monopolistic hoarding" narrative from Muse Group's history of acquisitions. StaffPad's tech could have been made exclusive to just the paid apps under Muse Group. However, a more jaded view is that this move, while beneficial to the user, can be anti-competitive. By leveraging their paid assets (StaffPad) to subsidise their free assets (MuseScore), Muse Group makes it impossible for other FOSS projects or independent forks to compete. While the new component libraries used in MuseScore 4 are open-source, no standalone community project can afford to record orchestras to create a complex playback engine. 

## 2.3 Stakeholder Analysis and Reflection
| Stakeholder | Positive Impact | Negative Impact | Reflection on Ethical Dilemma |
| --- | --- | --- | --- |
| Users | High-quality, stable FOSS. Copyright-legal scores. | Exposure to Muse Group's proprietary interests just to use FOSS: bundled MuseHub installer, using the playback feature (Muse Sounds) within MuseScore requires a MuseHub account. | Users enjoy continued functionality, but lose autonomy as they are nudged towards commercial interests. |
| Developers | Key community contributors are hired, receiving remuneration. Other contributors receive the assurance of quality given the FOSS apps now have full-time professional teams. | Unpaid labour fuels corporate interests. Volunteers expected the software to remain unencumbered. | Proprietary initiatives, while restricting choice and freedom, are necessary to financially support development. |
| Muse Group | Massive user base and FOSS goodwill acquisition at low cost compared to building from scratch. | Obligation to balance profit with FOSS spirit given community scrutiny. | A corporation has the duty to maximise profit for shareholders. Acquiring FOSS to consolidate market share and then monetising these assets, even if conflicting the FOSS spirit, are just methods to fulfill that duty. |

## 2.4 Ethical Reflection

Given its nuance, this ethical issue relies on ethical theories instead of clauses.

| Theory | Reflection | Conclusion |
| --- | --- | --- |
| Act Utilitarian | Corporate intervention saved MuseScore.com from copyright issues and prevented MuseScore Studio from stagnation. The utility of the continued survival of MuseScore.com, the improvements of MuseScore Studio 4, and salaried developers outweigh the pain of a proprietary storefront (MuseHub) and a dark-patterned score-sharing platform (MuseScore.com). | Ethical |
| Virtue Ethics | Transparency and honesty are compromised. When users install MuseScore Studio or Audacity, they expect just the standalone app installed. The design choices on the download pages obfuscate this. | Unethical |


# 3. MuseScore.com – Beyond Dark Patterns, Into Deception
This section first scrutinises how the evolution in quantity and severity of dark patterns in MuseScore.com pre- and post-acquisition by Muse Group indicate a calculated, systemic approach to maximising revenue through exploiting user vigilance and inertia. It then highlights potentially legally dubious financial practices which progress past mere UI manipulation into outright deception of customers.

## 3.1 Strategically Worsening Dark Patterns
The oldest archived version of MuseScore.com’s [pricing page](https://web.archive.org/web/20111002014615/http://musescore.com/upgrade) in 2011 advertises a $49/year subscription - $29/year for the first 100 subscribers - noting that buyers will "support the future development of MuseScore".[5]  It offers an ad-free website, unlimited upload capacity, and user statistics. Scores were not monetised then. Post-acquisition, the following dark patterns can be observed, with each element identified with its corresponding category defined in the Mathur et al. taxonomy (2019), along with the time period it first appeared on the site.[6] The year column is roughly split into 3 periods - 2016+ (pre-acquisition), 2020+ (early acquisition) and 2025 (present day), with some exceptions in cases where evidence is hard to find. The "Source (Not Present)" column contains evidence that the site did *not* have a certain pattern before, while "Source (Present)" contains evidence that the site has it at the claimed time period.

| Category | Type | Example from MuseScore.com | Year   | Source (Not Present) | Source (Present) |
| -------- | ---- | -------------------------- | ------ | -------------------- | ---------------- |
| Sneaking | Sneak into Basket     | Advertising and defaulting to the discounted price for a score, which bundles it with the purchase of a significantly more expensive subscription (with a free trial). | 2025+ | [Main Page](https://web.archive.org/web/20201004052457/https://musescore.com/) | [User Testimony](https://www.reddit.com/r/Musescore/comments/1nw48n6/wtf_musescorecom/), Screenshot (below table) |
| Sneaking | Hidden Subscription   | Offering users a free trial on initial signup to a plan, then charging users on expiry. | 2016+ | N/A | [Pricing Page](https://web.archive.org/web/20160705165726/https://musescore.com/upgrade) | 
| Urgency  | Countdown Timers      | Employing countdown timers for discount offers present on many of their pages on any particular day. | 2025+ | [Main Page](https://web.archive.org/web/20201004052457/https://musescore.com/), [Youtube](https://www.youtube.com/watch?v=ANyrGqQaYpI) | [Main Page](https://web.archive.org/web/20250930070354/https://musescore.com/) |
| Urgency  | Limited Time Message  | Offering seemingly one-time discounts to users upon actions such as leaving the checkout page. | 2025+ | Unavailable | Screenshot (Below Table) |
| Misdirection | Trick Wording     | An overwhelming number of subscription services and associated pricing models, from daily charges to yearly to "Charge Today". A premium currency ("Credits") which expires, is listed with a low-contrast font. | 2025+ | [Upgrade Page](https://web.archive.org/web/20200602051810/https://musescore.com/upgrade?feature=badge) (No indication of other subscriptions), [Reddit](https://www.reddit.com/r/Musescore/comments/13rm43y/what_are_musescore_pro_credits/) (Credits being new in 2023) | [Pricing Page](https://web.archive.org/web/20250930113658/https://musescore.com/pro/landing/pricing), [Credit Page](https://web.archive.org/web/20250307221943/https://musescore.com/pro/landing/credits) |
| Misdirection | Pressured Selling | MuseScore PRO+ is MuseScore.com's most advertised subscription service, with their cheaper services such as MuseScore LEARN Lite only being accessible through a hard-to-find pricing comparison page. | 2025+ | [Upgrade Page](https://web.archive.org/web/20200602051810/https://musescore.com/upgrade?feature=badge) (No indication of other subscriptions) | [Main Page](https://web.archive.org/web/20250806060332/https://musescore.com/) (Free Trial, offer for PRO), [Pricing Page](https://web.archive.org/web/20250930113658/https://musescore.com/pro/landing/pricing), [Credit Page](https://web.archive.org/web/20250307221943/https://musescore.com/pro/landing/credits) (Other cheaper subscriptions) |
| Social Proof | Testimonials   | Having user testimonials of unclear origin on their page advertising MuseScore PRO+. | 2025+ | [Upgrade Page](https://web.archive.org/web/20200602051810/https://musescore.com/upgrade?feature=badge) | [Upgrade Page](https://web.archive.org/web/20250131173608/https://musescore.com/upgrade?funnelState=plan) |
| Obstruction  | Hard to Cancel | Many users report difficulties cancelling their subscriptions or getting an advertised refund, often requiring emailing or calling MuseScore.com's support team. | 2021+ | Lack of online complaints pre-2017 | [Blog Post](https://gadanidis.ca/blog/musescore/) |
| Forced Action | Forced Enrolment | Requiring the user to create an account utilising personal information such as their preferred instrument to view many basic pages, e.g. viewing the specifics of their subscription offers. | 2025+ | [Upgrade Page](https://web.archive.org/web/20200602051810/https://musescore.com/upgrade?feature=badge) | [Upgrade Page](https://web.archive.org/web/20250131173608/https://musescore.com/upgrade?funnelState=plan) |

Sneak into Basket:

<img src="./Images/forcedfreetrial.png" alt="Forced Free Trial" width="50%"/>

Limited Time Message:

<img src="./Images/limitedtime_full.png" alt="Limited Time" width="50%"/>


As detailed, MuseScore.com contains dark patterns within nearly every category within the taxonomy. Furthermore, there is a clear progression in severity, with most of the patterns only being added recently, being absent in the few years post-acquisition. This suggests a deliberate strategy.

## 3.2 Excessively Predatory and Deceptive Practices
A consequence of user interfaces designed to manipulate consumers into undesired actions is that users will be charged for plans they did not intend to purchase, and will thus request a refund. From various user testimonies and [complaints](https://www.reddit.com/media?url=https%3A%2F%2Fi.redd.it%2Fl6vasykvrd3e1.jpeg) sourced, MuseScore.com has a known reputation for not granting refunds, and instead making an offer of a partial refund or a free extension on the existing subscription.[7]  MuseScore's Reddit community has permanently pinned [warnings](https://www.reddit.com/r/Musescore/comments/1g6n8k5/beware_of_musescorecoms_deceptive_practices_how/?ref=share&ref_source=link) on their practices and [advice](https://www.reddit.com/r/Musescore/comments/1oim4vj/how_not_to_get_unnecessarily_charged_on/?ref=share&ref_source=link) on how to avoid being charged deceptively.\[8]\[9] Users report only receiving a full refund when requesting a chargeback from the payment processor directly. 

While such exploitative financial practices remain a legal method to sustain the for-profit Muse Group, a comparison below with competing music score distributions services reveal that MuseScore.com’s methods are overly aggressive and beyond the industry norm.

| Service                                   | Description                                                                             | Dark Patterns                                                                                                                                                                                                                                | Competitive Status                                                                                                                                           |
| ----------------------------------------- | --------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| International Music Score Library Project | A digital library for public-domain music scores.                                       | None. A subscription plan is available to support the organization, but is not directly advertised and plan details are straightforward.                                                                                                     | Non-competitor, as it is non-commercial.                                                                                                                     |
| Musicnotes.com                            | A digital storefront for sheet music.                                                   | Countdown banners, discount popups, some convoluted pricing models ('Pro Credit's, discount on subscription). However, payment plans are transparent, with clear pricing and feature listing, and less intrusive marketing.                  | Direct competitor. Highly similar to MuseScore, but primarily works with PDF files.                                                                          |
| Sheet Music Plus                          | A digital storefront for sheet music, acquired by Muse Group. Focus on physical copies. | Countdown banners, a discount coupon expiring in only 10 minutes, "lowered price under premium" bait and switch for buying scores similar to MuseScore.com, and more. Notably, they had many dark patterns before their acquisition as well. | Non-competitor, given Muse Group acquisition.                                                                                                                |
| 8notes.com                                | A digital storefront for sheet music, with _free selections as the priority_.           | Few to none. Lists unsourced testimonials, but advertising is very unintrusive, and provides only a single subscription plan.                                                                                                                | Direct competitor. Less aggressive financial strategy due to its stated commitment to providing free content and use of website ads to support the business. |


| Deceptive Practice (MuseScore.com)     | Severity                                                                                                                                                                                                                                                     |
| -------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Sneak into Basket (bundled subscription) | This is *extremely* misleading and financially damaging for consumers. As evidenced by the referenced user experience, users expecting a mere 2$ purchase of a score can be hit with as much as a 39.99$ one.                                                  |
| Difficult Refund Policy                | After getting hit with an unwanted purchase, getting a refund is difficult or outright impossible, preventing users from recouping costs from their accidental purchase.                                                                                   |
| Confusing Pricing                      | The 7 different subscriptions, massively varying pricing models and extremely long list of differing benefits is so severe, that we have not found a comparable site in our research. It is a herculean task to calculate the real value of one's purchase.  |

## 3.4 Stakeholder Analysis and Reflection
| Stakeholder | Positive Impact | Negative Impact | Reflection on Ethical Dilemma |
| ----------- | --------------- | --------------- | --------------- |
| Users       | The continued development and upkeep of Muse Group products and services, along with the growth of content libraries on MuseScore.com. | Financial harm from unwanted or unnecessary subscriptions, having to constantly stay vigilant and be aware of manipulation to avoid further losses, a worsened experience due to the constant intrusion of advertising. | Users benefit from the continued development, but are also the ones taking the fall for it through financial loss. Vulnerable populations such as the young or elderly are especially targeted by such deceptive practices, due to difficulties involved in avoiding them, such as carefully reading fine print. | 
| Developers  | Muse Group can both afford to pay its existing developers and also to hire new ones. | Professional developers of MuseScore.com may feel guilt over intentionally exploiting users, volunteer developers of FOSS projects may dislike their work being associated with such deceptive practices. | The work that MuseScore.com developers produce intentionally exploits users, yet it is part of the reason that that they are able to be paid in the first place. | 
| Muse Group  | Higher revenue, leading to higher profits and the ability to fund further development. | Negative reputational damage within the community. | While they certainly benefit through such practices, could they have acted in a more ethical manner while achieving a similar level of success, through not garnering such negative reputation? |
| Competitors | Can avoid the deceptive practices of MuseScore.com as a way to differentiate their own product. | Hard-to-cancel subscriptions and other techniques cause vendor lock-in, preventing users from choosing a service freely and thus impeding fair competition. | N/A |

## 3.5 Ethical Reflection
| Ethical Clauses | Reflection |
| ----------- | ---------- | 
| 1.02        | The extensive use of dark patterns suggests that monetisation and user retention, even at the expense of potential financial harm to users, were prioritised during development over the "public good", however, the employer has a strong interest in improving profits and the individual software engineers require salaries during their employment. |
| 1.06        | The spirit of "avoid(ing) deception" is violated as hidden subscriptions and trick wording are inherently dishonest. Forced enrolment and hard-to-cancel subscriptions, which may disproportionately affect vulnerable groups of people, such as the young or elderly, also defeat the idea of "be(ing) fair". |
| 3.12        | Information required on signup such as the user's preferred instrument and employment status is not essential for the operation of the site, and may constitute disrespecting privacy. |
| 6.07        | The trick wording used is inherently "deceptive" and "misleading", while the testimonials of unclear origin may be "vacuous" and "doubtful". |

The deception of users directly conflicts many ethical clauses. Furthermore, the increased efficacy of such deception on vulnerable populations reveals a disproportionate, unfair impact. However, the monetisation of their service(s) is the duty of a for-profit company to sustain its shareholders and employees. The counterpoint to this is that other for-profit competitors are able to monetise while not being exploitative to MuseScore.com’s extent.

# 4. Intellectual Property and User Exploitation

MuseScore relies entirely on a community-driven model, where the platform's value is derived from User-Generated Content (UGC). Intellectual Property (IP) frameworks, such as those outlined by the World Intellectual Property Organization (WIPO), exist to encourage creation by ensuring fair usage and compensation.[10] However, the power dynamic between the platform and the creator on MuseScore raises significant ethical concerns regarding the extraction of value without compensation.

MuseScore has licensing agreements with major music publishers. However, it realistically cannot have agreements with every single independent copyright holder. This creates opacity: if a user arranges a song by an indie artist not covered by those major publisher deals, MuseScore might still charge a fee to download it, with the artist not receiving their fair share due to the lack of a system for remuneration.

MuseScore charging for a community score based off music from an indie artist:
<center>
<img src="./Images/community_score_price.png" alt="Download page of 'The World Revolving - Deltarune (piano)'." width=35%>
</center>

From the Terms of Service (ToS), by uploading content, users grant MuseScore a "perpetual, irrevocable, worldwide, royalty-free, sublicensable, and transferable license" to use and reproduce the content.[11] More concerning is the contradiction found within the ToS regarding the sale of this content: while Clause 7.2 states the license does not allow the sale of UGC outside the platform, Clause 7.4 explicitly states that MuseScore reserves the right to sell any UGC to third parties.[11] This effectively allows MuseScore to monetise user labor without sharing revenue.

Furthermore, there are ethical concerns regarding the potential use of this vast library of scores for training Machine Learning models, as [commented](https://github.com/Xmader/musescore-downloader/issues/5) on GitHub by the then Director of Strategy of MuseScore in 2020. Even if the stated intention by MuseScore was to compile scores into clean datasets for universities to support academic research, within the user journey there is no explicit soliciting of user consent at the point of upload, no explicit opt-out choice, and no explicit statement in the ToS. This indicates a lack of transparency.

A counterargument to the point that MuseScore exploits users by forcing them to give away rights for free is the existence of ArrangeMe, which is a digital print publishing program - created and owned by Hal Leonard - that allows any arranger to publish and sell their arrangements (both original and arrangements of copyrighted music) through sheet music platforms such as Sheet Music Plus.[12] ArrangeMe handles all copyright matters for the user so they can be published legally, taking some percentage of the cut. ArrangeMe users can earn some amount of money from their arrangements as stated in ArrangeMe's ToS, Section 4.2.[13] Therefore, a user who wishes to monetise their work has a direct, supported pathway to do so via ArrangeMe. Users who choose to upload to MuseScore.com instead are implicitly prioritising community visibility.

## 4.2 Stakeholder Analysis and Reflection

| Stakeholder | Positive impact | Negative impact | Reflection on Ethical Dilemma |
| --- | --- | --- | --- |
| Arrangers | Access to a global audience and community feedback. Free notation tools. Option to monetise via ArrangeMe (if well-informed). | ToS grants MuseScore perpetual licensing with no revenue share. Scores potentially used for AI/ML training without explicit consent. | Arrangers must agree to a ToS which obscures relevant points just to participate in the community. |
| Muse Group | Ability to monetise the platform through fees and data collection. Monetisation of UGC financially supports operations and employees. Accumulation of a massive dataset for market share and future purposes. | Perceived exploitation could lead to users choosing competitors. | The business needs to monetise user content, consisting of legally obtained assets, against the moral obligation to compensate arrangers originally creating that value. |
| Copyright holders | Major publishers receive royalties from digital downloads that are now made available legally. | Independent artists not covered by major publisher deals may have their work monetised without receiving payment. | The ideal scenario would be to ensure all original content creators are fairly compensated, yet such a mechanism may be unrealistic. |

## 4.3 Ethical Reflection using Clauses

| Ethical Clauses | Reflection |
| ------ | ------ |
| 2.03 |  While accepting the ToS indicates "consent", the confusing and lengthy wording casts doubt on whether any given user is sufficiently informed. |
| 3.13 | As stated above, MuseScore's usage of UGC "in ways properly authorised" may be doubted. |

While MuseScore's use of UGC is detailed in its ToS, it can be argued that the wording is confusing and lengthy, with conflicting clauses (see figure below of clauses 7.2 and 7.4). Furthermore, it is difficult to find the ToS as a regular user on the platform. Nowhere on the platform is a user required to agree to the ToS. MuseScore may also be using UGC to train AI/ML, which is not stated anywhere on their platform. When users publish their score through MuseScore, there is also no mention of AI at this specific point of action.

Conflicting clauses 7.2 and 7.4:
<center>
<img src="./Images/musescore_conflicting_clause.png" alt="License provided to MuseScore" width="1000"/>
</center>

No AI/ML notice on the score publishing page:
<center>
<img src="./Images/publishing_score_page.png" alt="License provided to MuseScore" width="1000"/>
</center>

The lack of transparency and respect of UGC by MuseScore does not follow the SE Code of Ethics.

## 4.4 Ethical Reflection using Theories

| Theory | Reflection | Conclusion |
| --- | --- | --- |
| Act Utilitarian | Benefit: monetising all user-arranged scores of copyrighted music saves time and follows licensing agreements. However, some users may stop using the site because of the lack of transparency. Using UGC to train AI/ML for educational purposes, providing ArrangeMe to aid MuseScore users to monetise their arrangements &mdash; these all aid in continuing Muse Group's goal of sharing more music. | Ethical |
| Kantian | MuseScore's lack of transparency about licensing agreements and UGC use in AI/ML training indicates treating users as data sources (means) rather than acknowledged contributors (ends), despite the availability of the ArrangeMe platform for compensation. | Unethical |

# 5. Additional General Reflection
Applying both the SE Code of Ethics and broader ethical theories revealed distinct layers of complexity across the three issues. For the issue of monopolistic dominance, the SE Code proved difficult to apply strictly, as business acquisitions do not inherently violate specific clauses. Here, Act Utilitarianism provided a clearer framework, justifying the "harm" of proprietary bundling (MuseHub) as a necessary cost for the "greater good" of saving the platform. However, this Utilitarian defence collapses when applied to dark patterns. While one could argue aggressive monetisation is necessary to fund free software, the report establishes that MuseScore’s practices far exceed industry norms. Moreover, even if such patterns were standard, professional ethics demands resisting their normalisation. While businesses must remain competitive, a compromise must be struck where financial viability is not built on the exploitation of user vulnerability. The prevalence of a harmful practice does not equate to its ethical validity.

These frameworks highlight a significant conflict between the corporate duty to maximise profit and the professional duty to respect user autonomy. Kantian ethics was particularly powerful in analysing the UGC issue, countering the view that uncompensated data usage is acceptable if the individual harm is negligible. It emphasised that treating users merely as data sources (means) rather than contributors (ends) is unethical. This critique extends to the treatment of FOSS assets; viewing open-source communities merely as reservoirs for commercial extraction sets a dangerous precedent that could erode the trust essential for the FOSS ecosystem. Professional responsibility, therefore, involves more than just legal compliance; it requires actively resisting features that cross from persuasion into coercion, ensuring the product respects the autonomy of the community that built it.
  
# 6. Recommendations

Following the analysis on MuseScore, these are the proposed recommendations to improve their ethical standing.

**Suggestion 1: Implement On-Demand Download for MuseHub**

The primary download option for the FOSS MuseScore Studio and Audacity, with its vague wording of "Free Download", should not bundle the MuseHub desktop app. When users explicitly try to access proprietary content (like Muse Sounds sound packs) within MuseScore Studio, they are already redirected to the MuseHub website in the browser. Any prompting to download the MuseHub desktop app should be at this point of action.

This removes the manipulative design pattern and clearly delineates FOSS from commercial interests (aligned with Virtue Ethics of honesty), while preserving the ability to integrate and monetise proprietary assets via an explicit, opt-in choice.

**Suggestion 2: Keep in Line with Monetisation Standards**

MuseScore should revise its monetisation strategies to be more in line with industry standards. This includes:

- Reducing the number of subscription plans to a maximum of 3, with clear pricing and distinct benefits for each plan. This reduces confusion and allows users to make informed decisions.
- Removing overly deceptive dark patterns such as Sneak into Basket (bundled subscription), which can cause significant financial harm to users.
- Avoid using deceptive practices outside of their website interface, such as making it overly difficult to receive a refund.

These practices would allow MuseScore to profit through their business model while treating its users as an equal, providing a fair and transparent service.

**Suggestion 3: Clarity regarding MuseScore's ToS**

Clauses in MuseScore's ToS should be incorporated with the User Interface at the point of user action. This includes subscription policies, virtual currencies and uploading community scores. 

One example would be to respect user agency by providing a clear notice on the Upload Screen ("By uploading this score, you agree to allow MuseScore to compile this for datasets that may be used to train models. Learn how we use this for Academic Research."). This explicitly communicates the AI training usage to users at the point of action, aligning with Kantianism where users are treated as ends not means, while also highlighting Muse Group's contribution to universities to support academic research.

# References
1. Press Release (MuseScore Blog, 2018) E. Naidenov, “Welcoming MuseScore to the UG Family!,” MuseScore Blog. [Online]. Available: https://web.archive.org/web/20180226164533/https://blog.musescore.com/post/171048786232/ultimate-guitar-welcomes-musescore [Accessed: 17 Nov. 2025].
2. Comment on Y Combinator (Hacker News, 2021) E. Naidenov, “Comment on MuseScore 3.6 Discussion,” Hacker News (Y Combinator). [Online]. Available: https://news.ycombinator.com/item?id=25825533 [Accessed: 17 Nov. 2025].
3. Comments on GitHub (GitHub, 2020) D. Ray, “Comment in Issue: How to respond to the takedown request email? #5,” GitHub. [Online]. Available: https://web.archive.org/web/20250628015044/https://github.com/Xmader/musescore-downloader/issues/5 [Accessed: 17 Nov. 2025].
4. Video on MuseScore Studio 4 (YouTube, 2022) Tantacrul, “How We Made MuseScore 4 - Music App Design is Challenging!,” YouTube. [Video File]. Available: https://www.youtube.com/watch?v=Qct6LKbneKQ [Accessed: 17 Nov. 2025].
5. Upgrade Page (MuseScore.com, 2011), MuseScore, "Go Pro on MuseScore.com", MuseScore.com. [Online]. Available: https://web.archive.org/web/20111002014615/http://musescore.com/upgrade [Accessed: 28 Nov. 2025]
6. Brignull, H., Leiser, M., Santos, C., & Doshi, K. (2023, April 25). Deceptive patterns – user interfaces designed to trick you. deceptive.design. Retrieved October 28, 2025, from https://www.deceptive.design/
7. Image on Reddit (Reddit, 2024), NotDeletedMoto, "Heads up, this is the email you’ll get if you ask for a refund the day you auto-renew", Reddit. [Online]. Available: https://www.reddit.com/media?url=https%3A%2F%2Fi.redd.it%2Fl6vasykvrd3e1.jpeg [Accessed: 28 Nov. 2025].
8. Post on Reddit (Reddit, 2024), Unknown User, "Beware of MuseScore.com's Deceptive Practices: How to get refund.", Reddit. [Online]. Available: https://www.reddit.com/r/Musescore/comments/1g6n8k5/beware_of_musescorecoms_deceptive_practices_how/?ref=share&ref_source=link [Accessed: 28 Nov. 2025].
9. Post on Reddit (Reddit, 2025), irisgirl86, "How not to get unnecessarily charged on musescore.com", Reddit. [Online], Available: https://www.reddit.com/r/Musescore/comments/1oim4vj/how_not_to_get_unnecessarily_charged_on/?ref=share&ref_source=link [Accessed: 28 Nov. 2025].
10. WIPO (2020). What is Intellectual Property? https://www.wipo.int/edocs/pubdocs/en/wipo_pub_450_2020.pdf
11. MuseScore Terms of Service (2025). Retrieved 1 December 2025 from https://web.archive.org/web/20251002024054/https://musescore.com/legal/terms
12. About ArrangeMe (2025). Retrieved 1 December 2025 from https://web.archive.org/web/20251002224206/https://www.arrangeme.com/about.
13. ArrangeMe Terms of Use (2025). Retrieved 1 December 2025 from https://web.archive.org/web/20250809141132/https://www.arrangeme.com/terms.
14. Muse Group (2023, December). Hal Leonard joins Muse Group: Uniting two content leaders on a shared Mission to Improve the Lives of Music Makers. Retrieved 31 October 2025 from https://www.mu.se/post/hal-leonard-joins-muse-group
