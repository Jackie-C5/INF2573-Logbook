# INF2573 Logbook: Jacklyn Chen (FridgePal)

Dec 14, 2026 · Jacklyn Chen

## About this logbook

| Logbook | Dates | Reading | Main team event |
| --- | --- | --- | --- |
| 1 | Week 3, Sept 20–26 | [Amplitude, North Star Metric and inputs](https://amplitude.com/books/north-star/amplitudes-north-star-metric-and-inputs); [Torres, Opportunity Solution Trees](https://www.producttalk.org/opportunity-solution-trees/) | North Star and opportunity tree |
| 2 | Week 4, Sept 27–Oct 3 | Meadows, *Thinking in Systems*, Part One | Sketch Zero prototypes |
| 3 | Week 6, Oct 13–17 | Amershi et al., "Guidelines for Human-AI Interaction" (CHI 2019) | Diary study |
| 4 | Week 7, Oct 18–23 | Bainbridge, "Ironies of Automation" (1983) | Usability tests, midterm pitch |
| 5 | Week 8, Nov 2–6 | No new reading; revisits Torres and Amershi | Feedback review, skins |
| 6 | Week 10, Nov 15 | Crawford and Joler, "Anatomy of an AI System" | Onboarding uploaded to the repo |
| 7 | Nov 16–21 | No new reading; revisits Amershi and Meadows | Recipe personalization, latency |
| 8 | Nov 23–27 | Crawford, *Atlas of AI*, Introduction and Ch. 1 "Earth" | Final presentation |

## Logbook 1 · Week 3 (Sept 20–26): choosing what to measure and which problem to solve

### Reading to decision

Amplitude's North Star guide argues that a team needs one metric that captures the value customers get, supported by input metrics the team can actually move. It warns against counting activity that looks like success but is not. Torres's opportunity solution tree starts from a desired outcome, then maps customer opportunities found in interviews, and only then solutions and tests.

Both readings shaped our September 24 meeting. We set our North Star as **weekly food items marked "used" before expiry**, with input metrics such as items saved per weekly active user. We deliberately did not choose "items logged" or "alerts opened". Amplitude made it clear those are outputs of effort, not value. From the tree we picked opportunity O3: notice seldom-used food before it spoils. It came from an interviewee's story of cheese pushed to the back of the fridge and a forgotten half-brick of cottage cheese.

The insight I took was that the two readings point at the same gap. Torres says the tree should rest on many customer stories. Ours rested on one group interview, recorded twice. Amplitude says the metric should reflect real value. Ours rests on a self-reported tap. We picked the right *shape* of problem, but the evidence under it was thin.

### My contribution

I took part in the meeting where we framed the app as giving people visibility into their fridge, not promising to end food waste. I contributed to drafting and creating the North Star to the repository on September 28. Honestly, this week I mostly listened and helped with brainstorming ideas and concepts for the platform and for the North Star

### Wider implications

A North Star decides what a team will optimize for months. If FridgePal counts taps on "Used it", the easiest way to grow the number is to make tapping fun, not to make people waste less. Later in the term our code counted every "used" item in the last seven days, without checking whether it was used before expiry. That is exactly the drift Amplitude warns about. At a wider scale, framing waste as a household attention problem puts responsibility on individuals. It leaves aside supermarket pack sizes and promotions that push people to over-buy, which our later diary study found were a real cause of waste.

### Reflection

The same meeting proposed a "use soon" warning at the last 20% of an item's shelf life. We saw the flaw straight away: for a three-day apple, 20% is about 12 hours. We left it "to refine later". In the end the app used a two-day rule, a one-day rule and a three-day rule in different places, and nobody decided between them. Looking back, I probably would have asked for one definition before we built anything on it.

### AI use

I used Claude to summarize our team's decision log and meeting notes and to draft this entry. I checked the facts against the repository and rewrote it in my own words.

## Logbook 2 · Week 4 (Sept 27–Oct 3): my Sketch Zero as a system

### Reading to decision

Meadows describes a system as elements, interconnections and a purpose. The purpose is read from how the system behaves, not from what it claims. Behaviour comes from stocks, flows and feedback loops. Balancing loops pull a stock towards a goal, while reinforcing loops amplify whatever is already happening, and delays make both overshoot.

This week the team decided that each member would build an individual "Sketch Zero" on their own branch, then combine them into one shared version for a team review. Reading Meadows alongside my sketch changed how I saw it. A fridge is a stock: groceries flow in, and food flows out as eaten or tossed. The problem we chose in Week 3 is an **information delay**. The door is closed, so you don't see the stock until it has already gone bad. FridgePal's core job is to shorten that delay, so a balancing loop can work: see the expiring item, then use it.

My sketch also added streaks, a "food saved" count and a mascot. In Meadows's terms, those create a second, reinforcing loop around the *app*: log food, earn rewards, log more. That loop is useful only if it feeds the first one. If it becomes stronger, then by Meadows's test the system's real purpose becomes engagement, whatever our slides say.

### My contribution

I built my sketch zero FridgePal prototype in Figma Make and committed it on October 1 (`fridgepal-figma-prototype`). It had a pixel-art fridge with shelves, food sprites with days-left tags, item details, recipes, stats, streaks and a mascot. A teammate's Expo sketch instead tested urgency-sorted shelves and explicitly had no mascot. As a team we decided to use my sketch zero for the art directions, the FridgePal name and a companion character (Sprout). My sketch influenced the product's direction more than I expected.

### Wider Implication

The loop picture also shows what the app cannot reach. Supermarket promotions and bulk packs control the inflow, and our design only touches the household outflow. A single app cannot fix a system whose largest flows sit with retailers. Gamification at scale is also a known pattern in the attention economy. Streak mechanics are designed to make people return, and they can be turned to serve the app's metrics rather than the user.

### AI use

The prototype was generated with Figma Make, an AI design tool, from my prompts. I used Claude to summarize the team records and draft this entry, then checked and revised it.

## Logbook 3 · Week 6 (Oct 13–17): the diary study and guidelines for AI

### Reading to decision

Amershi et al. offer 18 guidelines for human-AI interaction, grouped by when they apply: at first use, during interaction, when the AI is wrong, and over time. Among them: make clear how well the system can do what it does (G2), time services to the user's context (G3), support efficient correction (G9), and scope services when in doubt (G10).

Two team decisions this week map directly onto them. On October 14 the team added correction controls to scan review: rename, retype, change quantity and date, remove, and add what the scan missed. That is G9 in practice. On October 15 the team sent every scan, receipt or photo, through Gemini, and dropped the earlier on-device pipeline. The earlier design kept unknown quantities as "unknown" for the user to resolve. The Gemini version can default an uncertain quantity to `1` and generate a date estimate. By Amershi's G2 and G10, that hides exactly the uncertainty users need to see. The correction screen only helps if people can tell what to correct.

The diary study added a different angle. Our diary showed that the main failure is the user *not* interacting at all. None of the five participants consistently tracked their fridge. The interpretation we wrote down was that people would rather forget than maintain a tedious list. No interface guideline fixes a user who never opens the app.

### My contribution

I ran one of the five diary participants. I had two possible "edge case" participants: one who was using a meal prep service that week and another who meal preps for the week. As a team we agreed to use the participant who was using a meal prep service as they fit our audience more (lived alone, in school), as well as we wanted to see how a meal prep service would impact food logging.  My participant found the hardest part was writing down *why* they tossed something. They logged right after meals, then reread their log at night and added what they had forgotten. The entries they most often forgot were tosses. Their grocery reminders were triggered mid-task: running out of milk while making coffee.

That last detail is G3 in real life. The useful moment for a reminder was in the kitchen, at the moment of running out, not when an app decides to send a notification

### Wider implications

Sending every receipt and fridge photo to a cloud model has consequences the guidelines barely touch. A receipt shows diet, household size, spending and where someone shops. Over time, that is a detailed consumer profile held by a third-party AI provider. Our code doesn't store the images, but that tells us nothing about the provider's own retention. We made the switch to simplify the build, and privacy wasn't part of the recorded reasoning.

### Reflection

This week we had a discussion on having a camera set up in fridges to help the scanning processes, making it less tedious for the user. The team went back and forth on this idea, which I was against. My first question was who was going to pay for this addition and how would it be compatible with different fridges. If it was the user's responsibility, I argued it would be more work for the user to have to purchase and set up a camera. I mentioned the idea of using speech to audio instead as an alternative.&#32;

### AI use

I used Claude to summarize the team records and draft this entry, then checked the facts against the meeting notes and revised it.

## Logbook 4 · Week 7 (Oct 18–23): the midterm pitch

### Reading to decision

Bainbridge's "Ironies of Automation" argues that automating a task doesn't remove the human; it changes their job. People are left monitoring the machine, which humans are poor at sustaining, and handling the failures the designers couldn't automate, which are the hardest cases. Meanwhile, the skills needed to take over decay because the machine does the work.

This was the week we built the control map for the midterm pitch. It showed where AI proposes and where the human decides. AI scans groceries, estimates freshness and suggests recipes. The human approves the scanned list and decides whether to use or toss. We also wrote the question for our risk slide: "How do we make checking the AI feel like a glance, without missing its mistakes?" Reading Bainbridge, I realized that question *is* his irony. We were asking people to be the monitors of our scanner and to catch its errors, while also promising that the app takes effort away.

My usability test the same week showed the irony concretely. The review and edit screens are where a person is supposed to catch the AI's mistakes, and my participant couldn't save an edit. They used half a box of raspberries, and the whole item disappeared. The human check our control map relied on was the weakest part of the build.

### My contribution

I ran a usability session with my participant on Sunday, October 18. They understood "use soon" immediately and found scanning and recipes the most useful features. But they couldn't find receipt scanning from the empty-fridge prompt, faced three competing "add" entry points, and a manually added apple was filed as "Other".. They also pointed out some bugs such as, there being no save button after editing an item. They also noted how they would use an app like this and how in comparison to the logging this was a fun way to do so

I also organized the pitch week. I booked and led the Sunday pitch planning, the Monday slide revisions, the Tuesday check-in and the Wednesday mock run before the pitch on Thursday, October 22.&#32;

### Wider implications

Bainbridge's point about skill decay applies to households. If people trust an app to know what's in their fridge, they may stop looking. When the app's inventory drifts from reality, through a missed toss or a misread receipt, they are worse off than before, because they have stopped checking. The team rejected an in-fridge camera this week over privacy, cost and hidden items. But any automated tracking carries the same trade-off between less effort and less awareness.

### Reflection

Again we had a discussion about the in-fridge camera. I argued it wasn't realistic as not everyone can afford or install one, it raises obvious privacy problems, and it would still miss food hidden behind other items. Everyone has a phone, so voice logging seemed more plausible. David added the technical problems (the light is off when the door is closed, and it can't see inside containers), and the team rejected the camera but the main argument for one was that if people won't log at all, maybe only the people who care most would accept a camera. We kept "busy people" as our audience while admitting that getting them to log was our biggest risk.

