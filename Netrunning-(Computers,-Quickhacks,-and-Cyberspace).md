Netrunning is the computer, Quickhack, and Cyberspace systems. A Netrunner uses a Cyberdeck to store executable Quickhacks, download Microprograms, run Macroprograms, and enter Cyberspace through Server Towers found in Netrunner Hideouts and Data Centers.
There are three parts of the system that work together:

**Computers** are used to store data, read files, play games, chat with other computers, and most notably, compile custom Quickhacks.

**Cyberspace** is entered through certain Server Towers found in the world and is where Microprograms and other Netrunner tools can be acquired and used.

**The Cyberdeck** is the Netrunner’s implanted program-launching computer. It stores Quickhacks, a Microprogram library, Macroprograms, Cyberspace inventory data, and provides the RAM needed to run programs.

---

## Getting Started

A basic Netrunner setup requires a **Cyberdeck** installed in the Brain slot.

The Cyberdeck has separate storage for several different kinds of software:

| Storage | Purpose |
|---|---|
| 4 Quickhack slots | Holds compiled Quickhack Shards used against other characters |
| 1 Microprogram Library slot | Holds a Microprogram Development Library shard |
| 10 Macroprogram slots | Holds Macroprograms for use inside Cyberspace |

A Netrunner who intends to enter Cyberspace also needs a **Coaxial Port** installed and a **Link Cable** in hand.

Your Cyberdeck also provides **RAM**. Quickhacks and Macroprograms have RAM costs, so larger or more advanced programs require more available RAM.

---

# Computers

## Building a Computer

The standard computer setup consists of:

1. Place a **Computer Tower**.
2. Place a **Computer directly on top of the Computer Tower**.
3. Supply the Computer with power using the power system configured for your world.
4. Right-click the powered Computer to open its desktop.

The Computer Tower is the machine's storage device. It contains **24 Data Shard slots**, and each slot accepts one Data Shard.

Without connected storage, the Computer cannot access the files required for most of its applications.

A Computer can also be connected to a Server Tower when positioned as part of the Server Tower setup. Server-connected Computers can use the larger server infrastructure, although compiling Quickhacks currently uses a normal Computer Tower directly below the Computer.

---

## Computer Towers and Data Shards

Data Shards act as removable storage. Different kinds of Data Shards can hold different kinds of information, including Infologs, Quickhack Shards, Game Shards, and Microprogram Libraries.

For Netrunning, the most important ones are:

| Shard | Purpose |
|---|---|
| **Microprogram Development Library** | Stores Microprograms downloaded from Cyberspace |
| **Quickhack Shard** | Stores one compiled custom Quickhack |
| **Infolog Data Shard** | Stores readable or editable text |

The Computer Tower can hold several shards at once, allowing the Computer to access all of them.

---

## The Computer Desktop

Opening a connected Computer gives access to its desktop and installed applications.

The most important Netrunning application is:

**`ide.exe` — Quickhack IDE**

This is where Microprograms are assembled into executable Quickhacks.

Computers also support other software such as **ChatSpace**, Infolog files, and games. Every Computer receives its own Computer Code, which can be used by networked applications such as ChatSpace to communicate with other registered Computers.

**`server-stats` — Server Statistics**

Computers connected to a Server Tower also have access to the `server-stats` application. This allows a Netrunner to inspect the Cyberspace architecture associated with that Server Tower before attempting to jack in.

Some particularly useful information includes:

| Statistic | Meaning |
|---|---|
| **Defense Level** | An estimated danger rating between 1 and 5 |
| **ICE Program** | The type of AI ICE protecting the server |
| **Active Daemons** | The number of Daemon Anchors associated with the dungeon |

The Defense Level is determined by the number of Daemon Anchors present within the dungeon and the type of ICE protecting it. Servers protected by **BLACK ICE** have the highest Defense Level.

Checking a Server Tower's statistics before jacking in can help you decide which Macroprograms to bring and whether you are sufficiently equipped to explore its Cyberspace.

---

# Microprograms

Microprograms are the building blocks used to create Quickhacks. A Microprogram is **not a complete Quickhack by itself**. Instead, each one represents a single instruction that can be combined with others.

There are three types:

| Type | Meaning |
|---|---|
| **Target** | Chooses what part of the victim's cyberware the following Functions operate on |
| **Function** | Performs an action |
| **Modifier** | Changes how the immediately preceding Function behaves |

Microprogram items use the `.mprog` naming convention.

For example:

`Cyberoptics.mprog`

`Reboot.mprog`

`Silent.mprog`

---

## Downloading Microprograms

Microprograms are acquired in **Cyberspace**. Before attempting to download one, install a **Microprogram Development Library** into the dedicated Microprogram slot of your Cyberdeck. The library can store up to **14 Microprograms**.

When you find a Microprogram in Cyberspace, hold **right-click** with it for approximately 5 seconds. The download will display its progress while the data is copied into your installed library.

Downloading requires:

- You must be in Cyberspace.
- You must have a Cyberdeck.
- The Cyberdeck must contain a Microprogram Development Library.
- The library must have room for the new Microprogram.
- The library cannot already contain that Microprogram.

Once downloaded, the Microprogram becomes part of that library.

To use the downloaded Microprograms at a Computer, remove the Microprogram Development Library from your Cyberdeck and place it into the Computer Tower.

---

# Building Quickhacks

## Preparing the Computer

To compile a Quickhack, the Computer Tower needs two things:

**A Microprogram Development Library** containing the Microprograms you want to use.

**A Quickhack Shard** that will receive the finished program.

Place both in the Computer Tower, open the Computer, and launch **`ide.exe`**. The Quickhack IDE reads the Microprograms available in the connected tower and allows them to be assembled into a program.

---

## How Quickhack Programs Work

A Quickhack is a short linear program made from up to **10 Microprogram nodes**.

The basic pattern is:

`TARGET → FUNCTION → MODIFIER`

For example:

`Cyberoptics → Reboot → Duration+`

means:

> Select the target's Cyberoptics, Reboot them, and increase the duration of that Reboot.

The Target remains selected until another Target is added.

That means:

`Cyberoptics → Ping → Trace → Reboot`

runs all three Functions against the target's Cyberoptics.

You do **not** need to repeat `Cyberoptics` before every Function.

---

## Targets

Targets decide which cyberware a Function attempts to affect.

