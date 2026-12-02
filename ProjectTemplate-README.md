# The title of your game #

## Summary ##

**A paragraph-length pitch for your game.**

## Project Resources

[Web-playable version of your game.](https://itch.io/)  
[Trailor](https://youtube.com)  
[Press Kit](https://dopresskit.com/)  
[Proposal: make your own copy of the linked doc.](https://docs.google.com/document/d/1qwWCpMwKJGOLQ-rRJt8G8zisCa2XHFhv6zSWars0eWM/edit?usp=sharing)  

## Gameplay Explanation ##

**In this section, explain how the game should be played. Treat this as a manual within a game. Explaining the button mappings and the most optimal gameplay strategy is encouraged.**


**Add it here if you did work that should be factored into your grade but does not fit easily into the proscribed roles! Please include links to resources and descriptions of game-related material that does not fit into roles here.**

# External Code, Ideas, and Structure #

If your project contains code that: 1) your team did not write, and 2) does not fit cleanly into a role, please document it in this section. Please include the author of the code, where to find the code, and note which scripts, folders, or other files that comprise the external contribution. Additionally, include the license for the external code that permits you to use it. You do not need to include the license for code provided by the instruction team.

If you used tutorials or other intellectual guidance to create aspects of your project, include reference to that information as well.

# Team Member Contributions

This section be repeated once for each team member. Each team member should provide their name and GitHub user information.

The general structure is 
```
## Team Member 1
### Main Role
    Brief explanation of the role and the scope of work.
### Sub-Role
    Brief explanation of the sub-role and the scope of work.
### Contributions outside of roles.
    Documentation for contributions to the project outside of the main and sub roles.
### Joint contributions.
    What did you do that was genuinely developed in a group fashion.

###Claim 1 [Area] [Level]
    See the template below.
###Claim 1 [Area] [Level]
    See the template below.
... 

Team Member 2
  ...
...
```



# Template for Claims

The purpose of a competency claim is to demonstrate what you
know and what you are able to do as a gameplay programmer. 
The work you did, your reasoning about that work, and the
process by which you arrived at your implementation are all
of interest to the instruction team.

A good claim is grounded in the work you did over the course
of the project. Make liberal use of the history of your
repository. Links to earlier versions of your code, changes
between versions, discussions with your teammates, and the
resolution of issues are particularly useful. Don't make us
hunt through your repository to find evidence of your work.

You may use the same game system as the basis for multiple
competency claims as long as each claim demonstrates a
distinct competency.

The questions are meant to guide your writing; you do not need
to answer each one individually. Not all questions will be
relevant to all claims.

Be concise sand provide few well-explained technical decisions with
good supporting evidence.

```
### Competency Claim: [Name of Competency] [Level]

**Name:**  
**GitHub Username:**  
**Competency:**  
**Relevant Game System(s):**  

#### Claim

What competency are you claiming? Briefly describe the work you
did on the game that demonstrates this competency. Be specific
about what you are claiming to know and be able to do.

#### Technical Approach

Describe the problem you were trying to solve and how you went
about solving it.

- What were the gameplay and technical considerations?
- What techniques, algorithms, data structures, or software
  design patterns did you make use of?
- Why did you choose this approach? What other approaches did
  you consider?
- How does your work fit into the other systems of the game?

Include links to the relevant portions of the codebase as part
of your explanation. Use links to specific lines of code,
functions, scenes, and resources where appropriate.

#### Development and Iteration

Describe the evolution of your work over the course of the
project. The final implementation is only part of what we are
interested in here. How did you arrive at it?

Some things worth discussing:

- Your initial approach to the problem.
- Problems you encountered and how you went about solving them.
- Changes to your implementation and the reasoning behind them.
- Approaches that did not work out.
- Changes made as a result of playtesting or feedback from
  your teammates.
- Refactoring and integration with other game systems.

Make liberal use of links to commits, comparisons between
commits, pull requests, issues, prototypes, and other artifacts
of your development process. Explain what is of interest in
each of the things you link to.

#### Testing and Evaluation

How do you know your implementation works? Does it accomplish
what you wanted it to from both a technical and a game design
perspective?

Include evidence of testing, debugging, and/or playtesting.
Discuss any interesting edge cases, shortcomings of your
implementation, or problems that remain unsolved.

### Your Contribution

Be clear about what work was yours, particularly when working
on a system with other members of your team.

Identify any significant use of existing code, engine
functionality, third-party libraries, tutorials, or generative
AI. What did you make use of and what did you have to figure
out or implement yourself?

#### Supporting Evidence

Include any additional evidence that would be useful in
assessing your claim that has not already been linked above.

- [Link] - Description of what this demonstrates.
- [Link] - Description of what this demonstrates.
- [Link] - Description of what this demonstrates.
```


# Example Claims

## Competency Claim: Design Patterns Developed

### Claim

I am claiming Developed in Design Patterns for my use of the
Command pattern in our player combat system. I adapted the
pattern from our first exercise to handle attacks that can
be initiated by either player input or enemy AI.

### Technical Approach

Initially, our player controller handled movement, input,
and attacks. As we started implementing different weapons,
the player controller became difficult to work with. Adding
a weapon meant adding more conditionals to the input handling
code.

I made use of the Command pattern from Exercise 1 to separate
the request for an attack from its execution. Each weapon
provides its own attack command, which is executed by the
character's combat controller.

- [AttackCommand](scripts/combat/attack_command.gd)
- [MeleeAttackCommand](scripts/combat/melee_attack_command.gd)
- [RangedAttackCommand](scripts/combat/ranged_attack_command.gd)
- [CombatController](scripts/combat/combat_controller.gd)

This allowed our AI programmer to use the same attack
commands for enemies without having to make separate
implementations of the attacks.

### Development and Iteration

My [original player controller](LINK_TO_COMMIT) handled
attacks directly. This worked fine when we only had a sword,
but became cumbersome when we added the bow.

In my [first implementation of the Command pattern](LINK_TO_COMMIT),
I created a separate command for each attack. I initially
put the cooldown logic in each command.

During integration with the enemy AI, we found that enemies
could get around the cooldown by creating new instances of
the commands. I discussed this with our AI programmer in
[this issue](LINK_TO_ISSUE).

I moved the cooldown logic into the combat controller.
This also meant that we no longer needed to implement
cooldown behavior separately for each weapon.

The changes can be seen in
[this comparison](LINK_TO_COMMIT_COMPARISON).

### Testing and Evaluation

I created a [combat testing scene](tests/combat_test.tscn)
with a player and an enemy using the same sword and bow
commands.

I tested the following:

- Attacking repeatedly during a cooldown.
- Switching weapons during a cooldown.
- Executing attacks from both player input and enemy AI.

Both characters now respect the attack cooldown regardless
of how the command is initiated.

One limitation is that the combat controller assumes that
a character can only execute one attack at a time. This
would need to change if we wanted to support combinations
of simultaneous attacks.

### Your Contribution

I wrote the command classes and combat controller. Our AI
programmer implemented the enemy's decision-making logic and
helped identify the cooldown problem.

My implementation was based on the Command pattern from
Exercise 1. I also used the Godot documentation to figure
out how to pass references to the characters executing
the commands.

I did not use generative AI for this implementation.

### Supporting Evidence

- [Initial combat implementation](LINK_TO_COMMIT)
- [Combat refactoring pull request](LINK_TO_PULL_REQUEST)
- [Cooldown bug and discussion](LINK_TO_ISSUE)
- [Combat testing scene demonstration](LINK_TO_VIDEO)

## Competency Claim: Design Patterns Mastered

### Claim

I am claiming Mastered in Design Patterns for the design
and implementation of our action execution system. I used
a variation of the Command pattern to support player actions,
enemy actions, interrupted attacks, and the recording and
playback of combat encounters.

One of the more interesting parts of this work was figuring
out what should and should not be represented as a command.

### Technical Approach

Our game is a tactical RPG in which characters can interrupt
one another's actions. We also wanted to give the player the
ability to replay the previous combat encounter.

I identified three requirements that affected the architecture:

- Player input and AI should use the same means of requesting
  an action.
- An action can be interrupted before its effects take place.
- Actions need to be recorded and replayed without depending
  on the original input or AI decisions.

I considered implementing actions using signals, having
each character manage its own action execution, and using
a centralized command execution system.

Signals were useful for communicating the results of
actions, but did not give me a particularly good means of
representing pending actions or maintaining their execution
order. Giving each character its own execution system made
it difficult to resolve interactions between characters.

I settled on a shared action scheduler that operates on
commands containing the data needed to request an action.

- [ActionCommand](scripts/actions/action_command.gd)
- [ActionScheduler](scripts/actions/action_scheduler.gd)
- [CombatState](scripts/combat/combat_state.gd)

Commands do not directly play animations, produce sound,
or manipulate the UI. These systems respond to events
produced by the action scheduler. This separation was
important for being able to test the combat logic without
running the entire game.

The [architecture diagram](docs/action_architecture.png)
shows the relationship between these systems.

### Development and Iteration

My [initial prototype](LINK_TO_COMMIT) represented each
action as a command with execute() and undo() functions.
I had originally planned to implement replay by maintaining
a history of these commands.

This turned out to be a poor fit for our combat system.
Undoing an attack also meant undoing its consequences,
which could include status effects, changes to initiative,
and actions triggered by other characters. Individual
commands ended up needing to know too much about the
other systems.

I documented the problem and proposed an alternative in
[this issue](LINK_TO_ISSUE).

In the [second iteration](LINK_TO_PULL_REQUEST), I removed
undo() and implemented replay by recording action requests
and reconstructing the encounter from its initial state.
I also separated the data describing an action from the
runtime object responsible for executing it.

This introduced another problem. Replaying an encounter
did not always produce the same outcome because combat,
AI, and particle effects were drawing from the same random
number generator.

I made a [small test case](LINK_TO_TEST_COMMIT) that
reproduced the problem and used it to verify my fix. Combat
now has its own seeded random number generator. The seed
and the initial combat state are stored with the action
history.

The final significant change was the introduction of
explicit action states (pending, executing, completed,
and cancelled). Before this change, interrupted actions
sometimes applied damage after they had been cancelled.

- [Interrupted action bug](LINK_TO_ISSUE)
- [Action lifecycle implementation](LINK_TO_PULL_REQUEST)
- [Comparison of initial and final architecture](LINK_TO_COMPARE)

### Testing and Evaluation

I wrote a set of [automated tests](tests/test_action_scheduler.gd)
that exercise the action scheduler independently of the
characters, animations, and UI.

Some of the more useful test cases were:

- Cancelling an attack before its damage is applied.
- Cancelling an action that has already completed.
- Resolving two actions scheduled for the same turn.
- Removing a character that has pending actions.
- Replaying an encounter involving randomized damage
  and status effects.

I also wrote a [replay verification tool](tools/verify_replay.gd)
that compares the combat state after each action in an
original encounter and its replay.

I ran the tool on 100 simulated encounters using different
random seeds. All 100 produced matching combat states after
each action. The [results and instructions for reproducing
them](docs/testing/replay_results.md) are in the repository.

One consequence of the architecture is that commands are
now fairly inexpensive to record, but replaying a long
encounter requires executing all of the preceding actions.
If we were to support jumping to arbitrary points in a
replay, I would investigate periodically storing snapshots
of the combat state.

The replay system also assumes that the game's combat rules
have not changed since the encounter was recorded.

### Your Contribution

I designed the architecture and implemented the command
representation, action scheduler, recording and playback,
and automated tests.

Our AI programmer integrated the enemy decision-making
system with the scheduler. Our technical artist implemented
animation responses to the events emitted by the scheduler.

I reviewed their integration work and made several changes
to the scheduler's interface as a result of
[our discussions](LINK_TO_PULL_REQUEST_DISCUSSION).

I drew from the Command pattern discussed in class and
the chapter in Game Programming Patterns. I used an LLM
to help identify potential edge cases in the action
scheduler. I reviewed these suggestions, selected the
ones applicable to our implementation, and wrote and ran
the corresponding tests myself.

### Supporting Evidence

- [Original architecture proposal](LINK_TO_ISSUE)
- [First implementation](LINK_TO_COMMIT)
- [Action scheduler refactoring](LINK_TO_PULL_REQUEST)
- [Discussion of action ordering and cancellation](LINK_TO_ISSUE)
- [Automated tests](tests/test_action_scheduler.gd)
- [Reproducible replay evaluation](docs/testing/replay_results.md)
- [Final combat system demonstration](LINK_TO_VIDEO)
