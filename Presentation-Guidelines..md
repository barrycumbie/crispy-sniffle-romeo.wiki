# Post Hoc Presentation Guidelines.

*You presented with no guidelines. This was a nice practice run. Here's some considerations as you embark on your professional careers & will face plenty of standup, presentation, and similar sceanrios* ==> [...hardening...] ===>

## Outline
- (a handout?)
- (the screen: your repo, readme?... script ...what are we looking at?) 
- INTRO: We are [each raise hand and say name], team name [significance in name?], working on an app called [name and explain]
- VALUE PROPOSITION: [your epic?) 
> We help [target] to [achieve result/solve problem] by [service/product]
> Example:
> ”We help ecom stores 2x their monthly revenue with personalized email flows & campaigns”.
> Simple. Concise. Profitable.
- PRODUCT: APP
- PROCESS
- connecting the PIECES...class requirements, crud? all the keywords.




## Timeframe
- 20 minutes max = Set up + presentation + questions + close out + extra time in case of emergency like losing power
- Sweet spot: ~12-15 minutes

## Script / Outline 
- Prepare a “script” to guide your presentation, e.g., a Wiki page or section on `Readme.md`
- The script '!=' word-for-word what to day but instead is '=== 'an outline including links to pages and waypoints 
- Write out key definitions or terms that you want to use. 
  - This is a nice breather during our presentation, to display a definition of API or something and not have to remember it.
- Use permalink to specific code sections vs. nav to files and scrolling through 
- Provides a basic presentation structure: background - app demo - behind the scenes - wrap up and next steps. 

## In General 
- Speaking. Loudly, slowly, & clearly (I know, lol, coming from me). 
- Caution against turning toward the screen vs. facing the audience. 
- Caution against low tone/deep voice. It’s quite alright to check if audience can hear or see. "Can everyone hear and see?"
- Avoid intergroup chatter and talking amongst yourselves. 
- ENHANCE. Zoom. Can we see? Zoom into web pages! Code! Everything! 
- Show Mobile view. 
- Clear start and handoffs. `Greeting + introduction + what you are doing.` 
> … Thanks Bill. For those of you I don’t know, I’m Steve and I want to show you some of tools and processes we used to manage this PRODUCT DEVELOPMENT team effort… (goes into GitHub project board, issue cards, wiki, etc.) 
- Engage the audience. Ask questions. Show of hands...how many ever have this happen? 
- Consider backups: Take screen grabs of key code or app or mongodb in case it fails during presentation 
- **Record yourself.** Try it. It. Is. Painful. But so helpful. Otherwise you are presenting blind. Presenting is kinda like a blur… lot of juggling and moving parts. Coordinating your ideas, with visual, with reading flow, etc.  
  - just record as a voice memo on your phone and set it on the podium
- Caution against being presumptuous. We are not in your brain. I heard "the lady at oac” ... so much is loaded in that statement. What lady? When did she see? What did she see? How, when, what is going on? 

## Set Up / Spin Up 
- Pull up “script” replete with links to login: GitHub, heroku, mongo, or whatever else needed
- “Mute” or “Freeze” the projector so we don’t watch you login and set up everything: 
  - Freeze it on something of value to look at! ... like a diagram, a user story, a title screen
- Set up your space: Lower the screen if you want, adjust lighting and area as you need it. 
- Consider team spacing…no group really did but avoid “execution line” stance (you know, when students line up in the front of the class for a group presentation and look like they are bout to meet the end) but do consider where is the best spot to speak and be heard, grab attention. 
- Caution about standing between projector and screen.

## Product / Demo'ing your app
- Set the stage: make it clear the problem that exists and what you are fixing. 
  - Most just jumped into a solution and didn’t strongly address the problem area, 
  - e.g., making big plans for the weekend and then heading to the OAC only to find the kayaks are gone. 
  - e.g., spend 15 mintues trying to figure out where to eat. Let's put what we want to eat first, then find a place. 
  - e.g., every show up to a meeting and realize you wore the same thing? 
