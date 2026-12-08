# notes


HUMAN CAPTCHA — Complete Autonomous Application Build

1. Mission

Build a complete, exceptionally polished, humorous, interactive web application called Human CAPTCHA for the GitHub Universe on the Road London Ship & Tell competition.

This is a time-sensitive hackathon project. I need you to autonomously implement the entire application from start to finish using this single prompt.

Do not merely generate a plan, provide code snippets, explain how to build it, or stop after scaffolding. Actually create all required files, implement every interaction, acquire or create the necessary assets, launch the application, test its essential functionality and leave it ready for immediate use and screen recording.

Make reasonable implementation decisions independently wherever necessary.

The application must be both:

* A genuinely playable, interactive CAPTCHA parody.
* A presentation-ready experience with an automated, cinematographically directed Demo Mode that I can screen-record without manually interacting with anything.

Prioritise exceptional visual execution, comedic timing, authentic CAPTCHA styling, functional interactions and a memorable finale.

2. Core creative concept

Artificial intelligence is becoming increasingly intelligent and capable of completing conventional CAPTCHAs.

Human CAPTCHA is a fictional, supposedly revolutionary verification system that claims to be completely AI-proof.

Instead of identifying humans through their intelligence, it identifies them through their incompetence, irrationality, dishonesty, technological frustrations, perceptual errors and increasing dependence on artificial intelligence.

The worse the player performs, the more convinced the CAPTCHA becomes that they are human.

The entire application is deliberately satirical. It is not a real security product or biometric verification system.

The experience should initially appear completely ordinary and legitimate before progressively descending into absurdity.

The fundamental comedic contrast is:

An extremely ordinary, professionally designed CAPTCHA interface making increasingly ridiculous demands and becoming increasingly contemptuous of humanity.

Do not make the application visually resemble a conventional video game, comedy website, futuristic dashboard or generic AI-generated landing page.

The interface should remain serious while its behaviour becomes completely insane.

3. Environment discovery and implementation strategy

Before implementing, briefly inspect the current working directory, available runtime, operating system, installed development tools and permitted capabilities.

This is a shared event laptop. Only work within my allocated project directory. Respect existing sandbox, network and permission restrictions.

If available, use your web search, web fetch, shell, file editing and browser inspection capabilities to complete this project autonomously.

Determine whether outbound internet access is available and whether you can download image assets.

Do not spend excessive time investigating the environment.

Use the simplest reliable architecture:

* Vanilla HTML5.
* CSS.
* Modern JavaScript.
* SVG for interactive vector illustrations.
* Canvas where useful for particle effects.
* Native browser animation APIs.
* Local static assets.

Do not introduce React, Next.js, TypeScript, Tailwind, a database, backend, authentication, external API integrations or unnecessary dependencies.

There is no requirement for production infrastructure.

The application should ideally run directly from index.html and also support being served using a simple localhost static server.

Use an existing available runtime to serve the application if necessary, such as Python’s built-in HTTP server.

Do not install a large development toolchain.

Do not depend on remote assets, CDNs, external fonts or internet access at runtime.

Everything necessary to run the finished application must be stored locally within the project.

4. Asset research and acquisition

If internet access and web search are available, actively research visual references before implementing.

Research:

* Original Google reCAPTCHA v2 checkbox interface.
* Original Google reCAPTCHA v2 photographic image-selection challenges.
* Real street photographs containing traffic lights, bicycles and fire hydrants.
* Realistic USB Type-A connectors and corresponding USB ports.
* Müller-Lyer optical illusion.
* Ebbinghaus optical illusion.
* Simultaneous contrast optical illusion.
* Superior-view anatomical illustrations of the human brain and cerebral vasculature.
* Surgical scalpels.
* GitHub Copilot iconography.

Use these references to achieve recognisable, accurate visual representations.

Where actual photographic or anatomical assets are needed, obtain suitable openly licensed assets from Wikimedia Commons or other legitimate accessible sources.

Download them into the local project assets directory. Record source URLs and attribution in a simple ASSETS.md file.

Verify that downloaded files are actual valid images rather than HTML error pages.

The most important external asset is a realistic street photograph for the first CAPTCHA.

Prefer a photograph of an intersection containing traffic lights positioned across multiple regions of the image.

Use CSS background positioning or canvas cropping to divide a single continuous photograph into a 3×3 grid of independently selectable tiles.

Ensure the image is genuinely appropriate for the challenge. Do not blindly download unrelated images.

If network access is unavailable, permissions are denied or appropriate assets cannot be obtained quickly, continue immediately using carefully constructed, detailed SVG or Canvas illustrations.

Do not stop implementation because of asset acquisition problems.

Avoid emojis, generic placeholder graphics, broken images and crude icon-only substitutes.

The initial CAPTCHA should be as visually convincing as the available assets allow.

5. Global visual design

The entire application should use a pure white background.

The visual language should be exceptionally clean, restrained, professional and minimal.

No gradients, decorative backgrounds, colourful cards, unnecessary borders, excessive rounded corners, glassmorphism, futuristic HUD elements or generic AI dashboard styling.

