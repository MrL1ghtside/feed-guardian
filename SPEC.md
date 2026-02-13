# Feed Guardian — Product Specification
*Version 1.0 | February 12, 2026*

---

## Overview

**Feed Guardian** is a digital wellness platform that helps users take control of their social media algorithms, curate healthier content feeds, and nurture real-world relationships. Available as both a mobile app (iOS/Android) and browser extension.

**Mission:** Help people become the best version of themselves by intentionally curating what influences them.

**Business Model:** Free with optional donations. Periodic gentle reminders to support development (non-intrusive, aligned with the app's values).

---

## Core Philosophy

1. **Quality over Quantity** — We don't track screen time. We help users improve what they see.
2. **Empowerment, not Restriction** — Users choose what serves them; we don't block or filter.
3. **Relationships First** — Real connections matter more than parasocial ones.
4. **Gentle Guidance** — No shame, no guilt. Supportive nudges only.
5. **Privacy Paramount** — We don't collect or sell user data. Everything stays on-device where possible.

---

## Target Users

### Primary
- Adults 25-45 who feel "off" after social media but can't pinpoint why
- Parents wanting to model healthy digital habits
- People in personal growth/self-improvement mindset

### Secondary
- Couples wanting to improve relationship quality
- Families wanting shared digital wellness goals

---

## Platform Architecture

### Mobile App (iOS + Android)
- **Framework:** React Native or Flutter (cross-platform)
- **Primary Functions:** Feed audits, relationship reminders, positive content, settings
- **Notifications:** Scheduled reminders (user-configurable)
- **Data Storage:** Local-first (SQLite/Realm), optional cloud sync for multi-device

### Browser Extension (Chrome, Firefox, Safari, Edge)
- **Framework:** JavaScript/TypeScript, Manifest V3
- **Primary Functions:** Content awareness, time tracking, gentle interventions
- **Scope:** Works on major social platforms (X, Instagram, Facebook, YouTube, TikTok web, Reddit, LinkedIn)

### Backend (Minimal)
- **Purpose:** Donation processing, optional account sync, anonymized analytics
- **Stack:** Node.js or Python, PostgreSQL, Stripe for donations
- **Privacy:** No content tracking, no personal data storage

---

## Feature Specification

### MOBILE APP FEATURES

#### 1. Feed Audit System
**Purpose:** Guided walkthrough to help users evaluate and curate their social feeds.

**Flow:**
1. User selects platform to audit (Instagram, X, TikTok, YouTube, etc.)
2. App presents series of reflection prompts:
   - "Think of 5 accounts you see most often. Write them down."
   - "For each one: How do you FEEL after seeing their content?"
   - "Rate: Inspired / Neutral / Drained"
   - "Would your best self follow this account?"
3. App provides actionable suggestions:
   - "Consider unfollowing accounts that drain you"
   - "Search for and follow 3 accounts that inspire you"
   - "Like/save positive content to retrain the algorithm"
4. User marks audit complete
5. App tracks audit history and reminds for next audit

**Screens:**
- Platform selection screen
- Reflection prompt cards (swipeable)
- Summary/action screen
- Completion celebration screen

**Data Model:**
```
FeedAudit {
  id: UUID
  platform: String (instagram, twitter, tiktok, youtube, facebook, reddit, linkedin)
  startedAt: DateTime
  completedAt: DateTime?
  reflections: [Reflection]
  actionsPlanned: [String]
  actionsTaken: [String]
  mood_before: Int (1-5)
  mood_after: Int (1-5)
}

Reflection {
  accountName: String
  feeling: Enum (inspired, neutral, drained)
  keepFollowing: Boolean
  notes: String?
}
```

**Reminder Schedule:**
- Default: Monthly audit reminder per platform
- User-configurable: Weekly, Bi-weekly, Monthly, Quarterly
- Smart timing: Based on user's typical active hours

---

#### 2. Algorithm Reset Guides
**Purpose:** Step-by-step instructions to "reset" platform algorithms.

**Content per platform:**
- Clear watch/search history
- Unlike old content that no longer serves you
- Intentionally engage with positive content
- Use "Not Interested" features
- Adjust platform settings (content preferences, sensitive content, etc.)

**Format:**
- Checklist-style with checkboxes
- Platform-specific screenshots/instructions
- Progress saved locally
- "Last reset" timestamp tracked

**Screens:**
- Platform selection
- Step-by-step checklist (scrollable)
- Completion screen with "next reset" scheduler

---

#### 3. Relationship Nurturing
**Purpose:** Remind users to maintain real-world relationships.

**Features:**
- Add important people (name, relationship type, contact frequency goal)
- Track last contact date (manual entry or future: contact integration)
- Gentle reminders: "You haven't reached out to [Mom] in 2 weeks"
- Suggested actions: "Send a text", "Schedule a call", "Plan a meetup"
- Relationship intentions: Weekly prompt to set one relationship goal

**Data Model:**
```
Relationship {
  id: UUID
  name: String
  type: Enum (family, close_friend, friend, mentor, partner, other)
  contactGoal: Enum (daily, weekly, biweekly, monthly, quarterly)
  lastContact: DateTime
  notes: String?
  reminderEnabled: Boolean
}

ContactLog {
  id: UUID
  relationshipId: UUID
  date: DateTime
  type: Enum (text, call, video, in_person, other)
  notes: String?
}
```

**Screens:**
- Relationship list (sorted by "needs attention")
- Add/edit relationship
- Contact log entry
- Weekly intention setting

---

#### 4. Positive Content Feed
**Purpose:** Curated uplifting content as an alternative to algorithm-driven feeds.

**Content Types:**
- Daily gratitude prompt
- Inspirational quotes (non-cheesy, actionable)
- Relationship tips
- Personal growth micro-lessons
- "Digital wellness tip of the day"
- User-submitted positive stories (moderated)

**Implementation:**
- Content stored in app bundle + periodic updates
- Simple card-based feed UI
- Save favorites locally
- Share functionality

**Content Sourcing:**
- Initial: Manually curated library (200+ items)
- Future: User submissions, partnerships with wellness creators

---

#### 5. Mood & Progress Tracking
**Purpose:** Help users see the impact of their curation efforts.

**Features:**
- Optional daily mood check-in (1-5 scale + optional note)
- Weekly summary: mood trends, audits completed, relationships nurtured
- Monthly progress report
- Celebrate streaks and milestones

**Data Model:**
```
MoodEntry {
  id: UUID
  date: Date
  score: Int (1-5)
  note: String?
  socialMediaUsageFeeling: Enum? (better, same, worse)
}
```

**Screens:**
- Quick mood entry (accessible from home screen)
- Weekly/monthly dashboard with charts
- Milestone celebration modals

---

#### 6. Donation System
**Purpose:** Sustain development without ads or data selling.

**Implementation:**
- Non-intrusive reminders (monthly max, after value delivered)
- Donation tiers: $5, $10, $25, Custom
- Stripe integration
- Optional: "Supporter" badge in app
- Transparency: Show how donations are used

**Reminder Triggers:**
- After completing 3+ feed audits
- After 30 days of active use
- After viewing donation impact page

**Messaging Tone:**
- "Feed Guardian is free forever. If it's helped you, consider supporting us."
- "Your donation keeps us ad-free and privacy-focused."
- Never guilt-based, always optional, easy dismiss

---

### BROWSER EXTENSION FEATURES

#### 1. Time Awareness (Non-Blocking)
**Purpose:** Gentle awareness of time spent, not hard limits.

**Features:**
- Small, unobtrusive timer in corner of social media sites
- Optional: Notification after user-defined duration
- Weekly summary: time per platform
- Tone: Informative, not judgmental

**Settings:**
- Enable/disable timer display per platform
- Set awareness notification threshold (e.g., 30 min, 1 hr)
- Snooze notifications

---

#### 2. Content Awareness (Future/Advanced)
**Purpose:** Help users notice patterns in what they're consuming.

**Features (v2+):**
- Analyze visible content for emotional tone (using on-device AI/heuristics)
- Periodic check-in: "You've been scrolling for 20 min. How do you feel?"
- Pattern insights: "You tend to feel worse after political content"
- Suggestions: "Consider taking a break" or "Your feed audit found this type drains you"

**Privacy:**
- All analysis on-device
- No content sent to servers
- User can disable entirely

**Technical Approach:**
- Content classification using lightweight ML model or keyword heuristics
- Sentiment analysis on visible text
- Image analysis NOT included (privacy, complexity)

---

#### 3. Quick Actions
**Purpose:** Easy access to common curation actions.

**Features:**
- "Hide" or "Not Interested" shortcut buttons (platform-specific)
- "Audit this account" — quick reflection prompt
- "Take a break" — optional screen overlay with breathing exercise
- Link to mobile app for full audit

---

#### 4. Cross-Platform Sync (Optional)
**Purpose:** Sync settings and progress between extension and mobile app.

**Implementation:**
- Optional account creation (email only)
- Sync: Settings, audit history, relationship data
- Works without account (local-only mode)

---

## User Experience Principles

### Onboarding (Mobile)
1. Welcome screen: Mission statement (brief)
2. Choose platforms you use (multi-select)
3. Set reminder preferences (default: monthly audits)
4. Optional: Add 3 important relationships
5. Optional: First mood check-in
6. Home screen tour

**Duration:** Under 2 minutes
**Skip Option:** Yes, can set up later

### Home Screen (Mobile)
- Current streak / days since last audit
- Quick mood check-in button
- "Start Feed Audit" primary CTA
- Relationships needing attention (if any)
- Daily positive content card
- Settings gear icon

### Notification Strategy
- **Audit Reminders:** User-scheduled, default monthly
- **Relationship Reminders:** Based on contact goals
- **Mood Check-in:** Optional daily, user chooses time
- **Donation:** Monthly max, only after engagement
- **All notifications:** Dismissable, configurable, respectful

---

## Design Guidelines

### Visual Style
- **Mood:** Calm, warm, supportive (not clinical)
- **Colors:** Soft blues, greens, warm neutrals. Avoid harsh/bright.
- **Typography:** Friendly, readable. No tiny text.
- **Icons:** Rounded, friendly. No aggressive imagery.
- **Illustrations:** Optional, simple line art or subtle gradients

### Tone of Voice
- Supportive friend, not authority figure
- "You might consider..." not "You should..."
- Celebrate progress, don't shame lapses
- Conversational, not corporate
- Brief, not verbose

### Accessibility
- Minimum AA contrast compliance
- Support for system font size
- VoiceOver/TalkBack support
- Colorblind-friendly palette
- Reduce motion option

---

## Technical Requirements

### Mobile App
- **Platforms:** iOS 15+, Android 10+
- **Framework:** React Native (preferred) or Flutter
- **State Management:** Redux or Zustand (React Native) / Riverpod (Flutter)
- **Local Database:** SQLite or Realm
- **Notifications:** Firebase Cloud Messaging (FCM) + APNs
- **Analytics:** Privacy-focused (Plausible, PostHog self-hosted, or none)
- **Crash Reporting:** Sentry (anonymized)

### Browser Extension
- **Manifest:** V3 (required for Chrome)
- **Browsers:** Chrome, Firefox, Safari, Edge
- **Framework:** Vanilla JS/TS or Svelte (lightweight)
- **Storage:** chrome.storage.local / browser.storage.local
- **Permissions:** Minimal (activeTab, storage, specific site access)

### Backend (Minimal)
- **Framework:** Node.js (Express/Fastify) or Python (FastAPI)
- **Database:** PostgreSQL
- **Auth:** Email magic link (no passwords)
- **Payments:** Stripe
- **Hosting:** Vercel, Railway, or Fly.io
- **CDN:** Cloudflare

---

## Data Privacy Specification

### Data We Collect (with consent)
- Email (only if user creates account)
- Donation history (for receipts)
- Anonymized usage analytics (optional opt-in)

### Data We NEVER Collect
- Social media content
- Browsing history
- Personal messages
- Location data
- Contact lists (relationships entered manually)

### Data Storage
- All personal data (moods, relationships, audits) stored locally by default
- Optional encrypted cloud sync for multi-device users
- User can export all data (JSON)
- User can delete all data (one tap)

---

## Development Phases

### Phase 1: MVP (Weeks 1-3)
**Mobile App:**
- [ ] Onboarding flow
- [ ] Home screen
- [ ] Feed Audit (one platform: Instagram)
- [ ] Basic relationship list + reminders
- [ ] Daily mood check-in
- [ ] Local data storage
- [ ] Push notifications (basic)

**Browser Extension:**
- [ ] Time awareness timer
- [ ] Works on X, Instagram, YouTube
- [ ] Basic settings popup

**Backend:**
- [ ] None required for MVP (fully local)

### Phase 2: Core Features (Weeks 4-6)
**Mobile App:**
- [ ] All platform audits (X, TikTok, YouTube, Facebook, Reddit, LinkedIn)
- [ ] Algorithm reset guides
- [ ] Positive content feed
- [ ] Weekly/monthly progress dashboard
- [ ] Donation system (Stripe)
- [ ] Settings screen

**Browser Extension:**
- [ ] All major platforms
- [ ] Quick actions (not interested, take break)
- [ ] Settings sync with app

**Backend:**
- [ ] User accounts (optional)
- [ ] Donation processing
- [ ] Cloud sync (optional)

### Phase 3: Polish & Launch (Weeks 7-8)
- [ ] Design polish
- [ ] Accessibility audit
- [ ] Performance optimization
- [ ] App Store / Play Store submission
- [ ] Extension store submissions
- [ ] Landing page
- [ ] Launch marketing

### Phase 4: Post-Launch (Ongoing)
- [ ] Content awareness (extension)
- [ ] Family/couple shared features
- [ ] Community features (anonymous)
- [ ] Partnerships with wellness creators
- [ ] Localization

---

## File Structure (Recommended)

```
feed-guardian/
├── apps/
│   ├── mobile/               # React Native app
│   │   ├── src/
│   │   │   ├── screens/
│   │   │   ├── components/
│   │   │   ├── hooks/
│   │   │   ├── services/
│   │   │   ├── store/
│   │   │   ├── utils/
│   │   │   └── App.tsx
│   │   ├── android/
│   │   ├── ios/
│   │   └── package.json
│   │
│   └── extension/            # Browser extension
│       ├── src/
│       │   ├── background/
│       │   ├── content/
│       │   ├── popup/
│       │   └── options/
│       ├── manifest.json
│       └── package.json
│
├── packages/
│   └── shared/               # Shared types, utils
│       ├── types/
│       └── utils/
│
├── backend/                  # Optional backend
│   ├── src/
│   ├── prisma/
│   └── package.json
│
├── docs/
│   ├── SPEC.md              # This file
│   ├── DESIGN.md            # Design guidelines
│   └── API.md               # API documentation
│
├── .github/
│   └── workflows/
│
├── package.json             # Monorepo root
├── turbo.json               # Turborepo config
└── README.md
```

---

## Success Metrics

### User Engagement
- Daily active users
- Audit completion rate
- Return rate (weekly, monthly)
- Relationship reminders acted upon

### User Outcomes (surveys)
- "Do you feel better about your social media use?"
- "Have you unfollowed accounts that drained you?"
- "Have you connected more with important people?"
- Net Promoter Score (NPS)

### Sustainability
- Donation conversion rate
- Average donation amount
- Recurring vs one-time donations

---

## Appendix A: Platform-Specific Audit Questions

### Instagram
- "Who shows up most in your Stories?"
- "Do you feel inspired or inadequate after seeing their posts?"
- "Are you following accounts for who they were, not who they are now?"
- "When did you last use 'Not Interested' on Reels?"

### X (Twitter)
- "Which accounts make you feel angry or outraged?"
- "Are you following for information or for conflict?"
- "Would you want these opinions in your head?"
- "Have you muted/blocked words that trigger you?"

### TikTok
- "Does your For You page reflect who you want to become?"
- "Are you learning or just numbing?"
- "Have you used 'Not Interested' this week?"
- "What time of day do you use TikTok? How do you feel after?"

### YouTube
- "Are your recommendations helping you grow?"
- "Do you watch out of interest or out of habit?"
- "Have you cleared your watch history recently?"
- "Are you subscribed to channels you no longer watch?"

### Facebook
- "Do the groups you're in add value to your life?"
- "Does seeing certain friends' posts affect your mood?"
- "Are you comparing your life to highlight reels?"

### Reddit
- "Which subreddits bring out the best in you?"
- "Are any communities making you more cynical?"
- "Do you sort by controversial? Why?"

### LinkedIn
- "Does LinkedIn content inspire you or stress you?"
- "Are you comparing career progress to curated profiles?"
- "Could you unfollow 'hustle culture' influencers?"

---

## Appendix B: Algorithm Reset Checklists

### Instagram
- [ ] Go to Settings > Your Activity > Time Spent
- [ ] Clear search history
- [ ] Review and remove Saved posts that no longer serve you
- [ ] Unfollow 10 accounts that drain you
- [ ] Follow 5 accounts that inspire you
- [ ] Like 10 posts from accounts you want to see more
- [ ] Use "Not Interested" on 5 Reels
- [ ] Turn off Suggested Posts (if desired)

### TikTok
- [ ] Long-press and mark "Not Interested" on 10 videos
- [ ] Clear watch history
- [ ] Search for positive content you want more of
- [ ] Like and save 10 videos aligned with your values
- [ ] Review followed accounts, unfollow those that drain you
- [ ] Set daily time reminder (optional)

### YouTube
- [ ] Clear watch history (or pause it)
- [ ] Clear search history
- [ ] Review subscriptions, unsubscribe from inactive/negative
- [ ] Use "Not Interested" or "Don't Recommend Channel"
- [ ] Create a playlist of content you WANT to watch
- [ ] Like 10 videos from creators you want more of

### X (Twitter)
- [ ] Mute keywords that trigger you (Settings > Privacy > Muted Words)
- [ ] Mute or block accounts that upset you
- [ ] Turn off Retweets from accounts that share negativity
- [ ] Switch to "Following" tab instead of "For You"
- [ ] Unfollow accounts you follow out of obligation
- [ ] Follow 5 accounts that inspire or educate

---

## Appendix C: Donation Messaging Examples

**Soft Reminder (after 30 days):**
> "You've completed 4 feed audits this month! 🎉
>
> Feed Guardian is free forever—no ads, no data selling. If we've helped you feel better online, consider supporting our small team.
>
> [Support Us] [Maybe Later]"

**After Milestone:**
> "You've been nurturing your relationships and curating your feeds for 3 months now.
>
> We're grateful you're here. If Feed Guardian has made a difference, a small donation helps us keep improving.
>
> [Donate] [Not Now]"

**Annual Reflection:**
> "2026 in review: You completed 12 audits, connected with 24 people, and checked in 156 times.
>
> That's real progress. If you'd like to support our mission, we'd be honored.
>
> [Support Feed Guardian] [Skip]"

---

## Appendix D: Content Examples (Positive Feed)

**Gratitude Prompts:**
- "Name one person who made your life better this week."
- "What's something you're looking forward to?"
- "What's a small win from today?"

**Relationship Tips:**
- "Ask someone how they're *really* doing today."
- "Send a voice note instead of a text—it's more personal."
- "Put your phone away during meals with others."

**Micro-Lessons:**
- "The algorithm optimizes for engagement, not your wellbeing. You're allowed to curate."
- "Unfollow guilt is not real. Your feed is your space."
- "You don't owe anyone your attention."

**Wellness Tips:**
- "Take 3 deep breaths before opening social media."
- "Notice how you feel before and after scrolling."
- "If you're numbing, ask what you're avoiding."

---

*End of Specification*
