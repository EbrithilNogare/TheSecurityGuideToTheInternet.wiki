# Marketing

| Delivery date       | 07/2025                                                                                                 |
| :------------------ | :------------------------------------------------------------------------------------------------------ |
| Genre               | Educational hypercasual                                                                                 |
| Audience            | Kids at secondary school (years 12-15)                                                                  |
| Similar titles      | Interland <br/> Datova Lhota                                                                            |
| Setting             | Real-world indoor spaces with computer and mobile phone                                                 |
| Technology          | Engine: Unity v2022.3.9f1                                                                               |
| Supported platforms | x64: Windows <br/> WebGL: Android, iPhone, MacOS, Windows, Linux <br/> Phones: Android and maybe iPhone |

### Concept

The Security Guide To The Internet is an educational game split into 4 categories, each teaching kids about some cyber security topic.

| Topic   | Subtopics                                                          |
| :------ | :----------------------------------------------------------------- |
| Malware | Virus, Antivirus, Firewall, Software updates, Data backup          |
| Privacy | Stealing credentials, Phishing, Identity theft, Social engineering |
| Phone   | Permission to take photos, contacts, etc                           |
| Access  | Weak passwords, Cookies, Two-factor Authentication                 |

### Uniqueness

There are not many games that teach security, and they often use standard gameplay mechanics that have nothing in common with the subject.  
This game will have mechanics that simulate real security workflow.

# User interface

