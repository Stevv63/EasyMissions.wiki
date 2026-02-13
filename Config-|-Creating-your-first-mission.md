Assuming you've read the **[example mission](https://github.com/Stevv63/EasyMissions/wiki/Config-%7C-Example-mission)**. you should know enough about mission creation to begin, time to make your own working mission! 

First we must create (or use an existing) **.yml** file inside the plugin's `missions` directory to add our mission in.

Lets begin by giving our mission a key (name), we will call it `taming`

We then create a section with the name of our mission key, this is called the top level key:

```yaml
taming:
  
```

#### Choosing a default

EasyMissions provides 4 defaults for you in the `defaults.yml`: 
- **default**: the default default..
- **default_easy**: the default for easy missions (xdd) 
- **default_medium**: the default for medium missions
- **default_hard**: the default for hard missions

Each default has its own display defaults and rewards, we can tell the plugin which default we want to use like this inside of our mission:

```yaml
default: default_easy
```

Or we can also not specify a default, which in this case the plugin will use the default default shown above.

We will make our mission easy so we will use the `default_easy` default

```yaml
taming: # our top level key we just made
  default: default_easy # our default!
```

#### Setting the type

Now we need to decide what the mission actually *is*. Since we called it `taming`, let's make it a mission where you have to tame animals.

A list of available types can be found in the wiki [**here**](https://github.com/Stevv63/EasyMissions/wiki/Config-%7C-Mission-types-&-Matchers) and addons to the plugin can also give us new, custom types to use

We'll use the `tame` type from there, which lets us progress the mission when an animal is tamed.

```yaml
taming:
  default: default_easy
  type: tame # our mission type!
```

#### Setting the Requirement

How many pets do they need to tame? We can set a specific number or a range using `requirement_range`. Let's make it random between 2 and 5.

```yaml
taming:
  default: default_easy
  type: tame
  requirement_range: 2-5 # inclusive range
```

#### Configuring the target

Our type, `tame` says that it allows us to specify an `entity` section which uses an [**entity matcher**](https://github.com/Stevv63/EasyMissions/wiki/Config-%7C-Mission-types-&-Matchers#entity-matcher)

This means that we can specify *what* needs to be tamed. Let's say we only want the player to tame Wolves or Cats. We do this in the `entity` section as specified (because `tame` targets entities).

> **Pro Tip:** You can put the target configuration directly under the mission key to save space, or inside a `targets:` section if you want to be organized.

```yaml
taming:
  default: default_easy
  type: tame
  requirement_range: 2-5
  entity: # our entity matcher begins here
    types: 
      - "WOLF"
      - "CAT"
```

#### Setting the Task Description

Our mission now works fine and will progress when we use it, but only us know what we need to do to progress and how many times do we need to do it. 

To fix that we have to define our own `task` and include the requirement placeholder, we can find the list of placeholders [**here**](https://github.com/Stevv63/EasyMissions/wiki/Config-%7C-Placeholders)

The `default_easy` config uses the `<task>` placeholder in its lore. We only need to define what that text says so the player knows what to do and it will appear nicely in the final item's lore.

```yaml
taming:
  default: default_easy
  type: tame
  requirement_range: 2-5
  task: "Tame <requirement> pets" # <requirement> is a placeholder replaced with the actual number between 2 and 5 chosen
  entity:
    types: 
      - "WOLF"
      - "CAT"
```

#### Adding Rewards

Finally, our players can now use the mission and complete it, but they don't really get anything from completing it so lets fix that.

We need to give the player something for their hard work. The `default_easy` already includes a congratulatory message, but let's add some items.

We can use the special `[REWARDS!]` tag to include the default rewards (the message) alongside our own.

```yaml
taming:
  default: default_easy
  type: tame
  task: "Tame <requirement> pets"
  requirement_range: 2-5
  entity:
    types: [ "WOLF", "CAT" ]
  rewards:
    - "[REWARDS!]" # Keeps the "Amazing!" message from default_easy to be sent to the player and every other command in the default_easy
    - "give <player> bone 10"
    - "give <player> salmon 10"
```

And that's it! You've created a fully functional taming mission. Save the file, run `/easymissions reload`, and you're good to go!