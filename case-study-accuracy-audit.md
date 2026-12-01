# Case Study: Auditing NuroWorks for Accuracy

*Jonathan Scott · November 2026*

In November 2026 I checked every claim on nuroworks.com and in my three AI products against its source or against what the product actually delivers. I removed made-up testimonials, invented statistics and fake reference prices, fixed features that were described but did not exist, and replaced competitor price ranges with cited data.

## What I checked

The review covered about 30 pages and 3 products, every claim a buyer could read before or after paying.

- **Website:** the homepage, About, services and pricing pages, checkout and refund policy, product sales pages and 8 blog posts.
- **Products:** SocialFlow Pro, LeadFlow Pro and NuroFlow Pro, three browser-based tools built on the Claude API, plus the bundle's quick-start guide.
- **What counted as a claim:** statistics, testimonials, prices and "value" figures, feature descriptions, delivery and refund promises, and urgency lines.

I worked with Claude as an AI assistant to find and fix issues. Every keep, revise or remove decision was mine.

## How I rated each claim

I built the framework from the FTC's truth-in-advertising standard: a business needs evidence for a claim before it makes it. Each claim was checked against four questions.

1. **Substantiation:** is it backed by a source a reader could check?
2. **Delivery match:** does the product actually do what the copy says?
3. **Pricing integrity:** are prices, comparisons and "value" figures real and sourced?
4. **Authenticity:** are testimonials, results and urgency lines genuine?

Each claim then got one of three outcomes: **keep** it, **revise** it with a source or more accurate wording, or **remove** it.

## What I found

The problems fell into eight types. Every one was fixed and the fixes are live.

| Problem | Real example | Failed | Fix |
| --- | --- | --- | --- |
| Made-up testimonials | 5-star reviews from "Danielle R." and "Marcus T." on a checkout page | Authenticity | Removed |
| Invented statistics | LeadFlow showed 28 result tiles like "3–5×" with no source; a blog post claimed "80% of businesses quit after 2 months" | Substantiation | Replaced with the product's own plan targets, or removed |
| Earnings claims | SocialFlow showed income badges up to "$8,000–$25,000/mo" per niche | Substantiation | Replaced with what each niche includes |
| Features that did not exist | NuroFlow showed app connections and analytics it never had; LeadFlow promised a contract template and onboarding kit that were missing | Delivery match | Rebuilt NuroFlow honestly; corrected the LeadFlow listing |
| A broken core feature | SocialFlow's generator failed for every buyer | Delivery match | Fixed and tested |
| Fake reference prices | "Was $97", "Was $147" and a "$47 value" label, with no history of selling at those prices | Pricing integrity | Removed |
| Wrong comparisons and math | A freelancer price range too low by about 5×; a "Saves $200+" bundle claim that did not add up | Pricing integrity | Replaced with cited ranges; savings line removed |
| False urgency and contradictions | "Limited to 4 spots per month" with no real limit; a no-refunds line that contradicted the 30-day guarantee | Authenticity | Removed; refund terms made consistent |

## One claim, start to finish

The Brand Identity page compared NuroWorks with other options, and one row looked fine at first glance.

1. **The claim:** "Freelance designer: $200–$800" for a brand identity package.
2. **The check:** I looked for published pricing data. [DesignRush](https://www.designrush.com/agency/logo-branding/trends/how-much-does-branding-cost) puts freelancer and small-studio identity packages at $1,000–$5,000. [Clutch](https://clutch.co/agencies/branding/pricing) puts typical agency branding projects at $10,000–$49,999, from verified client reviews.
3. **The verdict:** it failed substantiation. The real range was about five times higher than the page said.
4. **The fix:** the table now shows $1,000–$5,000 for freelancers and $10,000–$49,999 for agencies, with both sources linked under it.

The correction made the comparison more favorable to NuroWorks, not less. An unsupported number can be wrong in either direction, so I checked the ones that already looked good too.

## Why this matters for AI evaluation work

Checking marketing claims uses the same skills as rating AI responses.

- **Invented statistics are hallucinations.** A confident number with no source is the most common AI failure, and I caught dozens of them in human-written copy.
- **Delivery match is instruction following.** Comparing what was promised with what was delivered is how a response is checked against its prompt.
- **A fixed rubric keeps judgments consistent.** The same four questions on every claim meant similar problems got the same verdict.
- **Verifying the good-looking answers matters too.** The freelancer price looked plausible and was still wrong.

## Sources

- [Clutch, Branding Pricing Guide](https://clutch.co/agencies/branding/pricing)
- [DesignRush, How Much Does Branding Cost](https://www.designrush.com/agency/logo-branding/trends/how-much-does-branding-cost)
- [Upwork, Social Media Manager Cost](https://www.upwork.com/hire/social-media-managers/cost/)
- [Clutch, Web Design Pricing Guide](https://clutch.co/web-designers/pricing)
- [Upwork, Web Designer Cost](https://www.upwork.com/hire/web-designers/cost/)
- [FTC, Truth in Advertising](https://www.ftc.gov/news-events/topics/truth-advertising)