Use Arial, Roboto if locally available, or a closely matching system sans-serif font for CAPTCHA elements.

The introductory presentation screens may use a slightly more refined modern sans-serif treatment, but should remain understated.

The CAPTCHA itself must closely reproduce the familiar reCAPTCHA v2 visual language:

* Classic blue instruction header, approximately #4285f4.
* White instruction text.
* Larger bold target instruction.
* White or very light grey content area.
* Thin neutral grey borders.
* Subtle authentic drop shadow.
* Square or minimally rounded corners.
* Compact footer.
* Grey refresh, accessibility and information icons.
* Blue rectangular VERIFY button with uppercase white text.
* Authentic photographic tile selection treatment.
* Blue selected-tile checkmarks.
* Realistic spacing and typography.
* Red inline verification feedback where appropriate.

Use a locally created Human CAPTCHA or reHUMAN identity rather than implying this is a genuine Google security service.

The CAPTCHA should be visually faithful to the proportions of the original interface, but substantially enlarged for a projected video demonstration.

At a 1920×1080 viewport, target a CAPTCHA width of approximately 580–680 pixels, adjusting intelligently for content and available height.

Do not stretch or distort its proportions.

All important text must remain easily readable when the screen recording is projected in a large auditorium.

Keep the CAPTCHA centred horizontally and vertically.

Avoid unnecessary surrounding UI.

A small, understated Demo button should be positioned in the top-right corner of the viewport when not actively playing the automated demonstration.

6. Opening presentation sequence

The application must begin with a presentation-style introductory experience, not a conventional homepage.

No navigation bar, hero illustration, feature cards, promotional buttons or explanatory paragraphs.

The opening state is a completely white screen with large, bold, standout black text positioned precisely in the horizontal and vertical centre of the viewport.

Use centre-aligned text, generous whitespace, excellent typography and carefully controlled line breaks.

Introduction screen 1

Display exactly:

Artificial intelligence is getting smarter.

Traditional CAPTCHAs are becoming obsolete.

Underneath, display a small understated grey Next button with a right-arrow icon.

The button should be considerably smaller than the main text.

Introduction screen 2

When Next is clicked, transition elegantly to:

Using GitHub Copilot, I’ve developed the world’s first truly AI-proof CAPTCHA.

Display the same Next button underneath.

Introduction screen 3

Transition to:

Rather than testing intelligence, it tests something machines have yet to master…

Underneath, replace Next with Start and a right-arrow icon.

The Start button should retain the same restrained visual language but have a subtle attention-drawing animation, such as a gentle pulse or small animated arrow movement.

Do not reveal the words human stupidity, incompetence or the underlying comedic methodology during the introduction.

The audience should discover the joke through the challenges.

Introduction transitions

Transitions must feel like a premium, professionally directed product presentation.

Use smooth opacity changes, subtle vertical movement and restrained scaling where appropriate.

Avoid abrupt cuts, excessive motion, spinning elements or distracting effects.

Each transition should take approximately 350–500 milliseconds.

When Start is clicked, the introductory text should disappear smoothly and the first conventional image CAPTCHA should appear in the centre of the same white screen.

Do not insert an unnecessary additional menu or onboarding screen.

7. Shared CAPTCHA game architecture

Implement seven sequential challenge stages.

Each challenge must be genuinely interactive and playable using the mouse.

The application must have a shared CAPTCHA shell that maintains visual consistency across all stages.

Each challenge should define:

* Its instruction header.
* Interactive content.
* Valid user actions.
* Internal state.
* Verification behaviour.
* Relevant sarcastic feedback.
* Humanity score changes.
* Completion conditions.
* Optional challenge variants.
* Automated Demo Mode actions.

All challenges should be completed within the same visual CAPTCHA environment.

The challenge content changes, but the familiar blue-and-white verification interface remains.

Do not turn this into seven separate webpages or seven unrelated mini-games with different design languages.

Implement smooth transitions between challenges.

Once a challenge has produced its comedic outcome, allow the player to continue using a clear CAPTCHA-style Next or Continue control.

Do not automatically advance normal gameplay before the player has had an opportunity to read the feedback.

In Demo Mode, advancement is automatic.

8. Humanity verification system

The game should gradually become more convinced that the player is human.

Start with 0% human confidence.

Introduce a small, understated diagnostic indicator beneath or within the CAPTCHA after the first challenge.

Label it:

Human probability

Use a restrained horizontal progress bar and numerical percentage.

It must look like part of a security verification system rather than a video-game experience bar.

Use the following approximate progression for the canonical demo:

* Challenge 1: 12%.
* Challenge 2: 26%.
* Challenge 3: 40%.
* Challenge 4: 55%.
* Challenge 5: 72%.
* Challenge 6: 90%.
* Challenge 7: 100%.

Animate percentage changes and progress-bar movement smoothly.

Display short diagnostic labels explaining what has been detected, such as:

* Visual incompetence detected.
* Biological hallucination detected.
* Cybersecurity hypocrisy detected.
* Technological incompetence confirmed.
* Authentic human dishonesty detected.
* Dependence on artificial intelligence confirmed.
* Catastrophic surgical incompetence detected.