| Target | RAM | What it selects |
|---|---:|---|
| System All | 4 | All installed cyberware |
| Processor | 2 | Brain and processor systems |
| Cyberoptics | 2 | Optical cyberware |
| Auditory | 2 | Auditory systems |
| Motor Control | 3 | Movement systems, including limbs, muscle and bone |
| Arms | 2 | Left and right arm cyberware |
| Legs | 2 | Left and right leg cyberware |
| Internal Organs | 3 | Internal organs |
| Heart | 2 | Heart and circulatory cyberware |
| Lungs | 2 | Respiratory cyberware |
| Skeleton | 2 | Bone cyberware |
| Dermal | 2 | Skin and dermal cyberware |
| Power System | 2 | Energy-producing or energy-storing cyberware |
| Cyberdeck | 3 | The target's Cyberdeck |
| Neural System | 3 | Brain and muscle-related neural systems |
| Active Cyberware | 3 | Cyberware that is currently active |
| Highest Draw | 3 | The implant currently drawing the most power |
| Random Implant | 1 | One random installed implant |

Some Targets are broad categories, while others are dynamic.

For example, `Highest Draw` does not refer to one fixed implant. It checks the victim when the Quickhack is executed and selects whichever matching implant has the highest energy demand at that moment.

---

## Functions

Functions perform the actual attack or operation.

| Function | RAM | Effect |
|---|---:|---|
| Reboot | 3 | Temporarily shuts down the selected cyberware |
| Overclock | 4 | Forces the target hardware beyond safe operation, damaging it and interfering with input |
| Drain | 3 | Doubles energy consumption of the affected cyberware |
| Spike | 4 | Sends a damaging signal that reduces cyberware integrity |
| Burnout | 5 | Severely damages cyberware and can ignite the target |
| Toggle Off | 2 | Disables matching cyberware that can legitimately be toggled |
| Toggle On | 2 | Enables matching cyberware that can legitimately be toggled |
| Malfunction | 3 | Causes target-dependent hardware faults |
| Loop | 4 | Repeatedly cycles affected cyberware on and off |
| Ping | 2 | Scans and identifies matching installed cyberware |
| Trace | 2 | Returns more detailed information about the selected cyberware |
| Corrupt | 5 | Corrupts affected implants and increases their Humanity penalty |
| Purge | 3 | Removes active Quickhack effects affecting the selected cyberware |
| Desync | 4 | Causes target-dependent synchronization failures |

Many Functions behave differently depending on the Target.

For example, `Desync` against Legs can interfere with movement, while `Desync` against Cyberoptics interferes with vision.

Similarly, `Malfunction` can produce very different failures depending on whether it hits arms, legs, optics, neural systems or a power system.

---

# Modifiers

Modifiers change the Function immediately before them.

This rule is extremely important.

Consider:

`Cyberoptics → Reboot → Trace → Silent`

`Silent` affects **Trace only**.

It does not affect Reboot.

To make both Functions Silent, the program must be:

`Cyberoptics → Reboot → Silent → Trace → Silent`

Multiple Modifiers can be attached to the same Function:

`Arms → Malfunction → Intensity+ → Contagion`

Both `Intensity+` and `Contagion` modify that Malfunction.

| Modifier | RAM | Effect |
|---|---:|---|
| Duration+ | 2 | Increases the duration of the Function |
| Duration++ | 4 | Greatly increases the duration of the Function |
| Intensity+ | 3 | Increases Function strength |
| Efficiency | -2 | Reduces program cost |
| Delay | 1 | Delays Function execution |
| Repeat | 3 | Causes the Function to execute additional times |
| Cascade | 4 | Enables cascading behavior where supported |
| Silent | 2 | Suppresses the normal target-side Quickhack notification |
| Persistent | 4 | Greatly extends eligible runtime effects |
| Randomize | -1 | Applies random-selection behavior where supported |
| Contagion | 4 | Attempts to spread the Function to nearby compatible targets |

`Silent` does not make the effect invisible and does not bypass ICE. A victim hit by a Silent Reboot may still notice that their cyberware suddenly stopped working; they simply do not receive the normal explicit Quickhack notification from that instruction.

`Contagion` spreads the modified Function to nearby viable entities. Each secondary target has an independent chance for the spread to fail, and the same Target is resolved separately against each victim.

---

## Program Rules

A valid Quickhack must establish a Target before using a Function, and it must contain at least one Function.

Modifiers cannot be placed before a Function.

A new Target changes which cyberware later Functions operate on.

A Modifier never carries forward automatically to another Function.

The entire Quickhack can contain at most **10 nodes**, including Targets, Functions and Modifiers.

---

## Example Quickhacks

### Basic Scanner

`System All → Ping`

This scans all compatible cyberware on the target.

### Covert Scanner

`System All → Ping → Silent`

This performs the same scan without sending the normal Quickhack notification to the victim.

### Optical Shutdown

`Cyberoptics → Reboot → Duration++`

This shuts down the target's optical cyberware for an extended period.

### Power Attack

`Power System → Drain → Persistent`

This causes the victim's cyberware power system to consume energy at an increased rate for a much longer period.

### Spreading Arm Malfunction

`Arms → Malfunction → Intensity+ → Contagion`

This causes an intensified arm malfunction and attempts to spread the same modified Function to nearby compatible targets.

### Multi-System Program

`Cyberoptics → Reboot → Silent → Arms → Malfunction → Intensity+`

This silently Reboots the target's optics, then changes Target to the arms and applies an intensified Malfunction.

---

# RAM Cost

Every Microprogram has a RAM value. The RAM cost of a compiled Quickhack is the total cost of all nodes in the program.

For example:

`Cyberoptics (2) → Reboot (3) → Duration+ (2)`

has a total cost of **7 RAM**. 

Negative-cost Modifiers such as Efficiency can reduce the total cost. A program's final RAM cost cannot fall below zero. Your available Cyberdeck RAM limits how much software you can execute. RAM regenerates according to your RAM Regeneration attribute, which can be modified by some implants.

---

# Compiling the Quickhack

Once the program is assembled, enter an executable name at the top of the IDE. The program name is stored on the Quickhack Shard and appears as an executable, such as:

`Blindside.exe`

Select the Quickhack Shard you want to write to and press **COMPILE**.

The IDE validates that:

- The program is structurally valid.
- It does not exceed 10 nodes.
- Every selected Microprogram actually exists in one of the Microprogram libraries installed in the Computer Tower.
- A writable Quickhack Shard is installed.

Once compiled, the Quickhack Shard stores the complete program, its name and its calculated RAM cost. You can then remove the Quickhack Shard from the Computer Tower and install it in one of the Cyberdeck's four Quickhack slots.

---

# Using Quickhacks

Install the compiled Quickhack Shard into one of your Cyberdeck's **four Quickhack slots**. To attack a target, aim at a valid living entity and open the Cyberdeck Quickhack interface using your configured Quickhack control.

The Quickhack wheel displays the programs currently installed in your Cyberdeck. Select the program you want to execute while aiming at the intended target.

