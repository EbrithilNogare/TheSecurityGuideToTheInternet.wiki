# Marketing

| Delivery date       | Alpha 07/2024 <br/>Beta: 01/2025 <br/>Final: 07/2025                                                                                                                                             |
| :------------------ | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Genre               | Educational hypercasual                                                                                                                                                                          |
| Audience            | Kids at secondary school (years 12-15)                                                                                                                                                           |
| Similar titles      | Interland: Google's educational game with multiple minigame mechanics<br/> Datova Lhota: Czech educational project about IT <br/> Papers Please: Daily missions with actions player needs follow |
| Setting             | Real-world indoor spaces with computer and mobile phone                                                                                                                                          |
| Technology          | Engine: Unity v2022.3.9f1                                                                                                                                                                        |
| Supported platforms | x64: Windows <br/> WebGL: Android, iPhone, MacOS, Windows, Linux <br/> Phones: Android and maybe iPhone                                                                                          |

### Concept

The Security Guide To The Internet is an educational game divided into four categories, each teaching kids about a specific cybersecurity topic.

| Topic   | Subtopics                                                          |
| :------ | :----------------------------------------------------------------- |
| Malware | Virus, Antivirus, Firewall, Software updates, Data backup          |
| Privacy | Stealing credentials, Phishing, Identity theft, Social engineering |
| Phone   | Permission to take photos, contacts, etc.                          |
| Access  | Weak passwords, Cookies, Two-factor Authentication                 |

### Uniqueness

There are not many games out that teach security, and they often use standard gameplay mechanics that have nothing in common with the subject.  
This game will have mechanics that simulate actual security workflow.

# User interface

