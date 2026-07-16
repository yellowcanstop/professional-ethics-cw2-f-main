https://github.com/COMP3041-2025-2026/professional-ethics-cw2-fContent: WIP Report Layout

Notes:
- Every one of these points is lacking lots of details and things to mention - the concept is to just get the ordering out first.
- I believe that it's best to cover each issue one by one, like in CW1.

CW2 Details Structure:
- Introduction
  - Overview of the system and its place in the landscape, more in depth than CW1
- Involved stakeholders
  - For each ethical issue
  - How it impacts each stakeholder, identify dilemmas, add new perspectives/examples coming from CW1
- Analysis w/ SE Code of Ethics
  - Examine key ethical themes (privacy, accountability, fairness, etc) related to the system
  - Use the SE Code of Ethics as the guide
  - How does the software *align with* or *diverge* from industry-specific ethical standards?
- Apply selected ethical theories (when needed, but best to include anyway imo)
  - The 5 framework analysis from class?
  - Apply to the most unsolved ethical dilemmas, I imagine in this case it would be the open source takeover issue
- Critical Reflection
  - Reflect on how SE Code of Ethics and ethical theories influence understanding of ethical issues, explain conflicting insights between these two approaches and how they shape perspective on professional responsibilities.
- Recommendations for improving ethical standing

# 1. Introduction
MuseScore.com is a commercial platform which distributes music scores associated with MuseScore Studio, a free and open-source music notation software. They are headed by their parent company Muse Group. This report aims to perform an ethical review of the MuseScore.com service. It highlights specific issues with regards to its site and corporate practices, and how they take place within the broader context of the music software industry. Each topic contains a stakeholder analysis, identifies relevant ethical issues and analyzes them using various ethical frameworks. It concludes with general reflections and a set of recommendations. 

## 1.1 MuseScore and Muse Group
MuseScore Studio (or MuseScore.org) is a FOSS music notation software, allowing composers to produce music scores in its native MCSZ file format and other file formats for sharing. Its development is financially supported by its commercial site MuseScore.com (hereafter referred to as MuseScore), where users can view, upload/sell and download/purchase associated music scores. MuseScore profits from various subscription models which provide benefits such as additional site features and purchase discounts. 

MuseScore advertises itself as the "largest free sheet music catalog" and thus operates in the same market as other free or commercial sheet music libraries. While MuseScore Studio is used by composers, MuseScore.com reaches an audience of musicians, students and educators who use sheet music. The discovery of sheet music itself usually serves as the first point of contact between a user and the MuseScore site, giving it a broad reach to anyone searching for sheet music online. 

Muse Group originated as Ultimate Guitar, which is a similar service providing guitar tabs and chord sheets. It acquired MuseScore Studio and MuseScore.com in 2017 and rebranded to Muse Group in 2021. It expanded rapidly through acquisitions such as Audacity(2021), a major FOSS audio editor, and Hal Leonard(2023), the largest sheet music publisher in the world. 

## 1.2 Why an Ethical Review?
While MuseScore Studio is highly praised within the online music community, many have criticized MuseScore.com for the site's predatory monetization practices and design. Its parent company Muse Group has shown a similar trend in acquiring the FOSS audio editor Audacity and launching a sister service audio.com, a commercialized audio distribution platform. Site profits are used to support respective in-house development groups, contributing to the development of the software, but the ethics of their financial practice should be called into question. Furthermore, their apparent commercial interests may impact the future integrity of the FOSS software that they manage.

In addition, Muse Group's operation of multiple music sharing platforms face the same ethical issues that arise from hosting user-generated content. Their handling of user data, intellectual property, copyright and plagiarism should be subject to scrutiny. 
 