The target must have a cyberware interface that the program can operate on. You cannot Quickhack yourself. When executed, the Quickhack resolves each Target at runtime and runs its Functions in order. Keep in mind that a victim with an **ICE Defense Protocol** installed may negate the Quickhack (75% chance).

Successful informational Functions such as Ping and Trace can return information directly to the Netrunner, while offensive Functions alter the victim's cyberware. 

Quickhacks also have a 10 second casting cooldown, so programs cannot simply be spammed continuously.

---

# ICE

ICE (Intrusion Countermeasures Electronics) is defensive hardware and software designed to interfere with hostile Quickhacks.

When a target's ICE successfully blocks an incoming Quickhack, the attack is stopped before its program executes. The `Silent` Modifier does not bypass ICE.

Within Cyberspace, ICE takes the form of powerful hostile AIs responsible for detecting and eliminating intruders within their respective Server Towers. Each AI has its own methods of defending its Cyberspace, and can interfere with a Netrunner long before they reach the AI's physical location within the dungeon.

Cyberspace also contains dedicated anti-ICE tools such as the **ICEbreaker Macroprogram** for dealing with AI ICE. 

---

# ICE Upgrades

The **ICE Defense Protocol** is a Brain implant that provides protection against incoming Quickhacks. By default, the ICE Defense Protocol has a **75% chance** to intercept an incoming Quickhack, consuming **15 Energy** per interception attempt.

However, Netrunners capable of defeating the AIs protecting Cyberspace dungeons can acquire specialized software capable of altering the behavior of their own ICE Defense Protocol.

These upgrades are known as **ICE Module Installers**.

Each ICE Module Installer contains a portion of the defensive software belonging to the AI from which it was acquired. Installing one of these modules allows a Netrunner to incorporate that software into their own cyberware, providing unique methods of defending against hostile Quickhacks.

Some ICE Modules prioritize interception reliability, while others sacrifice much of their interception chance in exchange for particularly debilitating consequences for the attacking Netrunner.

---

## Acquiring ICE Modules

Each AI has a **25% chance** to drop its corresponding ICE Module Installer upon death. This chance is unaffected by Looting.

| AI | Item | Drop Chance |
|---|---|---:|
| **S810** | Red ICE Module Installer | 25% |
| **WYRM** | Orange ICE Module Installer | 25% |
| **K1NG** | Yellow ICE Module Installer | 25% |
| **ZBMB** | Green ICE Module Installer | 25% |
| **SRPHM** | Blue ICE Module Installer | 25% |
| **SPDR** | Purple ICE Module Installer | 25% |
| **WTHR** | Black ICE Module Installer | 25% |

Since an AI's Daemon Anchor can produce additional instances of that AI, it is possible to repeatedly fight the same AI in an attempt to acquire its ICE Module Installer.

Keep this in mind before destroying an AI's Daemon Anchor, as doing so will prevent you from acquiring additional modules from that particular dungeon once the remaining AI has been killed.

If you are searching for a particular ICE Module, the `server-stats` application on a Computer connected to a Server Tower can be used to identify which AI protects that server before jacking in.

---

## Installing ICE Modules

ICE Module Installers are Cyberspace items and must be downloaded while inside Cyberspace.

To install an ICE Module:

1. Install an **ICE Defense Protocol** in your Brain slot.
2. Enter Cyberspace.
3. Acquire the desired ICE Module Installer.
4. Hold the ICE Module Installer in your hand.
5. Hold **right-click** for approximately 2 seconds until the download completes.

The download will display its progress while the software is copied directly into your installed ICE Defense Protocol.

If you attempt to download an ICE Module without an ICE Defense Protocol installed, you will receive the following message:

> No ICE Defense Protocol Detected

A Microprogram Development Library is not required to download an ICE Module.

Once successfully downloaded, the ICE Module Installer is consumed and the upgrade becomes part of the ICE Defense Protocol itself. The installed module and its effects can be viewed through the implant's tooltip.

An ICE Defense Protocol can only contain **one ICE Module at a time**. Downloading a different ICE Module will permanently overwrite the previously installed module. Attempting to install a module that is already installed will not consume the installer.

Installed ICE Modules remain associated with the individual implant, even when it is surgically removed and subsequently reinstalled.

---

## ICE Module Types

There are currently seven different ICE Modules available.

| ICE Module | Interception Chance | Special Effect |
|---|---:|---|
| **Default ICE** | 75% | No additional effects |
| **RED ICE** | 60% | Successful interceptions increase interception chance to 100% for 3 minutes |
| **ORANGE ICE** | 60% | Failed interceptions hide you from the attacker's Cyberdeck for 2 minutes |
| **YELLOW ICE** | 25% | Successful interceptions reduce the attacker's Humanity by 75% for 30 seconds |
| **GREEN ICE** | 50% | Successful interceptions ignite the attacker and return their Quickhack to them |
| **BLUE ICE** | 50% | Failed interceptions highlight the attacker for 90 seconds |
| **PURPLE ICE** | 15% | Failed interceptions double the attacker's RAM cost and inflict Slowness for 30 seconds |
| **BLACK ICE** | 80% | Successful interceptions inflict Synapse Burnout on the attacker for 3 minutes |

Each module replaces the original 75% interception chance of the ICE Defense Protocol with its own interception chance. These percentages are **not additive**.

All ICE Modules retain the original Energy requirement of the ICE Defense Protocol.

An ICE Module can have one of two conditions for activating its special effect:

**Successful Interception**  
The incoming Quickhack is blocked before its program executes, and the ICE Module's additional effect is activated.

**Failed Interception**  
The incoming Quickhack is allowed to execute, but the ICE Module's additional effect is activated in response to the failed interception.

An ICE Defense Protocol that lacks sufficient Energy to attempt an interception, or has been temporarily disabled, cannot activate either of these effects.

---

## RED ICE — The Learning ICE

**Acquired from:** S810  
**Interception Chance:** 60%

RED ICE is capable of learning from successfully intercepted Quickhacks and temporarily improving its ability to defend against subsequent attacks.

Upon successfully intercepting an incoming Quickhack, RED ICE increases its interception chance to **100% for 3 minutes**.

During this period, every incoming Quickhack will be intercepted, provided the ICE Defense Protocol has sufficient Energy to continue operating and has not been disabled.

Successfully intercepting additional Quickhacks during this period will not reset the timer. Once the 3 minutes have elapsed, RED ICE returns to its original 60% interception chance until another successful interception occurs.

RED ICE is particularly effective against multiple hostile Netrunners or opponents who rely heavily on repeated Quickhack attacks.

---

## ORANGE ICE — The Hiding ICE

**Acquired from:** WYRM  
**Interception Chance:** 60%

ORANGE ICE is designed to conceal the user's cyberware from hostile Cyberdecks following a successful intrusion.

