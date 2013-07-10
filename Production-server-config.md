This is the config that my server uses to format chat.

`# Configuration 
# Use Color codes to represent colors 
# Prefix is group name, Suffix is player name, Muffix is message 
# Make sure your groups here match your groups in your privileges groups.yml
# This version is currently only compatible with Privileges
# Formatting chat: g = Group, p = Name, m = Message
groups:
  Recruit:
    Prefix: '&7'
    Suffix: '&7'
    Muffix: '&f'
    Format: '[%g]%p: %m'
    ShownGroup: Recruit
    Color: '&f'
  Builder:
    Prefix: '&2'
    Suffix: '&a'
    Muffix: '&f'
    Format: '[%g]%p: %m'
    ShownGroup: Builder
    Color: '&a'
  Trusted:
    Prefix: '&3'
    Suffix: '&a'
    Muffix: '&f'
    Format: '[%g]%p: %m'
    ShownGroup: Trusted
    Color: '&3'
  Veteran:
    Prefix: '&c'
    Suffix: '&6'
    Muffix: '&f'
    Format: '[%g]%p: %m'
    ShownGroup: Veteran
    Color: '&a'
  Prestige:
    Prefix: '&b'
    Suffix: '&a'
    Muffix: '&f'
    Format: '[%g]%p: %m'
    ShownGroup: Prestige][&71&b
    Color: '&b'
  PrestigeTwo:
    Prefix: '&b'
    Suffix: '&3'
    Muffix: '&f'
    Format: '[%g]%p: %m'
    ShownGroup: Prestige][&82&b
    Color: '&d'
  PrestigeThree:
    Prefix: '&b'
    Suffix: '&3'
    Muffix: '&f'
    Format: '[%g]%p: %m'
    ShownGroup: Prestige][&53&b
    Color: '&d'
  PrestigeFour:
    Prefix: '&d'
    Suffix: '&b'
    Muffix: '&f'
    Format: '[%g]%p: %m'
    ShownGroup: Prestige][&94&d
    Color: '&d'
  PrestigeFive:
    Prefix: '&5'
    Suffix: '&c'
    Muffix: '&b'
    Format: '[%g]%p: %m'
    ShownGroup: Prestige][&05&5
    Color: '&d'
  Iron:
    Prefix: '&5'
    Suffix: '&7'
    Muffix: '&f'
    Format: '(%g)%p: %m'
    ShownGroup: Iron
    Color: '&7'
  Lapis:
    Prefix: '&9'
    Suffix: '&2'
    Muffix: '&f'
    Format: '(%g)%p: %m'
    ShownGroup: Lapis
    Color: '&9'
  Emerald:
    Prefix: '&6'
    Suffix: '&2'
    Muffix: '&f'
    Format: '(%g)%p: %m'
    ShownGroup: Emerald
    Color: '&2'
  Diamond:
    Prefix: '&b'
    Suffix: '&9'
    Muffix: '&f'
    Format: '(%g)%p: %m'
    ShownGroup: Diamond
    Color: '&b'
  Quartz:
    Prefix: '&f'
    Suffix: '&6'
    Muffix: '&f'
    Format: '(%g)%p: %m'
    ShownGroup: Quartz
    Color: '&b'
  Obsidian:
    Prefix: '&9'
    Suffix: '&b'
    Muffix: '&f'
    Format: '(%g)%p: %m'
    ShownGroup: Obsidian
    Color: '&1'
  MilkyKing:
    Prefix: '&e'
    Suffix: '&b'
    Muffix: '&7'
    Format: '(%g)[+]%p: %m'
    ShownGroup: Milky&9King&e
    Color: '&1'
  Moderator:
    Prefix: '&5'
    Suffix: '&d'
    Muffix: '&f'
    Format: '{%g}%p: %m'
    ShownGroup: Moderator
    Color: '&d'
  Administrator:
    Prefix: '&4'
    Suffix: '&e'
    Muffix: '&f'
    Format: '{%g}%p: %m'
    ShownGroup: Administrator
    Color: '&c'
  Co-Owner:
    Prefix: '&9'
    Suffix: '&c'
    Muffix: '&f'
    Format: '{%g}%p: %m'
    ShownGroup: Co-Owner
    Color: '&6'
  Owner:
    Prefix: '&e'
    Suffix: '&9'
    Muffix: '&f'
    Format: '[%g]%p: %m'
    ShownGroup: Owner
    Color: '&e'
  Architect:
    Prefix: '&6'
    Suffix: '&e'
    Muffix: '&f'
    Format: '[%g]%p: %m'
    ShownGroup: Architect
    Color: '&6'
options:
  debug: false
  import: false
  in-game-set: true
  backup-on-disable: true
  allow-color-codes: false
  override: false
`

Feel free to simply modify this for your own server