In normal gameplay, allow the feedback and score changes to respond to actual player behaviour.

Competent behaviour should occasionally be considered suspicious.

Incompetent, irrational or recognisably human behaviour should increase the fictional humanity score.

However, never create a frustrating permanent dead end. Every challenge must eventually allow progression.

The percentages are fictional comedic game mechanics, not genuine biometric measurements.

9. CAPTCHA 01 — Conventional image recognition

Premise

The experience begins with an entirely ordinary-looking image CAPTCHA.

This establishes familiarity and makes the subsequent escalation more surprising.

Visual design

Display a classic blue instruction header:

Select all squares containing

traffic lights

Underneath, display a realistic continuous street photograph divided into a 3×3 grid.

Each tile must have a clearly visible but unobtrusive number from 1 to 9 in its top-left corner.

The numbers should have a small translucent dark background with white text, allowing easy identification during the video.

Each tile must be independently selectable and deselectable by clicking.

Selected tiles should shrink slightly within their grid cell and display the familiar blue circular checkmark.

Maintain image continuity across the nine tiles.

Interaction

The player selects the obvious squares containing traffic lights and clicks VERIFY.

The CAPTCHA rejects the first submission over an absurdly small or ambiguous fragment of a traffic light.

Where possible, choose or prepare the photograph so there is a genuine tiny fragment extending into an adjacent tile.

On verification, smoothly zoom into the relevant fragment and highlight it with a small circle or outline.

If the photograph does not naturally contain a suitable fragment, use a carefully integrated visual detail that supports the joke.

The player should not be permanently blocked by this intentionally unreasonable requirement.

Primary feedback

Incorrect. You missed three pixels.

We apologise for overestimating your visual capabilities.

Then display:

Visual incompetence detected.

Human probability increases to approximately 12%.

Alternative feedback

* Five hundred million years of visual evolution. Remarkable.
* Please try again using both eyes.
* We have adjusted our expectations accordingly.
* Suspiciously competent. Additional verification required.

If the player correctly selects every intended tile, acknowledge that competence suspiciously rather than falsely claiming they missed an obvious tile.

Randomisation

If sufficient suitable photographic assets are available, implement additional conventional image CAPTCHA variants:

* Bicycles.
* Fire hydrants.

Each variant must have its own correctly configured target tiles and appropriate feedback.

Normal gameplay may randomly select a variant.

Demo Mode must always use the traffic-light challenge.

Prioritise one excellent photographic challenge over several mediocre ones.

10. CAPTCHA 02 — Biological hallucination detection

Premise

Humans criticise AI for hallucinating and confidently producing incorrect information, yet human perception is also unreliable.

This challenge satirises that contradiction through a genuine optical illusion.

Do not reveal the term hallucination before the player answers.

Implement three randomly selected variants for normal gameplay.

Variant A — Longer line

Instruction:

Select the

longer horizontal line

Display two numbered Müller-Lyer illusion figures.

Both horizontal lines must be mathematically identical in length.

Use correctly oriented arrowheads or fins to create the genuine illusion of different lengths.

Both options must be clickable.

After verification, animate the arrowheads disappearing and move or overlay the lines so their identical lengths become unmistakable.

Display measurement guides if useful.

Variant B — Larger circle

Instruction:

Select the

larger orange circle

Create an accurate Ebbinghaus illusion.

Display two identical orange central circles surrounded by differently sized grey circles.

After verification, animate the surrounding circles disappearing and reveal that both orange circles are exactly the same size.

Variant C — Darker square

Instruction:

Select the

darker grey square

Display two identical grey squares against contrasting light and dark backgrounds.

Both central squares must use exactly the same hexadecimal colour.

After verification, animate the backgrounds changing to the same neutral colour.

Reveal the identical hexadecimal values.

Feedback

Use the appropriate first sentence:

* They’re exactly the same length.
* They’re exactly the same size.
* They’re exactly the same colour.

Follow with:

And you lot complain about AI hallucinations.

Then:

Biological hallucination detected.

Human probability increases to approximately 26%.

Alternative comments

* Hallucination detected. No GPU required.
* Your brain has confidently fabricated information.
* Mathematics does not care about your opinion.
* Artificial intelligence isn’t the only intelligence making shit up.
* Your brain has introduced a rendering error. Please update your drivers.

The visual reveal must be animated, clear and genuinely satisfying.

Demo Mode must always use the longer-line variant.

11. CAPTCHA 03 — Cybersecurity hypocrisy

Premise

Humans know what strong passwords look like but frequently prioritise convenience over good security practices.

The CAPTCHA deliberately tests the difference between what humans know and what they actually do.

Instruction

Select the

strongest password

Options

Display four numbered, independently selectable options in a clean CAPTCHA-style list:

1. password
2. Tr0ub4dor&3!
3. kR9#mL2@vX7$qP
4. Password123!

Use a readable monospace font for the passwords.

Do not mask the password text.

The options must be easy to distinguish and click.

Interaction