Upon failing to intercept an incoming Quickhack, ORANGE ICE renders the user invisible to the attacking Netrunner's Cyberdeck for **2 minutes**.

The original Quickhack will still execute, but the attacker will be unable to target the user with additional Quickhacks for the duration of the effect.

This concealment applies individually to each attacker. Other Netrunners will still be capable of targeting you unless their own Quickhacks trigger ORANGE ICE.

ORANGE ICE does not provide physical invisibility. The attacker can still see you and engage you through conventional means.

---

## YELLOW ICE — The Madness ICE

**Acquired from:** K1NG  
**Interception Chance:** 25%

YELLOW ICE retaliates against hostile Netrunners by temporarily interfering with their Humanity.

Upon successfully intercepting an incoming Quickhack, YELLOW ICE reduces the attacker's current Humanity by **75% for 30 seconds**.

For example, an attacking Netrunner with 80 Humanity will temporarily be reduced to 20 Humanity.

This can have particularly severe consequences for heavily augmented Netrunners who are already operating with low Humanity, potentially pushing them into Cyberware Rejection or Cyberpsychosis.

Once the effect expires, the temporary Humanity reduction is removed.

---

## GREEN ICE — The Return to Sender ICE

**Acquired from:** ZBMB  
**Interception Chance:** 50%

GREEN ICE is capable of returning an intercepted Quickhack to the Netrunner who originally executed it.

Upon successfully intercepting an incoming Quickhack, GREEN ICE performs two actions:

- Sets the attacking Netrunner on fire for **20 seconds**.
- Executes the intercepted Quickhack against its original caster.

For example, a Netrunner attempting to execute:

`Cyberoptics → Reboot → Duration++`

against a target equipped with GREEN ICE may instead find their own Cyberoptics Rebooted for an extended period of time.

The reflected Quickhack retains its original Targets, Functions and Modifiers. Its effectiveness will therefore depend on the cyberware installed within the original attacker.

Reflected Quickhacks cannot be repeatedly reflected between two users equipped with GREEN ICE.

---

## BLUE ICE — The Discovery ICE

**Acquired from:** SRPHM  
**Interception Chance:** 50%

BLUE ICE is designed to identify hostile Netrunners who successfully penetrate the user's defenses.

Upon failing to intercept an incoming Quickhack, BLUE ICE applies the **Glowing** effect to the attacker for **1 minute and 30 seconds**.

The incoming Quickhack will still execute, but the attacking Netrunner's location will be revealed through a visible outline, even when standing behind solid blocks.

BLUE ICE is particularly useful for identifying concealed Netrunners attempting to attack from a distance.

---

## PURPLE ICE — The Inefficiency ICE

**Acquired from:** SPDR  
**Interception Chance:** 15%

PURPLE ICE has the lowest interception chance of any available ICE Module. Its primary purpose is to make successfully Quickhacking the user considerably more expensive.

Upon failing to intercept an incoming Quickhack, PURPLE ICE performs two actions:

- Doubles the RAM cost of the incoming Quickhack.
- Applies **Slowness** to the attacker for **30 seconds**.

If the doubled RAM cost exceeds the amount of RAM available to the attacker, PURPLE ICE will instead drain all of their remaining RAM.

For example:

| Original Quickhack Cost | Available RAM Before Casting | Total RAM Consumed | Remaining RAM |
|---|---:|---:|---:|
| 4 RAM | 20 RAM | 8 RAM | 12 RAM |
| 7 RAM | 20 RAM | 14 RAM | 6 RAM |
| 12 RAM | 20 RAM | 20 RAM | 0 RAM |
| 18 RAM | 20 RAM | 20 RAM | 0 RAM |

The original Quickhack will still execute, even if the additional RAM cost completely depletes the attacker's Cyberdeck.

PURPLE ICE is particularly effective against Netrunners who rely on expensive, heavily modified Quickhacks.

---

## BLACK ICE — The Lethal ICE

**Acquired from:** WTHR  
**Interception Chance:** 80%

BLACK ICE is the most aggressive form of ICE available to Netrunners and has the highest base interception chance of any ICE Module.

Upon successfully intercepting an incoming Quickhack, BLACK ICE immediately inflicts **Synapse Burnout** on the attacking Netrunner for **3 minutes**.

Synapse Burnout has several consequences for an attacking Netrunner:

- Immediately depletes all available Cyberdeck RAM.
- Prevents RAM regeneration for the duration of the effect.
- Prevents the execution of Quickhacks.
- Prevents the attacker from jacking into Cyberspace.
- Severely reduces movement speed, attack speed and mining speed.

A Netrunner whose Quickhack is intercepted by BLACK ICE can therefore find themselves almost completely defenseless against further attacks.

BLACK ICE is exclusively acquired from **WTHR**, the AI responsible for protecting the most dangerous Cyberspace dungeons.

---

## ICE Upgrades and ICE Detection

ICE Modules installed within an ICE Defense Protocol are personal defensive upgrades intended to protect the user against incoming Quickhacks.

Installing an ICE Module does not grant immunity to the corresponding AI, reduce ICE Detection or prevent the AI's detection-based attacks within Cyberspace.

For example, a Netrunner equipped with BLACK ICE will still be vulnerable to WTHR's sweeping lasers upon reaching 100% ICE Detection within a dungeon protected by BLACK ICE.

Similarly, disabling a Server Tower's ICE will have no effect on any ICE Modules previously acquired from that server and installed within a Netrunner's cyberware.

---

# Cyberspace

Cyberspace is a separate digital environment accessed through Server Towers. It uses a different inventory from meatspace and is home to software, digital combat tools, Microprograms and Macroprogram mechanics.

Each provisioned Server Tower has its own **Cyberspace dungeon**, consisting of a series of interconnected rooms containing hostile programs, Digital Gates, Data Caches, Code Fragments and Daemon Anchors.

At the end of each dungeon is a powerful **AI** responsible for the server's ICE. The type of AI protecting a server determines the consequences of being detected while exploring it.

Cyberspace dungeons are persistent. Returning to the same Server Tower allows you to continue exploring its existing architecture, including any changes made during previous expeditions. Multiple Netrunners connected to the same Server Tower can explore the same dungeon together.

---

# Finding a Cyberspace Access Point

Cyberspace is accessed through **Server Towers found in Netrunner Hideouts and Data Centers**. These world-generated Server Towers are provisioned with Cyberspace architecture.

A Server Tower that you simply construct yourself is not necessarily a valid Cyberspace server. Jack-in requires a **provisioned** Server Tower. The tower must also be operational and must be powered.

---

## Powering Server Towers

When FE power is enabled in the mod configuration, Server Towers require a continuous supply of energy to remain operational (otherwise, by default, it requires a redstone signal). A Server Tower is intended to represent a large rack of active server hardware, so it consumes substantially more energy than a normal Computer.

