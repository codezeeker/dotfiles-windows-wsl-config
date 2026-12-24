# Minimal Blue Oh My Posh Prompt

This is the Oh My Posh theme shown in the reference setup. Save it as `minimal-blue.omp.json` beside the PowerShell profile. The PowerShell profile must initialize Oh My Posh before mise activation; see [windows-pshell.md](windows-pshell.md).

The first prompt line shows a folder icon, the last two path components, the Git branch when available, and the last command's status. The 24-hour clock is right-aligned and hidden when it would overflow. The second line starts with a blue prompt character. A Nerd Font is required for the folder and status glyphs.

```json
{
    "$schema": "https://raw.githubusercontent.com/JanDeDobbeleer/oh-my-posh/main/themes/schema.json",
    "version": 3,
    "blocks": [
        {
            "type": "prompt",
            "alignment": "left",
            "segments": [
                {
                    "type": "path",
                    "style": "plain",
                    "foreground": "#86BCE8",
                    "template": "\uf07c {{ $count := len .Folders }}{{ if eq $count 0 }}{{ .Path }}{{ else }}{{ if gt $count 1 }}<#A9D6F5>{{ (index .Folders (sub $count 2)).Name }}</>/{{ end }}<#7B97C2>{{ (index .Folders (sub $count 1)).Name }}{{ end }}"
                },
                {
                    "type": "git",
                    "style": "plain",
                    "foreground": "#FFFFFF",
                    "background": "#315C80",
                    "template": " {{ .HEAD }} "
                },
                {
                    "type": "status",
                    "style": "plain",
                    "foreground": "#72A4D0",
                    "template": " \u2717 {{ .Code }}"
                }
            ]
        },
        {
            "type": "prompt",
            "alignment": "right",
            "overflow": "hide",
            "segments": [
                {
                    "type": "time",
                    "style": "plain",
                    "foreground": "#7099C2",
                    "template": "{{ .CurrentDate | date .Format }}",
                    "properties": {
                        "time_format": "15:04"
                    }
                }
            ]
        },
        {
            "type": "prompt",
            "alignment": "left",
            "newline": true,
            "segments": [
                {
                    "type": "text",
                    "style": "plain",
                    "foreground": "#86BCE8",
                    "template": "› "
                }
            ]
        }
    ]
}
```

The theme uses the Oh My Posh v3 configuration format captured in the screenshot. If you use a newer Oh My Posh release that reports a theme schema or migration warning, consult its current theme documentation before changing the version or segment options.
