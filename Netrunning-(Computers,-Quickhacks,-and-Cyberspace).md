# Netrunning

Netrunning is the computer, Quickhack, and Cyberspace system in **Create: Cybernetics**. A Netrunner uses a Cyberdeck to store executable Quickhacks, download Microprograms, run Macroprograms, and enter Cyberspace through Server Towers found in Netrunner Hideouts and Data Centers.
There are three parts of the system that work together:

**Computers** are used to store data, read files, play games, chat with other computers, and most notably, compile custom Quickhacks.

**Cyberspace** is entered through certain Server Towers and is where Microprograms and other Netrunner tools can be acquired and used.

**The Cyberdeck** is the Netrunner’s implant-side computer. It stores Quickhacks, a Microprogram library, Macroprograms, Cyberspace inventory data, and provides the RAM needed to run programs.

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
| Internal Organs | 2 | Heart, lungs and other internal cyberware |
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
| Overclock | 3 | Forces the target hardware beyond safe operation, damaging it and interfering with input |
| Drain | 3 | Doubles energy consumption of the affected cyberware |
| Spike | 4 | Sends a damaging signal that reduces cyberware integrity |
| Burnout | 5 | Severely damages cyberware and can ignite the target |
| Toggle Off | 2 | Disables matching cyberware that can legitimately be toggled |
| Toggle On | 2 | Enables matching cyberware that can legitimately be toggled |
| Malfunction | 3 | Causes target-dependent hardware faults |
| Loop | 4 | Repeatedly cycles affected cyberware on and off |
| Ping | 1 | Scans and identifies matching installed cyberware |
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
| Duration++ | 4 | Greatly increases the duration |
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

Cyberspace also contains dedicated anti-ICE tools such as the **ICEbreaker Macroprogram** for dealing with AI ICE. (WIP)

---

# Cyberspace

Cyberspace is a separate digital environment accessed through Server Towers. It uses a different inventory from meatspace and is home to software, digital combat tools, Microprograms and Macroprogram mechanics.

> **Development Note:** Cyberspace is still under active development. At present, its playable architecture is limited compared with the intended final system. The long-term plan is for Server Towers to generate dungeon-style Cyberspace environments made from multiple rooms and encounters. Currently, Cyberspace only exists as single rooms. 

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

# Leaving Cyberspace

A normal jack-out is performed through an **Access Node** inside Cyberspace. Look at the Access Node and hold the jack-out control until the progress completes. A normal jack-out takes approximately **10 seconds**.

When the connection closes safely, your current Cyberspace inventory is saved back into your Cyberdeck. Your Cyberspace inventory is removed from your active player inventory, and your original meatspace inventory is restored. You return to your physical body's current location and orientation, and the stand-in body disappears. If your physical body has taken damage while you were away, you return with the corresponding health.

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
| **VPN Shroud** | 12 | Temporarily cloaks the Netrunner |

Armor Macroprograms temporarily replace the player's equipped armor while the program is running. Existing equipment is moved into available inventory space before the digital armor is materialized.

Higher armor tiers provide increasingly strong damage reduction, with the most advanced tiers also improving movement speed and attack damage.

---

# Macroprogram Duration and Cooldowns

Macroprograms do not all behave the same way. Some are instant, some remain active for a fixed duration, some stay active until their materialized tool is used, and many enter a cooldown after ending.

For example, temporary armor or VPN Shroud remains active for a period of time before terminating, while certain materialized weapons end after their primary attack has been used. Leaving Cyberspace ends active Macroprograms and begins their appropriate cooldowns.

---

# RAM and Macroprograms

Macroprograms draw directly from Cyberdeck RAM. If you do not have enough available RAM, the Macroprogram cannot and will not activate. RAM is consumed when the program successfully begins. Programs with no RAM cost can execute without draining the pool. This means Netrunners need to balance powerful expensive programs against keeping enough RAM available for later actions.