| ![image](https://github.com/EbrithilNogare/TheSecurityGuideToTheInternet/assets/22661032/f4ee8643-80c6-42dd-b6ed-ee6e805a010a) | ![image](https://github.com/EbrithilNogare/TheSecurityGuideToTheInternet/assets/22661032/8af297f4-78e4-447e-9ad5-8f9aac90a9b8) |
| :----------------------------------------------------------------------------------------------------------------------------: | :----------------------------------------------------------------------------------------------------------------------------: |
|                                                           Main menu                                                            |                                                           Ingame UI                                                            |

### Settings

- Audio settings
- Remove progress
- Show history, export history, or send history

# Gameplay

## Story & background

The player gets into position, where he meets Billy Rain (brain in a jar), who explains to him that he can travel in time and that he needs the player's help to save people from being cyber-harmed.

The player will take missions to save some person and because the Billy knows future and knows what happens, we know about which thread we are fighting.

So the player will need to take some actions/tasks to prevent that scenario from happening.

## Levels

- Multiple levels (around 20)
- Every level adds one gameplay mechanic
- When a mechanic is introduced a large amount of text and information will show about that thread topic/solution.
  The second encounter with the mechanic will be faster as no information is given and only a solution is needed to apply.
- Known mechanics will randomly pop in some levels to remind self to the player.

## Game loop

To complete a level, the player must complete tasks given (they may be revealed or hidden).

Tasks will be about solving some security issues.

The task will be 1 minigame 3 actions and 1 optional thing.  
The minigame should last for 30 seconds.  
The action should be done in 10 seconds.

For completing all tasks will player gets 3 stars out of 3.

![Game flow](https://github.com/EbrithilNogare/TheSecurityGuideToTheInternet/assets/22661032/bf41e73b-6a54-4448-af0c-a533ad8345b9)

## Minigames

To introduce some security topics text information is given, for some even animation and for some even minigame to solve and to try it.

### Antivirus emulator
The player gets a set of some files, with an extension, and in the role of antivirus he needs to decide, if the file is safe to use, or not.  
Some files are easy to decide as `.txt`, `.png`, or `.mp3`. But some as `.exe` or `.pdf` need to be put into the emulator, to get proper results.  
If the result from the emulator says it is a virus, then the file needs to be moved into quarantine, in another case it is allowed by dragging it into a safe space.

![image](https://github.com/EbrithilNogare/TheSecurityGuideToTheInternet/assets/22661032/cf0fe4a8-dc89-41df-9c48-b2bc03b54bd4)

### Virus footsteps

The player will have to compare the "footprints" of programs with the footprints of viruses to decide about the virus even faster.

## Tasks

Tasks have steps to complete and hazards when not applied.

Some tasks can pop up as disruption (eg. phone ringing).

Some tasks are optional and the player gets more points/money when completed.

| Task                         | Solution                                                                       | Hazard                                 | Mechanic | Type       |
| :--------------------------- | :----------------------------------------------------------------------------- | :------------------------------------- | :------- | :--------- |
| Antivirus is missing         | Download and install                                                           | Virus is free to spread                | Action   | Main       |
| Firewall                     | Do not turn it off while fulfilling another task |                                        | Minigame | Main       |
| Software Update + BIOS       | "Windows" update                                                               |                                        | Action   | Optional   |
| Backup data                  | set online / offline backup service                                            | data are removed and can't be restored | Action   | Optional   |
| Dangerous apps in PC         | Open folder and remove potential hazards                                       | User opens virus                       | Minigame | Main       |
| Fake Game                    | Find valid installation of game                                                                              |Game from unknown source may be virus                                         | Action   | Main       |
| Free stuff webpage           | Explain there is no free stuff out there                                                                              |                                        | Action   | Optional   |
| Page that steals credentials | Verify website's URL                                                                              |                                        | Action   | Main       |
| Fake page                    | Dont open the link that comes (or do if it is valid)                                |                                        | Action   | Additional |
| Identity theft               | Report to the police my fake clone on social page                                                                              |                                        | Action   | Additional |
| Social engineering           | Response the call and decide if it is valid (requesting password or birth date)  |                                        | Action   | Additional |
| Sharing credentials          | Just do not share them. Resolve problem else how                                                                              |                                        | Action   | Additional |
| Digital footprint            | Do not send private photos and other sets to friends only                                                                              |                                        | Action   | Main       |
| Malicious wifi               | Disconnect from unprotected wifi or use VPN                                     |                                        | Action   | Main       |
| Lock PC                      | When finishing lock pc                                                         | In public place somebody can take over | Action   | Main       |
| Phone permissions            | Select valid permissions for new app                                          |                                        | Minigame | Main       |
| Phone antivirus              | Precautions and tool: Install it when something is not right, or there is a potential issue                                                                            |                                        | Action   | Optional   |
| Strong password              | Change password with a minigame that tests strength and how memorable the password is |                                        | Minigame | Main       |
| Cookies                      | Just introduce them, so there is informed agreement of them on the webpage                                                                            |                                        | Action   | Main        |
| Two-Factor auth              | Setup 2 fact via mobile phone app                                              |                                        | Action   | Optional   |

## In-game currency

To motivate the players to continue playing new levels and improve their star count in already played levels, they can collect binary currency.

This currency will be based on a binary system, so the label "100" will mean 4 coins.

Binary currency will be used to purchase cosmetics for the player, Billy, computer, or room.

## Completionist

Players' progress is measured by levels completed (at least 3 stars), proficiency is measured by stars (5 is best), and overall knowledge of the topic is by achievements (achievement for completing some milestone topic).

# Visuals

|                                                          Room sketch                                                           |                                                         Library sketch                                                         |                                                           Room model                                                           |
| :----------------------------------------------------------------------------------------------------------------------------: | :----------------------------------------------------------------------------------------------------------------------------: | :----------------------------------------------------------------------------------------------------------------------------: |
| ![image](https://github.com/EbrithilNogare/TheSecurityGuideToTheInternet/assets/22661032/d8129fcc-909d-4d25-ae9a-3fd63eaaf3b9) | ![image](https://github.com/EbrithilNogare/TheSecurityGuideToTheInternet/assets/22661032/02adf740-7298-475c-b5e4-5a2cf1d12c9b) | ![image](https://github.com/EbrithilNogare/TheSecurityGuideToTheInternet/assets/22661032/d888591d-13f1-42c9-97fd-e1826a51dccf) |

|                                                         Zoom to phone                                                          |                                                        Zoom to network                                                         |                                                        Zoom to monitor                                                         |
| :----------------------------------------------------------------------------------------------------------------------------: | :----------------------------------------------------------------------------------------------------------------------------: | :----------------------------------------------------------------------------------------------------------------------------: |
| ![image](https://github.com/EbrithilNogare/TheSecurityGuideToTheInternet/assets/22661032/1cd76b0e-b41d-4147-b543-4e8462b3474c) | ![image](https://github.com/EbrithilNogare/TheSecurityGuideToTheInternet/assets/22661032/1750d5a9-6b1b-4168-ae7a-75ac27241881) | ![image](https://github.com/EbrithilNogare/TheSecurityGuideToTheInternet/assets/22661032/7a58a5b6-5810-435d-b423-6335a927c19d) |

# Sounds

**Music** on the background will be some standard non disturbing melody, that will have separate volume controll.

**Sounds** of players actions will also have own colume controll and will send user the feedback of his action.
Sound of success, sound of failure, ringing phone and more.

**Voice** messages would be great. Haveing all texts recorded as voice to support audio learners.
But time will show, it is duable and if there is a budget for that.
