<!--
author:   ICoBC - International Council on Badges and Credentials
email:    info@icobc.net
version:  1.0.0
language: en
narrator: UK English Female
comment:  A self-paced introduction to the small design choices in badge images, credential pages, criteria, claim flows and EU rules that decide who can earn, read and use a credential.
@style
:root { --icobc-navy:#02375B; --icobc-orange:#F78222; --icobc-cyan:#5DCAE7; --icobc-lime:#B1CF37; --icobc-mist:#F1F5F8; --icobc-line:#D8E2E9; --icobc-muted:#4F6576; }
body { font-family: "Open Sans", Arial, sans-serif; }
h1, h2, h3, h4 { color: var(--icobc-navy); }
a { color: var(--icobc-navy); }
table th { background: var(--icobc-mist); color: var(--icobc-navy); }
blockquote { border-left: 4px solid var(--icobc-orange); background: var(--icobc-mist); padding: 8px 16px; }
@end
-->

# Accessible and Inclusive Credentials: the Basics

*Small design choices that decide who can earn, read and use a credential.*

Course ID: ICB-F08

## About this course

This course is for four groups of people who shape or run credentials:

- Learning designers and teaching staff.
- L&D and corporate academy leads.
- Education IT and credential operations staff.
- Professional bodies and sector associations.

You do not need any prior knowledge. The course follows the ICoBC Credentialing Skills Framework (ICSF), skill INCL "Inclusion and accessibility" (VRITE pillar: Experience), level L1 "Contribute", stage K "Knowledge". At this level you explain accessibility and inclusion basics for credentials and spot common barriers.

**Learning outcomes.** When you finish, you can:

1. Identify common barriers in badge images, credential pages, claim flows and assessment.
2. Apply basic accessibility rules: text alternatives, contrast, plain language, keyboard access.
3. Explain how recognition of non-formal learning can widen or narrow access.
4. Name the accessibility requirements that apply to digital services in the EU.

**Workload.** The self-paced part takes about 1.5 hours. Facilitator notes in each module describe optional live or workshop elements.

**Assessment.** You complete a knowledge check of 10 questions and a checklist review of one sample credential.

**Badge.** "Accessible and Inclusive Credentials: the Basics (Knowledge, L1)", alignment code ICSF-INCL-L1-K. The badge evidence is a passed knowledge check and a completed checklist. The badge records that you showed knowledge of the topic. It does not prove that you are competent in a job role.

| Outcome | Module | How it is assessed |
|---|---|---|
| 1. Identify common barriers in badge images, credential pages, claim flows and assessment | Who gets left out and why | Module quiz, knowledge check, checklist review |
| 1. Identify common barriers (claim flows) | Inclusive claim and share flows | Module quiz, knowledge check, checklist review |
| 2. Apply basic accessibility rules: text alternatives, contrast, plain language, keyboard access | Accessible badge images and pages | Module quiz, knowledge check, checklist review |
| 2. Apply basic accessibility rules (plain language) | Plain language in criteria | Module quiz, knowledge check, checklist review |
| 3. Explain how recognition of non-formal learning can widen or narrow access | Who gets left out and why | Module quiz, knowledge check |
| 4. Name the accessibility requirements that apply to digital services in the EU | Rules and standards | Module quiz, knowledge check |

--{{0}}--
Welcome to this course on accessible and inclusive credentials. Take your time with each module, and try the practice activities.

## Who gets left out and why

### What a barrier is

A barrier is anything in a credential journey that makes it harder, or impossible, for some people to take part. The journey has four main places where barriers appear:

- **The badge image**: the picture people see and share.
- **The credential page**: where the criteria, evidence and issuer details are shown.
- **The claim flow**: the steps an earner follows to accept and share the credential.
- **The assessment**: how learning is checked.

Barriers affect many people. Some have a permanent disability, such as blindness or limited use of the hands. Some have a temporary condition, such as a broken arm. Some face a situational limit, such as a bright screen outdoors or a noisy room. Others read in a second language, use an older phone or have a slow connection. A design that works for these people usually works better for everyone.

The graphic below shows an earner journey with barrier markers. Each marker is numbered and labelled, so you do not need colour to read it.

<svg viewBox="0 0 800 450" width="100%" role="img" xmlns="http://www.w3.org/2000/svg">
  <title>Earner journey with barrier markers</title>
  <desc>A horizontal journey with four stages: assessment, claim, credential page and share. Each stage has a numbered barrier marker with a short label: 1 timed test with no alternative, 2 claim email with an image-only button, 3 low contrast text and no alternative text, 4 share button reachable only by mouse.</desc>
  <rect x="0" y="0" width="800" height="450" fill="#FFFFFF"/>
  <line x1="60" y1="150" x2="740" y2="150" stroke="#D8E2E9" stroke-width="2"/>
  <circle cx="110" cy="150" r="30" fill="#02375B" stroke="#02375B" stroke-width="2"/>
  <text x="110" y="156" font-family="Open Sans, Arial, sans-serif" font-size="14" fill="#FFFFFF" text-anchor="middle">Earner</text>
  <rect x="190" y="120" width="130" height="60" rx="6" fill="#5DCAE7" stroke="#02375B" stroke-width="2"/>
  <text x="255" y="156" font-family="Open Sans, Arial, sans-serif" font-size="14" fill="#02375B" text-anchor="middle">Assessment</text>
  <rect x="350" y="120" width="130" height="60" rx="6" fill="#5DCAE7" stroke="#02375B" stroke-width="2"/>
  <text x="415" y="156" font-family="Open Sans, Arial, sans-serif" font-size="14" fill="#02375B" text-anchor="middle">Claim</text>
  <rect x="510" y="120" width="130" height="60" rx="6" fill="#5DCAE7" stroke="#02375B" stroke-width="2"/>
  <text x="575" y="156" font-family="Open Sans, Arial, sans-serif" font-size="14" fill="#02375B" text-anchor="middle">Credential page</text>
  <rect x="670" y="120" width="90" height="60" rx="6" fill="#B1CF37" stroke="#02375B" stroke-width="2"/>
  <text x="715" y="156" font-family="Open Sans, Arial, sans-serif" font-size="14" fill="#02375B" text-anchor="middle">Share</text>
  <circle cx="255" cy="230" r="16" fill="#F78222" stroke="#02375B" stroke-width="2"/>
  <text x="255" y="236" font-family="Open Sans, Arial, sans-serif" font-size="14" fill="#02375B" text-anchor="middle">1</text>
  <circle cx="415" cy="230" r="16" fill="#F78222" stroke="#02375B" stroke-width="2"/>
  <text x="415" y="236" font-family="Open Sans, Arial, sans-serif" font-size="14" fill="#02375B" text-anchor="middle">2</text>
  <circle cx="575" cy="230" r="16" fill="#F78222" stroke="#02375B" stroke-width="2"/>
  <text x="575" y="236" font-family="Open Sans, Arial, sans-serif" font-size="14" fill="#02375B" text-anchor="middle">3</text>
  <circle cx="715" cy="230" r="16" fill="#F78222" stroke="#02375B" stroke-width="2"/>
  <text x="715" y="236" font-family="Open Sans, Arial, sans-serif" font-size="14" fill="#02375B" text-anchor="middle">4</text>
  <text x="60" y="300" font-family="Open Sans, Arial, sans-serif" font-size="14" fill="#02375B">1  Timed test with no alternative format</text>
  <text x="60" y="330" font-family="Open Sans, Arial, sans-serif" font-size="14" fill="#02375B">2  Claim email with an image-only button</text>
  <text x="60" y="360" font-family="Open Sans, Arial, sans-serif" font-size="14" fill="#02375B">3  Low contrast text and no alternative text</text>
  <text x="60" y="390" font-family="Open Sans, Arial, sans-serif" font-size="14" fill="#02375B">4  Share button that works only with a mouse</text>
</svg>

### Barriers in assessment and recognition of non-formal learning

Assessment can exclude people before they ever reach the badge. Common examples are:

- A strict time limit with no option for extra time.
- Only one format, such as a written essay, where a spoken answer would show the same knowledge.
- Evidence that must be uploaded as a large video file by someone with a poor connection.
- Test questions that depend on idioms or cultural references unrelated to the skill.

Recognition of non-formal learning is learning gained outside a formal course, for example at work, through volunteering or through self-study. Recognition can **widen** access. A person with a long work history but no formal qualification can show what they know and receive a credential for it.

Recognition can also **narrow** access. This happens when:

- The evidence required is costly, such as paid portfolio reviews.
- The process is hard to find or explain.
- Only certain kinds of evidence count, such as letters from large employers, which people in small or informal workplaces cannot get.
- The language of the process assumes insider knowledge.

The aim is to design recognition so that the route is visible, fair and possible for people with different backgrounds and abilities.

**Worked example: The corporate academy and the long-serving technician**

*Context: a corporate academy or HR department. The numbers are illustrative.*

A corporate academy offers a credential for "Equipment maintenance". The only route is a two-day course in a city office. Rahul, a technician with 18 years of experience, works at a remote site and cares for his mother. He cannot attend. The academy's L&D lead, Ana, reviews who earns the credential and sees that only 5 of 120 holders come from remote sites (illustrative). She adds a second route: Rahul submits a workplace log and a short recorded demonstration, assessed against the same criteria as the course. Ana publishes the criteria and both routes on one page. The standard stays the same. Only the way of showing it widens.

**Practice activity: Find the barrier**

Think of a credential you know, for example a course certificate from your own organisation. Write down one possible barrier at each of the four places: image, credential page, claim flow and assessment. For each barrier, note one group of people who could be affected. Then note whether your organisation offers a route for non-formal learning, and one thing that might narrow access to it.

**Question 1.** Which situation is a barrier in the claim flow?

[( )] The badge image uses a navy background.
[(X)] The claim email contains only an image button with no text link.
[( )] The criteria are written in full sentences.
[( )] The credential has a clear issuer name.
****
An image-only button gives no text for screen readers and can fail when images are blocked. A text link or a button with a text label solves this. The other options are not barriers by themselves.
****

**Question 2.** An assessment allows one written essay in a fixed 30 minutes. Who is most likely to be excluded without a reason linked to the skill?

[( )] People who enjoy writing.
[( )] People who finish quickly.
[(X)] People who need more time or a different format, such as some people with dyslexia or limited use of the hands.
[( )] People who have taken similar tests before.
****
A rigid time limit and a single format can exclude people for reasons unrelated to the skill being assessed. Offering extra time or another format keeps the standard while widening access.
****

**Question 3.** How can recognition of non-formal learning narrow access?

[( )] It lets people show learning from work.
[( )] It publishes the criteria in plain language.
[(X)] It accepts only costly evidence, such as paid portfolio reviews, that many people cannot afford.
[( )] It offers more than one way to show evidence.
****
Recognition widens access when routes are visible, affordable and flexible. It narrows access when evidence is costly, hard to find or limited to kinds that only some groups can provide.
****

**Question 4.** Which group can benefit from accessible design, beyond people with a permanent disability?

[( )] Only people who use screen readers.
[( )] Nobody else, because the groups are separate.
[(X)] People with temporary or situational limits, such as a broken arm or bright sunlight on a screen.
[( )] Only people who read quickly.
****
Accessibility helps people with permanent, temporary and situational limits, and also people reading in a second language or using older devices.
****

<details>
<summary>Facilitator notes</summary>

Optional 30-minute workshop. Ask participants to bring one real credential page. In pairs, they walk the earner journey from the graphic and mark barriers. Collect the barriers on a shared board and group them by place: image, page, claim flow, assessment. Discuss one example where recognition of non-formal learning could narrow access. Do not ask participants to disclose personal disabilities. Use hypothetical earners instead.

</details>

## Accessible badge images and pages

### Text alternatives for badge images

A badge image is usually a picture. People who cannot see it, or who use a screen reader, need a text version of the information it carries. This is called a **text alternative**, often written as "alt text".

Good alternative text:

- States what the badge is and what it stands for, in a short sentence.
- Includes the badge title and the issuer when they appear in the image.
- Leaves out phrases such as "image of" because screen readers already announce an image.
- Does not repeat long criteria. Those belong in the page text.

Example: "Badge: Accessible and Inclusive Credentials: the Basics, issued by ICoBC."

If the badge is purely decorative on a page that already names it in text, the image can carry empty alternative text so that screen readers skip it. The credential page must still give the full information in real text.

### AI-generated alternative text needs checking

Tools that use AI can suggest alternative text for images. This saves time, but the suggestions can be wrong. An AI tool may:

- Describe the shapes and colours but miss the badge title or the issuer.
- Misread small or stylised text in the image.
- Invent details that are not in the image.
- Write a description that is too long or too vague.

A person must read each suggestion and compare it with the badge. Check that it names the badge, names the issuer where shown, is short and is correct. The person who publishes the badge remains responsible for the final text.

**Illustration of the check.** An AI tool suggests: "A blue circle with an orange arc and some text." A reviewer replaces it with: "Badge: Data Handling Basics, issued by the training centre." The reviewer's text carries the information people need.

### Contrast, text and keyboard access

**Contrast** is the difference in brightness between text and its background. Low contrast makes text hard to read for people with low vision, and for anyone in bright light. WCAG 2.2 sets minimum contrast ratios. For normal text at level AA the minimum is 4.5 to 1. For large text it is 3 to 1. Use a contrast checker to measure your colours.

The graphic below shows the same badge twice, with poor and good design. The labels say what is different, so colour is not the only clue.

<svg viewBox="0 0 800 450" width="100%" role="img" xmlns="http://www.w3.org/2000/svg">
  <title>The same badge with poor and good contrast and alternative text</title>
  <desc>Two badge panels side by side. The left panel is labelled poor: light grey title text on a white badge with low contrast and alternative text reading image. The right panel is labelled good: navy title text on a white badge with strong contrast and alternative text reading Badge: Data Handling Basics, issued by the training centre.</desc>
  <rect x="0" y="0" width="800" height="450" fill="#FFFFFF"/>
  <text x="200" y="40" font-family="Open Sans, Arial, sans-serif" font-size="16" fill="#02375B" text-anchor="middle">Poor</text>
  <text x="600" y="40" font-family="Open Sans, Arial, sans-serif" font-size="16" fill="#02375B" text-anchor="middle">Good</text>
  <rect x="80" y="60" width="240" height="200" rx="6" fill="#FFFFFF" stroke="#D8E2E9" stroke-width="2"/>
  <circle cx="200" cy="130" r="40" fill="#F1F5F8" stroke="#D8E2E9" stroke-width="2"/>
  <text x="200" y="215" font-family="Open Sans, Arial, sans-serif" font-size="16" fill="#D8E2E9" text-anchor="middle">Data Handling Basics</text>
  <rect x="480" y="60" width="240" height="200" rx="6" fill="#FFFFFF" stroke="#02375B" stroke-width="2"/>
  <circle cx="600" cy="130" r="40" fill="#02375B" stroke="#02375B" stroke-width="2"/>
  <text x="600" y="215" font-family="Open Sans, Arial, sans-serif" font-size="16" fill="#02375B" text-anchor="middle">Data Handling Basics</text>
  <text x="200" y="300" font-family="Open Sans, Arial, sans-serif" font-size="14" fill="#02375B" text-anchor="middle">Title: very light grey on white</text>
  <text x="200" y="330" font-family="Open Sans, Arial, sans-serif" font-size="14" fill="#02375B" text-anchor="middle">Alt text: "image"</text>
  <text x="600" y="300" font-family="Open Sans, Arial, sans-serif" font-size="14" fill="#02375B" text-anchor="middle">Title: navy on white, strong contrast</text>
  <text x="600" y="330" font-family="Open Sans, Arial, sans-serif" font-size="14" fill="#02375B" text-anchor="middle">Alt text: "Badge: Data Handling Basics,</text>
  <text x="600" y="352" font-family="Open Sans, Arial, sans-serif" font-size="14" fill="#02375B" text-anchor="middle">issued by the training centre"</text>
  <line x1="400" y1="60" x2="400" y2="380" stroke="#D8E2E9" stroke-width="2"/>
</svg>

Other rules for the credential page:

- **Do not rely on colour alone.** If a status is shown by a green or red dot, add a text label as well.
- **Keyboard access.** Everything that works with a mouse must also work with the keyboard alone. People who cannot use a mouse, and screen reader users, rely on the Tab and Enter keys. Check that every link and button can be reached, that the focus is visible and that the order of focus makes sense.
- **Headings and structure.** Use real headings in order, so screen reader users can move through the page.
- **Resizing.** Text should stay readable when the user zooms in.

**Worked example: The college and the grey badge**

*Context: a college or training provider. Figures are illustrative.*

A college issues a badge for "Workshop safety". Its designer, Mei, chose a pale grey title on white because it looked calm. A learner, Tomas, who has low vision, cannot read the title on his phone outside. The badge image also has the alternative text "image". Mei checks the colours with a contrast checker and sees a ratio far below 4.5 to 1. She changes the title to navy and rewrites the alternative text to "Badge: Workshop Safety, issued by the college." A colleague, Priya, tries the credential page with the Tab key only and finds that the share button cannot be reached. The web team fixes this. Three small changes remove three barriers.

**Practice activity: Four-point check**

Open any credential page you can access. Check four points and note the result for each:

1. Does the badge image have a useful text alternative? (Use your browser's tools, or ask a colleague.)
2. Is the text clearly readable against its background? (Try a contrast checker.)
3. Can you reach every link and button with the Tab key and see where you are?
4. Is any meaning shown by colour alone?

Write one improvement for each point that fails.

**Question 5.** Which text is the best alternative text for a badge image?

[( )] Image
[( )] Image of a badge with a circle and some words
[(X)] Badge: Data Handling Basics, issued by the training centre.
[( )] The learner completed all five modules of the course, passed every assessment and earned this badge on the final day.
****
Good alternative text is short, names the badge and the issuer, and leaves long criteria to the page text. "Image" says nothing. Describing shapes adds little. The long sentence belongs in the page body.
****

**Question 6.** An AI tool suggests alternative text for your badge. What should you do?

[( )] Publish it, because AI text is always accurate.
[( )] Publish it, but only if it is long.
[(X)] Check it against the badge, and correct any missing title, missing issuer or invented detail before publishing.
[( )] Remove all alternative text so nothing wrong is shown.
****
AI suggestions can miss text in the image, invent details or be vague. A person must check and correct them. Removing alternative text creates a barrier.
****

**Question 7.** Under WCAG 2.2 level AA, what is the minimum contrast ratio for normal-size text?

[( )] 2 to 1
[( )] 3 to 1
[(X)] 4.5 to 1
[( )] 10 to 1
****
Level AA asks for at least 4.5 to 1 for normal text and 3 to 1 for large text.
****

**Question 8.** What does "keyboard access" require?

[( )] That the page has a keyboard shortcut for every word.
[(X)] That every link and button can be reached and used without a mouse, with a visible focus.
[( )] That the page works only with a keyboard.
[( )] That the page has large buttons.
****
Keyboard access means all functions work without a mouse, in a sensible order, with a visible indication of focus. The page may still work with a mouse as well.
****

<details>
<summary>Facilitator notes</summary>

Optional 30-minute demonstration. Show a credential page with the mouse unplugged, or ask participants to put their mouse aside. Let them try Tab and Enter. If a screen reader is available, play the badge alternative text aloud. Show an AI-generated suggestion for a sample badge and ask the group to correct it. Keep the focus on the checking habit, not on any tool.

</details>

## Plain language in criteria

### Why plain language matters

Criteria tell people what they must do or show to earn a credential. If the words are hard, some people stay away or fail for the wrong reason. Plain language helps people with a learning disability, people reading in a second language, people with little time and people new to the subject. It also helps assessors apply criteria in the same way.

Plain language does not mean lowering the standard. The standard says what the earner must show. Plain language makes that clear.

### Rules for plain criteria

Use these basic rules:

- **Short sentences.** Aim for one idea per sentence.
- **Common words.** Use "use" instead of "utilise", and "show" instead of "demonstrate" where the meaning is the same.
- **Active voice.** Say "The learner submits a plan" instead of "A plan is to be submitted."
- **Explain terms.** If a technical term is needed, explain it the first time.
- **Start with the action.** Use clear verbs such as "write", "explain", "choose" and "compare".
- **Say what counts as evidence.** Tell earners what they can submit, and how it is judged.
- **Use lists and headings.** Break up long blocks of text.
- **Avoid idioms.** Phrases such as "hit the ground running" confuse readers in a second language.

The graphic below shows a criterion before and after a plain language edit. Both are labelled, so the meaning does not depend on colour.

<svg viewBox="0 0 800 450" width="100%" role="img" xmlns="http://www.w3.org/2000/svg">
  <title>A criterion before and after a plain language edit</title>
  <desc>Two panels. The left panel, labelled before, shows a long criterion with difficult words. The right panel, labelled after, shows the same standard in short sentences with a list of evidence.</desc>
  <rect x="0" y="0" width="800" height="450" fill="#FFFFFF"/>
  <rect x="40" y="40" width="340" height="340" rx="6" fill="#F1F5F8" stroke="#D8E2E9" stroke-width="2"/>
  <text x="60" y="75" font-family="Open Sans, Arial, sans-serif" font-size="16" fill="#02375B">Before</text>
  <text x="60" y="115" font-family="Open Sans, Arial, sans-serif" font-size="14" fill="#02375B">The candidate shall demonstrate</text>
  <text x="60" y="140" font-family="Open Sans, Arial, sans-serif" font-size="14" fill="#02375B">proficiency in the utilisation of</text>
  <text x="60" y="165" font-family="Open Sans, Arial, sans-serif" font-size="14" fill="#02375B">stakeholder communication</text>
  <text x="60" y="190" font-family="Open Sans, Arial, sans-serif" font-size="14" fill="#02375B">methodologies, whereby artefacts</text>
  <text x="60" y="215" font-family="Open Sans, Arial, sans-serif" font-size="14" fill="#02375B">are to be submitted as appropriate.</text>
  <text x="60" y="260" font-family="Open Sans, Arial, sans-serif" font-size="14" fill="#4F6576">One long sentence, passive voice,</text>
  <text x="60" y="285" font-family="Open Sans, Arial, sans-serif" font-size="14" fill="#4F6576">unclear evidence</text>
  <rect x="420" y="40" width="340" height="340" rx="6" fill="#FFFFFF" stroke="#02375B" stroke-width="2"/>
  <text x="440" y="75" font-family="Open Sans, Arial, sans-serif" font-size="16" fill="#02375B">After</text>
  <text x="440" y="115" font-family="Open Sans, Arial, sans-serif" font-size="14" fill="#02375B">You explain your message to a group.</text>
  <text x="440" y="140" font-family="Open Sans, Arial, sans-serif" font-size="14" fill="#02375B">You choose a method that fits them.</text>
  <text x="440" y="175" font-family="Open Sans, Arial, sans-serif" font-size="14" fill="#02375B">Evidence you can submit:</text>
  <text x="440" y="200" font-family="Open Sans, Arial, sans-serif" font-size="14" fill="#02375B">1  A short plan</text>
  <text x="440" y="225" font-family="Open Sans, Arial, sans-serif" font-size="14" fill="#02375B">2  A recording or notes of the talk</text>
  <text x="440" y="260" font-family="Open Sans, Arial, sans-serif" font-size="14" fill="#4F6576">Short sentences, active voice,</text>
  <text x="440" y="285" font-family="Open Sans, Arial, sans-serif" font-size="14" fill="#4F6576">clear evidence</text>
</svg>

### Plain language on the credential page

Plain language applies to the whole page, not only the criteria. Check these places:

- The badge title: choose a name that says what it covers.
- The description: one or two short sentences.
- Instructions for claiming and sharing.
- Error messages: say what went wrong and what to do next.
- The name of the issuer and a contact point for help.

A short summary at the top of the page, followed by detail, lets readers choose how much to read. If your audience speaks several languages, offering translations of key text widens access. Check translations with a speaker of that language, because errors can change the meaning of criteria.

**Worked example: Rewriting a criterion in HR**

*Context: a corporate academy or HR department. Figures are illustrative.*

An HR department offers a credential for "Onboarding buddy". The original criterion reads: "The participant shall evidence proficiency in facilitating the integration of newly onboarded personnel through the utilisation of structured mentoring protocols." Several staff for whom English is a second language say they are unsure if they qualify. HR specialist Kofi rewrites it: "You help a new colleague settle in. You use a simple mentoring plan. You can submit your plan and a short note from the new colleague." The standard has not changed. Applications from non-native speakers rise, from 2 to 9 in a quarter (illustrative figures).

**Practice activity: Rewrite one criterion**

Take this criterion: "The learner will be required to articulate a comprehensive understanding of data protection principles whereby compliance obligations are operationalised." Rewrite it in plain language in two or three short sentences, and add one line saying what evidence counts. Check that your version keeps the same standard.

**Question 9.** What is the main aim of plain language in criteria?

[( )] To lower the standard so more people pass.
[(X)] To make the standard clear, so people are judged on the skill and not on difficult wording.
[( )] To make the criteria shorter than any other text.
[( )] To remove all technical terms.
****
Plain language keeps the same standard and makes it understandable. Technical terms can stay if they are explained.
****

**Question 10.** Which sentence follows plain language rules best?

[( )] The submission of a plan is to be undertaken by the participant.
[( )] Participants shall endeavour to facilitate the submission of planning artefacts.
[(X)] You submit a plan.
[( )] A plan, wherein the approach is described, should be provided where appropriate.
****
Short sentences with active verbs and common words are clearest. The other options use passive or formal wording.
****

**Question 11.** Why should criteria say what counts as evidence?

[( )] It makes the page longer.
[( )] It lets assessors skip their checks.
[(X)] It helps earners know what to submit and helps assessors judge in the same way.
[( )] It removes the need for assessors.
****
Clear evidence descriptions reduce guesswork for earners and improve consistency for assessors.
****

<details>
<summary>Facilitator notes</summary>

Optional 30-minute workshop. Give each group one real criterion from their organisation, anonymised if needed. Groups rewrite it, then swap with another group, who check that the standard is unchanged. Discuss where the line lies between simplifying wording and lowering the standard. A speaker of another language can review a short translation if available.

</details>

## Inclusive claim and share flows

### What the claim flow is

The claim flow is the set of steps between "you have earned this" and "you can show it". It often includes an email, a link, an account or wallet step, acceptance and sharing. Each step is a place where someone can be stopped.

Common barriers in claim flows are:

- **Image-only buttons or links** with no text.
- **Time-limited links** that expire before a person has finished.
- **Forced account creation** with a complex form or a CAPTCHA that blocks some users.
- **Forms** with unclear labels, errors shown only by colour, or fields that cannot be reached with a keyboard.
- **Unclear steps**, with no progress shown and no help.
- **Single device assumptions**, for example a flow that works only on a large screen or only with a mouse.
- **Language** that is full of jargon.

### Making the flow inclusive

Apply the same basic rules as for pages:

- Give every button and link a clear text label.
- Make the whole flow usable with the keyboard alone.
- Label every form field in text, and show errors in words next to the field, not by colour alone.
- Give enough time, or offer a way to ask for a new link.
- Offer a route to get help, such as a named contact or a support address.
- Keep steps few and show the user where they are.
- Test on a phone and with a screen magnifier.
- Avoid puzzles such as image-based CAPTCHAs. If a check is required, offer an alternative.

Sharing is part of the flow. Earners may want to post a badge on a social network, add it to a CV or send it to an employer. Check that the share options work for people who do not use social media. A plain link or a downloadable file gives choice. Think about privacy as well: let earners decide what to share and with whom, and explain what is visible publicly.

The graphic below shows a claim flow with inclusive choices at each step. Labels are in text.

<svg viewBox="0 0 800 450" width="100%" role="img" xmlns="http://www.w3.org/2000/svg">
  <title>An inclusive claim and share flow</title>
  <desc>Four steps in a row: email with text link, simple sign-in with help, review and accept, share with choices. Under each step is one inclusive design choice in text.</desc>
  <rect x="0" y="0" width="800" height="450" fill="#FFFFFF"/>
  <rect x="30" y="80" width="160" height="70" rx="6" fill="#5DCAE7" stroke="#02375B" stroke-width="2"/>
  <text x="110" y="120" font-family="Open Sans, Arial, sans-serif" font-size="14" fill="#02375B" text-anchor="middle">1  Email</text>
  <rect x="220" y="80" width="160" height="70" rx="6" fill="#5DCAE7" stroke="#02375B" stroke-width="2"/>
  <text x="300" y="120" font-family="Open Sans, Arial, sans-serif" font-size="14" fill="#02375B" text-anchor="middle">2  Sign in</text>
  <rect x="410" y="80" width="160" height="70" rx="6" fill="#5DCAE7" stroke="#02375B" stroke-width="2"/>
  <text x="490" y="120" font-family="Open Sans, Arial, sans-serif" font-size="14" fill="#02375B" text-anchor="middle">3  Accept</text>
  <rect x="600" y="80" width="160" height="70" rx="6" fill="#B1CF37" stroke="#02375B" stroke-width="2"/>
  <text x="680" y="120" font-family="Open Sans, Arial, sans-serif" font-size="14" fill="#02375B" text-anchor="middle">4  Share</text>
  <line x1="190" y1="115" x2="220" y2="115" stroke="#02375B" stroke-width="2"/>
  <line x1="380" y1="115" x2="410" y2="115" stroke="#02375B" stroke-width="2"/>
  <line x1="570" y1="115" x2="600" y2="115" stroke="#02375B" stroke-width="2"/>
  <text x="110" y="200" font-family="Open Sans, Arial, sans-serif" font-size="14" fill="#02375B" text-anchor="middle">Text link,</text>
  <text x="110" y="222" font-family="Open Sans, Arial, sans-serif" font-size="14" fill="#02375B" text-anchor="middle">clear subject</text>
  <text x="300" y="200" font-family="Open Sans, Arial, sans-serif" font-size="14" fill="#02375B" text-anchor="middle">Few fields,</text>
  <text x="300" y="222" font-family="Open Sans, Arial, sans-serif" font-size="14" fill="#02375B" text-anchor="middle">help contact</text>
  <text x="490" y="200" font-family="Open Sans, Arial, sans-serif" font-size="14" fill="#02375B" text-anchor="middle">Keyboard use,</text>
  <text x="490" y="222" font-family="Open Sans, Arial, sans-serif" font-size="14" fill="#02375B" text-anchor="middle">errors in words</text>
  <text x="680" y="200" font-family="Open Sans, Arial, sans-serif" font-size="14" fill="#02375B" text-anchor="middle">Link or file,</text>
  <text x="680" y="222" font-family="Open Sans, Arial, sans-serif" font-size="14" fill="#02375B" text-anchor="middle">earner decides</text>
  <text x="400" y="320" font-family="Open Sans, Arial, sans-serif" font-size="14" fill="#4F6576" text-anchor="middle">Test each step on a phone, with a keyboard and with a screen magnifier</text>
</svg>

**Worked example: The expiring link at a training provider**

*Context: a university, college or training provider. Figures are illustrative.*

A training provider emails claim links that expire after 48 hours. Credential operations officer Lena notices that many learners from a night-shift programme claim late and lose access (illustrative: 14 out of 60 in one cohort). One learner, Samir, uses a screen reader and takes longer to complete the sign-in form because two fields have no labels. Lena and the web developer make three changes: links stay valid for 30 days and can be renewed by a single request, form fields get text labels, and errors are written in words beside each field. The claim rate in the next cohort rises. The standard of the credential has not changed.

**Practice activity: Walk the flow**

Choose a claim flow you can try, or sketch one from memory. List each step. For each step write one thing that could stop someone, and one change that would help. Include one point about sharing: what can the earner choose, and what is public by default?

**Question 12.** Which design choice makes a claim flow more inclusive?

[( )] A CAPTCHA with no alternative.
[( )] A claim link that expires after one hour.
[(X)] Form fields with text labels and error messages written in words next to the field.
[( )] A button that shows only an icon.
****
Text labels and written errors help screen reader users and anyone who cannot rely on colour or icons. The other options create barriers.
****

**Question 13.** A claim link expires after 48 hours and many earners on night shifts miss it. What is the best fix?

[( )] Send reminders every hour.
[(X)] Extend the validity and allow a simple request for a new link.
[( )] Remove the claim step and give the credential to everyone.
[( )] Make the link longer.
****
A longer validity and an easy renewal route remove the time barrier without changing the standard. Hourly reminders add pressure. Removing the claim step removes consent and control.
****

**Question 14.** Why should earners control what they share?

[( )] To make the process slower.
[(X)] Because they should decide what is visible and to whom, and the flow should explain what is public.
[( )] Because sharing is not important.
[( )] Because only issuers need to see credentials.
****
Control over sharing supports privacy and trust, and helps people who do not want or cannot use certain platforms.
****

<details>
<summary>Facilitator notes</summary>

Optional 30-minute workshop. Provide a mock claim email and a mock sign-in screen on paper or slides. Groups mark each barrier with a numbered sticky note and propose a fix. Discuss privacy: who can see an earned credential by default, and who decides. Agree one small change each participant will propose in their own organisation.

</details>

## Rules and standards

### The European Accessibility Act

The **European Accessibility Act** (EAA) sets accessibility requirements for a range of products and services in the European Union. It applies since 28 June 2025. Digital services that fall within its scope must meet its accessibility requirements. Whether a particular credential platform or service is covered depends on what it does and who provides it. Check the legal text and your national rules, and take legal advice if you are unsure.

Status as of November 2026; check before publishing. <!-- VERIFY: scope of the EAA for credential platforms and any transitional provisions or national differences before publishing. -->

### WCAG 2.2

The **Web Content Accessibility Guidelines (WCAG) 2.2** are the current recommendation from the World Wide Web Consortium (W3C). They set out testable criteria for making web content accessible. WCAG is built on four principles, often remembered as POUR:

- **Perceivable**: people can perceive the content, for example through text alternatives and sufficient contrast.
- **Operable**: people can use the interface, for example with a keyboard.
- **Understandable**: the content and the interface are clear and predictable.
- **Robust**: the content works with different browsers and assistive technologies.

WCAG has three conformance levels: A, AA and AAA. Many legal and policy texts refer to level AA. The rules you met in this course, such as text alternatives, contrast, keyboard access and clear labels, map to WCAG criteria.

Status as of November 2026; check before publishing. <!-- VERIFY: confirm WCAG 2.2 remains the current W3C recommendation before publishing. -->

### EN 301 549

**EN 301 549** is a European standard on accessibility requirements for information and communication technology (ICT) products and services. It sets out requirements and test methods. For web content, it points to WCAG. Public bodies and suppliers in Europe often use it as a technical reference when buying or building digital services. <!-- VERIFY: check the current version of EN 301 549 and its relationship to legal references before publishing. -->

The graphic below shows how the three fit together, as a simple layered picture. Labels are in text.

<svg viewBox="0 0 800 450" width="100%" role="img" xmlns="http://www.w3.org/2000/svg">
  <title>How the EAA, EN 301 549 and WCAG 2.2 relate</title>
  <desc>Three stacked boxes. At the top, the European Accessibility Act sets the legal requirement in the EU. In the middle, EN 301 549 gives a European technical standard. At the bottom, WCAG 2.2 gives testable criteria for web content. Arrows point downwards from law to standard to criteria.</desc>
  <rect x="0" y="0" width="800" height="450" fill="#FFFFFF"/>
  <rect x="150" y="40" width="500" height="80" rx="6" fill="#B1CF37" stroke="#02375B" stroke-width="2"/>
  <text x="400" y="76" font-family="Open Sans, Arial, sans-serif" font-size="16" fill="#02375B" text-anchor="middle">European Accessibility Act</text>
  <text x="400" y="100" font-family="Open Sans, Arial, sans-serif" font-size="14" fill="#02375B" text-anchor="middle">Legal requirement in the EU, applies since 28 June 2025</text>
  <line x1="400" y1="120" x2="400" y2="160" stroke="#02375B" stroke-width="2"/>
  <rect x="150" y="160" width="500" height="80" rx="6" fill="#F1F5F8" stroke="#02375B" stroke-width="2"/>
  <text x="400" y="196" font-family="Open Sans, Arial, sans-serif" font-size="16" fill="#02375B" text-anchor="middle">EN 301 549</text>
  <text x="400" y="220" font-family="Open Sans, Arial, sans-serif" font-size="14" fill="#02375B" text-anchor="middle">European standard for ICT accessibility</text>
  <line x1="400" y1="240" x2="400" y2="280" stroke="#02375B" stroke-width="2"/>
  <rect x="150" y="280" width="500" height="80" rx="6" fill="#F1F5F8" stroke="#02375B" stroke-width="2"/>
  <text x="400" y="316" font-family="Open Sans, Arial, sans-serif" font-size="16" fill="#02375B" text-anchor="middle">WCAG 2.2</text>
  <text x="400" y="340" font-family="Open Sans, Arial, sans-serif" font-size="14" fill="#02375B" text-anchor="middle">Testable criteria for web content (W3C)</text>
  <text x="400" y="410" font-family="Open Sans, Arial, sans-serif" font-size="14" fill="#4F6576" text-anchor="middle">Law sets the duty, standards and guidelines show how to meet it</text>
</svg>

### What this means for credential work

Rules matter for several roles:

- **Credential operations and education IT** check that platforms, claim flows and pages meet accessibility requirements, and ask suppliers for evidence such as an accessibility statement or test report.
- **Learning designers and teaching staff** write criteria and assessments that are fair and clear, and prepare accessible badge images and text.
- **L&D and corporate academy leads** include accessibility in procurement and in design briefs.
- **Professional bodies and associations** set expectations for their members and the credentials they recognise.

This course gives you the basics. Legal duties depend on your organisation, your country and the service you offer. Ask your legal or compliance team about your own obligations. Meeting WCAG 2.2 criteria is a good practice step, but this course does not tell you whether your service complies with the law.

**Worked example: Buying a credential platform**

*Context: a university, college or training provider. The details are illustrative.*

A college plans to buy a new platform for issuing badges. Education IT manager Ines writes a short requirements list. It asks suppliers to state which version of WCAG the platform is tested against, to provide an accessibility statement, to describe how the claim flow works with a keyboard, and to say how alternative text for badge images is entered and checked. A supplier answers that its tool suggests alternative text using AI. Ines adds a requirement: a human must review and edit any suggested text before it is published. She sends the list to the legal team to check what the college must meet under national rules.

**Practice activity: Draft three supplier questions**

Imagine you are buying a digital credential service for your organisation. Write three questions to ask a supplier about accessibility. Use ideas from this module, such as WCAG 2.2, EN 301 549, an accessibility statement, keyboard access in the claim flow and human checks of AI-generated text. Then name one person in your organisation to ask about your legal duties.

**Question 15.** Since when does the European Accessibility Act apply?

[( )] Since 28 June 2015
[( )] Since 1 January 2020
[(X)] Since 28 June 2025
[( )] It does not apply yet
****
The European Accessibility Act applies since 28 June 2025. Always check the legal text and national rules for your own situation.
****

**Question 16.** Which statement about WCAG 2.2 is correct?

[( )] It is an EU law.
[(X)] It is the current W3C recommendation that gives testable criteria for accessible web content.
[( )] It applies only to mobile apps.
[( )] It is a licence for software.
****
WCAG 2.2 is a W3C recommendation, not an EU law. It sets testable criteria for web content and is often referenced by legal and policy texts.
****

**Question 17.** What is EN 301 549?

[( )] A badge image format.
[( )] A guideline for writing criteria in plain language.
[(X)] A European standard on accessibility requirements for ICT products and services.
[( )] A national law on education.
****
EN 301 549 is a European standard that sets accessibility requirements and test methods for ICT products and services, and points to WCAG for web content.
****

**Question 18.** A supplier says its tool writes alternative text with AI. What should your requirements say?

[( )] Nothing, because AI text is always correct.
[(X)] A person must review and correct suggested alternative text before it is published.
[( )] Alternative text is not needed if AI writes it.
[( )] Only long descriptions are allowed.
****
AI suggestions can be wrong or incomplete. Publishers remain responsible for the final text, so a human check belongs in your requirements.
****

<details>
<summary>Facilitator notes</summary>

Optional 30-minute session. Invite a compliance or legal colleague, if available, to explain how accessibility duties are handled in your organisation. Ask participants to share their three supplier questions and group them under the four WCAG principles: perceivable, operable, understandable, robust. Remind the group that this course gives knowledge, not legal advice.

</details>

## Assessment and badge

### Task

The assessment has two parts.

**Part A: Knowledge check.** Answer the 10 questions below. Each question has four options and one correct answer. You see an explanation after each question.

**Part B: Checklist review.** Review one sample credential with the checklist below. You can use a sample credential supplied by your facilitator, or a credential you are allowed to review. Record your answers and one improvement per failed item.

**Sample credential checklist**

| # | Check | Result (Pass, Fail, Not applicable) | Improvement idea |
|---|---|---|---|
| 1 | The badge image has a short, correct text alternative that names the badge and issuer | | |
| 2 | Text and key shapes have enough contrast with the background (at least 4.5 to 1 for normal text) | | |
| 3 | No meaning is conveyed by colour alone | | |
| 4 | The credential page uses real headings in a logical order | | |
| 5 | Every link and button can be reached and used with the keyboard, with a visible focus | | |
| 6 | The criteria use short sentences, common words and active voice | | |
| 7 | The criteria say what counts as evidence | | |
| 8 | Claim and share steps use text labels, written errors and a help contact | | |
| 9 | Assessment offers a way to request adjustments or another format | | |
| 10 | If AI helped write alternative text, a person has checked it | | |

### Part A: Final knowledge check

**Question 1.** Which of the following is a barrier in a badge image?

[( )] The image has a clear title.
[( )] The issuer name is shown on the badge.
[(X)] The title is in very light grey on white and the alternative text says only "image".
[( )] The image is a square shape.
****
Low contrast and a vague alternative text both create barriers for people with low vision and for screen reader users.
****

**Question 2.** A learner with a screen reader cannot complete the claim form because two fields have no labels. Which type of barrier is this?

[( )] A barrier in the badge image
[(X)] A barrier in the claim flow
[( )] A barrier in the legal framework
[( )] A barrier in the criteria wording
****
Unlabelled form fields are a claim flow barrier. Screen readers rely on text labels to tell users what to enter.
****

**Question 3.** An assessment offers only a timed written essay, and some learners cannot show the skill that way. Which change widens access without lowering the standard?

[( )] Remove the assessment and award the badge to everyone.
[(X)] Offer extra time or another format, such as a spoken answer, judged against the same criteria.
[( )] Make the essay shorter and easier.
[( )] Ask learners to explain why they need an adjustment in a long letter.
****
Offering flexibility in time or format keeps the same standard while removing a barrier unrelated to the skill.
****

**Question 4.** Which of these is the best alternative text for a badge image?

[( )] Badge image
[( )] A blue circle with an orange arc
[(X)] Badge: Workshop Safety, issued by the college.
[( )] A very long paragraph that repeats all the criteria
****
Good alternative text is short, names the badge and the issuer, and leaves long criteria to the page body.
****

**Question 5.** What is the minimum contrast ratio for normal-size text at WCAG 2.2 level AA?

[( )] 2 to 1
[( )] 3 to 1
[(X)] 4.5 to 1
[( )] 7.5 to 1
****
Level AA asks for at least 4.5 to 1 for normal text, and 3 to 1 for large text.
****

**Question 6.** Which rewrite of a criterion follows plain language rules?

[( )] The candidate shall evidence proficiency in the utilisation of planning methodologies.
[( )] A plan is to be submitted by the participant where appropriate.
[(X)] You write a plan. You can submit it as a document or a short recording.
[( )] The learner will be required to articulate a comprehensive understanding of planning.
****
Short sentences, active verbs, common words and a clear statement of evidence make the criterion easier to understand without changing the standard.
****

**Question 7.** A tool suggests alternative text for a badge image using AI. What is the right step?

[( )] Publish it at once, because the tool is automatic.
[( )] Delete all alternative text.
[(X)] Compare it with the badge, then correct missing titles, issuers or invented details before publishing.
[( )] Make it as long as possible.
****
AI suggestions can be wrong, vague or too long. A person reviews and corrects them, and remains responsible for the published text.
****

**Question 8.** How can recognition of non-formal learning narrow access?

[( )] By publishing the criteria in plain language.
[( )] By offering more than one route to show evidence.
[(X)] By requiring costly or hard-to-find evidence that some groups cannot provide.
[( )] By explaining the process in several languages.
****
Recognition widens access when routes are visible, affordable and flexible. It narrows access when evidence is costly, hard to find or limited to kinds that only some groups can provide.
****

**Question 9.** Which statement about keyboard access is correct?

[( )] It is needed only for people who cannot see.
[( )] It means the page works with a keyboard and not with a mouse.
[(X)] It means every link and button can be reached and used without a mouse, with a visible focus.
[( )] It means the page has a keyboard shortcut for every word.
****
Keyboard access helps people who cannot use a mouse and many screen reader users. All functions must work, in a sensible order, with visible focus.
****

**Question 10.** Which statement about EU accessibility requirements is correct?

[( )] The European Accessibility Act has no date of application yet.
[( )] WCAG 2.2 is an EU law.
[(X)] The European Accessibility Act applies since 28 June 2025, and EN 301 549 and WCAG 2.2 are technical references for accessible digital services.
[( )] EN 301 549 is a badge image format.
****
The European Accessibility Act applies since 28 June 2025. EN 301 549 is a European standard for ICT accessibility, and WCAG 2.2 is the W3C recommendation for web content. Check the legal text for your own obligations.
****

### Coverage of the learning outcomes

| Outcome | Where it is assessed |
|---|---|
| 1. Identify common barriers | Knowledge check questions 1, 2 and 3; checklist items 1 to 9 |
| 2. Apply basic accessibility rules | Knowledge check questions 4, 5, 6, 7 and 9; checklist items 1 to 8 and 10 |
| 3. Explain how recognition of non-formal learning can widen or narrow access | Knowledge check question 8; checklist item 9 |
| 4. Name the accessibility requirements that apply to digital services in the EU | Knowledge check question 10 |

### Rubric

| Criterion | Not yet | Meets the standard |
|---|---|---|
| Knowledge check | Fewer than 8 of 10 correct | At least 8 of 10 correct |
| Checklist completion | Fewer than 10 items answered, or failed items without an improvement idea | All 10 items answered, and each failed item has one improvement idea |
| Barrier identification | Barriers are named without saying who is affected | Barriers are named and the affected group is noted |
| Use of rules | Rules are named without linking them to the sample credential | Rules (text alternatives, contrast, plain language, keyboard access) are linked to what you observed |

### Pass rule

You pass when you meet the standard on all four criteria: at least 8 of 10 questions correct, and a fully completed checklist with improvement ideas that name who is affected and link to the rules. You can retake the knowledge check. Revisit the module that matches any question you missed.

### Evidence submitted for the badge

Submit these two items:

1. Your result from the passed knowledge check.
2. Your completed checklist for one sample credential.

Passing leads to the badge "Accessible and Inclusive Credentials: the Basics (Knowledge, L1)", alignment code ICSF-INCL-L1-K. The badge records that you showed knowledge of accessibility and inclusion basics for credentials. It does not prove competency in a job role.

<details>
<summary>Facilitator notes</summary>

Optional 30-minute debrief. Share anonymised checklist results across the group. Ask which barriers appeared most often and which fixes seem cheapest. Agree one small improvement to a real credential in your organisation, with an owner and a date. Remind participants that the badge records knowledge, and that legal compliance needs specialist advice.

</details>

## Sources and further reading

Status as of November 2026; check before publishing.

- Directive (EU) 2019/882 of the European Parliament and of the Council on the accessibility requirements for products and services (European Accessibility Act). Published in the Official Journal of the European Union. Search EUR-Lex for the directive number. <!-- VERIFY: confirm the directive number, title and dates of application against EUR-Lex before publishing. -->
- World Wide Web Consortium (W3C), Web Content Accessibility Guidelines (WCAG) 2.2. Available on the W3C website under the Web Accessibility Initiative (WAI). <!-- VERIFY: confirm WCAG 2.2 is still the current W3C recommendation. -->
- European Telecommunications Standards Institute (ETSI) with CEN and CENELEC, EN 301 549, Accessibility requirements for ICT products and services. <!-- VERIFY: confirm the current version and publisher details before publishing. -->
- W3C Web Accessibility Initiative (WAI), introductory materials on web accessibility, available on the W3C website.
- ICoBC Credentialing Skills Framework (ICSF), skill INCL "Inclusion and accessibility", published by ICoBC, the International Council on Badges and Credentials, Berlin.