### AI use

I used Claude to summarize the meeting notes and my calendar, and to draft this entry. I checked the facts and revised it.

## Logbook 5 · Week 8 (Nov 2–6): turning feedback into onboarding and skins

### Reading to decision

There was no new reading this week. Our midterm feedback said, in three different ways, that we had not chosen *who* FridgePal is for. Shauna told us to narrow the segment and ask what that person needs. Michelle said the pixel style should be designed for the exact user group, not chosen first. Majid asked for our ideal customer profile and suggested asking in onboarding, "What kind of fridge are you?"

Torres's tree starts from an outcome and a specific customer's opportunities. Ours had a clear opportunity (notice food before it spoils) but a vague customer ("busy people"). At our November 3 review the team leaned towards busy people or students, with cost savings as the clearest niche, but didn't settle it. Instead we decided on something more concrete: **two or three selectable skins, previewed during onboarding and applied across the app**, plus onboarding questions to personalize recipes.

### My contribution

I was responsible for the onboarding and skin customization. I designed a flow covering who you are (student, working professional, family), what matters most (save money, waste less, eat healthier, save time), food preferences, how often you shop and cook, and cooking level. It ends with a fridge style recommended from those answers. I also added a section for communication preferences for notifs which was a used to customize the smart notifs.

### Wider implications