A Server Tower requires **2,000 FE/t** to remain powered. This is a continuous requirement. If the tower can no longer supply that amount each tick, it will stop being operational and will eject any players active within it's Cyberspace, at least until sufficient power is restored.

The tower also contains an internal energy buffer of **1,000,000 FE**. This buffer allows the tower to continue running temporarily if external generation is interrupted. At the normal 2,000 FE/t operating cost, a fully charged Server Tower can run for a little over **1 minute** without receiving any additional energy.

The Server Tower can receive up to **20,000 FE/t** from connected energy sources. This means powerful generators or batteries can recharge the tower's internal storage much faster than the tower consumes it.

### Recommended Power Setup

You do not need to build a full-scale power plant at every Server Tower. The intended setup is something portable or relatively small that can provide at least **2,000 FE/t continuously**. Depending on the FE mod you are using, this could mean:

- One moderate-tier generator.
- Several smaller generators working together.
- A sufficiently powerful rechargeable battery or energy cell.
- A compact generator and fuel supply brought specifically for a Netrunning expedition.

A power source that produces exactly 2,000 FE/t can keep the tower running, but it will not significantly recharge the internal buffer while the tower is active. Supplying more than 2,000 FE/t allows the excess power to recharge the internal storage.

Because Server Towers are intended to be explored in remote locations, bringing a reliable portable energy solution is recommended before attempting a longer Cyberspace run. If the tower loses power while you are attempting to jack in, the connection cannot be completed. Losing the required infrastructure while already connected to Cyberspace can also result in an emergency ejection, depending on the circumstances.

---

## Requirements to Jack In

Before attempting to enter Cyberspace, you need:

- An installed **Cyberdeck**.
- An installed **Coaxial Port**.
- A **Link Cable** held in either hand.
- A provisioned and operational Server Tower.
- No active **Synapse Burnout**.
- Sufficient power to both Server Tower and installed cyberware (or you will be forcefully ejected and given the Synapse Burnout effect)

Stand near the Server Tower and look directly at the tower or one of its Server Tower blocks.

Hold **right-click** while holding the Link Cable. The jack-in process takes approximately **10 seconds**. Releasing the control, looking away from the tower or otherwise interrupting the connection cancels the process.

Once the connection reaches 100%, you are transferred into that Server Tower's Cyberspace.

---

# What Happens When You Jack In

Jacking into Cyberspace does **not** physically teleport your meatspace body away. Instead, a defenseless stand-in body is left behind at the Server Tower. That body represents your physical self while your consciousness is in Cyberspace, and can still be attacked or killed. 

Your meatspace inventory is stored with that body, while your separate Cyberspace inventory is loaded from your Cyberdeck. This means the two inventories are deliberately separate:

**Meatspace Inventory**  
Your normal meatspace equipment and items. These remain associated with your body outside.

**Cyberspace Inventory**  
Your digital equipment and other Cyberspace items. This inventory is stored with the Cyberdeck between sessions.

Your stand-in body retains your appearance and cyberware, and remains vulnerable in the physical world. Hostile mobs can target it. Damage dealt to your stand-in body affects you while you are jacked in. Leaving an undefended body in a dangerous location is therefore a serious risk. Always be sure to defend your meatspace body while jacked in.

---

# Exploring Cyberspace

Upon entering Cyberspace, you will find yourself within the dungeon associated with the Server Tower you used to jack in.

Cyberspace dungeons consist of several interconnected rooms of varying sizes and difficulties. Some rooms contain relatively little resistance, while others contain multiple Daemon Anchors capable of producing large numbers of hostile programs simultaneously.

Some of the most important blocks you will encounter include:

| Block | Purpose |
|---|---|
| **Access Node** | Allows a Netrunner to safely jack out of Cyberspace |
| **Digital Gate** | Restricts access to other rooms until successfully breached |
| **Daemon Anchor** | Spawns hostile programs or the AI protecting the dungeon |
| **Data Cache** | Contains downloadable Microprograms and usable Macroprograms |
| **Target Code Fragment** | Drops a Target Microprogram when mined |
| **Function Code Fragment** | Drops a Function Microprogram when mined |
| **Modifier Code Fragment** | Drops a Modifier Microprogram when mined |

The **Data Miner Macroprogram** can be used to mine blocks within Cyberspace, allowing you to collect Code Fragments and destroy Daemon Anchors.

Keep in mind that exploring Cyberspace will gradually attract the attention of the AI protecting it. Even if you manage to avoid every hostile program within a dungeon, simply remaining connected for an extended period of time will increase your ICE Detection.

---

## Data Caches and Code Fragments

**Data Caches** are storage containers found throughout Cyberspace dungeons. They can contain both Microprograms and Macroprograms, making them particularly valuable to Netrunners looking to expand their available software.

**Code Fragments** are crystalline formations found throughout Cyberspace. Breaking a Code Fragment produces a Microprogram associated with that particular type of fragment.

For example, breaking a **Function Code Fragment** can provide a Function such as `Reboot.mprog`, while breaking a **Modifier Code Fragment** can provide a Modifier such as `Silent.mprog`.

Microprograms obtained from either source must still be downloaded into a Microprogram Development Library before they can be used to compile Quickhacks in meatspace.

---

# Digital Gates

Digital Gates separate rooms within Cyberspace dungeons. They cannot be mined normally and must be opened by completing a **Breach Protocol**.

Right-click a Digital Gate to open the Breach Protocol interface.

The interface displays a grid of hexadecimal bytes, along with several possible codes that can be used to breach the gate. Each code has a different length and a corresponding effect on your ICE Detection.

To complete a Breach Protocol:

1. Select a byte from the top row of the grid.
2. Select the next byte from the column containing your previous selection.
3. Select the following byte from the row containing your previous selection.
4. Continue alternating between columns and rows until you have entered one of the displayed codes.

You cannot select the same cell more than once during a Breach Protocol.

The timer begins when you select your first byte. Once started, you have **15 seconds** to complete a valid code. You can take as much time as you need to plan your route before making your first selection.

Successfully entering a code removes the connected Digital Gate blocks, allowing you to proceed into the next room.

---

## Breach Protocol and ICE Detection

The length of the code you choose determines how much attention you attract while breaching a Digital Gate.

| Code Length | ICE Detection |
|---|---:|
| 3 Bytes | +10% |
| 4 Bytes | +5% |
| 5 Bytes | 0% |
| 6 Bytes | -5% |
| Failed Breach | +15% |

Shorter codes are generally easier to complete, but increase your ICE Detection. Longer codes require more careful planning and can allow you to open a gate without attracting any additional attention.

Successfully completing a **6-byte code** actually reduces your ICE Detection by 5%.

