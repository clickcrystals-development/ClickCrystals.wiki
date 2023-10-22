# Welcome to the Page of Configs
Configs can be found here to make your crystal clicking experience even better!
<br>
If you want your configs to be viewable here as well, dm **ImproperIssues#0** on Discord!

## Table of Contents
- [ImproperIssues Config](https://github.com/ItziSpyder/ClickCrystals/wiki/Client-Configs#improperissues-config)
- [Default Config](https://github.com/ItziSpyder/ClickCrystals/wiki/Client-Configs#default-config)

---

#### ImproperIssues Config
- Undetectable config
- Useful and keeps things tidy
- [table of contents](https://github.com/ItziSpyder/ClickCrystals/wiki/Client-Configs#table-of-contents)

```json
{
  "keybindEntries": {
    "command-prefix": 46,
    "module-toggle-keybind": 256,
    "open-hud-editor-screen": 59,
    "zoom-key": 66,
    "open-clickcrystals-module-screen": 344,
    "message-resend-keybind": 265
  },
  "positionEntries": {
    "crosshair-hud": {
      "x": 10,
      "y": 165,
      "width": 120,
      "height": 12
    },
    "cps-hud": {
      "x": 0,
      "y": 0,
      "width": 0,
      "height": 0
    },
    "armor-hud": {
      "x": 0,
      "y": 0,
      "width": 0,
      "height": 0
    },
    "clock-hud": {
      "x": 298,
      "y": 86,
      "width": 42,
      "height": 12
    },
    "module-list-text-hud": {
      "x": 0,
      "y": 0,
      "width": 0,
      "height": 0
    },
    "biome-hud": {
      "x": 10,
      "y": 135,
      "width": 120,
      "height": 12
    },
    "pos-hud": {
      "x": 10,
      "y": 119,
      "width": 120,
      "height": 12
    },
    "direction-hud": {
      "x": 10,
      "y": 150,
      "width": 120,
      "height": 12
    },
    "icon-hud": {
      "x": 511,
      "y": 196,
      "width": 120,
      "height": 30
    },
    "ping-hud": {
      "x": 10,
      "y": 25,
      "width": 34,
      "height": 12
    },
    "target-hud": {
      "x": 262,
      "y": 25,
      "width": 120,
      "height": 55
    },
    "rotation-hud": {
      "x": 10,
      "y": 180,
      "width": 120,
      "height": 12
    },
    "fps-hud": {
      "x": 10,
      "y": 10,
      "width": 45,
      "height": 12
    },
    "resource-hud": {
      "x": 606,
      "y": 73,
      "width": 20,
      "height": 94
    },
    "color-overlay-hud": {
      "x": 0,
      "y": 0,
      "width": 0,
      "height": 0
    }
  },
  "moduleEntries": {
    "no-view-bob": {
      "id": "no-view-bob",
      "objectEntries": {},
      "integerEntries": {
        "module-toggle-keybind": 256
      },
      "doubleEntries": {},
      "booleanEntries": {
        "module-enabled": true
      },
      "stringEntries": {}
    },
    "click-crystal": {
      "id": "click-crystal",
      "objectEntries": {},
      "integerEntries": {
        "module-toggle-keybind": 71
      },
      "doubleEntries": {},
      "booleanEntries": {
        "module-enabled": true
      },
      "stringEntries": {}
    },
    "full-bright": {
      "id": "full-bright",
      "objectEntries": {},
      "integerEntries": {
        "module-toggle-keybind": 72
      },
      "doubleEntries": {},
      "booleanEntries": {
        "module-enabled": true
      },
      "stringEntries": {}
    },
    "view-model": {
      "id": "view-model",
      "objectEntries": {},
      "integerEntries": {
        "module-toggle-keybind": 256
      },
      "doubleEntries": {
        "main-rotation-y": 0.0,
        "main-rotation-z": 0.0,
        "main-rotation-x": 0.0,
        "main-position-x": 0.0,
        "off-rotation-z": 0.0,
        "main-position-y": 0.0,
        "off-rotation-y": 0.0,
        "main-position-z": 0.0,
        "off-position-y": 0.0,
        "off-position-x": 0.0,
        "off-rotation-x": 0.0,
        "off-position-z": 0.0
      },
      "booleanEntries": {
        "module-enabled": false
      },
      "stringEntries": {}
    },
    "no-hurt-cam": {
      "id": "no-hurt-cam",
      "objectEntries": {},
      "integerEntries": {
        "module-toggle-keybind": 256
      },
      "doubleEntries": {},
      "booleanEntries": {
        "module-enabled": true
      },
      "stringEntries": {}
    },
    "auto-gg": {
      "id": "auto-gg",
      "objectEntries": {},
      "integerEntries": {
        "module-toggle-keybind": 256
      },
      "doubleEntries": {
        "entity-range": 7.5
      },
      "booleanEntries": {
        "module-enabled": false
      },
      "stringEntries": {
        "random-message-4": "noice",
        "random-message-5": "ha better luck next time",
        "random-message-2": "good game",
        "random-message-3": "ez",
        "random-message-1": "gg"
      }
    },
    "gui-borders": {
      "id": "gui-borders",
      "objectEntries": {},
      "integerEntries": {
        "module-toggle-keybind": 256
      },
      "doubleEntries": {},
      "booleanEntries": {
        "module-enabled": false
      },
      "stringEntries": {}
    },
    "tool-switcher": {
      "id": "tool-switcher",
      "objectEntries": {},
      "integerEntries": {
        "module-toggle-keybind": 256
      },
      "doubleEntries": {},
      "booleanEntries": {
        "exclude-sword": true,
        "exclude-glowstone": true,
        "exclude-totem": true,
        "module-enabled": false,
        "exclude-crystal": true,
        "exclude-obsidian": true,
        "exclude-anchor": true
      },
      "stringEntries": {}
    },
    "auto-respawn": {
      "id": "auto-respawn",
      "objectEntries": {},
      "integerEntries": {
        "module-toggle-keybind": 256
      },
      "doubleEntries": {},
      "booleanEntries": {
        "module-enabled": true
      },
      "stringEntries": {}
    },
    "no-load-screen": {
      "id": "no-load-screen",
      "objectEntries": {},
      "integerEntries": {
        "module-toggle-keybind": 256
      },
      "doubleEntries": {},
      "booleanEntries": {
        "module-enabled": true
      },
      "stringEntries": {}
    },
    "client-crystals": {
      "id": "client-crystals",
      "objectEntries": {},
      "integerEntries": {
        "module-toggle-keybind": 256
      },
      "doubleEntries": {},
      "booleanEntries": {
        "module-enabled": true
      },
      "stringEntries": {}
    },
    "shield-switch": {
      "id": "shield-switch",
      "objectEntries": {},
      "integerEntries": {
        "module-toggle-keybind": 256
      },
      "doubleEntries": {},
      "booleanEntries": {
        "module-enabled": false
      },
      "stringEntries": {}
    },
    "gap-swap": {
      "id": "gap-swap",
      "objectEntries": {},
      "integerEntries": {
        "module-toggle-keybind": 256
      },
      "doubleEntries": {},
      "booleanEntries": {
        "module-enabled": false
      },
      "stringEntries": {}
    },
    "totem-pops": {
      "id": "totem-pops",
      "objectEntries": {},
      "integerEntries": {
        "module-toggle-keybind": 256
      },
      "doubleEntries": {},
      "booleanEntries": {
        "module-enabled": false,
        "show-own": true
      },
      "stringEntries": {
        "own-pop-name": "\u00266\u0026nYou",
        "enemy-death-message": "\u00267\u0026n%player% \u00268\u0026o died after popping \u00267\u0026o(\u0026e%pops%\u00267\u0026o) \u00268totems!",
        "enemy-pop-message": "\u00267\u0026n%player% \u00268\u0026o popped \u00267\u0026o(\u0026e%pops%\u00267\u0026o) \u00268totems!"
      }
    },
    "health-as-bar": {
      "id": "health-as-bar",
      "objectEntries": {},
      "integerEntries": {
        "module-toggle-keybind": 256
      },
      "doubleEntries": {},
      "booleanEntries": {
        "show-value-text": true,
        "module-enabled": true
      },
      "stringEntries": {}
    },
    "crystal-switch": {
      "id": "crystal-switch",
      "objectEntries": {},
      "integerEntries": {
        "module-toggle-keybind": 71
      },
      "doubleEntries": {},
      "booleanEntries": {
        "on-obsidian": true,
        "on-glowstone": true,
        "on-totem": true,
        "module-enabled": true,
        "on-sword": true,
        "on-anchor": true,
        "on-crystal": true
      },
      "stringEntries": {}
    },
    "crystal-speed": {
      "id": "crystal-speed",
      "objectEntries": {},
      "integerEntries": {
        "module-toggle-keybind": 256
      },
      "doubleEntries": {},
      "booleanEntries": {
        "module-enabled": true
      },
      "stringEntries": {}
    },
    "gui-cursor": {
      "id": "gui-cursor",
      "objectEntries": {},
      "integerEntries": {
        "module-toggle-keybind": 256
      },
      "doubleEntries": {},
      "booleanEntries": {
        "totem-shift-holder": true,
        "module-enabled": true
      },
      "stringEntries": {
        "cursor-action": "HOVER_TOTEM"
      }
    },
    "anti-crash": {
      "id": "anti-crash",
      "objectEntries": {},
      "integerEntries": {
        "module-toggle-keybind": 256
      },
      "doubleEntries": {
        "max-explosion-velocity": 100000.0,
        "max-explosion-radius": 100.0,
        "max-particle-amount": 500.0,
        "max-explosion-blocks": 100000.0
      },
      "booleanEntries": {
        "module-enabled": true,
        "send-feedback": true
      },
      "stringEntries": {}
    },
    "rail-swap": {
      "id": "rail-swap",
      "objectEntries": {},
      "integerEntries": {
        "module-toggle-keybind": 256
      },
      "doubleEntries": {},
      "booleanEntries": {
        "module-enabled": false
      },
      "stringEntries": {}
    },
    "module-list-hud": {
      "id": "module-list-hud",
      "objectEntries": {},
      "integerEntries": {
        "module-toggle-keybind": 256
      },
      "doubleEntries": {},
      "booleanEntries": {
        "module-enabled": false
      },
      "stringEntries": {}
    },
    "tnt-swap": {
      "id": "tnt-swap",
      "objectEntries": {},
      "integerEntries": {
        "module-toggle-keybind": 256
      },
      "doubleEntries": {},
      "booleanEntries": {
        "module-enabled": false,
        "instant": false
      },
      "stringEntries": {}
    },
    "in-game-huds": {
      "id": "in-game-huds",
      "objectEntries": {},
      "integerEntries": {
        "color-alpha": 64,
        "color-green": 205,
        "color-blue": 223,
        "module-toggle-keybind": 256,
        "color-red": 7
      },
      "doubleEntries": {
        "target-hud-stay-time": 600.0
      },
      "booleanEntries": {
        "render-hud-borders": true,
        "render-resource-hud": true,
        "module-enabled": true,
        "render-icon-hud": false,
        "render-clock-hud": true,
        "render-crosshair-hud": false,
        "render-biome-hud": false,
        "target-hud-no-combat-disable": true,
        "render-fps-hud": true,
        "render-position-hud": false,
        "render-ping-hud": true,
        "render-direction-hud": false,
        "render-target-hud": true,
        "render-rotation-hud": false
      },
      "stringEntries": {
        "clock-hud-hour-display": "HOUR_12"
      }
    },
    "render-own-name": {
      "id": "render-own-name",
      "objectEntries": {},
      "integerEntries": {
        "module-toggle-keybind": 256
      },
      "doubleEntries": {},
      "booleanEntries": {
        "module-enabled": true
      },
      "stringEntries": {}
    },
    "message-resend": {
      "id": "message-resend",
      "objectEntries": {},
      "integerEntries": {
        "module-toggle-keybind": 256,
        "message-resend-keybind": 265
      },
      "doubleEntries": {},
      "booleanEntries": {
        "module-enabled": true
      },
      "stringEntries": {}
    },
    "ghost-totem": {
      "id": "ghost-totem",
      "objectEntries": {},
      "integerEntries": {
        "module-toggle-keybind": 256
      },
      "doubleEntries": {},
      "booleanEntries": {
        "module-enabled": true
      },
      "stringEntries": {
        "render-mode": "Both"
      }
    },
    "next-block": {
      "id": "next-block",
      "objectEntries": {},
      "integerEntries": {
        "module-toggle-keybind": 78
      },
      "doubleEntries": {},
      "booleanEntries": {
        "should-raytrace": true,
        "module-enabled": true
      },
      "stringEntries": {}
    },
    "glowing-entities": {
      "id": "glowing-entities",
      "objectEntries": {},
      "integerEntries": {
        "module-toggle-keybind": 72
      },
      "doubleEntries": {},
      "booleanEntries": {
        "module-enabled": true
      },
      "stringEntries": {}
    },
    "no-item-bounce": {
      "id": "no-item-bounce",
      "objectEntries": {},
      "integerEntries": {
        "module-toggle-keybind": 256
      },
      "doubleEntries": {},
      "booleanEntries": {
        "module-enabled": true
      },
      "stringEntries": {}
    },
    "totem-overlay": {
      "id": "totem-overlay",
      "objectEntries": {},
      "integerEntries": {
        "module-toggle-keybind": 256
      },
      "doubleEntries": {},
      "booleanEntries": {
        "Fill": true,
        "Meme": false,
        "Crosshair icon": false,
        "module-enabled": false,
        "Border": false
      },
      "stringEntries": {}
    },
    "no-game-overlay": {
      "id": "no-game-overlay",
      "objectEntries": {},
      "integerEntries": {
        "module-toggle-keybind": 256
      },
      "doubleEntries": {},
      "booleanEntries": {
        "module-enabled": true
      },
      "stringEntries": {}
    },
    "sword-swap": {
      "id": "sword-swap",
      "objectEntries": {},
      "integerEntries": {
        "module-toggle-keybind": 256
      },
      "doubleEntries": {},
      "booleanEntries": {
        "module-enabled": false
      },
      "stringEntries": {}
    },
    "armor-hud": {
      "id": "armor-hud",
      "objectEntries": {},
      "integerEntries": {
        "module-toggle-keybind": 256
      },
      "doubleEntries": {},
      "booleanEntries": {
        "module-enabled": true
      },
      "stringEntries": {
        "hand-option": "MAIN_HAND"
      }
    },
    "pearl-switch": {
      "id": "pearl-switch",
      "objectEntries": {},
      "integerEntries": {
        "module-toggle-keybind": 71
      },
      "doubleEntries": {},
      "booleanEntries": {
        "on-totem": true,
        "module-enabled": true,
        "on-sword": true
      },
      "stringEntries": {}
    },
    "zoom": {
      "id": "zoom",
      "objectEntries": {},
      "integerEntries": {
        "module-toggle-keybind": 256,
        "zoom-key": 66
      },
      "doubleEntries": {
        "Multiplier.": 0.3
      },
      "booleanEntries": {
        "module-enabled": true,
        "scroll-to-change": true
      },
      "stringEntries": {}
    },
    "anchor-switch": {
      "id": "anchor-switch",
      "objectEntries": {},
      "integerEntries": {
        "module-toggle-keybind": 71
      },
      "doubleEntries": {},
      "booleanEntries": {
        "module-enabled": true
      },
      "stringEntries": {}
    },
    "crystal-anchor": {
      "id": "crystal-anchor",
      "objectEntries": {},
      "integerEntries": {
        "module-toggle-keybind": 71
      },
      "doubleEntries": {},
      "booleanEntries": {
        "module-enabled": true,
        "on-sword": false,
        "on-crystal": true,
        "on-pickaxe": false
      },
      "stringEntries": {}
    },
    "chat-prefix": {
      "id": "chat-prefix",
      "objectEntries": {},
      "integerEntries": {
        "module-toggle-keybind": 256
      },
      "doubleEntries": {
        "mentions-pitch": 2.0,
        "mentions-volume": 10.0
      },
      "booleanEntries": {
        "mentions": true,
        "module-enabled": true
      },
      "stringEntries": {
        "text-font-style": "Normal",
        "chat-suffix": "\"}",
        "chat-prefix": "{\"text\":\""
      }
    },
    "silk-touch": {
      "id": "silk-touch",
      "objectEntries": {},
      "integerEntries": {
        "module-toggle-keybind": 256
      },
      "doubleEntries": {},
      "booleanEntries": {
        "module-enabled": false
      },
      "stringEntries": {}
    },
    "slow-hand-swing": {
      "id": "slow-hand-swing",
      "objectEntries": {},
      "integerEntries": {
        "module-toggle-keybind": 256
      },
      "doubleEntries": {},
      "booleanEntries": {
        "module-enabled": false
      },
      "stringEntries": {}
    },
    "bow-swap": {
      "id": "bow-swap",
      "objectEntries": {},
      "integerEntries": {
        "module-toggle-keybind": 256
      },
      "doubleEntries": {},
      "booleanEntries": {
        "module-enabled": false,
        "pull-bow": false
      },
      "stringEntries": {}
    },
    "axe-swap": {
      "id": "axe-swap",
      "objectEntries": {},
      "integerEntries": {
        "module-toggle-keybind": 256
      },
      "doubleEntries": {},
      "booleanEntries": {
        "module-enabled": false
      },
      "stringEntries": {}
    },
    "no-scoreboard": {
      "id": "no-scoreboard",
      "objectEntries": {},
      "integerEntries": {
        "module-toggle-keybind": 256
      },
      "doubleEntries": {},
      "booleanEntries": {
        "cancel-scoreboard-packets": false,
        "module-enabled": true
      },
      "stringEntries": {}
    },
    "no-server-packs": {
      "id": "no-server-packs",
      "objectEntries": {},
      "integerEntries": {
        "module-toggle-keybind": 256
      },
      "doubleEntries": {},
      "booleanEntries": {
        "module-enabled": true
      },
      "stringEntries": {}
    },
    "explode-particles": {
      "id": "explode-particles",
      "objectEntries": {},
      "integerEntries": {
        "module-toggle-keybind": 256
      },
      "doubleEntries": {},
      "booleanEntries": {
        "disable-black-fire-smoke": true,
        "module-enabled": true,
        "disable-potion-particles": true,
        "disable-white-poof-cloud": true
      },
      "stringEntries": {}
    },
    "obsidian-switch": {
      "id": "obsidian-switch",
      "objectEntries": {},
      "integerEntries": {
        "module-toggle-keybind": 71
      },
      "doubleEntries": {},
      "booleanEntries": {
        "on-obsidian": true,
        "on-glowstone": true,
        "on-totem": true,
        "module-enabled": true,
        "on-sword": true,
        "on-anchor": true,
        "on-crystal": true
      },
      "stringEntries": {}
    },
    "discord-rpc": {
      "id": "discord-rpc",
      "objectEntries": {},
      "integerEntries": {
        "module-toggle-keybind": 256
      },
      "doubleEntries": {},
      "booleanEntries": {
        "module-enabled": true
      },
      "stringEntries": {
        "Presence Details": "ClickCrystals on TOP!"
      }
    },
    "death-resprint": {
      "id": "death-resprint",
      "objectEntries": {},
      "integerEntries": {
        "module-toggle-keybind": 256
      },
      "doubleEntries": {},
      "booleanEntries": {
        "module-enabled": true
      },
      "stringEntries": {}
    },
    "entity-statuses": {
      "id": "entity-statuses",
      "objectEntries": {},
      "integerEntries": {
        "module-toggle-keybind": 256
      },
      "doubleEntries": {},
      "booleanEntries": {
        "module-enabled": false
      },
      "stringEntries": {}
    }
  }
}
```

#### Default Config
- Default generated
- [table of contents](https://github.com/ItziSpyder/ClickCrystals/wiki/Client-Configs#table-of-contents)

```json
{
  "keybindEntries": {
    "command-prefix": 44,
    "open-hud-editor-screen": 59,
    "open-clickcrystals-module-screen": 39
  },
  "positionEntries": {},
  "moduleEntries": {
    "full-bright": {
      "id": "full-bright",
      "objectEntries": {},
      "integerEntries": {
        "module-toggle-keybind": 256
      },
      "doubleEntries": {},
      "booleanEntries": {
        "module-enabled": false
      },
      "stringEntries": {}
    },
    "no-view-bob": {
      "id": "no-view-bob",
      "objectEntries": {},
      "integerEntries": {
        "module-toggle-keybind": 256
      },
      "doubleEntries": {},
      "booleanEntries": {
        "module-enabled": false
      },
      "stringEntries": {}
    },
    "click-crystal": {
      "id": "click-crystal",
      "objectEntries": {},
      "integerEntries": {
        "module-toggle-keybind": 256
      },
      "doubleEntries": {},
      "booleanEntries": {
        "module-enabled": false
      },
      "stringEntries": {}
    },
    "view-model": {
      "id": "view-model",
      "objectEntries": {},
      "integerEntries": {
        "module-toggle-keybind": 256
      },
      "doubleEntries": {
        "main-rotation-y": 0.0,
        "main-rotation-z": 0.0,
        "main-rotation-x": 0.0,
        "main-position-x": 0.0,
        "off-rotation-z": 0.0,
        "main-position-y": 0.0,
        "off-rotation-y": 0.0,
        "main-position-z": 0.0,
        "off-position-y": 0.0,
        "off-position-x": 0.0,
        "off-rotation-x": 0.0,
        "off-position-z": 0.0
      },
      "booleanEntries": {
        "module-enabled": false
      },
      "stringEntries": {}
    },
    "no-hurt-cam": {
      "id": "no-hurt-cam",
      "objectEntries": {},
      "integerEntries": {
        "module-toggle-keybind": 256
      },
      "doubleEntries": {},
      "booleanEntries": {
        "module-enabled": false
      },
      "stringEntries": {}
    },
    "auto-gg": {
      "id": "auto-gg",
      "objectEntries": {},
      "integerEntries": {
        "module-toggle-keybind": 256
      },
      "doubleEntries": {
        "entity-range": 7.5
      },
      "booleanEntries": {
        "module-enabled": false
      },
      "stringEntries": {
        "random-message-4": "noice",
        "random-message-5": "ha better luck next time",
        "random-message-2": "good game",
        "random-message-3": "ez",
        "random-message-1": "gg"
      }
    },
    "gui-borders": {
      "id": "gui-borders",
      "objectEntries": {},
      "integerEntries": {
        "module-toggle-keybind": 256
      },
      "doubleEntries": {},
      "booleanEntries": {
        "module-enabled": false
      },
      "stringEntries": {}
    },
    "tool-switcher": {
      "id": "tool-switcher",
      "objectEntries": {},
      "integerEntries": {
        "module-toggle-keybind": 256
      },
      "doubleEntries": {},
      "booleanEntries": {
        "exclude-sword": true,
        "exclude-glowstone": true,
        "exclude-totem": true,
        "module-enabled": false,
        "exclude-crystal": true,
        "exclude-obsidian": true,
        "exclude-anchor": true
      },
      "stringEntries": {}
    },
    "auto-respawn": {
      "id": "auto-respawn",
      "objectEntries": {},
      "integerEntries": {
        "module-toggle-keybind": 256
      },
      "doubleEntries": {},
      "booleanEntries": {
        "module-enabled": false
      },
      "stringEntries": {}
    },
    "no-load-screen": {
      "id": "no-load-screen",
      "objectEntries": {},
      "integerEntries": {
        "module-toggle-keybind": 256
      },
      "doubleEntries": {},
      "booleanEntries": {
        "module-enabled": false
      },
      "stringEntries": {}
    },
    "client-crystals": {
      "id": "client-crystals",
      "objectEntries": {},
      "integerEntries": {
        "module-toggle-keybind": 256
      },
      "doubleEntries": {},
      "booleanEntries": {
        "module-enabled": false
      },
      "stringEntries": {}
    },
    "shield-switch": {
      "id": "shield-switch",
      "objectEntries": {},
      "integerEntries": {
        "module-toggle-keybind": 256
      },
      "doubleEntries": {},
      "booleanEntries": {
        "module-enabled": false
      },
      "stringEntries": {}
    },
    "totem-pops": {
      "id": "totem-pops",
      "objectEntries": {},
      "integerEntries": {
        "module-toggle-keybind": 256
      },
      "doubleEntries": {},
      "booleanEntries": {
        "module-enabled": false,
        "show-own": true
      },
      "stringEntries": {
        "own-pop-name": "\u00266\u0026nYou",
        "enemy-death-message": "\u00267\u0026n%player% \u00268\u0026o died after popping \u00267\u0026o(\u0026e%pops%\u00267\u0026o) \u00268totems!",
        "enemy-pop-message": "\u00267\u0026n%player% \u00268\u0026o popped \u00267\u0026o(\u0026e%pops%\u00267\u0026o) \u00268totems!"
      }
    },
    "gap-swap": {
      "id": "gap-swap",
      "objectEntries": {},
      "integerEntries": {
        "module-toggle-keybind": 256
      },
      "doubleEntries": {},
      "booleanEntries": {
        "module-enabled": false
      },
      "stringEntries": {}
    },
    "health-as-bar": {
      "id": "health-as-bar",
      "objectEntries": {},
      "integerEntries": {
        "module-toggle-keybind": 256
      },
      "doubleEntries": {},
      "booleanEntries": {
        "show-value-text": true,
        "module-enabled": false
      },
      "stringEntries": {}
    },
    "crystal-switch": {
      "id": "crystal-switch",
      "objectEntries": {},
      "integerEntries": {
        "module-toggle-keybind": 256
      },
      "doubleEntries": {},
      "booleanEntries": {
        "on-obsidian": true,
        "on-glowstone": true,
        "on-totem": true,
        "module-enabled": false,
        "on-sword": true,
        "on-anchor": true,
        "on-crystal": false
      },
      "stringEntries": {}
    },
    "gui-cursor": {
      "id": "gui-cursor",
      "objectEntries": {},
      "integerEntries": {
        "module-toggle-keybind": 256
      },
      "doubleEntries": {},
      "booleanEntries": {
        "totem-shift-holder": false,
        "module-enabled": false
      },
      "stringEntries": {
        "cursor-action": "CENTER_FIX"
      }
    },
    "crystal-speed": {
      "id": "crystal-speed",
      "objectEntries": {},
      "integerEntries": {
        "module-toggle-keybind": 256
      },
      "doubleEntries": {},
      "booleanEntries": {
        "module-enabled": false
      },
      "stringEntries": {}
    },
    "anti-crash": {
      "id": "anti-crash",
      "objectEntries": {},
      "integerEntries": {
        "module-toggle-keybind": 256
      },
      "doubleEntries": {
        "max-explosion-velocity": 100000.0,
        "max-explosion-radius": 100.0,
        "max-particle-amount": 500.0,
        "max-explosion-blocks": 100000.0
      },
      "booleanEntries": {
        "module-enabled": false,
        "send-feedback": true
      },
      "stringEntries": {}
    },
    "rail-swap": {
      "id": "rail-swap",
      "objectEntries": {},
      "integerEntries": {
        "module-toggle-keybind": 256
      },
      "doubleEntries": {},
      "booleanEntries": {
        "module-enabled": false
      },
      "stringEntries": {}
    },
    "module-list-hud": {
      "id": "module-list-hud",
      "objectEntries": {},
      "integerEntries": {
        "module-toggle-keybind": 256
      },
      "doubleEntries": {},
      "booleanEntries": {
        "module-enabled": false
      },
      "stringEntries": {}
    },
    "tnt-swap": {
      "id": "tnt-swap",
      "objectEntries": {},
      "integerEntries": {
        "module-toggle-keybind": 256
      },
      "doubleEntries": {},
      "booleanEntries": {
        "module-enabled": false,
        "instant": false
      },
      "stringEntries": {}
    },
    "in-game-huds": {
      "id": "in-game-huds",
      "objectEntries": {},
      "integerEntries": {
        "color-alpha": 64,
        "color-green": 205,
        "color-blue": 223,
        "module-toggle-keybind": 256,
        "color-red": 7
      },
      "doubleEntries": {
        "target-hud-stay-time": 10.0
      },
      "booleanEntries": {
        "render-hud-borders": true,
        "module-enabled": false,
        "render-icon-hud": true,
        "render-clock-hud": true,
        "render-crosshair-hud": true,
        "render-biome-hud": true,
        "target-hud-no-combat-disable": false,
        "render-fps-hud": true,
        "render-position-hud": true,
        "render-ping-hud": true,
        "render-direction-hud": true,
        "render-target-hud": true,
        "render-rotation-hud": true
      },
      "stringEntries": {
        "clock-hud-hour-display": "HOUR_12"
      }
    },
    "render-own-name": {
      "id": "render-own-name",
      "objectEntries": {},
      "integerEntries": {
        "module-toggle-keybind": 256
      },
      "doubleEntries": {},
      "booleanEntries": {
        "module-enabled": false
      },
      "stringEntries": {}
    },
    "message-resend": {
      "id": "message-resend",
      "objectEntries": {},
      "integerEntries": {
        "module-toggle-keybind": 256,
        "message-resend-keybind": 265
      },
      "doubleEntries": {},
      "booleanEntries": {
        "module-enabled": false
      },
      "stringEntries": {}
    },
    "next-block": {
      "id": "next-block",
      "objectEntries": {},
      "integerEntries": {
        "module-toggle-keybind": 256
      },
      "doubleEntries": {},
      "booleanEntries": {
        "should-raytrace": true,
        "module-enabled": false
      },
      "stringEntries": {}
    },
    "ghost-totem": {
      "id": "ghost-totem",
      "objectEntries": {},
      "integerEntries": {
        "module-toggle-keybind": 256
      },
      "doubleEntries": {},
      "booleanEntries": {
        "module-enabled": false
      },
      "stringEntries": {
        "render-mode": "OffHand"
      }
    },
    "glowing-entities": {
      "id": "glowing-entities",
      "objectEntries": {},
      "integerEntries": {
        "module-toggle-keybind": 256
      },
      "doubleEntries": {},
      "booleanEntries": {
        "module-enabled": false
      },
      "stringEntries": {}
    },
    "no-item-bounce": {
      "id": "no-item-bounce",
      "objectEntries": {},
      "integerEntries": {
        "module-toggle-keybind": 256
      },
      "doubleEntries": {},
      "booleanEntries": {
        "module-enabled": false
      },
      "stringEntries": {}
    },
    "no-game-overlay": {
      "id": "no-game-overlay",
      "objectEntries": {},
      "integerEntries": {
        "module-toggle-keybind": 256
      },
      "doubleEntries": {},
      "booleanEntries": {
        "module-enabled": false
      },
      "stringEntries": {}
    },
    "pearl-switch": {
      "id": "pearl-switch",
      "objectEntries": {},
      "integerEntries": {
        "module-toggle-keybind": 256
      },
      "doubleEntries": {},
      "booleanEntries": {
        "on-totem": true,
        "module-enabled": false,
        "on-sword": true
      },
      "stringEntries": {}
    },
    "armor-hud": {
      "id": "armor-hud",
      "objectEntries": {},
      "integerEntries": {
        "module-toggle-keybind": 256
      },
      "doubleEntries": {
        "enemy-tracking-distance": 10.0
      },
      "booleanEntries": {
        "show-enemy-info": false,
        "show-offhand-item": true,
        "module-enabled": false,
        "show-mainhand-item": true,
        "left-side": false
      },
      "stringEntries": {}
    },
    "totem-overlay": {
      "id": "totem-overlay",
      "objectEntries": {},
      "integerEntries": {
        "module-toggle-keybind": 256
      },
      "doubleEntries": {},
      "booleanEntries": {
        "Fill": true,
        "Meme": false,
        "Crosshair icon": false,
        "module-enabled": false,
        "Border": false
      },
      "stringEntries": {}
    },
    "sword-swap": {
      "id": "sword-swap",
      "objectEntries": {},
      "integerEntries": {
        "module-toggle-keybind": 256
      },
      "doubleEntries": {},
      "booleanEntries": {
        "module-enabled": false
      },
      "stringEntries": {}
    },
    "zoom": {
      "id": "zoom",
      "objectEntries": {},
      "integerEntries": {
        "module-toggle-keybind": 256,
        "zoom-key": 66
      },
      "doubleEntries": {
        "Multiplier.": 0.3
      },
      "booleanEntries": {
        "module-enabled": false,
        "scroll-to-change": false
      },
      "stringEntries": {}
    },
    "anchor-switch": {
      "id": "anchor-switch",
      "objectEntries": {},
      "integerEntries": {
        "module-toggle-keybind": 256
      },
      "doubleEntries": {},
      "booleanEntries": {
        "module-enabled": false
      },
      "stringEntries": {}
    },
    "crystal-anchor": {
      "id": "crystal-anchor",
      "objectEntries": {},
      "integerEntries": {
        "module-toggle-keybind": 256
      },
      "doubleEntries": {},
      "booleanEntries": {
        "module-enabled": false,
        "on-sword": false,
        "on-crystal": true,
        "on-pickaxe": false
      },
      "stringEntries": {}
    },
    "chat-prefix": {
      "id": "chat-prefix",
      "objectEntries": {},
      "integerEntries": {
        "module-toggle-keybind": 256
      },
      "doubleEntries": {
        "mentions-pitch": 2.0,
        "mentions-volume": 1.0
      },
      "booleanEntries": {
        "mentions": true,
        "module-enabled": false
      },
      "stringEntries": {
        "text-font-style": "Normal",
        "chat-suffix": "",
        "chat-prefix": ""
      }
    },
    "silk-touch": {
      "id": "silk-touch",
      "objectEntries": {},
      "integerEntries": {
        "module-toggle-keybind": 256
      },
      "doubleEntries": {},
      "booleanEntries": {
        "module-enabled": false
      },
      "stringEntries": {}
    },
    "slow-hand-swing": {
      "id": "slow-hand-swing",
      "objectEntries": {},
      "integerEntries": {
        "module-toggle-keybind": 256
      },
      "doubleEntries": {},
      "booleanEntries": {
        "module-enabled": false
      },
      "stringEntries": {}
    },
    "bow-swap": {
      "id": "bow-swap",
      "objectEntries": {},
      "integerEntries": {
        "module-toggle-keybind": 256
      },
      "doubleEntries": {},
      "booleanEntries": {
        "module-enabled": false,
        "pull-bow": false
      },
      "stringEntries": {}
    },
    "axe-swap": {
      "id": "axe-swap",
      "objectEntries": {},
      "integerEntries": {
        "module-toggle-keybind": 256
      },
      "doubleEntries": {},
      "booleanEntries": {
        "module-enabled": false
      },
      "stringEntries": {}
    },
    "no-scoreboard": {
      "id": "no-scoreboard",
      "objectEntries": {},
      "integerEntries": {
        "module-toggle-keybind": 256
      },
      "doubleEntries": {},
      "booleanEntries": {
        "cancel-scoreboard-packets": false,
        "module-enabled": false
      },
      "stringEntries": {}
    },
    "no-server-packs": {
      "id": "no-server-packs",
      "objectEntries": {},
      "integerEntries": {
        "module-toggle-keybind": 256
      },
      "doubleEntries": {},
      "booleanEntries": {
        "module-enabled": false
      },
      "stringEntries": {}
    },
    "explode-particles": {
      "id": "explode-particles",
      "objectEntries": {},
      "integerEntries": {
        "module-toggle-keybind": 256
      },
      "doubleEntries": {},
      "booleanEntries": {
        "disable-black-fire-smoke": true,
        "module-enabled": false,
        "disable-potion-particles": true,
        "disable-white-poof-cloud": true
      },
      "stringEntries": {}
    },
    "obsidian-switch": {
      "id": "obsidian-switch",
      "objectEntries": {},
      "integerEntries": {
        "module-toggle-keybind": 256
      },
      "doubleEntries": {},
      "booleanEntries": {
        "on-obsidian": true,
        "on-glowstone": true,
        "on-totem": true,
        "module-enabled": false,
        "on-sword": true,
        "on-anchor": true,
        "on-crystal": true
      },
      "stringEntries": {}
    },
    "discord-rpc": {
      "id": "discord-rpc",
      "objectEntries": {},
      "integerEntries": {
        "module-toggle-keybind": 256
      },
      "doubleEntries": {},
      "booleanEntries": {
        "module-enabled": false
      },
      "stringEntries": {
        "Presence Details": "ClickCrystals on TOP!"
      }
    }
  }
}
```