Personalization means collecting personal data: diet, allergies, household type, budget priorities. For a student who just wants to stop wasting milk, that is a lot to hand over to an app before it does anything for them. It also makes FridgePal more valuable to advertisers, which became important later when the team chose ads as the business model.

### Reflection

At our November 3 feedback review, the team debated who FridgePal is really for. Most of the team argued for busy people, since the midterm feedback said busy users shouldn't need to open the app at all. A teammate suggested narrowing that to college students, who need to save money and time and cook simply. I proposed a different direction: eco-conscious users. If we went that way, I argued, we should lean into gamification, such as a leaderboard and a live counter of how much food the community had saved. Junaid added that eco-conscious users want to see their impact on everyone, not just on themselves. But Lala asked whether we were "ditching the busy people," and James said he thought that was our audience. The group felt saving money and convenience were a more direct pitch than environmental impact. The team leaned towards busy students. Looking back, I'm still unsure "busy people" was ever narrow enough. It describes almost everyone, which is exactly what our reviewers warned against. Part of my idea survived anyway: on November 15 a teammate added a community impact total and weekly goal to the app's achievements. So the eco-conscious angle shipped as a feature even though it didn't define our audience.

### AI use

I used Claude to summarize the feedback notes and draft this entry, then checked the facts and revised it.