Entering a sequence that can no longer complete any of the available codes, or running out of time, will cause the Breach Protocol to fail.

The Breach Protocol interface displays the projected change to your ICE Detection for each available code.

---

# Daemon Anchors

Daemon Anchors are blocks responsible for spawning hostile programs within Cyberspace. They function similarly to Mob Spawners, with several important differences.

Each Daemon Anchor found within a basic room is assigned a randomly selected hostile program. Once assigned, that Daemon Anchor will continue to spawn the same type of program for the remainder of its existence.

Daemon Anchors spawn enemies in **waves**. The number of enemies within each wave depends on the program assigned to the anchor.

Once every program belonging to a wave has been killed, the Daemon Anchor will attempt to spawn another wave immediately.

For example, a Daemon Anchor assigned to Hellhounds will spawn a pack of 3–5 Hellhounds. Killing a single Hellhound will not cause the anchor to replace it. Once the entire pack has been killed, the anchor will spawn another pack.

**Destroying the Daemon Anchor prevents it from producing additional waves.** Any programs already spawned by the anchor must still be dealt with.

Rooms containing multiple Daemon Anchors can become extremely dangerous, particularly when several different types of programs are working together. Destroying the anchors before eliminating every enemy in a room is often advisable.

---

## AI Daemon Anchors

Daemon Anchors found within AI rooms are assigned to the specific AI protecting that dungeon.

Unlike basic program anchors, these anchors can only maintain **one AI at a time**. If the AI is killed while its Daemon Anchor remains intact, the anchor can spawn another instance of that AI.

To permanently eliminate an AI and disable the server's ICE, you must accomplish both of the following:

- Destroy the AI's Daemon Anchor.
- Kill the AI protecting the dungeon.

Destroying the anchor first will prevent the AI from being replaced when killed.

---

# Hostile Programs

Cyberspace contains several types of basic hostile programs designed to interfere with, immobilize or eliminate intruding Netrunners.

Basic programs are considerably weaker than the AIs protecting Cyberspace dungeons individually, although several of them can become extremely dangerous when encountered together.

| Program | Wave Size | Behavior |
|---|---:|---|
| **Hellhound** | 3–5 | Leaps at Netrunners and delivers fiery bites. Immune to fire |
| **Kraken** | 1 | Lunges at Netrunners and grapples them, preventing escape |
| **Skunk** | 3–5 | Releases clouds of RAMDrain before rapidly retreating |
| **Scorpion** | 3–5 | Stings Netrunners, draining health and inflicting Slowness in both Cyberspace and meatspace |
| **Wisp** | 4–7 | Small flying program that zaps Netrunners and places random equipped Macroprograms on cooldown |
| **Raven** | 3–6 | Dive-bombs Netrunners and derezzes randomly selected active Macroprograms |
| **Dragon** | 1 | Flying serpentine program capable of biting Netrunners and breathing a cone of fire |

---

## Hellhound

Hellhounds are fast-moving, aggressive programs that hunt in packs. They are capable of leaping at nearby targets and setting them on fire with their bites.

Hellhounds are immune to fire, making fire-based attacks ineffective against them.

---

## Kraken

Krakens are large, tentacled programs capable of rapidly slithering across the ground and launching themselves at nearby Netrunners.

Upon reaching a target, a Kraken will immediately grapple them. A grappled Netrunner can be held in place or dragged toward other hostile programs.

While grappled, a Netrunner cannot use an Access Node or perform an Emergency Jackout.

**The Kraken must be killed to escape its grasp.**

Krakens have **100 health** and are particularly dangerous when encountered alongside programs capable of dealing significant damage.

---

## Skunk

Skunks are small, fast-moving programs that attempt to approach Netrunners, release a cloud of **RAMDrain**, and retreat.

RAMDrain has two effects:

- Drains **1 RAM per second** from the affected Netrunner.
- Reduces RAM regeneration speed by **50%**.

Skunks deal little direct damage, but can severely interfere with a Netrunner's ability to execute Macroprograms during combat.

---

## Scorpion

Scorpions are small, fast-moving programs that attempt to sting Netrunners before retreating to a safe distance. After successfully landing an attack, a Scorpion will attempt to avoid its target until the target is no longer paying attention to it.

A successful sting drains health and applies Slowness to both the Netrunner and their physical body.

| Location | Slowness Duration |
|---|---:|
| Cyberspace | 1 minute |
| Meatspace | 3 minutes |

The effects of a Scorpion sting can remain a problem even after leaving Cyberspace.

---

## Wisp

Wisps are small flying programs that attempt to maintain their distance from Netrunners between attacks.

A Wisp's zap deals a small amount of damage and places randomly selected equipped Macroprograms on cooldown, temporarily preventing them from being executed.

Their small size and tendency to travel in large groups can make them particularly difficult to eliminate.

---

## Raven

Ravens are aerial programs that patrol Cyberspace before diving toward nearby Netrunners.

Their initial attack can derezz a randomly selected active Macroprogram, prematurely terminating its effects. Ravens will then attempt to peck at their target before preparing another attack.

Any active Macroprogram can be affected, including armor, weapons and defensive utilities.

---

## Dragon

Dragons are flying serpentine programs that patrol Cyberspace rooms.

They are capable of biting nearby Netrunners and breathing a cone of fire at targets from a distance. Their mobility allows them to attack from above and pursue Netrunners across open rooms.

---

# Technomancers in Cyberspace

Netrunners are not the only inhabitants of meatspace capable of accessing Cyberspace.

Technomancers can occasionally jack into a Server Tower's Cyberspace while you are exploring it. A Technomancer entering an occupied dungeon can appear within Cyberspace and attempt to eliminate the Netrunners already connected to it.

Unlike the basic programs found throughout a dungeon, Technomancers are independent intruders and do not originate from Daemon Anchors.

Technomancers killed within Cyberspace have a separate loot table containing digital items, including Microprograms and Macroprograms.

---

# ICE Detection

Each Cyberspace dungeon is protected by an AI responsible for detecting intruders and defending the server.

While exploring a protected dungeon, an **ICE DETECTION** bar appears at the top center of your screen. This bar represents how aware the AI is of your presence within its Cyberspace.

ICE Detection ranges from **0% to 100%**.

Performing certain actions increases your ICE Detection, while others can reduce it.

| Action | ICE Detection |
|---|---:|
| Killing a hostile enemy | +10% |
| Breaking a block | +2% |
| Remaining in a dungeon with an active AI and intact AI Daemon Anchor | +5% per minute |
| Successfully completing a 3-byte Breach Protocol | +10% |
| Successfully completing a 4-byte Breach Protocol | +5% |
| Successfully completing a 5-byte Breach Protocol | 0% |
| Successfully completing a 6-byte Breach Protocol | -5% |
| Failing a Breach Protocol | +15% |
| Remaining outside that dungeon | -5% per minute |
| Maintaining an active VPN Shroud | -5% per minute |
| Being directly targeted by the AI | Immediately reaches 100% |

