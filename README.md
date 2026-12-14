# haContext

A standalone Home Assistant YAML package for a two-adult household. It estimates occupancy, sleep, activity and quiet needs, then publishes recommendations. It never calls your lights, vacuum, speakers, heating or other household devices.

**Observation is the default on every restart.** Leave the enable switch off for at least seven days. No existing automation changes behaviour until you wire it to a decision.

## Install

1. Download [household_context.yaml](packages/household_context.yaml). Keep a local copy of your mappings when upgrading. Check that the household entity IDs are free before installing. Renamed or suffixed IDs break internal references.
2. Edit the attributes of **Household sources** in the file using Developer Tools → States. Replace the example IDs using the table below. Keep the list expressions intact, including their braces. Only use trusted indoor motion detectors. Exclude pet-prone zones, garages and outdoor motion.
3. Copy the edited file to `/config/packages/household_context.yaml`. Merge the following into configuration.yaml if packages are not already enabled. Keep a single homeassistant key.

```yaml
homeassistant:
  packages: !include_dir_named packages
```

4. Check configuration before restarting Home Assistant. After two minutes inspect `binary_sensor.household_inputs_valid`, the source attributes and the reason. Away requires a full 30-minute startup window. Keep the existing automations in charge.
5. Paste [the optional card](dashboard/context-card.yaml) into a manual dashboard card. Keep this file outside the packages directory.

## Local source mapping

| Attribute | Expected signal |
| --- | --- |
| adult_1, adult_2 | Two person entities reporting home, not_home or named zones. Unknown and unavailable block permissions. |
| bed_1, bed_2 | Matching selects reporting exactly In bed when settled. Only adults currently home count. |
| sitter, holiday, rest, quiet | Required on/off entities for a carer, holiday controller, manual rest and bedroom quiet time. Use a local toggle for any missing signal. |
| approach | On when returning from outside the home zone. Must be explicitly off for Away. A proximity sensor that stays on at home can delay departure. |
| lights | Existing automatic lighting switch. Must be on for lighting permission. |
| motion | Non-empty list of indoor on/off sensors. Any unavailable input blocks permissions. |
| extra | Optional people or binary presence sensors. Only home or on counts. Use the sitter or Guests override for untracked occupants. |
| tv, music | Media player lists. TV includes paused, playing, buffering and on. Music counts playing and buffering. |
| cooking, showering, laundry, gaming | Optional on/off lists. Laundry is informational. Use an empty list for unused activities. |

A list with one entry looks like `"{{ ['binary_sensor.hall_motion'] }}"`. An unused list looks like `"{{ [] }}"`. Keep private mappings out of public forks and issues.

## Decisions

- **Home** means a tracked adult is present. **Occupied** covers a sitter, additional resident, override, activity or lingering motion after departure. Holiday takes precedence. Unreliable inputs can yield Uncertain or Low confidence. Confidence describes the occupancy estimate only.
- **Leaving** lasts two minutes, followed by five minutes of **Checking**. Away also requires 30 minutes clear of indoor motion and a clear approach signal. Returning requires approach after the seven-minute departure check. Vacuum requires at least 15 minutes of candidate absence and confirmed Away.
- Arrival measures continuous absence of both adults. Under five minutes is ignored, five to under 15 is silent, 15 minutes through five hours is Welcome, and longer is Fresh arrival. Tracking interruptions suppress greetings when validity recovers during absence. The arrival label persists until departure. Welcome permission is brief and checked on minute boundaries between 08:00 and 22:00.
- The first sleeper protects quiet time. Sleeping requires all adults at home to be in bed. Goodnight requires ten settled minutes with clear motion and no conflicting activity, between 21:30 and 03:00. The one-minute recommendation is recorded once per night even in observation mode. It does not prove an action ran.
- Quiet levels run from 0 normal through 1 considerate, 2 quiet, 3 silent and 4 do not disturb. Brightness suggestions for main_bedroom, children, hall, kitchen, lounge and outside are percentages. Combine them with the lighting permission and existing room holds. Zero means skip.
- Choose a manual override for two hours. Renew with the card or return to Automatic to cancel. The timer restores across restarts. All manual modes inhibit Away and Goodnight.

Compare `binary_sensor.household_recommend_*` with what actually happened. The matching `binary_sensor.household_allow_*` also requires `input_boolean.household_context_enabled`. Enabling it only publishes permissions. It resets on restart. Migrate one consumer at a time and preserve its manual controls. Keep holiday, hot water, energy and safety controls independent. Presence estimates can miss quiet or untracked occupants.

## Acceptance checks

| Scenario | Expected |
| --- | --- |
| Restart while home | No welcome from startup, permissions off |
| One adult asleep, another awake | Resting on, Goodnight off |
| Both adults away with a sitter | Occupied, no away shutdown |
| Missing required motion sensor | Inputs invalid, permissions off |
| Brief departure lasting 133 seconds | Ignored |
| Holiday active | Holiday, no welcome or away shutdown |
| Override expires | Automatic resumes |

Review history for false departures, missed arrivals and unwanted interruptions before connecting consumers. To roll back, disconnect consumers, remove the card and package, check configuration and restart. Leave shared package configuration in place.
