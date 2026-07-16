# 4. Intellectual Property and User Exploitation

MuseScore relies entirely on a community-driven model, where the platform's value is derived from User-Generated Content (UGC). Intellectual Property (IP) frameworks, such as those outlined by the World Intellectual Property Organization (WIPO), exist to encourage creation by ensuring fair usage and compensation. [cite WIPO's what is IP document] However, the power dynamic between the platform and the creator on MuseScore raises significant ethical concerns regarding the extraction of value without compensation.

MuseScore has licensing agreements with major music publishers but realistically, cannot have agreements with every single independent copyright holder. This creates opacity: if a user arranges a song by an indie artist who is not covered by those major publisher deals, then MuseScore might still charge a fee to download it, but that indie artist may not get their fair share since there is no mechanism in place to pay them.

<center>
<figure>
<img src="../Images/community_score_price.png" alt="Download page of 'The World Revolving - Deltarune (piano)'." width=50%>
<figcaption>MuseScore charging for a community score based off music from an indie artist.</figcaption>
</figure>
</center>

From the Terms of Service (ToS), by uploading content, users grant MuseScore a "perpetual, irrevocable, worldwide, royalty-free, sublicensable, and transferable license" to use and reproduce the content. [cite MuseScore ToS] More concerning is the contradiction found within the ToS regarding the sale of this content: while Clause 7.2 states the license does not allow the sale of UGC outside the platform, Clause 7.4 explicitly states that MuseScore reserves the right to sell any UGC to third parties. This effectively allows MuseScore to monetize user labor without sharing revenue. [cite MuseScore ToS]

Furthermore, there are ethical concerns regarding the potential use of this vast library of scores for training AI/ML models, [commented](https://github.com/Xmader/musescore-downloader/issues/5) on GitHub by the then Director of Strategy of MuseScore in 2020. Even if the stated intention by MuseScore was to compile scores into clean datasets for universities to support academic research, within the user journey there is no explicit soliciting of user consent at the point of upload, no explicit opt-out choice, and no explicit statement in the ToS. This indicates a lack of transparency.

A counterargument to the point that MuseScore exploits users by forcing them to give away rights for free is the existence of ArrangeMe, which is a digital print publishing program - created and owned by Hal Leonard - that allows any arranger to publish and sell their arrangements (both original and arrangements of copyrighted music) through sheet music platforms such as Sheet Music Plus. [cite ArrangeMe about me] ArrangeMe handles all copyright matters for the user so they can be published legally, taking some percentage of the cut. ArrangeMe users can earn some amount of money from their arrangements as stated in ArrangeMe's ToS Section 4.2. [cite ArrangeMe ToS] Therefore, a user who wishes to monetise their work has a direct, supported pathway to do so via ArrangeMe. Users who choose to upload to MuseScore.com instead are implicitly prioritising community visibility.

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

MuseScore's use of UGC are somewhat stated in its ToS, however it can be argued that the wording is confusing and lengthy, with conflicting clauses in their ToS (see figure below of clause 7.2 and 7.4 from MuseScore). Furthermore, it is difficult to find the ToS as a regular user on the platform. Nowhere on the platform are users required to agree to the ToS. MuseScore is also using UGC to train AI/ML, which is not stated anywhere on their platform. When users publish their score through MuseScore, there is also no mention of AI at this specific point of action.

<center>
<img src="../Images/publishing_score_page.png" alt="License provided to MuseScore" width="1000"/>
</center>

The lack of transparency and respect of UGC by MuseScore does not follow the SE Code of Ethics.

## 4.4 Ethical Analysis

| Theory | Analysis | Conclusion |
| --- | --- | --- |
| Utilitarianism | Monetising user arrangement scores of copyrighted music to follow licensing agreements. Using UGC to train AI/ML for educational purposes. Providing ArrangeMe to aid MuseScore users to monetise their arrangements. These all aid in continuing Muse Group's goal of sharing more music. | Ethical |
| Kantianism | MuseScore not being transparent about their licensing agreements and not properly informing users about what they use UGC for such as AI/ML training. However, they do provide ArrangeMe as a platform to assist users in fair compensation, helping the MuseScore community. | Unethical |