ICE Detection is tracked **individually for each Netrunner and each Server Tower**.

For example, reaching 80% ICE Detection within one Server Tower will have no effect on your ICE Detection within another Server Tower. Similarly, two Netrunners exploring the same dungeon can have completely different ICE Detection levels.

Jacking out of Cyberspace does not immediately reset your ICE Detection. Instead, detection decreases by **5% for every minute** spent outside that particular dungeon.

This means a Netrunner can leave a heavily alerted server, explore another Server Tower, and return once the original AI has had sufficient time to lose track of them.

---

## Reaching 100% ICE Detection

Upon reaching **100% ICE Detection**, the AI protecting the dungeon will begin actively interfering with the detected Netrunner.

The consequences of being detected depend entirely on the type of ICE protecting that particular Server Tower. Some AIs interfere with your ability to execute Macroprograms, while others are capable of directly attacking you from elsewhere within the dungeon.

These effects can occur regardless of how far away you are from the AI's room.

Reducing your ICE Detection below 100% stops the AI from initiating additional detection-based attacks until you reach 100% again.

Being directly targeted by the AI itself will immediately maximumize your ICE Detection, regardless of how successfully you avoided detection while exploring the rest of the dungeon.

---

## Avoiding ICE Detection

There are several ways to minimize the amount of attention you attract while exploring Cyberspace:

- Avoid unnecessary combat.
- Avoid breaking blocks unless necessary.
- Prioritize longer codes when completing Breach Protocols.
- Destroy Daemon Anchors to prevent repeated waves of enemies.
- Leave the dungeon temporarily to allow detection to decrease.
- Execute the **VPN Shroud Macroprogram**.

VPN Shroud is particularly useful when attempting to explore heavily defended servers. While active, it prevents all increases to ICE Detection, including those caused by killing enemies, breaking blocks, failed Breach Protocols, remaining connected to the server and being targeted by the AI.

Additionally, VPN Shroud reduces your ICE Detection by **5% for every minute** it remains active. A complete two-minute activation can therefore reduce your detection by 10%.

Detection-reducing actions, such as successfully completing a 6-byte Breach Protocol, will continue to reduce your ICE Detection while VPN Shroud is active.

---

## Disabling ICE Detection

ICE Detection can be permanently disabled within a dungeon by destroying the AI's Daemon Anchor and killing the AI responsible for protecting the server.

Destroying the AI's Daemon Anchor alone will prevent additional instances of the AI from spawning and stop the passive increase in ICE Detection. The surviving AI can still detect and attack intruders.

Killing the AI while leaving its Daemon Anchor intact allows the anchor to spawn a replacement.

Once both the AI and its Daemon Anchor have been eliminated, the ICE Detection bar disappears for every Netrunner connected to that dungeon. Subsequent expeditions into the same Server Tower will no longer be subject to that AI's ICE Detection.

Any remaining basic programs and Daemon Anchors within the dungeon will continue to function.

---

# AI ICE

There are currently **seven different AIs** capable of protecting Cyberspace dungeons. Each AI is associated with a particular color of ICE, which can be identified through the `server-stats` application on a Computer connected to the Server Tower.

AIs are significantly more powerful than basic hostile programs and occupy dedicated rooms at the end of their respective dungeons.

Each AI has its own combat abilities and a unique response to reaching 100% ICE Detection.

| AI | ICE Program | Effect at 100% ICE Detection |
|---|---|---|
| **S810** | RED ICE | Derezzes active armor and Firewall Macroprograms |
| **WYRM** | ORANGE ICE | Appears directly at the detected Netrunner's location |
| **K1NG** | YELLOW ICE | Periodically induces Cyberpsychosis |
| **ZBMB** | GREEN ICE | Drops Slowness-inducing bombs on the detected Netrunner |
| **SRPHM** | BLUE ICE | Randomly immobilizes the detected Netrunner |
| **SPDR** | PURPLE ICE | Launches the detected Netrunner in random directions |
| **WTHR** | BLACK ICE | Generates sweeping lasers from nearby blocks |

---

## S810 — RED ICE

S810 is a massive, tentacled AI that moves erratically across the ground. It is capable of grabbing and biting nearby Netrunners, as well as launching its entire body toward a target.

Its unpredictable movements can make it difficult to anticipate when and where it will attack.

At 100% ICE Detection, S810 immediately derezzes any active armor or Firewall Macroprograms. Attempting to execute another armor or Firewall Macroprogram while fully detected will cause it to be derezzed almost immediately.

This applies to every tier of Macroprogram armor, including Administrator Access Armor.

---

## WYRM — ORANGE ICE

WYRM is a large serpentine AI capable of burrowing through the architecture of Cyberspace.

At 100% ICE Detection, WYRM will appear directly at the detected Netrunner's location, allowing it to initiate combat before the Netrunner reaches its dedicated AI room.

Physical barriers within Cyberspace provide little protection against WYRM's ability to burrow.

---

## K1NG — YELLOW ICE

K1NG is an AI capable of interfering with the mental state of intruding Netrunners.

At 100% ICE Detection, K1NG will periodically inflict **Cyberpsychosis** on the detected Netrunner, temporarily interfering with their ability to control their actions.

These episodes can occur while fighting other hostile programs or attempting to navigate the dungeon.

---

## ZBMB — GREEN ICE

ZBMB is an AI that utilizes explosive attacks capable of inflicting Slowness.

At 100% ICE Detection, ZBMB will periodically drop bombs directly above the detected Netrunner. These are the same Slowness-inducing bombs used during combat with ZBMB itself.

Remaining stationary for extended periods of time becomes particularly dangerous while fully detected by GREEN ICE.

---

## SRPHM — BLUE ICE

SRPHM is an AI capable of restricting a Netrunner's movement.

At 100% ICE Detection, SRPHM will periodically lock the detected Netrunner in place for short periods of time. Both the duration of these immobilizations and the intervals between them are randomized.

Being immobilized while attempting to escape a group of hostile programs can quickly become fatal.

---

## SPDR — PURPLE ICE

SPDR is an AI capable of forcibly displacing intruding Netrunners.

At 100% ICE Detection, SPDR will launch the detected Netrunner in random directions at unpredictable intervals.

This can interrupt movement, throw Netrunners into groups of hostile programs or knock them off elevated platforms within Cyberspace.

---

## WTHR — BLACK ICE

WTHR is the most dangerous AI currently capable of protecting a Server Tower. Servers protected by BLACK ICE are assigned a **Defense Level of 5**.