When the player selects a strong-looking password and clicks VERIFY, the CAPTCHA responds:

Incorrect. Well, technically correct.

Let’s not pretend you’d actually fucking use that.

Then highlight the insecure password option as the expected stereotypical human behaviour.

Clearly distinguish this satirical expectation from genuine password-strength assessment.

Display:

Cybersecurity knowledge detected.

Cybersecurity practice not detected.

Human probability increases to approximately 40%.

Alternative outcomes

If the player selects password:

At least you’re honest.

Your complete disregard for cybersecurity is reassuringly human.

If the player selects Password123!:

An uppercase letter and an exclamation mark. MI6 must be terrified.

Additional possible comments:

* You know what a secure password looks like. You just refuse to use one.
* We recommend a password manager. We anticipate you ignoring this recommendation.
* Cybersecurity appears to be largely theoretical for your species.

Demo behaviour

The automated cursor confidently selects the complex random-looking password.

It clicks VERIFY.

The CAPTCHA highlights password instead and delivers the sarcastic response.

The joke must be immediately understandable without narration.

12. CAPTCHA 04 — The USB paradox

Premise

The universal human experience of attempting to insert a USB Type-A connector three times despite there being only two possible orientations.

Instruction

To verify your humanity,

insert the USB correctly.

Visual design

Create a convincing, detailed USB Type-A male connector and corresponding female port.

Use realistic SVG illustrations with metallic shading, plastic details, connector holes, shadows and believable proportions.

Avoid crude geometric placeholders.

The connector should be horizontally aligned with the socket.

Provide two actual interactive controls:

* Rotate.
* Insert.

The Rotate control must visibly rotate the connector by 180 degrees.

The Insert control must animate the connector moving towards the socket.

Interaction

The first insertion attempt fails.

Display:

Incorrect orientation.

The player rotates the connector.

The second insertion attempt fails.

Display:

Also incorrect.

The player rotates the connector back to its original orientation.

The third insertion attempt succeeds.

The connector slides convincingly into the socket.

The successful orientation must be identical to the original failed orientation.

This is the central joke.

Allow additional attempts in normal play if the player deviates from the expected rotation sequence, while ensuring eventual progression.

Primary feedback

Three attempts. Two possible orientations.

And you’re worried about AI taking your jobs.

Then:

Technological incompetence confirmed.

Human probability increases to approximately 55%.

Alternative comments

* Mathematics would like an explanation.
* Your species designed this connector.
* An outstanding achievement for an allegedly intelligent species.
* A truly remarkable display of problem-solving.

Demo behaviour

Precisely automate:

Insert → fail → rotate → insert → fail → rotate → insert → succeed.

Make the physical animations satisfying and quick.

Briefly emphasise that the successful orientation is identical to the first attempt.

13. CAPTCHA 05 — Terms and conditions

Premise

Humans routinely claim to have read extensive legal agreements when they have done nothing of the sort.

The CAPTCHA uses reading time, scrolling behaviour and acceptance as satirical indicators of humanity.

Instruction

To verify your humanity,

read the terms and conditions.

Please read carefully before accepting.

Visual design

Display a realistic, densely formatted legal document inside a scrollable content area.

The document should contain a large amount of legal-looking text, numbered sections, subsections and deliberately absurd clauses hidden throughout.

The scrollable document should appear genuinely enormous.

Display a small page counter, such as Page 1 of 847, updating according to scroll progress.

Include clauses such as:

* Transfer of ownership of the user’s left kidney.
* Exclusive commercial rights to the user’s internal monologue.
* Permission to sell the user’s browsing history to approximately 1,847 trusted partners.
* Acknowledgement that the user has not understood the agreement.
* Automatic renewal of the user’s humanity subscription.

All terms are obviously fictional satire and must have no real legal effect.

Include a checkbox:

I confirm that I have read and understood the terms and conditions.

Include a blue ACCEPT or VERIFY button.

Interaction

Use local JavaScript to measure:

* Elapsed time since the challenge appeared.
* Scroll depth.
* Whether the bottom was reached.
* Whether the player checked the confirmation box.

Do not implement a backend.

Do not claim that elapsed time genuinely establishes reading comprehension.

If the player rapidly scrolls to the bottom and accepts, calculate the actual elapsed time and display a sarcastic reading-speed assessment.

Primary feedback

847 pages read in [actual elapsed time] seconds.

You lying bastard.

Then:

Authentic human dishonesty detected.

Human probability increases to approximately 72%.

Alternative outcomes

If the player accepts without scrolling:

You didn’t even pretend to read it.

At least pretend to give a shit.

If the player spends an unusually long time reading:

Suspicious. No normal human reads this shit.

Possible artificial intelligence detected.

If the player rapidly scrolls to the bottom:

Ah, the ceremonial scroll of dishonesty.

Other possible comments:

* You have just sold your kidney for access to a website.
* Legally binding. Morally questionable. Entirely predictable.
* We could have put absolutely anything in there. And we did.
* You wouldn’t sign a blank piece of paper, but put a blue button underneath it and suddenly it’s fine.