# 2. Muse Group - Stewardship or "Profiting from Openness"
## 2.1 Acquisitions: Helping Open-Source or Aggressive Vertical Integration
Muse Group has positioned itself as a savior with its acquisition of the company MuseScore BVBA, which owns the trademark for the name MuseScore and owns MuseScore.org (the free-and-open-source software (FOSS) MuseScore Studio) and MuseScore.com (the score-sharing platform). From a [press release](https://web.archive.org/web/20180226164533/https://blog.musescore.com/post/171048786232/ultimate-guitar-welcomes-musescore) by MuseScore in 2018, a [comment](https://news.ycombinator.com/item?id=25825533) on Y Combinator by the Chief Executive Officer (CEO) of Muse Group in 2021, and [comments](https://github.com/Xmader/musescore-downloader/issues/5) on GitHub by the then Director of Strategy of MuseScore in 2020, at the time MuseScore was acquired, MuseScore.com was on the verge of being shut down due to massive copyright infringement. 

The intervention by Muse Group (then Ultimate Guitar) facilitated deals with major music publishers and thousands of independent publishers to license the catalog on MuseScore.com. With this, there is no more free access to copyrighted works as royalties have to be collected and distributed to rights holders. Original and public domain songs continue to have no download restrictions, but MuseScore.com now requires user account registration. Since acquisition till January 2021, the CEO revealed that MuseScore's full-time team grew 7 times and its open-source contributor community grew 2 times. A [video](https://www.youtube.com/watch?v=Qct6LKbneKQ) on the design process behind MuseScore Studio 4 by Martin Keary, the Vice President of Product at Muse Group, revealed that the codebase for MuseScore pre-acquisition had "massive technical debt" from over a decade of piecemeal commits by volunteers. The hiring of a full-time team allowed larger design overhauls over "two and a half years" for a more stable MuseScore Studio 4. 

However, it is notable that the acquisition of MuseScore gave Ultimate Guitar a combined 300 million annual visitors, over 40 million accounts, and 3 million tabs and compositions. The subsequent acquisition of Audacity (which was not at risk of copyright shutdown like MuseScore) added audio editing to Muse Group's portfolio. Such FOSS acquisitions contribute to Muse Group's expanding empire in the freemium sheet music arranging space as shown in the table below.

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
When a user visits the official sites for MuseScore Studio or Audacity, the download page shows a primary button "Free Download" or "Download Audacity 3.7.5" respectively, with visually de-emphasized plain text beneath stating "Download without MuseHub". Clicking the primary button installs the desktop application MuseHub, an app store, instead of the standalone FOSS apps. Once MuseHub is installed, the user has to create a MuseHub account and then manually search for "MuseScore Studio" or "Audacity" to install these FOSS apps from within the commercial store. 

<img src="../Images/download_options.png" alt="Download pages for MuseScore Studio and Audacity" width="100%"/>

<img src="../Images/musehub.png" alt="Journey with MuseHub Installer and Downloading MuseScore Studio within MuseHub" width="100%"/>

While the bundling of MuseHub with installations of the FOSS MuseScore Studio and Audacity initially appears to be a purely commercial strategy to conveniently install a storefront on users' desktops, the aforementioned video by Martin Keary reveals a nuanced technical justification. In addition to other major UX improvements made by a full-time team, the overhaul of the playback system in MuseScore Studio 4 relied on the Staffpad team (acquired by Muse Group in 2021) recording new orchestral sounds and building new sampler technology. This proprietary technology is ported into MuseScore as the plug-in "Muse Sounds" in the form of free and paid sound packs in MuseHub. This suggests that the bundling of FOSS with MuseHub is a workaround to provide the closed-source playback utility, not just bloatware.

This creates a unique ethical tension. By framing MuseHub as the only path to professional-grade playback in FOSS MuseScore Studio, Muse Group conflates an essential utility with a commercial marketplace. A counterargument to this restriction of choice would be that a savvy user can avoid MuseHub (and thus Muse Sounds) entirely by using an older, albeit less capable, version of the software. Given the GPL license, despite the community giving up control to Muse Group, the community has gained a permanently improved asset which remains forkable post-acquisition. 

The use of proprietary technology from StaffPad (paid app) to create the playback engine for MuseScore (free) counters the "monopolistic hoarding" narrative from Muse Group's history of acquisitions. StaffPad's tech could have been made exclusive to just the paid apps under Muse Group. However, a more jaded view is that this move, while beneficial to the user, can be anti-competitive. By leveraging their paid assets (StaffPad) to subsidise their free assets (MuseScore), Muse Group makes it impossible for other FOSS projects or independent forks to compete. While the new component libraries used in MuseScore 4 are open-source, no standalone community project can afford to record orchestras to create a complex playback engine. 

## 2.3 Stakeholder Analysis
| Stakeholder | Positive Impact | Negative Impact | Ethical Dilemma |
| --- | --- | --- | --- |
| Users | High-quality, stable software which remains FOSS. Copyright-legal scores on MuseScore.com. | Exposure to Muse Group's proprietary interests just to use FOSS: primary install of FOSS is bundled with the storefront MuseHub (which is not explicitly stated on the download pages), using the playback feature (Muse Sounds) within MuseScore requires a MuseHub account, downloading any score (even public-domain work) on MuseScore.com require an account. | Users enjoy the continued functionality of FOSS (with funded improvements) and MuseScore.com, but lose autonomy as they are nudged towards Muse Group's commercial interests. |
| Developers | Key community contributors are hired, receiving remuneration for their work. Other contributors receive the assurance of quality and sustainability given the FOSS now have full-time professional teams. | Unpaid labour fuels corporate interests. Volunteers expected the software to remain unencumbered. | MuseScore.com, MuseHub, and other commercial interests under Muse Group, even if they restrict choice and freedom, are necessary to financially support continued high-quality development. |
| Muse Group | Massive user base and FOSS goodwill acquisition at low cost compared to building from scratch. | Obligation to balance profit with FOSS spirit given community scrutiny. | A corporation has the duty to maximise profit for shareholders. Acquiring FOSS to consolidate market share and then monetising these FOSS assets, even if at odds with the FOSS spirit, are just methods to fulfill that duty. |

## 2.4 Ethical Analysis

Given its nuance, this ethical issue relies on ethical theories instead of clauses.

| Theory | Analysis | Conclusion |
| --- | --- | --- |
| Act Utilitarian | If the claims by Muse Group personnel are true, then corporate intervention saved MuseScore.com from copyright issues (and potential lawsuits) and prevented MuseScore Studio from stagnation given its technical debt. The utility of the continued survival of MuseScore.com, the improvements of MuseScore Studio 4, and salaried developers outweigh the pain of a proprietary storefront (MuseHub) and a dark-patterned score-sharing platform (MuseScore.com). | Ethical |
| Virtue Ethics | Transparency and honesty are compromised. When users install MuseScore Studio or Audacity, they expect just the standalone app installed. The wording and design choices on the official download pages intentionally hide this bundling. | Unethical |


# 3. Monetisation and Dark Patterns
MuseScore offers users additional features and benefits through a subscription model. The oldest archived version of their [pricing page](https://web.archive.org/web/20111002014615/http://musescore.com/upgrade) in 2011 advertises a $49/year subscription - $29/year for the first 100 subscribers - noting that buyers will "support the future development of MuseScore".  It offers an ad-free website, unlimited upload capacity, and user statistics. Scores were not monetized at this time. 

Following the Muse Group acquisition, MuseScore.com introduced various subscription plans with elaborate benefits, incorporating discounts and site-specific credits for purchasing music scores. Scores could now be monetized by their uploaders or copyright holders. More concerningly, MuseScore.com began incorporating unethical marketing techniques within the website to promote their subscription plans. Within the context of web development and websites, these are known as dark patterns.

'Dark Pattern', coined by UX designer Harry Brignull, describes a user interface (UI) that benefits organisations by deceiving and manipulating users - particularly substantially affecting user autonomy, decision-making or choice.\[1\]\[2\]\[3\] They are widely prevalent in modern-day software applications - research in 2022 by the European Council found that 97% of the websites and apps reviewed contained at least one dark pattern.[4] While dark patterns have been normalized, they nevertheless harm individuals, broader groups in society and the software industry as a whole.[1]

The usage of dark patterns by MuseScore.com can be observed through the evolution of their website before and after their acquisition. Each element identified will be matched with its corresponding category defined in the Mathur et al. taxonomy (2019), along with the time period it first appeared on the site. [5] Various user testimonies and complaints regarding general deceptive business practices have also been sourced. 

## 3.1 Dark Patterns
| Category | Type | Example from MuseScore.com | Year   | Source (Not Present) | Source (Present) |
| -------- | ---- | -------------------------- | ------ | -------------------- | ---------------- |
| Sneaking | Hidden Subscription   | Offering users a free trial on initial signup to a plan, then charging users on expiry. | 2016+ | N/A | [Pricing Page](https://web.archive.org/web/20160705165726/https://musescore.com/upgrade) | 
| Urgency  | Countdown Timers      | Employing countdown timers for discount offers present on many of their pages on any particular day. | 2025+ | [Main Page](https://web.archive.org/web/20201004052457/https://musescore.com/), [Youtube](https://www.youtube.com/watch?v=ANyrGqQaYpI) | [Main Page](https://web.archive.org/web/20250930070354/https://musescore.com/) |
| Urgency  | Limited Time Message  | Offering seemingly one-time discounts to users upon actions such as leaving the checkout page. | 2025+ | Unavailable | Screenshot (Below Table) |
| Misdirection | Trick Wording     | An overwhelming number of subscription services and associated pricing models, from daily charges to yearly to "Charge Today". A premium currency ("Credits") which expires, is listed with a low-contrast font. | 2025+ | [Upgrade Page](https://web.archive.org/web/20200602051810/https://musescore.com/upgrade?feature=badge) (No indication of other subscriptions), [Reddit](https://www.reddit.com/r/Musescore/comments/13rm43y/what_are_musescore_pro_credits/) (Credits being new in 2023) | [Pricing Page](https://web.archive.org/web/20250930113658/https://musescore.com/pro/landing/pricing), [Credit Page](https://web.archive.org/web/20250307221943/https://musescore.com/pro/landing/credits) |
| Misdirection | Pressured Selling | MuseScore PRO+ is MuseScore.com's most advertised subscription service, with their cheaper services such as MuseScore LEARN Lite only being accessible through a hard-to-find pricing comparison page. | 2025+ | [Upgrade Page](https://web.archive.org/web/20200602051810/https://musescore.com/upgrade?feature=badge) (No indication of other subscriptions) | [Main Page](https://web.archive.org/web/20250806060332/https://musescore.com/) (Free Trial, offer for PRO), [Pricing Page](https://web.archive.org/web/20250930113658/https://musescore.com/pro/landing/pricing), [Credit Page](https://web.archive.org/web/20250307221943/https://musescore.com/pro/landing/credits) (Other cheaper subscriptions) |
| Social Proof | Testimonials   | Having user testimonials of unclear origin on their page advertising MuseScore PRO+. | 2025+ | [Upgrade Page](https://web.archive.org/web/20200602051810/https://musescore.com/upgrade?feature=badge) | [Upgrade Page](https://web.archive.org/web/20250131173608/https://musescore.com/upgrade?funnelState=plan) |
| Obstruction  | Hard to Cancel | Many users report difficulties cancelling their subscriptions or getting an advertised refund, often requiring emailing or calling MuseScore.com's support team. | 2021+ | Lack of online complaints pre-2017 | [Blog Post](https://gadanidis.ca/blog/musescore/) |
| Forced Action | Forced Enrolment | Requiring the user to create an account utilising personal information such as their preferred instrument to view many basic pages, e.g. viewing the specifics of their subscription offers. Requiring the user to enrol in a free trial for a subscription to purchase a single score, in order to achieve the stated price. | 2025+ | [Upgrade Page](https://web.archive.org/web/20200602051810/https://musescore.com/upgrade?feature=badge) | [Upgrade Page](https://web.archive.org/web/20250131173608/https://musescore.com/upgrade?funnelState=plan), Screenshot (Below Table) |

Limited Time Message:

<img src="../Images/limitedtime_full.png" alt="Limited Time" width="50%"/>

Score purchase free trial requirement:

<img src="../Images/forcedfreetrial.png" alt="Forced Free Trial" width="50%"/>

The table above contains all dark patterns from MuseScore we have identified that fit into the taxonomy. The year column is roughly split into 3 periods - 2016+ (pre-acquisition), 2020+ (early acquisition) and 2025 (present day), with some exceptions in cases where evidence is hard to find. The "Source (Not Present)" column contains evidence that the site did *not* have a certain pattern before, while "Source (Present)" contains evidence that the site has it at the claimed time period.

As can be seen, MuseScore covers nearly every category within the taxonomy. Furthermore, there is a clear progression in severity, with the majority of the most egregious examples only being added recently, not even being present on the site a few years post-acquisition. This suggests that the addition of specific dark patterns is not an accident, and is part of a larger plan, whether to increase revenues, retain users or otherwise..

## 3.2 User Testimonies
A consequence of deceptive website practices is that users will be charged for plans they did not intend to purchase, and will thus request a refund. MuseScore.com has a known reputation for not granting refunds, and instead making an offer of a partial refund or a free extension on the existing subscription. [Source](https://www.reddit.com/media?url=https%3A%2F%2Fi.redd.it%2Fl6vasykvrd3e1.jpeg) MuseScore's Reddit community has permanently pinned [warnings](https://www.reddit.com/r/Musescore/comments/1g6n8k5/beware_of_musescorecoms_deceptive_practices_how/?ref=share&ref_source=link) on their practices and [advice](https://www.reddit.com/r/Musescore/comments/1oim4vj/how_not_to_get_unnecessarily_charged_on/?ref=share&ref_source=link) on how to avoid being charged deceptively. Users report only receiving a full refund when requesting a chargeback from the payment processor directly. 

## 3.3 Industry Practices
MuseScore.com's increasingly exploitative financial practices ostensibly aim to increase profit. As Muse Group is a for-profit institution, they have a right to seek revenue growth through reasonable means. Profits will support further development, including a team of 200 on payroll[citation needed]. However, in comparison to other music score distribution services, it becomes apparent that MuseScore's site practices are excessively deceptive. 


| Service                                   | Description                                                                             | Dark Patterns                                                                                                                                                                                                                                | Competitive Status                                                                                                                                           |
| ----------------------------------------- | --------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| International Music Score Library Project | A digital library for public-domain music scores.                                       | None. A subscription plan is available to support the organization, but is not directly advertised and plan details are straightforward.                                                                                                     | Non-competitor, as it is non-commercial.                                                                                                                     |
| Musicnotes.com                            | A digital storefront for sheet music.                                                   | Countdown banners, discount popups, some convoluted pricing models ('Pro Credit's, discount on subscription). However, payment plans are transparent, with clear pricing and feature listing, and less intrusive marketing.                  | Direct competitor. Highly similar to MuseScore, but primarily works with PDF files.                                                                          |
| Sheet Music Plus                          | A digital storefront for sheet music, acquired by Muse Group. Focus on physical copies. | Countdown banners, a discount coupon expiring in only 10 minutes, "lowered price under premium" bait and switch for buying scores similar to MuseScore.com, and more. Notably, they had many dark patterns before their acquisition as well. | Non-competitor, given Muse Group acquisition.                                                                                                                |
| 8notes.com                                | A digital storefront for sheet music, with _free selections as the priority_.           | Few to none. Lists unsourced testimonials, but advertising is very unintrusive, and provides only a single subscription plan.                                                                                                                | Direct competitor. Less aggressive financial strategy due to its stated commitment to providing free content and use of website ads to support the business. |


| Deceptive Practice                     | Severity                                                                                                                                                                                                                                                     |
| -------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Sneak into Cart (premium subscription) | This is *extremely* misleading and financially damaging for consumers. As evidenced by the many user experiences, users expecting a mere 2$ purchase can be hit with as much as a 39.99$ one.                                                                |
| Difficult Refund Policy                | After getting hit with an unwanted purchase, getting a refund is difficult or outright impossible, preventing users from recouping costs from their accidental purchase.                                                                                     |
| Confusing Pricing                      | The 7 different subscriptions, massively varying pricing models and extremely long list of differing benefits is so severe, that we have not found a comparable site in our research. It is a herculean task to calculate the real value of one's purchase.  |

MuseScore has a unique edge against its competitors as it supports the MuseScore MCZS file format, providing a direct route for composers to create scores and upload them directly. However, its competitor sites do not possess dark patterns to the same degree, which indicates MuseScore's financial practices are not the norm for the industry.  

## 3.4 Stakeholder Analysis
| Stakeholder | Positive Impact | Negative Impact | Ethical Dilemma |
| ----------- | --------------- | --------------- | --------------- |
| Users       | The continued development and upkeep of Muse Group products and services, along with the growth of content libraries on MuseScore.com. | Financial harm from unwanted or unnecessary subscriptions, having to constantly stay vigilant and be aware of manipulation to avoid further losses, a worsened experience due to the constant intrusion of advertising. | Users benefit from the continued development, but are also the ones taking the fall for it through financial loss. Vulnerable populations such as the young or elderly are especially targeted by such deceptive practices, due to difficulties involved in avoiding them, such as carefully reading fine print. | 
| Developers  | Muse Group can both afford to pay its existing developers and also to hire new ones. | Professional developers of MuseScore.com may feel guilt over intentionally exploiting users, volunteer developers of FOSS projects may dislike their work being associated with such deceptive practices. | The work that MuseScore.com developers produce intentionally exploits users, yet it is part of the reason that that they are able to be paid in the first place. | 
| Muse Group  | Higher revenue, leading to higher profits and the ability to fund further development. | Negative reputational damage within the community. | While they certainly benefit through such practices, could they have acted in a more ethical manner while achieving a similar level of success, through not garnering such negative reputation? |
| Competitors | Can avoid the deceptive practices of MuseScore.com as a way to differentiate their own product. | Hard-to-cancel subscriptions and other techniques cause vendor lock-in, preventing users from choosing a service freely and thus impeding fair competition. | N/A |

## 3.5 Ethical Clauses
| Clause [11] | Reflection |
| ----------- | ---------- | 
| 1.02        | The extensive use of dark patterns suggests that monetisation and user retention, even at the expense of potential financial harm to users, were prioritised during development over the "public good", however, the employer has a strong interest in improving profits and the individual software engineers require salaries during their employment. |
| 1.06        | The spirit of "avoid(ing) deception" is violated as hidden subscriptions and trick wording are inherently dishonest. Forced enrolment and hard-to-cancel subscriptions, which may disproportionately affect vulnerable groups of people, such as the young or elderly, also defeat the idea of "be(ing) fair". |
| 3.12        | Information required on signup such as the user's preferred instrument and employment status is not essential for the operation of the site, and may constitute disrespecting privacy. |
| 6.07        | The trick wording used is inherently "deceptive" and "misleading", while the testimonials of unclear origin may be "vacuous" and "doubtful". |

The deception of users conflicts directly conflicts with many of the ethical clauses present. Furthermore, their increased efficacy regarding vulnerable populations means that they are inherently unfair. However, the monetisation of their service(s) is one of Muse Group's rights as a private company, and revenue is required to sustain the employment of software engineers. As such, we feel that the best approach to tackling this issue is to observe whether Muse Group's practices are in-line with the industry standard. As established in Section 3.3, many specific patterns are not, being exploitative to the point of arguably being illegal under certain laws. (insert citation for whatever act) As such, we believe that Muse Group, and specifically the design of MuseScore.com, does not uphold the code of ethics in its current state.

# 4. Intellectual Property and User Exploitation

MuseScore relies entirely on a community-driven model, where the platform's value is derived from User-Generated Content (UGC). Intellectual Property (IP) frameworks, such as those outlined by the World Intellectual Property Organization (WIPO), exist to encourage creation by ensuring fair usage and compensation.[6] However, the power dynamic between the platform and the creator on MuseScore raises significant ethical concerns regarding the extraction of value without compensation.

MuseScore has licensing agreements with major music publishers but realistically, cannot have agreements with every single independent copyright holder. This creates opacity: if a user arranges a song by an indie artist who is not covered by those major publisher deals, then MuseScore might still charge a fee to download it, but that indie artist may not get their fair share since there is no mechanism in place to pay them.

MuseScore charging for a community score based off music from an indie artist:
<center>
<img src="../Images/community_score_price.png" alt="Download page of 'The World Revolving - Deltarune (piano)'." width=35%>
</center>

From the Terms of Service (ToS), by uploading content, users grant MuseScore a "perpetual, irrevocable, worldwide, royalty-free, sublicensable, and transferable license" to use and reproduce the content.[7] More concerning is the contradiction found within the ToS regarding the sale of this content: while Clause 7.2 states the license does not allow the sale of UGC outside the platform, Clause 7.4 explicitly states that MuseScore reserves the right to sell any UGC to third parties. This effectively allows MuseScore to monetize user labor without sharing revenue.[7]

Furthermore, there are ethical concerns regarding the potential use of this vast library of scores for training AI/ML models, [commented](https://github.com/Xmader/musescore-downloader/issues/5) on GitHub by the then Director of Strategy of MuseScore in 2020. Even if the stated intention by MuseScore was to compile scores into clean datasets for universities to support academic research, within the user journey there is no explicit soliciting of user consent at the point of upload, no explicit opt-out choice, and no explicit statement in the ToS. This indicates a lack of transparency.

A counterargument to the point that MuseScore exploits users by forcing them to give away rights for free is the existence of ArrangeMe, which is a digital print publishing program - created and owned by Hal Leonard - that allows any arranger to publish and sell their arrangements (both original and arrangements of copyrighted music) through sheet music platforms such as Sheet Music Plus.[8] ArrangeMe handles all copyright matters for the user so they can be published legally, taking some percentage of the cut. ArrangeMe users can earn some amount of money from their arrangements as stated in ArrangeMe's ToS Section 4.2.[9] Therefore, a user who wishes to monetise their work has a direct, supported pathway to do so via ArrangeMe. Users who choose to upload to MuseScore.com instead are implicitly prioritising community visibility.

## 4.2 Stakeholder Analysis

| Stakeholder | Positive impact | Negative impact | Ethical dilemmas |
| --- | --- | --- | --- |
| Arrangers | Access to a global audience and community feedback. Free notation tools. Option to monetise via ArrangeMe (if well-informed). | ToS grants MuseScore perpetual licensing with no revenue share. Scores potentially used for AI/ML training without explicit consent. | Arrangers must agree to a ToS which obscures relevant points just to participate in the community. |
| Muse Group | Ability to monetize the platform through fees and data collection | Monetisation of UGC financially supports operations and employees. Accumulate a massive dataset for market share and future purposes. | Perceived exploitation could lead to users choosing competitors. | The business need to monetise user content, which are legally obtained assets, against the moral obligation to compensate arrangers who originally created that value. |
| Copyright holders | Major publishers receive royalties from digital downloads that are now made available legally. | Independent artists not covered by major publisher deals may have their work monetised without receiving payment. | The ideal scenario would be to ensure all original content creators are fairly compensated, yet such a mechanism may be unrealistic. |

## 4.3 Ethical Clauses

| Clause | Reflection |
| ------ | ------ |
| 2.03 |  While accepting the ToS indicates "consent", its confusing and lengthy wording casts doubt on whether a user is sufficiently informed before consenting.  |
| 3.13 | As stated above, MuseScore's usage of UGC "in ways properly authorized" may be doubted. |

MuseScore's use of UGC are somewhat stated in its ToS, however it can be argued that the wording is confusing and lengthy, with conflicting clauses in their ToS (see figure below).[7] Furthermore, it is difficult to find the ToS as a regular user on the platform. Nowhere on the platform are users required to agree to the ToS. MuseScore is also using UGC to train AI/ML, which is not stated anywhere on their platform. When users publish their score through MuseScore, there is also no mention of AI at this specific point of action.

Conflicting clauses from MuseScore's ToS:
<center>
<img src="../Images/musescore_conflicting_clause.png" alt="License provided to MuseScore" width="1000"/>
</center>

No AI/ML notice on the score publishing page:
<center>
<img src="../Images/publishing_score_page.png" alt="License provided to MuseScore" width="1000"/>
</center>

The lack of transparency and respect of UGC by MuseScore does not follow the SE Code of Ethics.

## 4.4 Ethical Analysis

| Theory | Analysis | Conclusion |
| --- | --- | --- |
| Act Utilitarian | Benefit: monetising all user arrangement scores of copyrighted music saves time and follows licensing agreements. However, some users may stop using the site because of the lack of transparency. Using UGC to train AI/ML for educational purposes. Providing ArrangeMe to aid MuseScore users to monetise their arrangements. These all aid in continuing Muse Group's goal of sharing more music. | Ethical |
| Kantian | MuseScore not being transparent about their licensing agreements and not properly informing users about what they use UGC for such as AI/ML training. However, they do provide ArrangeMe as a platform to assist users in fair compensation, helping the MuseScore community. | Unethical |

# 5. Reflection
Muse Group's actions towards FOSS creates a compelling utilitarian case: the survival of platforms at the cost of user autonomy. However, the dark patterns present in MuseScore.com, closely affliated with MuseScore Studio, suggest that the company views the user base as an asset to be harvested, rather than a community to be served. Despite the high-quality user-focused approach in software engineering for MuseScore Studio shared by Martin Keary, the business side of affairs via MuseScore.com seems to operate under a different, less virtuous set of rules. These predatory techniques, while generating short-term revenue, affects long-term trust and takes away from the goodwill built by FOSS MuseScore Studio and Audacity, as well as the prestige from Hal Leonard. 

# 6. Recommendations

Following the analysis on MuseScore, these are the proposed recommendations to improve the ethical standing of MuseScore.

**Suggestion 1: Remove MuseHub as a Desktop App**

The primary option of downloading FOSS via MuseHub should be removed. MuseHub is already an online marketplace for plug-ins and sound packs (for Muse Sounds), and within MuseScore studio any Muse Sounds related function redirects to the online marketplace MuseHub in the browser. 

Doing this would not cost any additional charges, as the online marketplace already exists. Users who only want to download FOSS can do so without installing an additional software (MuseHub). Hence, there is no need to include MuseHub as a desktop app.

**Suggestion 2: Keep in Line with Monetisation Standards**

MuseScore should revise its monetisation strategies to be more in line with industry standards. This includes:

- Reducing the number of subscription plans to a maximum of 3, with clear pricing and distinct benefits for each plan. This reduces confusion and allows users to make informed decisions.
- Removing dark patterns such as countdown timers and limited-time messages, which create false urgency and pressure users into making hasty decisions.
- Avoid using deceptive practices altogether.

These practices would allow MuseScore to profit through their business model while treating users as an equal, providing fair and transparent services.

**Suggestion 3: Clarity with MuseScore's ToS**

Clauses in MuseScore's ToS should be incorporated with the User Interface at the point of user's action. This includes subscription policies, virtual currencies and uploading community scores. 

One example would be to respect user's agency by providing a clear notice on the Upload Screen ("By uploading this score, you agree to allow MuseScore to compile this for datasets that may be used to train models. Learn how we use this for Academic Research."). This explicitly communicates the AI training usage to users at the point of action, aligning with Kantianism where users are treated as ends not means, and also highlights Muse Group's contribution to universities to support academic research.

# References

1. Brignull, H., Leiser, M., Santos, C., & Doshi, K. (2023, April 25). Deceptive patterns – user interfaces designed to trick you. deceptive.design. Retrieved October 28, 2025, from https://www.deceptive.design/
2. Narayanan, A., Mathur, A., Chetty, M., & Kshirsagar, M. (2020). Dark Patterns: Past, Present, and Future. ACM Queue, 18(2), 67–92. https://doi.org/10.1145/3400899.3400901
3. The California Consumer Privacy Act of 2018. (2023, January 20). State of California - Department of Justice - Office of the Attorney General. Retrieved 28 October 2025 from https://oag.ca.gov/privacy/ccpa.
4. European Commission, Directorate-General for Justice and Consumers, Lupiáñez-Villanueva, F., Boluda, A., Bogliacino, F. (2022). Behavioural study on unfair commercial practices in the digital environment : dark patterns and manipulative personalisation : final report, Publications Office of the European Union. https://data.europa.eu/doi/10.2838/859030
5. Mathur, A., Acar, G., Friedman, M.J., Lucherini, E., Mayer, J., Chetty, M., and Narayanan, A. (2019). Dark patterns at scale: Findings from a crawl of 11K shopping websites. Proceedings of the ACM on human–computer interaction, 3(CSCW), article 81. https://doi.org/10.1145/3359183
6. WIPO (2020). What is Intellectual Property? https://www.wipo.int/edocs/pubdocs/en/wipo_pub_450_2020.pdf
7. MuseScore Terms of Service (2025). Retrieved 1 December 2025 from https://web.archive.org/web/20251002024054/https://musescore.com/legal/terms
8. About ArrangeMe (2025). Retrieved 1 December 2025 from https://web.archive.org/web/20251002224206/https://www.arrangeme.com/about.
9. ArrangeMe Terms of Use (2025). Retrieved 1 December 2025 from https://web.archive.org/web/20250809141132/https://www.arrangeme.com/terms.