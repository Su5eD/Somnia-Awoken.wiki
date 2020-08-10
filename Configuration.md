# Configuration

## Fatigue
- `displayFatigue` The fatigue counter's position. Accepted values: `tc` (top center), `tl` (top left), `tr` (top right), `bc` (bottom center), `bl` (bottom left), `br` (bottom right). Default: `br`

- `fatigueRate` Your fatigue is incremented by this number every tick. Accepts: \<double>. Default: `0.00208`
- `fatigueReplenishRate` Your fatigue is decreased by this number while you sleep (every tick). Accepts: \<double>. Default: `0.00833`
- `fatigueSideEffects` Enables fatigue side effects. See [Fatigue](Fatigue) for more info. Accepts: \<boolean>. Default: `true`
- `minimumFatigueToSleep` The required amount of fatigue to sleep. Accepts: \<double>. Default: `20.0`

## Side effects
*Here's a [potion ID list](https://minecraftbuildinginc.com/potion-effects-and-ids/) for reference*  
*(example) Amplifier 1 of Poison gives Poison II*  
*Durations are in ticks*
- `sideEffectStage1` Amount of fatigue required to enter the first side effect stage. Accepts: \<integer>. Default: `70`
- `sideEffectStage1Potion` Potion effect ID of the first stage. Accepts: \<integer>. Default: `9`
- `sideEffectStage1Amplifier` Potion effect amplifier of the first stage. Accepts: \<integer>. Default: `0`
- `sideEffectStage1Duration` Effect duration of the first stage. Accepts: \<integer>. Default: `150`

- `sideEffectStage2` Amount of fatigue required to enter the second side effect stage. Accepts: \<integer>. Default: `80`
- `sideEffectStage2Potion` Potion effect ID of the second stage. Accepts: \<integer>. Default: `2`
- `sideEffectStage2Amplifier` Potion effect amplifier of the second stage. Accepts: \<integer>. Default: `2`
- `sideEffectStage2Duration` Effect duration of the second stage. Accepts: \<integer>. Default: `300`

- `sideEffectStage3` Amount of fatigue required to enter the third side effect stage. Accepts: \<integer>. Default: `90`
- `sideEffectStage3Potion` Potion effect ID of the third stage. Accepts: \<integer>. Default: `19`
- `sideEffectStage3Amplifier` Potion effect amplifier of the third stage. Accepts: \<integer>. Default: `1`
- `sideEffectStage3Duration` Effect duration of the third stage. Accepts: \<integer>. Default: `200`

- `sideEffectStage4` Amount of fatigue required to enter the fourth side effect stage. Accepts: \<integer>. Default: `95`
- `sideEffectStage4Potion` Potion effect ID of the fourth stage. Accepts: \<integer>. Default: `2`
- `sideEffectStage4Amplifier` Potion effect amplifier of the fourth stage. Accepts: \<integer>. Default: `3`  
*The fourth stage's effect is permanent*

## Logic
- `baseMultiplier` Minimum tick speed multiplier, activated during sleep. Accepts: \<double>. Default: `1.0`
- `multiplierCap` Maximum tick speed multiplier. Accepts: \<double>. Default: `100.0`

## Options
- `fading` Slightly slower sleep end. Accepts: \<boolean>. Default: `true`
- `ignoreMonsters` Let the player sleep even when there are monsters nearby. Accepts: \<boolean>. Default: `false`
- `muteSoundWhenSleeping` Deafens you while you're asleep. Mob sounds are confusing with the world sped up. Accepts: \<boolean>. Default: `false`
- `sleepWithArmor` Allows you to sleep while wearing armor. Accepts: `boolean`. Default: `false`
- `somniaGui` Provides an enhances sleeping gui. Accepts: \<boolean>. Default: `true`
- `vanillaBugFixes` Applies a very small FOV while sleeping, because a vanilla bug makes you face in a wrong direction when your bed doesn't face north. Accepts: \<boolean>. Default: `true`
- `wakeTimeSelectItem` The item used to select wake time. Accepts: \<item registry name>. Default: `minecraft:clock`

## Performance
- `disableCreatureSpawning` Disables mob spawning while you sleep. Accepts: \<boolean>. Default: `false`
- `disableMoodSoundAndLightCheck` Disabled chunk light checking from being called every tick. Accepts: \<boolean>. Default: `false`
- `disableRendering` Disable rendering while you're asleep. Accepts: \<boolean>. Default: `false`

## Timings
- `enterSleepEnd` Accepts: \<integer> Default: `24000`
- `enterSleepStart` Accepts: \<integer> Default: `0`

^^ *Configs above specify a period in which the player can enter sleep*

- `validSleepEnd` Accepts: \<integer> Default: `24000`
- `validSleepStart` Accepts: \<integer> Default: `0`

^^ *Configs above specify the valid sleep period*