- Show off your story card. Reading it now should make a ton of sense. 
  - Oh, as a kayaker I want to see if any kayaks are available so that I can reserve one. 
 - From here, I’d go to either tell some about 
   - (a) your approach and ideas for the app or 
   - (b) right into your app demo. 
- Approach/ideas: here (or later) show us your early sketches or plans that led to your app. 
  - This may be a good lead in to demonstrate your progress, going from an idea to an APP is a big deal. 
  - Or, if your early ideas were far off, you may want to delay this until near the end of the presentation.
- **App Demo.** I’d suggest a navigator and a driver. 
  - The driver is running the computer, clicking the links, submitting the form. It’s a good idea to have an idea of the fake names, emails, or info you are putting in vs. making it up on the spot. (That goes back to the bad variable naming dilemma of programming). Maybe even load in default form values for the demo. 
  - The navigator should talk us through what is going on. Explain who you are (what user role) what you are accomplishing. 
- Tell us what it is, describe what we are looking at. 
> This is a .. prototype, early version, limited featured version, sets up infrastructure, codebase, environment, …. 
- Don't undervalue yourself or your work...
  - It’s a BIG DEAL to go to a website and see an up-to-date kayak availability. That is a huge win. Then you can dive into the features of the app, how to enter in inventory from an admin’s perspective, how to reserve. 
  - It’s a BIG DEAL to connect and search from a database and return results. I feel like most groups undersold their work and the delicate balance to get it working to the stage it is. 
- It's worth repeating: ENHANCE.

## Process: The Code and The Team
- Now that I'm thinking about it, do we have a story card for this TEAM PRODUCT DEV? I know I've said things here & there. There is this too: 
```
Build a viable digital product with data, f/n, Ux.
end-to-end JS: node.js, express.js, json, (MongoDB), pug
tools: dev box / git => github => heroku
```
    - *Note: pug replaced with ejs. 
- Tell us what we are looking at: 
> You are seeing a working version of our APP, called COOL APP NAME, that is deployed using the Heroku Platform-as-a-Service (Or netlify, or circular) which connects to our Source Code repository hosted on GitHub and managed using GitHub’s project features, issue cards, and wiki page features. The APP is built as a full stack Node.js server backend, express.js middleware, and embedded javascript (ejs) dynamic html templating engine, all connected to a document-based nosql Mongo database hosted on Cloud Atlas free tier. This codebase powers an asynchronous API and is mobile-friendly. (Maybe even tell the audience how cutting edge this is!)
- Now pull off some of those layers and look in greater detail. 

### Connecting the pieces

- So, the main thing to show off is **an end-to-end data round trip**
  - here on the app, user presses this button
  - here's the code that listens for that button click
  - then it transmits the data from the form to our API on the post to slash endpoint
  - this async function receives data from the user on the APP and prepares it to send to the database
  - we connect to the database here, using the async await functionality ...
  - the data head to the database, let me show you our live MongoDB on Cloud Atlas to see it.
  - then the user is presented with a confirmation message and returns to the app. 
- This is the heavy lifting of the presentation. Weaving ALL the parts together in a cohesive, linear story. 

