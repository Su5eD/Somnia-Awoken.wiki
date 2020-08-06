# Configuration

## Fatigue
- `displayFatigue` The corner in which the player's current fatigue is displayed. Accepted values: `tl` (top left), `tr` (top right), `bl` (bottom left), `br` (bottom right). Default: `br`

- `fatigueRate` Your fatigue is incremented by this number every tick. Accepts: \<double>. Default: `0.00208`

- `fatigueReplenishRate` Your fatigue is decreased by this number while you sleep (every tick). Accepts: \<double>. Default: `0.00833`

- `fatigueSideEffects` Enables fatigue side effects. See [Fatigue](Fatigue) for more info. Accepts: \<boolean>. Default: `true`

- `minimumFatigueToSleep` The required amount of fatigue to sleep. Accepts: \<double>. Default: `20.0`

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

## Performance
- `disableCreatureSpawning` Disables mob spawning while you sleep. Accepts: \<boolean>. Default: `false`

- `disableMoodSoundAndLightCheck` Disabled chunk light checking from being called every tick. Accepts: \<boolean>. Default: `false`

- `disableRendering` disable rendering while you're asleep. Accepts: \<boolean>. Default: `false`

## Timings
- `enterSleepEnd` Accepts: \<integer> Default: `24000`
- `enterSleepStart` Accepts: \<integer> Default: `0`

^^ *Configs above pecify a period in which the player can enter sleep*

- `validSleepEnd` Accepts: \<integer> Default: `24000`
- `validSleepStart` Accepts: \<integer> Default: `0`

^^ *Configs above specify the valid sleep period*