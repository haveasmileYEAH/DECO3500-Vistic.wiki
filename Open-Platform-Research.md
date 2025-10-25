# Facebook / Instagram (Meta)
## Third-Party Fact-Checking Program (2016–2024):
Stage: Officially ended in 2024 (Meta shut it down).

Idea: Partnered with independent fact-checking organisations (like AFP, PolitiFact, etc.) who reviewed posts and marked them as false, partly false, or missing context.

Weakness: Too slow and not scalable—by the time a fact-check came out, the post had already gone viral.

Mechanism: Meta’s system used AI + user reports to flag posts that might contain misinformation. These flagged posts were sent to a queue for fact-checkers. Meta partnered with independent organisations certified by the International Fact-Checking Network (IFCN) (e.g., AFP, PolitiFact, FactCheck.org, Reuters). The fact-checkers followed a journalistic process:

    Read & interpret the claim inside the post (text, image, video).

    Cross-check sources: search government records, scientific publications, trusted media reports, and primary documents.

    Interview experts if needed.

    Compare against existing fact-check databases (like Snopes or PolitiFact archives).

    Write a report explaining whether the claim is true, partly false, misleading, or context-missing.

    The post wasn’t deleted, but its reach was reduced (“downranked” in the feed, so fewer people saw it).

    A warning label was attached, showing the fact-checker’s explanation and linking to the full article.

Why it was slow & limited.

    Human bottleneck: Each post had to be manually investigated, which could take hours to days.

    Volume problem: Billions of posts daily, but only a few dozen partner organisations.

    Language gaps: Coverage was strong in English but weak in other languages.

    Reactive model: Fact-checkers only reviewed flagged posts after they went viral, not before.

## CrowdTangle (tool for researchers/journalists)

Stage: Retired in 2024.

Idea: Let journalists track viral posts and misinformation trends. It was' t a detection tool inside the platform, more of a transparency dashboard.
Weakness: Researchers relied on it, but Meta shut it down, so less outside oversight.

Mechanism

    Data Access: Pulled publicly available posts from Facebook and Instagram (e.g., from public pages, groups, and verified accounts).Could track posts containing specific URLs, hashtags, or keywords.

    Dashboards: Researchers built dashboards to watch for certain topics (e.g., COVID-19, elections). Real-time graphs showed how quickly something was being shared or liked.

    Alerts & Notifications: CrowdTangle could send alerts when a post started going viral, helping journalists or fact-checkers jump in before it spread too widely.

    Public Lists & Leaderboards: Users could create and share lists of influencers, politicians, or media outlets to monitor their posting activity.
Weakness

    Not a prevention tool: CrowdTangle only showed what was trending—it didn’t stop the spread of misinformation inside the platform.

    Reliance on Meta’s goodwill: Researchers had access only as long as Meta allowed it; no independent guarantee of transparency

    API/Access limits: It didn’t cover all content (e.g., private groups, encrypted chats), which are major misinformation hubs.

    Shutdown in 2024: Meta closed it, saying it was outdated, but critics argued it reduced transparency and made independent oversight harder.

## Meta Content Library (replacement for CrowdTangle)

Stage: New, but limited features.

Idea: Let’s vetted researchers access some public data about posts and engagement to study misinformation.

Weakness: Much smaller in scope than CrowdTangle, criticised for being hard to use.

## AI + Community Approach (2024–present)

Stage: Early development.

Idea: Meta now wants to move towards community-based fact-checking + AI assistance instead of external fact-checkers.

Mechanism: Meta's new system merges AI-supported processes (e.g., algorithms adopted from X) with contributions from the community to flag and contextualise potentially misleading content. Here’s how it works:

    Community-Contributed Notes

        Users can sign up to become contributors (criteria: 18+, 6-month-old account, verified phone or two-factor authentication).

        Contributors write notes (up to 500 characters) and include a supporting link.

    Diverse Agreement Protocol

        A note only gets published if contributors with different viewpoints agree it’s helpful—this is not majority-rule consensus.

        No author names are shown initially to minimise bias

    No Penalisation: Unlike fact-checked posts (which were down-ranked), posts with Community Notes stay visible, without reach penalties. Notes just add context.

    Algorithm & AI Use

        Meta's system uses X's open-source rating algorithm as a base. Ratings factor in contributors' past history and disagreements.

        Meta plans to gradually enhance the algorithm over time as they learn from early results.

    Rollout Strategy

        Phased deployment, starting in the U.S., with a growing pool of contributors (~200,000 signed up).

        Broader global rollout planned later.

Weaknesses & Concerns:

    Unproven Effectiveness: The system is new, and its ability to catch misinformation reliably remains untested at scale.

    Speed & Latency Issues: X's Community Notes often take hours—or even days—to appear, allowing misinformation to go viral before context is added.

    Reliance on Volunteer Contributors: Random volunteers alone may not sustain the accuracy and coverage needed. Experts suggest hybrid models combining professionals and amateurs may work better.

        Bias & Manipulation Risk: Community Notes may still be subject to partisan motives or organised manipulation, as seen in research around X.

        No Impact on Reach: Since notes do not down-rank content, misinformation might still spread widely even after being flagged.

# Twitter / X
## Community Notes (originally Birdwatch, launched 2021, expanded 2022–present)

Stage: Active and growing.

Idea:

    Any user can write a "note" on a potentially misleading post.

    Other users rate whether the note is helpful or not.

    If enough people from diverse viewpoints agree, the note is published under the tweet so all readers can see context.

Strength: Transparent, bottom-up approach (community decides, not company). Notes often include sources.

Weakness:

    Median time for a note to appear is ~9 hours, so misinformation can already spread.

    Relies heavily on volunteers.

    Sometimes inconsistent because a diverse consensus is required.

## AI-Generated Notes (2024 test)

Stage: Experimental (early 2024 rollout to small groups).

Idea:

    AI systems generate draft "notes" explaining why a post may be misleading.

    Human users (Community Notes contributors) can edit, approve, or reject these drafts.

    Goal: speed up response time, since AI can draft faster than humans.

Weakness:

    Drafts might be inaccurate, biased, or too generic.

    Still requires human approval, so it hasn't solved the slowness completely.

    Strength: Could make Community Notes faster and scale better if fine-tuned.

## Twitter API (before 2023)

Stage: Mostly closed now (post-2023 pricing changes).

Idea:

    Researchers and journalists used the Twitter API to download tweets and study misinformation.

    Allowed building external tools to detect bot networks, track misinformation campaigns, and study spread patterns.

Weakness:    

    In 2023, Twitter raised API costs dramatically (from free/affordable → thousands per month).
    
    Most independent researchers and universities lost access, making external accountability difficult.

    Strength (before closure): Enabled large-scale independent research on misinformation.

# YouTube

## Information Panels + Redirects

Stage: Active.

Idea: For sensitive topics (COVID-19, elections), YouTube adds an information panel linking to trusted sources (e.g., WHO, news agencies).

Weakness: Doesn’t stop the video itself from spreading, just adds context.

## AI & Human Moderation

Stage: Ongoing.

Idea: Machine learning filters remove obvious misinformation (spam, scams), and humans review more nuanced cases.

Weakness: Multilingual detection is weak, slower outside English.
