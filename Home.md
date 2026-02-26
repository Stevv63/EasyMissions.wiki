Welcome to the EasyMissions wiki! Here will be the sections that will explain everything in detail for you, such as the config, the API, and other things in detail.

## API documentation
**UNFINISHED**

[Events](https://github.com/Stevv63/EasyMissions/wiki/API-%7C-Events)

[Your first custom option](https://github.com/Stevv63/EasyMissions/wiki/API-%7C-Your-first-custom-option)

[Your first custom type](https://github.com/Stevv63/EasyMissions/wiki/API-%7C-Your-first-custom-type)

[Creating your own defaults](https://github.com/Stevv63/EasyMissions/wiki/Config-%7C-Creating-your-own-defaults)

## Config documentation
**UNFINISHED**

[List of placeholders](https://github.com/Stevv63/EasyMissions/wiki/Config-%7C-Placeholders)

[Mission types and data matchers](https://github.com/Stevv63/EasyMissions/wiki/Config-%7C-Mission-types-&-Matchers)

[Example mission](https://github.com/Stevv63/EasyMissions/wiki/Config-%7C-Example-mission)

[Creating your first mission](https://github.com/Stevv63/EasyMissions/wiki/Config-%7C-Creating-your-first-mission)

## Other

### Range tricks

Ranges are simple, `min-max` (inclusive) but they come with some syntax sugar for your readability such as:

- **No range at all (any)** in most cases with ranges with the only exception being `requirement_range` in a mission config, not having a range will default to any range
- **Single number range** you can make the range just `1` and the range will be limited to 1 instead of `1-1`
- **Not smaller than range** you can make the range `5+` instead of `5-9999` and it'll be limited to any number that is 5 or bigger
- **Not bigger than range** you can make the range `-5` instead of `0-5` and it'll be limited from 0 to 5
