# X Ranking Algorithm Explained

A comprehensive guide to how the "For You" feed algorithm works on X (formerly Twitter), based on analysis of the open-sourced recommendation system.

## Table of Contents

- [Overview: How the Algorithm Works](#overview-how-the-algorithm-works)
- [What Drives Impressions on Your Homepage](#what-drives-impressions-on-your-homepage)
  - [Positive Signals (Good for Impressions)](#positive-signals-good-for-impressions)
  - [Negative Signals (Bad for Impressions)](#negative-signals-bad-for-impressions)
- [How to Optimize Posts for More Impressions](#how-to-optimize-posts-for-more-impressions)
- [The Author Diversity Penalty](#the-author-diversity-penalty)
- [Does "Warming Up" Your Account Help?](#does-warming-up-your-account-help)
- [Mermaid Diagrams](#mermaid-diagrams)
  - [Diagram 1: How YOUR Home Feed is Generated](#diagram-1-how-your-home-feed-is-generated)
  - [Diagram 2: How YOUR Posts Get Distributed](#diagram-2-how-your-posts-get-distributed)

---

## Overview: How the Algorithm Works

The X algorithm is surprisingly simple at its core: **it tries to predict what you'll engage with based on your past behavior**.

Here's the key insight: The algorithm doesn't use hand-engineered rules like "video is worth 10 points" or "replies are worth 5 points." Instead, it uses a **Grok-based transformer model** (the same type of AI that powers ChatGPT) that learns patterns from your engagement history.

### The Three-Stage Process

1. **Candidate Retrieval**: Gather ~1,500 posts from two sources:
   - **In-Network (Thunder)**: Recent posts from people you follow
   - **Out-of-Network (Phoenix Retrieval)**: ML-discovered posts from across X

2. **Ranking (Phoenix)**: The Grok-based transformer predicts how likely you are to engage with each post (like, repost, reply, click, etc.) based on your past behavior

3. **Filtering & Diversification**: Remove duplicates, apply diversity penalties, and filter out content you don't want to see

The final feed is just posts sorted by their predicted engagement score, with some diversity adjustments so you don't see 20 posts from the same person.

---

## What Drives Impressions on Your Homepage

### Positive Signals (Good for Impressions)

Your posts get shown to people who historically engage with content similar to yours. The algorithm predicts these engagement types and weights them:

| Engagement Type | What It Means | Relative Importance |
|----------------|---------------|---------------------|
| **Favorites/Likes** | User liked similar posts | ⭐⭐⭐ High |
| **Reposts** | User reshared similar posts | ⭐⭐⭐ High |
| **Replies** | User replied to similar posts | ⭐⭐⭐ High |
| **Quote Tweets** | User quote-tweeted similar content | ⭐⭐ Medium |
| **Clicks** | User clicked into similar posts | ⭐⭐ Medium |
| **Profile Clicks** | User checked out similar authors | ⭐⭐ Medium |
| **Video Views** (VQV) | User watched similar videos (>2 seconds) | ⭐⭐ Medium |
| **Photo Expands** | User expanded similar images | ⭐ Low |
| **Shares** | User shared similar posts externally | ⭐⭐ Medium |
| **Dwell Time** | User lingered on similar posts | ⭐⭐ Medium |
| **Follows** | User followed similar authors | ⭐⭐ Medium |

**The key insight**: The algorithm doesn't care about absolute engagement numbers. It cares about **whether the viewer has a pattern of engaging with content like yours**.

### Negative Signals (Bad for Impressions)

These actions train the algorithm to **avoid** showing your posts to certain people:

| Negative Action | What It Means | Impact |
|----------------|---------------|--------|
| **"Not Interested"** | User hid similar posts | 🔴 Strong Penalty |
| **Block Author** | User blocked similar authors | 🔴🔴 Very Strong Penalty |
| **Mute Author** | User muted similar authors | 🔴🔴 Very Strong Penalty |
| **Report** | User reported similar posts | 🔴🔴 Very Strong Penalty |

These negative signals have **negative weights** in the scoring formula, actively pushing down your posts for users who have shown they don't want similar content.

### What Doesn't Matter (Surprisingly)

- **Your follower count**: The algorithm doesn't boost posts from accounts with more followers
- **Verified badges**: No special treatment for verified accounts
- **Account age**: Old accounts don't get preferential treatment
- **External links**: No penalty for including links (contrary to popular belief)
- **Hashtags**: Not used as a ranking signal

---

## How to Optimize Posts for More Impressions

Based on how the algorithm actually works, here's what genuinely helps:

### 1. Create Content That Gets Meaningful Engagement

The algorithm cares about **engagement, not impressions**. Focus on content that makes people:
- Reply (start conversations)
- Like/favorite (show appreciation)
- Repost (endorse to their network)
- Quote tweet (add their perspective)

### 2. Target Your Actual Audience

Your posts get shown to people whose engagement history suggests they'll like your content. This means:
- **Niche content often performs better than broad content** because it strongly matches specific interest patterns
- Trying to appeal to "everyone" often means appealing to no one's specific interests
- Your "For You" reach is determined by how well your content matches patterns in other users' engagement histories

### 3. Consistency in Topic/Style Helps

When you post consistently about certain topics, you build a pattern of who engages with your content. This helps the algorithm find more of those people. Random, unrelated posts can confuse the targeting.

### 4. Video Content Has Advantages

Video posts can accumulate "video quality view" (VQV) engagement, which is any view longer than 2 seconds. This is an additional engagement signal on top of likes, reposts, etc.

### 5. Don't Spam

Posting too frequently from the same account triggers the **author diversity penalty** (see next section), which reduces your reach even to your own followers.

### What Doesn't Help

- **Engagement bait** ("RT if you agree") - May get surface engagement but hurts if it triggers negative signals
- **Threads for the sake of threads** - The algorithm treats each post individually
- **Timing your posts** - The feed is not chronological; good content resurfaces
- **Using specific keywords** - The algorithm doesn't do keyword matching; it learns patterns from engagement

---

## The Author Diversity Penalty

This is one of the most important and misunderstood aspects of the algorithm.

### What It Does

The algorithm intentionally **reduces the score** of your posts if you've already had posts shown to a user in the same feed session. This is called the **Author Diversity Scorer**.

### How It Works

The penalty is applied like this:

```
1st post from you:  100% of original score (no penalty)
2nd post from you:  ~50% of original score
3rd post from you:  ~25% of original score
4th post from you:  ~12% of original score
...and so on (exponential decay)
```

The exact formula uses an exponential decay factor (~0.5) with a floor (~10% minimum) to ensure even the 10th post has some chance.

### Why It Exists

Without this penalty, high-engagement accounts could dominate entire feeds. If you follow someone who posts 50 times a day and each post is moderately engaging, their content would crowd out everyone else.

The diversity penalty ensures **feed diversity** at the cost of **author reach per post**.

### The Posting Frequency Trap

This creates a paradox:

- **Posting more** = Each post gets less distribution
- **Posting less** = Each post gets more distribution, but you have fewer shots

There's no universal "right" frequency, but here's the insight:

- If you post 10 times a day, each post might reach 10% of your potential audience
- If you post once a day, that post might reach 100% of your potential audience
- Your total reach might be similar, but the **per-post engagement rate** will look worse with high frequency

### Impact on Your Followers

Yes, this affects even your own followers' feeds. If you post too much:
1. Your first few posts show up in your followers' feeds
2. Subsequent posts get diversity-penalized
3. Your followers may not see most of your posts even though they follow you

This is why some accounts with 100K followers get less engagement than accounts with 10K - they're posting too frequently and getting diversity-penalized.

---

## Does "Warming Up" Your Account Help?

**Short answer: No, not in the way people think.**

### The "Warm-Up" Theory

Many people believe that new accounts (or accounts returning from inactivity) need to "warm up" by:
- Posting consistently for days/weeks
- Gradually increasing posting frequency  
- Building up engagement slowly
- Avoiding "aggressive" posting early on

### Why This Is Mostly Placebo

The algorithm doesn't have a concept of "account warmth" or "trust building." Here's what's actually happening:

1. **No Cold Start Penalty**: There's no code that penalizes new or returning accounts. Your posts are evaluated the same way as everyone else's.

2. **The Learning Period Is Real, But It's About Targeting**: When you're new, the algorithm doesn't know who to show your posts to yet. It needs to:
   - See who engages with your content
   - Build a pattern of "people who like this account's posts"
   - Find similar users to target

3. **What Looks Like "Warming Up" Is Actually Audience Discovery**: Your first few posts might get low reach because the algorithm is still figuring out your audience. As engagement data accumulates, targeting improves. This happens whether you post once a week or every day.

### What Actually Helps New Accounts

1. **Consistent topic/style**: Helps the algorithm identify your audience faster
2. **Initial engagement from existing networks**: Bootstraps the targeting by showing the algorithm who likes your content
3. **Quality over quantity**: One highly engaging post teaches the algorithm more than 10 mediocre posts
4. **Patience**: The algorithm needs data. There's no way to speed this up artificially.

### The "Shadowban" Paranoia

Many people think they're shadowbanned when they're actually just:
- Not creating engaging content (harsh but true)
- Hitting the diversity penalty by posting too much
- In the audience discovery phase (first 10-20 posts)
- Being shown to the "wrong" audience because the algorithm is still learning

Real penalties (spam filters, visibility filtering) are for policy violations, not posting patterns.

---

## Mermaid Diagrams

### Diagram 1: How YOUR Home Feed is Generated

**From the viewer's perspective**: How X decides what to show you when you open the app.

```mermaid
graph TD
    A[You Open X App] --> B[Load Your Engagement History]
    B --> C{Query Your Profile}
    C --> D[Your Past Likes/Reposts/Replies]
    C --> E[Accounts You Follow]
    C --> F[Your Preferences/Blocks/Mutes]
    
    D --> G[Phoenix Retrieval<br/>Two-Tower Model]
    G --> G1[Encode your engagement<br/>patterns into embedding]
    G1 --> G2[Find similar posts from<br/>ENTIRE X via similarity search]
    G2 --> H[~800 Out-of-Network<br/>Candidate Posts]
    
    E --> I[Thunder In-Network]
    I --> I1[Fetch recent posts from<br/>people you follow]
    I1 --> J[~700 In-Network<br/>Candidate Posts]
    
    H --> K[Combined Pool:<br/>~1,500 Candidates]
    J --> K
    
    K --> L[Hydrate Post Data]
    L --> L1[Fetch post text, media,<br/>author info, metadata]
    
    L1 --> M[Pre-Ranking Filters]
    M --> M1[Remove blocked authors]
    M --> M2[Remove muted keywords]
    M --> M3[Remove old posts]
    M --> M4[Remove duplicates]
    M --> M5[Remove already-seen posts]
    
    M5 --> N[Phoenix Ranking Model<br/>Grok-based Transformer]
    
    N --> N1[For each candidate post,<br/>predict YOUR likelihood to:]
    N1 --> N2[Like it: 12%<br/>Repost it: 3%<br/>Reply to it: 8%<br/>Click it: 45%<br/>Block author: 0.1%<br/>etc.]
    
    N2 --> O[Weighted Scoring]
    O --> O1[Score = Σ weight × probability<br/><br/>Like: 0.12 × 1.5 = 0.18<br/>Repost: 0.03 × 2.0 = 0.06<br/>Reply: 0.08 × 1.8 = 0.14<br/>Block: 0.001 × -10 = -0.01<br/>= Total: 0.37]
    
    O1 --> P[Author Diversity Penalty]
    P --> P1[For each author:<br/>1st post: 100% score<br/>2nd post: 50% score<br/>3rd post: 25% score<br/>...]
    
    P1 --> Q[Sort by Final Score]
    Q --> R[Post-Selection Filters]
    R --> R1[Remove spam/violence/deleted]
    R1 --> R2[Dedupe conversation threads]
    
    R2 --> S[Your Personalized Feed<br/>~50 Posts]
    
    S --> T[You See Top Posts<br/>Scroll and Engage]
    T --> D
    
    style A fill:#e1f5ff
    style S fill:#c8e6c9
    style N fill:#fff9c4
    style G fill:#fff9c4
    style P fill:#ffccbc
```

**Key Insight**: Your feed is built by predicting what YOU will engage with based on YOUR past behavior. Every user sees a completely different feed.

---

### Diagram 2: How YOUR Posts Get Distributed

**From the author's perspective**: How X decides who to show your posts to when you hit "Post".

```mermaid
graph TD
    A[You Hit 'Post'] --> B[Post Stored in Thunder<br/>In-Memory Post Store]
    
    B --> C[Post Indexed by<br/>Phoenix Candidate Tower]
    C --> C1[Post encoded into<br/>embedding vector]
    
    C1 --> D{Who Sees Your Post?}
    
    D --> E1[Path 1: Your Followers]
    D --> E2[Path 2: Out-of-Network Users]
    
    E1 --> F1[Thunder In-Network Source]
    F1 --> F2[Your post appears in<br/>candidate pool for your followers]
    
    E2 --> G1[Phoenix Retrieval Source]
    G1 --> G2[Users whose engagement patterns<br/>match your post's embedding]
    G2 --> G3[Your post appears in their<br/>out-of-network candidate pool]
    
    F2 --> H[Each User's Feed Generation]
    G3 --> H
    
    H --> I[Phoenix Ranking Model]
    I --> I1[For this specific user,<br/>predict engagement probability]
    
    I1 --> J{Does this user's<br/>history suggest they'll<br/>engage with your post?}
    
    J -->|High Probability| K1[Weighted Score: +0.8]
    J -->|Medium Probability| K2[Weighted Score: +0.3]
    J -->|Low Probability| K3[Weighted Score: +0.05]
    J -->|Negative Signals| K4[Weighted Score: -0.2<br/>User blocked similar authors]
    
    K1 --> L[Author Diversity Check]
    K2 --> L
    K3 --> L
    K4 --> L
    
    L --> M{Has this user already<br/>seen other posts from<br/>you in this session?}
    
    M -->|First post| N1[Score × 1.0 = Full Score]
    M -->|Second post| N2[Score × 0.5 = Half Score]
    M -->|Third post| N3[Score × 0.25 = Quarter Score]
    M -->|Fourth+ post| N4[Score × 0.125 = Minimal Score]
    
    N1 --> O[Compete with ~1,500<br/>other candidate posts]
    N2 --> O
    N3 --> O
    N4 --> O
    
    O --> P{Does your post<br/>score in top ~50?}
    
    P -->|Yes| Q1[✅ User sees your post]
    P -->|No| Q2[❌ User doesn't see it]
    
    Q1 --> R[User Engages or Scrolls Past]
    R --> S{User Action}
    
    S -->|Like/Repost/Reply| T1[✅ Positive Signal<br/>Algorithm learns this user<br/>likes your content]
    S -->|Scroll Past| T2[⚪ Neutral Signal<br/>No learning occurs]
    S -->|Block/Mute/Report| T3[❌ Negative Signal<br/>Algorithm learns this user<br/>dislikes your content]
    
    T1 --> U[Future Post Distribution]
    T2 --> U
    T3 --> U
    
    U --> U1[Your next post will be<br/>more/less likely to be shown<br/>to this user based on history]
    
    Q2 --> V[Post Sits in Archive]
    V --> V1[May surface later if<br/>user's feed needs more content<br/>or if it gains engagement elsewhere]
    
    style A fill:#e1f5ff
    style Q1 fill:#c8e6c9
    style Q2 fill:#ffccbc
    style I fill:#fff9c4
    style L fill:#ffccbc
    style T1 fill:#c8e6c9
    style T3 fill:#ffccbc
```

**Key Insight**: Your posts are shown to users whose past engagement patterns suggest they'll engage with your content. Post frequency triggers diversity penalties that reduce per-post reach.

---

## Summary: The Algorithm in One Paragraph

The X algorithm uses a Grok-based transformer to predict how likely each user is to engage with each post based on their past behavior. Your posts get shown to users whose engagement history suggests they'll like your content. The algorithm doesn't care about follower counts, hashtags, or account age—it only cares about predicting engagement. Posting too frequently triggers an exponential diversity penalty that reduces your reach even to your own followers. There's no "warm-up" period or shadowban for new accounts—just an initial learning phase while the algorithm figures out who likes your content. The best strategy is to create genuinely engaging content for a specific audience and let the algorithm find those people for you.

---

## Technical Implementation Notes

For developers interested in the implementation:

- **Transformer Architecture**: Based on Grok-1 open source release, adapted for recommendation systems
- **Candidate Isolation**: Special attention masking ensures candidate scores don't depend on batch composition
- **Hash-Based Embeddings**: Multiple hash functions for efficient embedding lookup
- **Multi-Task Learning**: Single model predicts 14+ different engagement types simultaneously
- **Two-Tower Retrieval**: User tower and candidate tower produce embeddings for similarity search
- **Exponential Decay Diversity**: `multiplier = (1 - floor) × decay^position + floor` where decay ≈ 0.5, floor ≈ 0.1

See the codebase for full implementation details:
- `/home-mixer/` - Orchestration layer
- `/phoenix/` - ML models (retrieval + ranking)
- `/thunder/` - In-memory post store
- `/candidate-pipeline/` - Framework for building recommendation pipelines