| ![image](https://github.com/EbrithilNogare/TheSecurityGuideToTheInternet/assets/22661032/f4ee8643-80c6-42dd-b6ed-ee6e805a010a) | ![image](https://github.com/EbrithilNogare/TheSecurityGuideToTheInternet/assets/22661032/8af297f4-78e4-447e-9ad5-8f9aac90a9b8) |
| :----------------------------------------------------------------------------------------------------------------------------: | :----------------------------------------------------------------------------------------------------------------------------: |
|                                                           Main menu                                                            |                                                           Ingame UI                                                            |

### Settings

- Audio settings
- Remove progress
- Show history, export history, or send history
  - Parental control or progress prover for teacher

# Gameplay

## Story & background

The player meets Billy Rain (brain in a jar), who explains that he can travel in time and needs the player's help to save people from being cyber-harmed.

The player will take missions to save someone, and because Billy knows the future and what will happen, we know which thread we are fighting.

So, the player must take some actions/tasks to prevent that scenario.

| ![Billy Rain visualization](https://github.com/EbrithilNogare/TheSecurityGuideToTheInternet/assets/22661032/7638dc41-da6b-4ec7-ae8d-bc25cae9b25a) |
| :-----------------------------------------------------------------------------------------------------------------------------------------------: |
|                                                                    Billy Rain                                                                     |

## Levels

- Multiple levels (around 20)
- Every level adds one gameplay mechanic
  When a mechanic is introduced, much text and information will appear about that thread topic/solution.
  - The second encounter with the mechanic will be faster as no information is given, and only a solution needs to be applied.
- Known mechanics will randomly pop in some levels to remind self to the player.

## Game loop

To complete a level, the player must complete tasks given (they may be revealed or hidden).

Tasks will be about solving some security issues.

The task will be one minigame, three actions, and one optional thing.  
The minigame should last for 30 seconds.  
The player should be able to do action in around 10 seconds.

For completing all tasks, the player gets three stars out of 3.

![Game flow](https://github.com/EbrithilNogare/TheSecurityGuideToTheInternet/assets/22661032/bf41e73b-6a54-4448-af0c-a533ad8345b9)

## Minigames

To introduce some security topics text information is given, for some even animation, and for some even a minigame to solve and try.

For each new minigame, a tutorial will open and inform the player about hazards, solutions, and steps to follow.

### Antivirus emulator

The player gets a set of some files with an extension, and in the role of antivirus, he needs to decide if the file is safe to use.  
Some files are easy to identify as `.txt`, `.png`, or `.mp3`. However, others, such as `.exe` or `.pdf`, need to be put into the emulator to get proper results.  
If the emulator's result says the file is a virus, it must be moved into quarantine. In other cases, it can be allowed by dragging it into a safe space.

![Antivirus emulator demo](https://github.com/EbrithilNogare/TheSecurityGuideToTheInternet/assets/22661032/cf0fe4a8-dc89-41df-9c48-b2bc03b54bd4)

### Virus footsteps

The player will have to compare the "footprints" of programs with the footprints of viruses to decide about the virus even faster.

## Tasks

Tasks have steps to complete and hazards when not applied.

Some tasks can pop up as disruption (e.g. the phone ringing).

Some tasks are optional, and the player gets more stars/money when they complete them.

| Task                         | Solution                                                                                    | Hazard                                                                        | Mechanic | Type       |
| :--------------------------- | :------------------------------------------------------------------------------------------ | :---------------------------------------------------------------------------- | :------- | :--------- |
| Antivirus is missing         | Download and install                                                                        | Virus is free to spread                                                       | Action   | Main       |
| Firewall                     | Do not turn it off while fulfilling another task                                            | PC opens gates for hackers and attacks                                        | Minigame | Main       |
| Software Update + BIOS       | "Windows" update                                                                            | Malicious virus can use zero day attack                                       | Action   | Optional   |
| Backup data                  | set online / offline backup service                                                         | data are removed and can't be restored                                        | Action   | Optional   |
| Dangerous apps in PC         | Open folder and remove potential hazards                                                    | User opens virus                                                              | Minigame | Main       |
| Fake Game                    | Find valid installation of game                                                             | Game from unknown source may be virus                                         | Action   | Main       |
| Free stuff webpage           | Explain there is no free stuff out there                                                    | Users data, attention are sold out for nothing                                | Action   | Optional   |
| Page that steals credentials | Verify website's URL                                                                        | User lose his access to the service                                           | Action   | Main       |
| Identity theft               | Report to the police my fake clone on social page                                           | Fake social account may appear that will spread harmfull content              | Action   | Additional |
| Social engineering           | Response the call and decide if it is valid (requesting password or birth date)             | Giving away personal information that can be used for bad things              | Action   | Additional |
| Phishing                     | Dont open the link that comes (or do if it is valid)                                        | Filling login information into fake form and so giving access to attacker     | Action   | Additional |
| Quishing                     | Decinde if scan QR code and if yes verify URL request validity                              | Opening fake page and filling credentials so giving access to attacker        | Action   | Additional |
| Sharing credentials          | Just do not share them. Resolve problem else how                                            | Telling login information may lead to account steal                           | Action   | Additional |
| Digital footprint            | Do not send private photos and other sets to friends only                                   | Private information can be see by anybody                                     | Action   | Main       |
| Malicious wifi               | Disconnect from unprotected wifi or use VPN                                                 | Man in the middle attack can steal credentials to services                    | Action   | Main       |
| Lock PC                      | When finishing lock pc                                                                      | In public place somebody can take over                                        | Action   | Main       |
| Phone permissions            | Select valid permissions for new app                                                        | App can steal data, or stalk user                                             | Minigame | Main       |
| Phone antivirus              | Precautions and tool: Install it when something is not right, or there is a potential issue | Running software that is not from trusty source can be virus                  | Action   | Optional   |
| Strong password              | Change password with a minigame that tests strength and how memorable the password is       | Weak passwords can be fastly guessed and account can be conmpromised          | Minigame | Main       |
| Cookies                      | Just introduce them, so there is informed agreement of them on the webpage                  | -----                                                                         | Action   | Main       |
| Two-Factor auth              | Setup 2 fact via mobile phone app                                                           | Without Two-Factor there is no second protection level agains stealing access | Action   | Optional   |

## In-game currency

To motivate the players to continue playing new levels and improve their star count in already played levels, they can collect binary currency.

This currency will be based on a binary system, so the label "100" will mean four coins.

Binary currency will be used to purchase cosmetics for the player, Billy, computer, or room.

## Completionist

Players' progress is measured by levels completed (at least three stars), proficiency is measured by stars (5 is best), and overall knowledge of the topic is by achievements (achievement for completing some milestone topic).

The progress can also be shared with parents, teachers, or friends.

# Visuals

|                                                             Room sketch                                                              |                                                             Library sketch                                                              |                                                             Room model                                                              |
| :----------------------------------------------------------------------------------------------------------------------------------: | :-------------------------------------------------------------------------------------------------------------------------------------: | :---------------------------------------------------------------------------------------------------------------------------------: |
| ![Room sketch](https://github.com/EbrithilNogare/TheSecurityGuideToTheInternet/assets/22661032/d8129fcc-909d-4d25-ae9a-3fd63eaaf3b9) | ![Library sketch](https://github.com/EbrithilNogare/TheSecurityGuideToTheInternet/assets/22661032/02adf740-7298-475c-b5e4-5a2cf1d12c9b) | ![Room model](https://github.com/EbrithilNogare/TheSecurityGuideToTheInternet/assets/22661032/d888591d-13f1-42c9-97fd-e1826a51dccf) |

|                                                             Zoom to phone                                                              |                                                             Zoom to network                                                              |                                                             Zoom to monitor                                                              |
| :------------------------------------------------------------------------------------------------------------------------------------: | :--------------------------------------------------------------------------------------------------------------------------------------: | :--------------------------------------------------------------------------------------------------------------------------------------: |
| ![Zoom to phone](https://github.com/EbrithilNogare/TheSecurityGuideToTheInternet/assets/22661032/1cd76b0e-b41d-4147-b543-4e8462b3474c) | ![Zoom to network](https://github.com/EbrithilNogare/TheSecurityGuideToTheInternet/assets/22661032/1750d5a9-6b1b-4168-ae7a-75ac27241881) | ![Zoom to monitor](https://github.com/EbrithilNogare/TheSecurityGuideToTheInternet/assets/22661032/7a58a5b6-5810-435d-b423-6335a927c19d) |

# Sounds

**Music** will be some standard, nondisturbing melody in the background, with a separate volume control.

**Sounds** of players' actions will also have their control and will send the user feedback on his action.
Sound of success, failure, ringing phones, and more.

**Voice** messages would be great. All texts should be recorded as a voice to support audio learners.
However, time will show if it is doable and if there is a budget.

# Fine-tuning

## Playtesting

The targeted audience and adults will test both Alpha and Beta versions.
Alpha testing will only be on a small random sample, and beta testing will be larger and more organized.

The feedback will be evaluated and implemented to ensure fine-tuned gameplay and educational content.

## Accesibility

After playtesting, need accesibility improvements will be applied.  
But by default none of them are planned as: color blind mode, motion sicness preventing, screen readers compatibility or readibility improvements.

## Feedback and bug reporting

The app will have a feedback button to contact developers and report bugs/request features.  
Unity's tool "Crash and Exception Reporting" will report app crashing bugs to the developer.