### Showing off Code (or the APP)
- Tell us why you are showing this off. 
- `Cmd/ctrl + click1 to open up link in new tabs. 
  - Open up several pages: back end - middleware - front end - two windows of same document (e.g. this code in index.ejs with form, this other block of code on same file) 
- Trace us through the code: APP / user interface 
  - Impressed how many groups used “partial” html pages and injected them into a single page (like the PHP include statement). The directory structure … purposeful, powerful, complex, lotta knowledge in there. 

## Wrap it up

- You've explained the point of your APP & what problem you are fixing
- We've seen the code. You've talked us through the infrastrucutre & environment a little
- Now, wrap things up. 
- Tell us about failures/ successes / plan / journey / lessons / takeaways
- here is where you may want to interject early ideas and why you changed directionss a little.
- share some team insights, issue cards, project tracking, something you are proud of
- tell us about some BUG you killed, some clever code to make it work, some struggle or challenge you overcame as a team
- tell us how awesome your team is. 
- here is where the Sprint 03 stuff should go. Where the next team should pick up and figure out. 


# Some Specific group feedback 

- most groups pretty aimless when showing code. Wasn't sure what looking at or why. 
- groups really missed the story part of the apps. Why doing it. 
- EAT: does this update data? 
- OAC: still that form! So many duplicate fields!
  - It's like database normalizing. When you see redundancies, probably need to split into a new table. In code, when see a lot of repetition, time to refactor. Same buttons over and over. Good idea to only have one input area.
- EAT: (and other groups to) email sent and return to main page, there was not action on the app, no confirmation msg or instruction to the user. If there isn’t one dev'd yet, tell us. The hungry user would receive a confirmation message and return to the main page. Your story can fill in the gaps of code that isn't all ready 
  - anogher example for OAC: working QR code...mentioned after conclusion of presentation. Woulda fit better somewhere in the demo. Not sure what it would do.  
- Powerpoint: yes, kinda scripty but feels (and is) divergent, a clunky add on. Seems like dropping all that info in a Wiki page makes more sense. Those flowcharts near impossible to see and not clear what they were. ENHANCE! Split into two slides. What were they? Logical view of what should happen? Was the one on the right the “hard-coded” version. 
- WEAR: didn’t understand difference from competitors, single items vs. outfits? 
- WEAR: Did you explain what mock up tool was? Great chance to educate us on a new tool… this is so-and-so and a great tool to help the team visualize the app, etc. 
- WEAR/ideas: notify me when clothes getting near replacement (jeans = 100 wears! Congrats, start looking for sales for new pair, here's a coupon). Rules: don’t wear after Labor Day. Reminders: funny holiday shirts, wear green on 3/17. 
- WEAR: started to tell us about architecture. Coulda done more but did more than most… explaining stack. Took us through react: lotta code, files, fast, no ENHANCE, did attempt to trace and sew it all together. 
- All groups/Quetions: all handled well. Good idea repeat the question so all can hear and so that you understand what is being asked. 
- kayaks: one collection in mongo was Title case, others lowercase. I have to point this out. It is my sworn duty. 
- All: A lot of mixed ideas together. Were in code, and how we did it, and our app and what we are planning to do. Then the next person does their part and ... boom, same thing. We are in code, and app, and what we plan to do. 
  - Try goruping togehter for the future. Like, save all improvemnt ideas for one part of the presentation vs. sprinkled in throughout. Same for use cases (user stories, scenarios); frame those up all early on. Not some here, some there, some now, some later. 
- All: good job in balance, everyone getting a voice, no overdominance
- Think it was...EAT: Mentioned using Zoom to accomplish share pair programming. That's great! That is under the Agile umbrella. 
- All: Big assumptions of what everyone knows. Like we’ve been in your team and in your brain. 
- OAC, maybe? had the `config.env` in the repo.
- EAT: mongodb values B C P vs. writing them out "Beef". Lol. Classic developer move. Like waht led to Y2K bug.
- EAT/Enneagram. Great inclusion but couldn't really hear. Then maybe even mixed in talking about how the app would work by pulling up your location? Seem ill-fit for this part of presentation. Great idea to bring TEAM stuff (usually in the REPO) as part of the APP. 
- EAT/idea: random eat suggestion based on your ennegram! 
- EAT/idea: what if you described how your ennegram would act in the context of your APP? A type 9 will agree with any restaurant suggestion and resent it later. A type 3 will just show up and expect a kayak to be there. I don't know, maybe that's dumb. 

## In Conclusion

I hope I stirke the right chord here. I'm very pleased with level of work. I sincerely do think what you do in this class matters and helps in many ways - hands on code and a ton of tools, attempting agile, working on a team, problem solving, troubleshooting, communicating - all this stuff. Even if not a dev in career; there is benefit. But you tell me. Keep in touch via LinkedIn and let me know if I was right or wrong, what I can do better based on your real life professional journeys.

Way to overcome adversity! Storms, US Game, weird schedule between T’Giv and Finals, Hot, windows open, noisy fan, Power flicker. Power Out ⚡️❌


Overall, well-done everyone. Best of luck :shamrock: and keep in touch 

Later, 
bc