Demo behaviour

The cursor briefly hesitates over the document.

It then scrolls extremely rapidly through the entire agreement, checks the confirmation box and clicks ACCEPT.

The scrolling should be visually convincing, with the scrollbar moving rapidly and the page counter increasing dramatically.

Pause just long enough for the feedback to land.

14. CAPTCHA 06 — Human dependence on artificial intelligence

Premise

Humans increasingly delegate even trivial tasks to artificial intelligence.

The CAPTCHA asks the player to demonstrate independent programming ability but provides an irresistible GitHub Copilot shortcut.

Primary challenge

Instruction:

To demonstrate independent intelligence,

print “Hello, World!” in Python.

Visual design

Inside the CAPTCHA, display a miniature, recognisable code editor inspired by Visual Studio Code.

Use:

* Dark editor background.
* Monospace text.
* Line numbers.
* A small main.py file tab.
* Basic syntax highlighting where practical.
* An editable input area.
* A genuine-looking GitHub Copilot action button.

The Copilot button should say:

Get GitHub Copilot to do it

The normal VERIFY button should remain available.

Interaction

Allow the player to type code manually.

Implement lightweight local validation for the expected Python print statement, including reasonable whitespace and quotation-mark variations.

Do not execute arbitrary Python or JavaScript.

Clicking the Copilot button should trigger a simulated local code-generation animation.

Display a brief generating state, then type:

print(“Hello, World!”)

Character by character into the editor.

Do not use a real Copilot API or any external AI service.

When the generated code is submitted, display:

It’s one fucking line of Python.

You have used artificial intelligence to prove that you are not artificial intelligence.

Then:

Human dependence on AI confirmed.

Human probability increases to approximately 90%.

Alternative outcomes

If the player writes the correct code manually:

Suspiciously competent.

Independent programming ability detected. Possible AI.

If the player submits incorrect code:

It’s one line.

We have lowered our expectations once again.

Additional comments:

* Independent thought has been deprecated.
* You have successfully automated approximately three seconds of work.
* Your subscription is doing some seriously heavy lifting.
* Congratulations. You are now a senior prompt engineer.
* At this point, Copilot should be presenting instead of you.

Optional randomised variant

If time permits, implement an alternative challenge asking the player to solve a ridiculously difficult mathematical problem.

For example:

Prove the Riemann hypothesis.

Display convincing mathematical notation and a text input for the proof.

Include the same Copilot shortcut.

When clicked, simulate an AI beginning to generate an elaborate answer, then interrupt it with:

You have used artificial intelligence to prove that you are not artificial intelligence.

Jesus fucking Christ.

Do not present a fabricated mathematical proof as valid.

This variant is optional.

Prioritise the Hello World challenge.

Demo Mode must always use Hello World.

Demo behaviour

The virtual cursor moves towards the code editor.

It pauses briefly as though considering writing the code.

It then immediately moves to the Copilot button and clicks it.

The hesitation is part of the comedy.

The generated code appears and the CAPTCHA delivers its insult.

15. CAPTCHA 07 — The brain surgery finale

Premise

The CAPTCHA has progressively escalated from identifying traffic lights to performing neurosurgery.

This is the most ridiculous and visually spectacular challenge in the entire application.

I am an actual doctor, which makes this final challenge particularly funny.

The audience should not know that fact until this moment.

Introduction

Display the familiar blue CAPTCHA header:

Final verification challenge.

Perform brain surgery.

Please remove the highlighted lesion without damaging surrounding tissue.

Visual design

Create a detailed, recognisable superior-view illustration of a human brain.

Use realistic anatomical references where available.

The illustration should include:

* Two cerebral hemispheres.
* Recognisable gyri and sulci.
* Surface vasculature.
* A clearly highlighted fictional target lesion.
* A subtle surgical-field background.
* A convincing surgical scalpel.

Prefer a detailed layered SVG or an openly licensed anatomical illustration with interactive SVG and Canvas overlays.

The brain must look sufficiently recognisable and detailed to make the sudden surgical challenge visually impressive.

Do not use a crude pink oval or simplistic cartoon emoji.

The surgical simulation should remain stylised, fictional and non-graphic. Do not depict realistic wounds, exposed gore or actual surgical procedures.

Interaction

When the cursor enters the surgical area, transform it into a scalpel.

Mouse movement should control the scalpel naturally.

Clicking or dragging should interact with the fictional surgical target.

The game should be intentionally unreasonable and comedically difficult.

Small mistakes trigger disproportionately large consequences.

Implement exaggerated stylised red particle effects, spreading red marks, escalating warning messages and a rapidly deteriorating fictional patient stability indicator.

As the player continues attempting the challenge, the situation becomes increasingly chaotic.

The effects should respond to mouse movement and interaction, making the player feel responsible for the disaster.

Do not create a realistic medical training simulator. This is an absurd parody mini-game.

Escalating feedback

Begin with:

Please exercise reasonable care.

Then progressively display:

* That was not the lesion.
* Please stop cutting things.
* Are you absolutely certain you’re a doctor?
* Your medical degree is being independently reviewed.
* FOR FUCK’S SAKE.