## Logbook 6 · Week 10 (Nov 15): what one tap on "Scan groceries" sets in motion

### Reading to decision

Crawford and Joler's "Anatomy of an AI System" traces everything behind one short voice command to an Amazon Echo. They map the minerals mined for the device, the factory and data labour that build and train it, and the e-waste it becomes. They argue the user is simultaneously a customer, a source of data and an unpaid worker who improves the product by using it. The interface's simplicity hides that chain.

November 15 was our biggest build day, and several merged decisions fit their map closely:

- **"Every scan becomes an eval case."** Each user's grocery scan is saved as a test case for measuring the scanner. Users become the unpaid testers Crawford and Joler describe.
- **Tracing Gemini calls to PostHog and LangSmith.** One scan now travels from the phone to our database, to Google's model, and to two analytics services.
- **Removing the estimated dollars saved.** We dropped a flat $4-per-item figure that the app couldn't actually back up.

To the user, "Scan groceries" is one button. Behind it, their receipt, and through it their diet, spending and household, passes through at least four organizations. Before this reading I thought of our scanner as a feature. Now I see it as a supply chain for data.

### My contribution

I pushed my onboarding work to the repository on November 15: welcome questions designed in Figma, then an optional first-fridge setup. A teammate merged my iOS onboarding branch into the main development branch and kept my sliding picker for choosing the app's look.

The same day, a teammate's used my skin designs to create a set of **themes** (Pixel, Paper, Play Mode, Paper Dark) was merged, and the fridge skins were removed "now that themes replace them". The onboarding now asks about routine, cooking and diet,  com preferences then picks a fridge style that themes the whole app. So my onboarding survived, but my skins concept was revised .

### Wider implications

Crawford and Joler's map also covers the earth itself: every model call runs on data-centre energy, water and hardware. FridgePal's purpose is environmental, saving food, but every scan and recipe now calls a large model. We haven't weighed the resources the app uses against the food it saves. Removing the dollar figure was a small honest step, and the same honesty should apply to environmental claims.

### Reflection

Because we had different skins, I questioned what would be the default and whether the pixel art style should be kept throughout the onboarding design. However, after discussion we agreed that the default art direction would be the pixel art. I also  mentioned that Loblaw's had just launched a paid feature that only works at Loblaw's stores. I suggested a version that kicks in "when you're at the grocery store," giving you a recipe and what to buy, using stores' weekly flyers, which are free. A teammate replied that "no one's paying for that" and I suggested o the idea for free. And another suggested building a grocery list and finding the cheapest prices across stores. But for feasibility, no partnership was decided; it became the grocery-store notifications and cost-linking features.

