Rerolling allows servers to give their users the ability to reroll a reward they don't like. This is recommended to be some kind of donator perk.

**REROLLING DOES NOT WORK WHEN OPENING MULTIPLE CRATES AT ONCE!**

![image](https://user-images.githubusercontent.com/98011858/197123822-068a7034-0f8c-4117-8fab-7e49b1e9500d.png)
![image](https://user-images.githubusercontent.com/98011858/197123862-daee0203-aded-4fbd-8f96-b1aa35e3a9f5.png)

You can configure the reroll GUI in the config.sk with the following options:

`  # Reroll Configurations`
    `# Permission for rerolling: zcratemaker.reroll`
    `# Configure the GUI`
    `reroll gui [name]: "&6Collect Prize"`
    `reroll gui [size]: 1`
    `reroll gui [fill-item]: 1 of black stained glass pane named "&6Crates"``

    `# Items inside of the GUI`
    `reroll gui [reroll-collect] [slot]: 2`
    `reroll gui [reroll-collect] [item]: 1 of lime stained glass pane named "&aCollect" with lore "&7Click to collect your crate prize."`
    `reroll gui [reroll-confirm] [slot]: 6`
    `reroll gui [reroll-confirm] [item]: 1 of red stained glass pane named "&cRoll Again" with lore "&7Click to roll again for a chance of a different prize."`
    `reroll gui [roll-reward] [slot]: 4  # The slot the preview for the reward won, also removing this will break the whole rerolling system so don't do that`