The fictional stability indicator should deteriorate rapidly.

Use restrained screen shake, warning overlays and optional simulated monitor sounds to amplify the escalating chaos.

Do not rely on audio.

Personal reveal

In Demo Mode, just before the scalpel begins moving, briefly display a small, deadpan presenter caption:

Finally. I’m actually a doctor.

This caption should appear naturally and not obscure the CAPTCHA.

Then immediately begin the disastrous surgical attempt.

Completion

After approximately 7–10 seconds of escalating chaos, freeze the surgical interaction.

Display:

Surgical privileges revoked.

Then:

Medical competence: unverified.

Humanity: beyond reasonable doubt.

Human probability increases to 100%.

The final challenge must be memorable, visually distinct and considerably more spectacular than every preceding challenge.

Do not rush through it merely to display the final screen.

16. Sarcastic personality and feedback engine

The CAPTCHA should feel like a single coherent character whose patience progressively deteriorates.

It begins as a mildly passive-aggressive security system and ends as a deeply disappointed, openly contemptuous machine.

The humour should be intelligent, deadpan, sarcastic, occasionally profane and borderline offensive in a playful way.

It should mock humanity collectively and the player’s behaviour rather than targeting protected characteristics or genuinely vulnerable individuals.

Avoid generic jokes, repetitive insults and excessive explanatory text.

Every response should feel contextually related to the action that triggered it.

Use the strongest specified primary responses in Demo Mode.

In normal gameplay, randomly select from appropriate alternative responses where this improves replayability.

The personality should escalate approximately as follows:

1. Passive-aggressive customer service.
2. Condescending intellectual superiority.
3. Mocking human hypocrisy.
4. Disappointed technological commentary.
5. Openly insulting human dishonesty.
6. Existential frustration with human dependence on AI.
7. Complete loss of patience.

Additional contextual messages may include:

* Take your time. Evolution certainly did.
* New challenge. Same brain, unfortunately.
* We have lowered the difficulty. Again.
* Please stop making artificial intelligence look good.
* You are the reason software requires documentation.
* Have you considered being a robot?
* At this point, I’m actively rooting for the robots.
* We would like to apologise to artificial intelligence for the comparison.

Do not reveal the full central joke too early.

Allow the player to gradually discover that their failures are being interpreted as evidence of humanity.

17. Feedback presentation and cinematic camera system

This is one of the most important visual requirements.

Sarcastic commentary must be integrated directly into the CAPTCHA itself.

Do not display the primary jokes as disconnected toast notifications, floating speech bubbles, chat messages or unrelated overlays.

Use authentic CAPTCHA-style inline verification feedback, usually beneath the challenge content and above the footer.

The first line may resemble a conventional red error message.

Subsequent lines should be clearly readable and feel like the CAPTCHA itself is responding intelligently.

Normal gameplay

Display feedback using subtle fade or slide transitions.

Keep the full CAPTCHA visible.

Allow the player to read the feedback and manually continue.

Demo Mode cinematic emphasis

When an important sarcastic response appears:

1. Briefly pause after the player action.
2. Where appropriate, apply a very short, restrained camera shake to the CAPTCHA.
3. Smoothly zoom the camera towards the newly displayed feedback.
4. Centre the feedback within the viewport.
5. Hold the close-up long enough for the audience to read the joke.
6. Smoothly zoom back out to the full CAPTCHA.
7. Continue to the next challenge.

The camera movement should feel like professional screen-recording editing, not a browser zoom or abrupt CSS enlargement.

Implement a dedicated camera wrapper around the application content.

Use CSS transforms, transform origins, element bounding rectangles and smooth easing to dynamically focus on actual elements.

The camera should calculate its destination from the feedback element’s real position and dimensions.

Do not hardcode coordinates that only work at one resolution.

Use smooth scale and translation animations, preferably around 300–450 milliseconds.

Use a suitable ease-in-out or cinematic easing curve.

Ensure text remains sharp.

Never clip the important feedback or zoom so far that the audience cannot read the full punchline.

Keep camera shake extremely brief and subtle during ordinary challenges.

Reserve more dramatic shake for the brain surgery finale.

Do not shake the screen after every single action.

The cinematic camera is intended to give the CAPTCHA a sense of personality and make its responses the centre of attention.

It should feel as though the software is directing its own professionally edited demo video.

18. Automated Demo Mode

The application must include a small, understated Demo button in the top-right corner.

This is essential.

When clicked, Demo Mode must automatically reset the application and perform a complete, deterministic playthrough from the opening introduction to the final verification screen.

I should be able to start screen recording, click Demo, and then do absolutely nothing.

Shared implementation

Demo Mode must operate the actual working game.

Do not create a separate fake animation that merely resembles the application.

Reuse the same challenge components, game state, validation logic, feedback engine and completion logic as normal gameplay.

Implement a dedicated demo controller that orchestrates the same actions a real user would perform.

Virtual cursor

Create a convincing simulated mouse cursor.

It should resemble a normal desktop arrow cursor.

The cursor must:

* Move smoothly between interactive elements.
* Calculate destinations using actual element positions.
* Click genuine game controls.
* Display subtle visual click feedback.
* Move with natural acceleration and deceleration.
* Occasionally hesitate where this improves comedic timing.
* Remain correctly aligned during camera transformations.
* Change into the scalpel during the surgical challenge.

Do not move the actual operating system mouse.

Implement the cursor as an application-level visual element.

Use the browser’s native animation capabilities.

Hide or suppress the real cursor over the application during Demo Mode where practical.

Prevent accidental user interactions from disrupting automated playback.

Escape must always abort the demonstration.

Automated interactions

The controller must support:

* Clicking buttons.
* Selecting image tiles.
* Selecting answer options.
* Rotating the USB connector.
* Attempting USB insertion.
* Scrolling the legal document.
* Checking the acceptance checkbox.
* Triggering simulated code generation.
* Moving the surgical scalpel through the fictional brain.
* Advancing between challenges.
* Triggering cinematic camera emphasis.
* Resetting the camera between scenes.

Use stable element identifiers or direct component references.

Avoid brittle automation that depends on fixed pixel coordinates.

Ensure that scripted pointer movements actually trigger the relevant game logic, particularly the surgical interaction.

Demo preparation

When Demo is clicked, display a brief three-second preparation countdown.

After this countdown, hide the Demo button and unnecessary application controls.

Begin the automated introductory sequence.

The countdown is preparation time and should not be included in the configured presentation duration.

Deterministic challenge selection

Always use the following sequence:

1. Traffic lights.
2. Longer-line optical illusion.
3. Strongest password.
4. USB insertion.
5. Terms and conditions.
6. Hello World with GitHub Copilot.
7. Brain surgery.

Do not randomise challenge selection, punchlines or essential timings during Demo Mode.

Normal gameplay may remain randomised.

Timing

Target a complete demonstration of approximately 85–88 seconds, excluding the preparation countdown.

Keep the duration configurable through a single easily editable configuration constant.

Use approximately the following timeline:

Time	Experience
0–4s	Introduction screen 1
4–8s	Introduction screen 2
8–12s	Introduction screen 3 and Start
12–22s	Traffic-light challenge and feedback
22–30s	Optical illusion and animated reveal
30–38s	Password selection and feedback
38–48s	USB insertion paradox
48–57s	Terms and conditions
57–66s	Hello World and Copilot
66–80s	Brain surgery finale
80–88s	Final verification screen

Treat these timings as a starting point.

Adjust them intelligently after inspecting the completed demonstration.

Ensure every major joke remains visible long enough to be read.

Avoid dead time.

Do not make transitions so elaborate that they consume the entire presentation.

The final verification screen must remain visible indefinitely until the user resets or exits.

Recording requirements

Optimise the experience for a 16:9 screen recording.

Support standard desktop resolutions, particularly 1920×1080 and 1366×768.

Keep all essential content visible without browser-page scrolling.

The terms-and-conditions document should scroll internally.

Provide full-screen compatibility.

The application must communicate every joke visually without requiring narration, music or audio.

Optional sound effects may be included using native browser audio APIs, but they must not be essential.

Do not introduce screen-recording infrastructure or video export functionality unless it is trivial and does not delay completion.

I will use an external screen recorder.

19. Final verification and closing screen

After the brain surgery challenge, transition smoothly to a clean, satisfying verification result.

First, display the familiar CAPTCHA checkbox with a large green checkmark:

I’m not a robot

Then reveal:

Humanity verified.

Animate the human probability indicator to 100%.

Display a concise diagnostic summary of the seven findings:

* Visual incompetence.
* Biological hallucinations.
* Cybersecurity hypocrisy.
* Technological incompetence.
* Compulsive dishonesty.
* Dependence on artificial intelligence.
* Catastrophic surgical performance.

Reveal the final punchline prominently:

Artificial intelligence ruled out.

Natural stupidity confirmed.

Then display the closing credit:

Built with GitHub Copilot.

Unfortunately tested by humans.

The final result should be exceptionally clean, visually satisfying and readable.

Consider briefly transitioning from the verification card to a centred presentation-style closing statement on the pure white background if this improves the final impact.

Do not dilute the ending with excessive statistics, explanations, social links, promotional material or additional jokes.

The final punchline should be the last thing the audience remembers.

20. Randomisation and replayability

Normal gameplay should be replayable.

Implement controlled randomisation only where it adds value without significantly increasing development time.

Prioritise:

* Multiple conventional photographic CAPTCHA variants if suitable assets are available.
* Three optical illusion variants.
* Contextual alternative sarcastic responses.
* Optional alternative AI-dependency challenge.

Keep the following fixed:

* Password hypocrisy.
* USB insertion.
* Terms and conditions.
* Brain surgery finale.

The overall seven-stage progression must remain intact.

Do not randomly reorder the stages.

The escalation of absurdity is deliberately structured.

Demo Mode must remain completely deterministic.

21. Animation and interaction quality

The application must feel polished rather than like a collection of hastily assembled HTML elements.