### AI use

I used Claude to read our Git history and draft this entry. I checked each commit it cites and revised the text.

## Logbook 7 · Nov 16–21: connecting onboarding to recipes, and the six-second wait

### Reading to decision

&#32;In class we decided to **personalise recipe suggestions from onboarding answers** through a predefined system prompt. For example, a user who chose "beginner" gets easy recipes. Settings would let them change those choices later. We rejected a free-text "What food do you like?" field. It would cost more tokens and ask more of the user.

This follows Amershi's G17 (provide global controls) and G13 (learn from the user). It also finally answers Majid's midterm question: what if someone only uses a microwave? My onboarding questions became inputs that change what the AI produces, not just a profile.

The same meeting faced a slow model. Our fastest recipe generation was about six seconds. Streaming partial results was rejected as too complex, so the proposal was to give visual feedback within three seconds, for example an animated Sprout. Amershi's G2 asks systems to make clear how well they work. An animation keeps attention but hides the wait rather than explaining it.

### My contribution

I opened the meeting, and mentioned adding the onboarding cooking level to the recipe prompt.  A teammate took on building the personalized notif prompt, which depends on my onboarding answers being stored. My work this week was making the onboarding data usable by the recipe feature.&#32;

### Wider Implications

The team's other work this week was a full communications system: a notifications plan, an "activation ladder" of emails from first sign-in, a housemate push alert, and per-phone switches for food, grocery and update notifications. In Meadows's terms this builds the reinforcing loop of return visits that our feedback ("moments that bring people back") asked for.

Two details reassure me. The plan includes a **holdout group** that doesn't receive messages, so we could measure whether they help at all. And users can switch each type off. Many apps build the loop without either.

### AI use

I used Claude to read the meeting transcript and Git history and draft this entry, then checked and revised it.

## Logbook 8 · Nov 23–27: the final pitch, ads and the Clever Hans problem

### Reading to decision

Crawford's *Atlas of AI* opens with Clever Hans, the horse that seemed to do arithmetic but was actually reading cues from the people questioning him. Her argument is that AI is neither artificial nor intelligent. It is built from minerals, energy, labour and data, and it serves those who own it. Chapter 1, "Earth", follows computing back to lithium mines and power-hungry data centres. It shows how "the cloud" hides a very physical, extractive industry.

Two decisions at our final planning meeting fit her argument uncomfortably well.

- **Evaluation.** A slide asked whether we had evaluated our solution. We had no user testing or quantitative evaluation of the final app. Our scanner tests used eight made-up receipts with known answers, and our live demo used a receipt we prepared. Like Hans, the app performs well on the test its makers set up. In the meeting one teammate suggested we could "make it up" because the audience wouldn't know. Others pushed back that it would "still be speculation". The answer we settled on was "kind of", leaning on qualitative feedback.
- **Business model.** We chose **ads integrated into recipes**: sponsored recipes and brand products matched to food already in the user's fridge. We also removed a slide promise that FridgePal would "never push you to buy". An app whose purpose is to reduce waste would then earn money when people buy more. Crawford's point is that AI systems serve their owners' interests. Ours would be trained by its revenue to encourage consumption.

### My contribution

I scheduled the meeting,  proposed dropping the skit and moving the app mechanics out of the slides and into the demo, because midterm feedback said our middle section felt technical. I argued the business-model slide should stay, because judges can't remember three revenue streams from a demo alone. I also caught a wording bug: the widget said "Use today" for food good for two more days. We agreed "Use today" should mean it expires today and "Use soon" should cover one to two days. I also came up with the metrics for how we measured improvements made,  booked the Wednesday rehearsal and sent recipe examples to the teammate designing the sponsored recipe card.

### Reflection

I wasn't fully onboard with the Fridgepal "Plus" subscription. My view was that I didn't expect anyone to pay for it, and that by having a tiered model, it would conflict with the app's goal of helping people use up food if certain features were limited and behind a paywall. However, I agreed on having it as an optional revenue option and not our main.

### AI use

I used Claude to read the meeting transcript and summary and draft this entry, then checked quotes against the transcript and revised it.
