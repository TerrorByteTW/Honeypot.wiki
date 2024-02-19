# Extra Events
Honeypot contains a slew of event listeners to ensure that Honeypot blocks can't be messed with. These include listeners for `BlockBreakEvent`, `BlockBurnEvent`, `BlockFromToEvent` (When water flows, as an example), `PistonExtendEvent` and `PistonRetractEvent`, and many more.

However, some events may not be necessary for you, and could cause additional overhead, such as `LeavesDecayEvent` or `SignChangeEvent`. These events are, therefore, disabled by default but can be enabled in config by changing `enable-extra-events` under **PLUGIN SETTINGS** to true.

A full list of events that can be enabled are here. Note that this is an "all-or-nothing" system. Each of these events is lumped under a single config option. You must have none or all of them enabled at a time.

| Event | What it does |
|-------|--------------|
| BlockFormEvent | This event listener is responsible for preventing Honeypot destruction by a block forming (Examples of block forming include snow from a snow golem). This event could trigger without player interaction, as a result. |
| LeavesDecayEvent | This event listener is responsible for preventing Honeypots created from naturally generating leaves from being destroyed when/if they decay. This also means that it'll trigger any time leaves decay, even if player interaction wasn't involved. |
| SignChangeEvent | This event listener is responsible for preventing text changing on Honeypots created from signs |
| BlockFromToEvent | This event monitors for water and lava flowing, breaking Honeypots in the process. This can be disabled, and the Ghost Honeypot Fixer will handle removing Honeypots that have been broken by water or lava based on the interval set in config |