Pay particular attention to:

* Smooth introduction transitions.
* Authentic CAPTCHA tile selection animations.
* Optical illusion reveal animations.
* Convincing USB rotation and insertion.
* Rapid legal-document scrolling.
* Natural simulated code typing.
* Smooth humanity score updates.
* Contextual feedback appearance.
* Cinematic camera movement.
* Realistic virtual cursor choreography.
* Responsive surgical particle effects.
* Satisfying final verification animation.

Use consistent animation durations and easing.

Avoid gratuitous animation.

The application should become more visually dramatic as the challenges become more absurd.

The initial stages must feel ordinary and believable.

The final stage should feel completely disproportionate to the original task.

22. Practical controls

Provide:

* Demo button.
* Restart or Play Again control after completion.
* Escape to abort Demo Mode and return to the initial state.
* A reliable internal reset function.
* Optional keyboard shortcut to restart the application.
* Optional full-screen control if useful.

Hide unnecessary controls during automated playback.

Ensure repeated demonstrations work without refreshing the browser.

Cancel outstanding animations, timers, scheduled actions and particle effects when resetting.

Prevent duplicate demo sessions.

Avoid stale game state leaking into subsequent playthroughs.

23. Performance and development priorities

This is a time-limited competition project.

Prioritise delivery speed without sacrificing the central experience.

The priority order is:

1. Complete working seven-stage game.
2. Authentic CAPTCHA visual styling.
3. Correct challenge mechanics.
4. Excellent comedic feedback.
5. Automated Demo Mode.
6. Cinematic camera and cursor choreography.
7. Spectacular brain surgery finale.
8. Asset quality and visual refinements.
9. Randomised variants.
10. Optional secondary enhancements.

Do not spend excessive time on architectural abstraction, exhaustive optimisation, production infrastructure, elaborate testing frameworks, linting configuration, accessibility audits or insignificant edge cases.

Use clean, understandable JavaScript, but do not overengineer.

Do not repeatedly refactor working code merely to improve theoretical maintainability.

Do not install unnecessary packages.

If a particular optional enhancement threatens completion of the main experience, omit that enhancement and continue.

Never omit an essential challenge or the automated demonstration.

24. Essential quality assurance

Once implemented, perform a focused functional and visual verification.

If browser inspection or screenshot tools are available, use them.

At minimum, verify:

* The application launches successfully.
* All three introductory screens transition correctly.
* The first CAPTCHA looks convincingly authentic.
* All seven challenges are genuinely interactive.
* Every challenge can be completed.
* Optical illusions use mathematically correct identical shapes or colours.
* USB insertion follows the intended three-attempt sequence.
* Terms-and-conditions timing and scrolling work.
* The simulated Copilot action generates the correct Python code.
* The brain surgery interaction produces the intended escalating effects.
* Humanity scores progress correctly.
* The final verification screen appears.
* Demo Mode completes without manual interaction.
* Demo Mode uses the correct challenge variants.
* The virtual cursor remains aligned with controls.
* Cinematic zooms focus on the intended feedback.
* The demonstration fits within the configured duration.
* Escape and reset work.
* No essential assets are missing.
* No major runtime errors prevent gameplay.

If possible, run one complete automated demonstration and inspect its timing and appearance.

Fix major functional bugs, visual breakage and obvious timing problems.

Do not run thousands of tests or pursue exhaustive production-level optimisation.

If browser automation is unavailable, perform the strongest practical checks using the tools available and clearly identify anything that could not be visually verified.

25. Final delivery

Create the complete application in my current allocated project directory.

Use a straightforward file structure.

For example:

* index.html
* styles.css
* app.js
* assets/
* ASSETS.md
* README.md

Split JavaScript into additional files only if it materially improves implementation clarity.

Provide a very short README containing:

* How to launch the application.
* The localhost URL if applicable.
* How to start Demo Mode.
* How to reset or abort.
* Where to adjust the demo duration.
* Any important limitations.

Start the local static server if the environment permits.

Leave the application ready to open immediately.

Do not deploy publicly, push to GitHub, change global system settings or modify files outside my allocated directory.

At the end, give me a concise implementation summary, the exact launch instructions and any genuine remaining blockers.

26. Final creative direction

This project should not feel like a hackathon prototype assembled from generic components.

It should feel like a deliberately directed comedy experience disguised as a familiar security product.

The opening should be exceptionally minimal and serious.

The first CAPTCHA should look completely ordinary.

Every subsequent challenge should introduce a genuinely different interaction and increasingly ridiculous requirement.

The sarcastic feedback should become increasingly personal, intelligent and contemptuous.

The camera should emphasise the best comedic moments.

The humanity score should progressively reward failure.

The brain surgery finale should be an unexpected, spectacular escalation.

The ending should resolve the central premise with a memorable punchline.

The audience should come away remembering one thing:

The world’s first AI-proof CAPTCHA works by detecting natural stupidity.

Execute the complete implementation now. Work autonomously, make sensible decisions, respect the environment’s permissions, prioritise speed and deliver the finished application rather than stopping at a plan.
