# ZeroSkills
```
 /$$$$$$$$                                /$$$$$$  /$$       /$$ /$$ /$$          
|_____ $$                                /$$__  $$| $$      |__/| $$| $$          
     /$$/   /$$$$$$   /$$$$$$   /$$$$$$ | $$  \__/| $$   /$$ /$$| $$| $$  /$$$$$$$
    /$$/   /$$__  $$ /$$__  $$ /$$__  $$|  $$$$$$ | $$  /$$/| $$| $$| $$ /$$_____/
   /$$/   | $$$$$$$$| $$  \__/| $$  \ $$ \____  $$| $$$$$$/ | $$| $$| $$|  $$$$$$ 
  /$$/    | $$_____/| $$      | $$  | $$ /$$  \ $$| $$_  $$ | $$| $$| $$ \____  $$
 /$$$$$$$$|  $$$$$$$| $$      |  $$$$$$/|  $$$$$$/| $$ \  $$| $$| $$| $$ /$$$$$$$/
|________/ \_______/|__/       \______/  \______/ |__/  \__/|__/|__/|__/|_______/                         
 ```                                                                          
A growing collection of agent skills for design, code, writing, and more. Each skill is a standard `SKILL.md` folder that works with any agent supporting the Agent Skills format.

## Skills

| Skill | What it does |
| --- | --- |
| [`zero-web-design`](skills/zero-web-design/SKILL.md) | Builds modern, polished, distinctive websites with deliberate typography, color, spacing, and restrained motion |
| [`zero-web-design-portfolio`](skills/zero-web-design-portfolio/SKILL.md) | Builds portfolio and personal showcase sites for designers, developers, photographers, and creatives — curated project gallery, case studies, and a human introduction |
| [`zero-web-copy`](skills/zero-web-copy/SKILL.md) | Writes and improves website copy and microcopy, from hero headlines and calls to action to error and empty states |
| [`zero-web-design-business`](skills/zero-web-design-business/SKILL.md) | Plans and designs business websites: site structure, page layouts, conversion paths, trust signals, and local findability |

## Install

Use the `skills` CLI, which detects your agents and installs to the right place:

```bash
npx skills add YOUR-USERNAME/ZeroSkills                           # choose skills interactively
npx skills add YOUR-USERNAME/ZeroSkills --skill zero-web-design   # one skill
npx skills add YOUR-USERNAME/ZeroSkills --list                    # list available skills
```

Or copy a skill folder into your agent's skills directory by hand, for example into a project:

```bash
git clone https://github.com/YOUR-USERNAME/ZeroSkills.git
mkdir -p .agents/skills
cp -r ZeroSkills/skills/zero-web-design .agents/skills/
```

## Layout

```
ZeroSkills/
├── README.md
└── skills/
    ├── zero-web-design/
    │   └── SKILL.md
    ├── zero-web-design-portfolio/
    │   └── SKILL.md
    ├── zero-web-copy/
    │   └── SKILL.md
    └── zero-web-design-business/
        └── SKILL.md
```

One folder per skill, directly under `skills/`.