WTHR is capable of attacking Netrunners with powerful sweeping lasers.

At 100% ICE Detection, sweeping lasers will periodically originate from random nearby blocks within the room occupied by the detected Netrunner. These lasers can damage Netrunners caught within their path.

The direction and origin of these attacks are randomized, making it difficult to remain in any one location safely.

---

# Leaving Cyberspace

A normal jack-out is performed through an **Access Node** inside Cyberspace. Look at the Access Node and hold the jack-out control until the progress completes. A normal jack-out takes approximately **10 seconds**.

When the connection closes safely, your current Cyberspace inventory is saved back into your Cyberdeck. Your Cyberspace inventory is removed from your active player inventory, and your original meatspace inventory is restored. You return to your physical body's current location and orientation, and the stand-in body disappears. If your physical body has taken damage while you were away, you return with the corresponding health.

A Netrunner currently being grappled by a Kraken cannot perform a normal jack-out or an Emergency Jackout until the Kraken has been killed.

---

# Synapse Burnout

A failed or unsafe connection to Cyberspace can result in **Synapse Burnout**. Synapse Burnout prevents the player from immediately reconnecting to a Server Tower. The current major penalty duration used by the Cyberspace system is **3 minutes**. 

Synapse Burnout is also applied when emergency ejecting from cyberspace (does not require an Access Node to perform). The Emergency Jackout key is 'U' by default. This can be changed in Key Mappings. 

---

# Microprograms in Cyberspace

One of the main reasons to enter Cyberspace is to acquire new Microprograms. Microprograms found there can be downloaded into the Microprogram Development Library installed in your Cyberdeck (as explained above). This creates the progression loop for Quickhack development:

**Enter Cyberspace → Find Microprograms → Download them → Bring the library back to a Computer → Compile Quickhacks**

The physical Microprogram item is only the source data. Once downloaded, the important copy is stored in the Microprogram Development Library.

---

# Macroprograms

Macroprograms are different from Microprograms. A **Microprogram** is a small function used to construct a Quickhack. A **Macroprogram** is a complete executable program used directly by the Netrunner while inside Cyberspace. Macroprograms are installed in the Cyberdeck's **10 Macroprogram slots**, and can only be executed while in Cyberspace. 

Executing a Macroprogram can consume RAM, activate a cooldown, run for a limited duration, or temporarily materialize a digital tool or piece of equipment. Materialized Macroprogram equipment cannot simply be dropped and/or taken back into meatspace. 

Macroprograms can be acquired from Data Caches found throughout Cyberspace dungeons, as well as from Technomancers killed within Cyberspace.

A **Data Miner** is automatically installed when entering Cyberspace if one is missing, providing Netrunners with a means of mining Code Fragments and destroying Daemon Anchors.

---

## Macroprogram Categories

Macroprograms are divided into two broad categories:

**Combat** programs create offensive tools or combat effects.

**Utility** programs provide protection, mobility, information, recovery or other support.

---

## Combat Macroprograms

| Macroprogram | RAM | Function |
|---|---:|---|
| **Bit Crusher** | 4 | Materializes a powerful melee weapon that briefly stuns struck targets |
| **Stack Overflow** | 8 | Materializes a weapon that builds a hit combo; reaching 15 hits releases a knockback wave |
| **ICEbreaker** | 12 | Materializes an anti-ICE weapon with a chance to break active ICE |
| **Ping** | 2 | Materializes a specialized ranged Ping weapon |
| **DDoS** | 12 | Materializes a specialized ranged DDoS weapon |
| **Banhammer** | 18 | Materializes a powerful single-use combat weapon |

Some combat Macroprograms end automatically when their attack is completed and then begin their cooldown.

---

## Utility Macroprograms

| Macroprogram | RAM | Function |
|---|---:|---|
| **Data Miner** | 4 | Materializes a digital mining tool |
| **Firewall** | 6 | Materializes a defensive shield |
| **Recovery** | 4 | Immediately restores health |
| **Basic Armor** | 4 | Materializes basic Cyberspace armor |
| **Intermediate Armor** | 6 | Stronger armor with additional mobility benefits |
| **Advanced Armor** | 8 | Strong defensive armor with movement and offensive bonuses |
| **Administrator Access Armor** | 12 | Highest-tier armor with very high damage resistance and major combat bonuses |
| **Packet Sniffer** | 4 | Activates a network-information utility |
| **VPN Shroud** | 12 | Temporarily cloaks the Netrunner, prevents ICE Detection gains and reduces detection by 5% per minute |

Armor Macroprograms temporarily replace the player's equipped armor while the program is running. Existing equipment is moved into available inventory space before the digital armor is materialized.

Higher armor tiers provide increasingly strong damage reduction, with the most advanced tiers also improving movement speed and attack damage.

---

## VPN Shroud

VPN Shroud obscures the Netrunner's network presence, hiding them from hostile system programs and rendering them invisible to other players.

VPN Shroud costs **12 RAM**, remains active for **2 minutes**, and has a **4-minute cooldown**.

While VPN Shroud is active, no action performed by the Netrunner will increase their ICE Detection. Additionally, their ICE Detection will decrease by 5% every minute the Macroprogram remains active.

VPN Shroud can be used to safely mine Code Fragments, destroy Daemon Anchors, eliminate hostile programs or breach Digital Gates without attracting additional attention from the server's AI.

Activating VPN Shroud while already at 100% ICE Detection does not immediately remove the existing detection level. The Netrunner must reduce their detection below 100% to stop additional detection-based attacks.

---

# Macroprogram Duration and Cooldowns

Macroprograms do not all behave the same way. Some are instant, some remain active for a fixed duration, some stay active until their materialized tool is used, and many enter a cooldown after ending.

For example, temporary armor or VPN Shroud remains active for a period of time before terminating, while certain materialized weapons end after their primary attack has been used. Leaving Cyberspace ends active Macroprograms and begins their appropriate cooldowns.

Certain hostile programs are also capable of interfering with Macroprogram availability. Wisps can place equipped Macroprograms on cooldown, while Ravens can prematurely terminate active Macroprograms. An active Macroprogram that is forcibly terminated is referred to as being **derezzed**.

---

# RAM and Macroprograms

Macroprograms draw directly from Cyberdeck RAM. If you do not have enough available RAM, the Macroprogram cannot and will not activate. RAM is consumed when the program successfully begins. Programs with no RAM cost can execute without draining the pool. This means Netrunners need to balance powerful expensive programs against keeping enough RAM available for later actions.

While exploring Cyberspace, be particularly careful around Skunks. Their RAMDrain effect can rapidly deplete your available RAM while simultaneously reducing your ability to regenerate it, leaving you unable to execute Macroprograms until sufficient RAM has been recovered.