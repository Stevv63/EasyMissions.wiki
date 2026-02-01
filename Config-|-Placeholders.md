list of placeholders used in the mission config.

The placeholders are:

>NOTE: The placeholders are ones that are wrapped in <'s, do not confuse them with ones like **[NAME]** in **completed_name** as those are keywords for the plugin to help make your life easier

- **\<uuid>** The UUID of the mission, e.g. `0942edfe-4ad5-4053-b0d0-7174120014fb`
- **\<type>** The type of the mission, e.g. `break`
- **\<type_cap>** The type of the mission, e.g. `break` but with its first letter capitalized. Useful for titles
- **\<category>** The category of the mission, e.g. `easy`
- **\<category_cap>** The category of the mission, e.g. `easy` but with its first letter capitalized. Useful for titles
- **\<task>** A short description of what the objective of the mission is, e.g. `Mine stone`, can contains other placeholders from here
- **\<progress>** The progress of the mission, e.g. `50`
- **\<requirement>** The required progress needed for the mission to be completed, e.g. `100`
- **\<percentage>** The completion percentage of the mission, e.g. `50`
- **\<config_id>** The mission's top-level key AKA config ID, e.g. `break_stone`
- **\<completed>** Whether the mission is completed or not, will just display either `true` or `false`