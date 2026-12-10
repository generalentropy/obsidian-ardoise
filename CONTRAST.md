# Contrast

Contrast ratios of the colours Ardoise uses, measured with the [WCAG 2](https://www.w3.org/TR/WCAG22/#contrast-minimum) formula. Ardoise aims for level AA:

- 4.5:1 for text
- 3:1 for large text (24px and up) and for icons, borders and controls

Translucent colours (tag pills, highlights, callout backgrounds, links to missing notes) are measured as they appear, laid over the note background.

This file is generated from `theme.css` by `node tools/contrast.mjs`.

## Dark mode

### Note text

| Element | Colour | Background | Ratio | AA |
| --- | --- | --- | ---: | --- |
| Body text | `#e2ded6` | `#2d343d` | 9.37:1 | Pass |
| Bold | `#f2efe9` | `#2d343d` | 10.96:1 | Pass |
| Secondary text | `#abb2b9` | `#2d343d` | 5.87:1 | Pass |
| Faint text (h6, list markers, done tasks) | `#78828c` | `#2d343d` | 3.22:1 | **Below** (4.5:1) |
| Blockquote | `#abb2b9` | `#2d343d` | 5.87:1 | Pass |
| Link | `#dbb57c` | `#2d343d` | 6.53:1 | Pass |
| Link (hover) | `#e7c796` | `#2d343d` | 7.79:1 | Pass |
| Link to a missing note (faded) | `#958163` | `#2d343d` | 3.37:1 | **Below** (4.5:1) |
| Tag | `#a9c7a1` | `#404a4c` | 4.94:1 | Pass |
| Tag (hover) | `#c0d8b9` | `#4b5755` | 4.91:1 | Pass |
| Highlighted text | `#e2ded6` | `#57534c` | 5.71:1 | Pass |
| Active highlight (search) | `#e2ded6` | `#686052` | 4.63:1 | Pass |

### Headings

| Element | Colour | Background | Ratio | AA |
| --- | --- | --- | ---: | --- |
| Heading 1 (about 27px) | `#dcbd8f` | `#2d343d` | 7.02:1 | Pass |
| Heading 2 | `#a7c1de` | `#2d343d` | 6.78:1 | Pass |
| Heading 3 | `#a9c7a1` | `#2d343d` | 6.81:1 | Pass |
| Heading 4 | `#e2ded6` | `#2d343d` | 9.37:1 | Pass |
| Heading 5 | `#abb2b9` | `#2d343d` | 5.87:1 | Pass |
| Heading 6 | `#78828c` | `#2d343d` | 3.22:1 | **Below** (4.5:1) |

### Code

| Element | Colour | Background | Ratio | AA |
| --- | --- | --- | ---: | --- |
| Inline code | `#e0aba6` | `#22282f` | 7.47:1 | Pass |
| Code block text | `#d6d1c7` | `#22282f` | 9.77:1 | Pass |
| Comment | `#78828c` | `#22282f` | 3.80:1 | **Below** (4.5:1) |
| String | `#a9c7a1` | `#22282f` | 8.05:1 | Pass |
| Function | `#9db7cf` | `#22282f` | 7.16:1 | Pass |
| Keyword | `#b4a9cf` | `#22282f` | 6.74:1 | Pass |
| Property | `#92c1c0` | `#22282f` | 7.51:1 | Pass |
| Value | `#d9a47e` | `#22282f` | 6.77:1 | Pass |
| Tag | `#d1a3bf` | `#22282f` | 6.87:1 | Pass |
| Important | `#d68c8c` | `#22282f` | 5.66:1 | Pass |
| Operator | `#abb2b9` | `#22282f` | 6.94:1 | Pass |
| Punctuation | `#8a939c` | `#22282f` | 4.77:1 | Pass |

### Callout titles

| Element | Colour | Background | Ratio | AA |
| --- | --- | --- | ---: | --- |
| Blue (note, info) | `#9db7cf` | `#38414c` | 4.98:1 | Pass |
| Cyan (tip, abstract) | `#92c1c0` | `#37424a` | 5.19:1 | Pass |
| Green (success) | `#a6bea2` | `#394247` | 5.15:1 | Pass |
| Yellow (custom) | `#d9c48a` | `#3e4245` | 5.87:1 | Pass |
| Orange (warning, question) | `#d9a47e` | `#3e3f44` | 4.77:1 | Pass |
| Red (danger, bug) | `#d68c8c` | `#3e3d45` | 4.09:1 | **Below** (4.5:1) |
| Purple (example) | `#b4a9cf` | `#3b404c` | 4.73:1 | Pass |
| Pink (custom) | `#d1a3bf` | `#3d3f4a` | 4.82:1 | Pass |
| Quote | `#abb2b9` | `#3a4149` | 4.85:1 | Pass |

### Interface

| Element | Colour | Background | Ratio | AA |
| --- | --- | --- | ---: | --- |
| File explorer | `#abb2b9` | `#262c33` | 6.58:1 | Pass |
| File explorer, active file | `#e2ded6` | `#353e48` | 8.09:1 | Pass |
| Tab | `#78828c` | `#262c33` | 3.60:1 | **Below** (4.5:1) |
| Active tab | `#e2ded6` | `#2d343d` | 9.37:1 | Pass |
| Status bar | `#78828c` | `#262c33` | 3.60:1 | **Below** (4.5:1) |
| Text on accent (buttons) | `#22282f` | `#dbb57c` | 7.73:1 | Pass |
| Text on accent (hover) | `#22282f` | `#e7c796` | 9.21:1 | Pass |
| Icons | `#abb2b9` | `#262c33` | 6.58:1 | Pass |
| Checkbox border | `#78828c` | `#2d343d` | 3.22:1 | Pass |
| Checked box | `#dbb57c` | `#2d343d` | 6.53:1 | Pass |

### Alternate checkbox icons

| Element | Colour | Background | Ratio | AA |
| --- | --- | --- | ---: | --- |
| Yellow (question, star, idea, key) | `#d9c48a` | `#2d343d` | 7.31:1 | Pass |
| Orange (important, cons, bookmark) | `#d9a47e` | `#2d343d` | 5.73:1 | Pass |
| Red (location, fire, down) | `#d68c8c` | `#2d343d` | 4.78:1 | Pass |
| Green (savings, pros, up) | `#a6bea2` | `#2d343d` | 6.29:1 | Pass |
| Purple (win) | `#b4a9cf` | `#2d343d` | 5.70:1 | Pass |
| Faint (cancelled, forwarded, scheduling) | `#78828c` | `#2d343d` | 3.22:1 | Pass |

## Light mode

### Note text

| Element | Colour | Background | Ratio | AA |
| --- | --- | --- | ---: | --- |
| Body text | `#2f3740` | `#eef0f2` | 10.56:1 | Pass |
| Bold | `#1d242b` | `#eef0f2` | 13.72:1 | Pass |
| Secondary text | `#5b6672` | `#eef0f2` | 5.12:1 | Pass |
| Faint text (h6, list markers, done tasks) | `#7b8590` | `#eef0f2` | 3.28:1 | **Below** (4.5:1) |
| Blockquote | `#5b6672` | `#eef0f2` | 5.12:1 | Pass |
| Link | `#8c5f1f` | `#eef0f2` | 4.87:1 | Pass |
| Link (hover) | `#734d17` | `#eef0f2` | 6.56:1 | Pass |
| Link to a missing note (faded) | `#b39973` | `#eef0f2` | 2.38:1 | **Below** (4.5:1) |
| Tag | `#4c7246` | `#dbe3dd` | 4.20:1 | **Below** (4.5:1) |
| Tag (hover) | `#3d5e38` | `#cfdad0` | 5.13:1 | Pass |
| Highlighted text | `#2f3740` | `#e1d2bb` | 8.11:1 | Pass |
| Active highlight (search) | `#2f3740` | `#dbc6a5` | 7.24:1 | Pass |

### Headings

| Element | Colour | Background | Ratio | AA |
| --- | --- | --- | ---: | --- |
| Heading 1 (about 27px) | `#946a2e` | `#eef0f2` | 4.22:1 | Pass |
| Heading 2 | `#3f6690` | `#eef0f2` | 5.23:1 | Pass |
| Heading 3 | `#4c7246` | `#eef0f2` | 4.83:1 | Pass |
| Heading 4 | `#2f3740` | `#eef0f2` | 10.56:1 | Pass |
| Heading 5 | `#5b6672` | `#eef0f2` | 5.12:1 | Pass |
| Heading 6 | `#7b8590` | `#eef0f2` | 3.28:1 | **Below** (4.5:1) |

### Code

| Element | Colour | Background | Ratio | AA |
| --- | --- | --- | ---: | --- |
| Inline code | `#974842` | `#dfe4e8` | 4.94:1 | Pass |
| Code block text | `#3a434d` | `#dfe4e8` | 7.85:1 | Pass |
| Comment | `#7b8590` | `#dfe4e8` | 2.93:1 | **Below** (4.5:1) |
| String | `#4c7246` | `#dfe4e8` | 4.31:1 | **Below** (4.5:1) |
| Function | `#3f6690` | `#dfe4e8` | 4.67:1 | Pass |
| Keyword | `#6c5a9c` | `#dfe4e8` | 4.58:1 | Pass |
| Property | `#2f7a78` | `#dfe4e8` | 3.93:1 | **Below** (4.5:1) |
| Value | `#a8602e` | `#dfe4e8` | 3.75:1 | **Below** (4.5:1) |
| Tag | `#9c4f7d` | `#dfe4e8` | 4.28:1 | **Below** (4.5:1) |
| Important | `#b04a4a` | `#dfe4e8` | 4.18:1 | **Below** (4.5:1) |
| Operator | `#5b6672` | `#dfe4e8` | 4.57:1 | Pass |
| Punctuation | `#6f7a85` | `#dfe4e8` | 3.42:1 | **Below** (4.5:1) |

### Callout titles

| Element | Colour | Background | Ratio | AA |
| --- | --- | --- | ---: | --- |
| Blue (note, info) | `#3f6690` | `#dde2e8` | 4.59:1 | Pass |
| Cyan (tip, abstract) | `#2f7a78` | `#dbe4e6` | 3.90:1 | **Below** (4.5:1) |
| Green (success) | `#4c7246` | `#dee3e1` | 4.26:1 | **Below** (4.5:1) |
| Yellow (custom) | `#8d7424` | `#e4e4dd` | 3.52:1 | **Below** (4.5:1) |
| Orange (warning, question) | `#a8602e` | `#e7e2de` | 3.72:1 | **Below** (4.5:1) |
| Red (danger, bug) | `#b04a4a` | `#e8dfe1` | 4.11:1 | **Below** (4.5:1) |
| Purple (example) | `#6c5a9c` | `#e1e1e9` | 4.51:1 | Pass |
| Pink (custom) | `#9c4f7d` | `#e6e0e6` | 4.22:1 | **Below** (4.5:1) |
| Quote | `#5b6672` | `#dfe2e5` | 4.51:1 | Pass |

### Interface

| Element | Colour | Background | Ratio | AA |
| --- | --- | --- | ---: | --- |
| File explorer | `#5b6672` | `#e5e9ec` | 4.79:1 | Pass |
| File explorer, active file | `#2f3740` | `#dce2e7` | 9.23:1 | Pass |
| Tab | `#7b8590` | `#e5e9ec` | 3.07:1 | **Below** (4.5:1) |
| Active tab | `#2f3740` | `#eef0f2` | 10.56:1 | Pass |
| Status bar | `#7b8590` | `#e5e9ec` | 3.07:1 | **Below** (4.5:1) |
| Text on accent (buttons) | `#eef0f2` | `#8c5f1f` | 4.87:1 | Pass |
| Text on accent (hover) | `#eef0f2` | `#734d17` | 6.56:1 | Pass |
| Icons | `#5b6672` | `#e5e9ec` | 4.79:1 | Pass |
| Checkbox border | `#7b8590` | `#eef0f2` | 3.28:1 | Pass |
| Checked box | `#8c5f1f` | `#eef0f2` | 4.87:1 | Pass |

### Alternate checkbox icons

| Element | Colour | Background | Ratio | AA |
| --- | --- | --- | ---: | --- |
| Yellow (question, star, idea, key) | `#8d7424` | `#eef0f2` | 3.95:1 | Pass |
| Orange (important, cons, bookmark) | `#a8602e` | `#eef0f2` | 4.20:1 | Pass |
| Red (location, fire, down) | `#b04a4a` | `#eef0f2` | 4.68:1 | Pass |
| Green (savings, pros, up) | `#4c7246` | `#eef0f2` | 4.83:1 | Pass |
| Purple (win) | `#6c5a9c` | `#eef0f2` | 5.13:1 | Pass |
| Faint (cancelled, forwarded, scheduling) | `#7b8590` | `#eef0f2` | 3.28:1 | Pass |

## Style Settings options

The options offered in the [Style Settings](https://github.com/mgmeyers/obsidian-style-settings) plugin. The tables above use the defaults: slate background, ochre accent.

### Accent colours

Ratios below 4.5:1 are in bold.

| Accent | Mode | Link | Link (hover) | Text on accent | Text on accent (hover) | Highlighted text | Active highlight |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Ochre | Dark | 6.53:1 | 7.79:1 | 7.73:1 | 9.21:1 | 5.71:1 | 4.63:1 |
| Ochre | Light | 4.87:1 | 6.56:1 | 4.87:1 | 6.56:1 | 8.11:1 | 7.24:1 |
| Blue | Dark | 6.78:1 | 8.22:1 | 8.02:1 | 9.71:1 | 5.59:1 | 4.51:1 |
| Blue | Light | 5.23:1 | 6.96:1 | 5.23:1 | 6.96:1 | 7.61:1 | 6.60:1 |
| Sage | Dark | 6.81:1 | 8.24:1 | 8.05:1 | 9.74:1 | 5.59:1 | 4.51:1 |
| Sage | Light | 4.83:1 | 6.43:1 | 4.83:1 | 6.43:1 | 7.76:1 | 6.79:1 |
| Rose | Dark | 6.31:1 | 7.64:1 | 7.47:1 | 9.04:1 | 5.77:1 | 4.70:1 |
| Rose | Light | 5.53:1 | 7.23:1 | 5.53:1 | 7.23:1 | 7.59:1 | 6.58:1 |
| Lavender | Dark | 5.70:1 | 7.22:1 | 6.74:1 | 8.54:1 | 5.93:1 | 4.90:1 |
| Lavender | Light | 5.13:1 | 6.77:1 | 5.13:1 | 6.77:1 | 7.62:1 | 6.60:1 |

### Warm background

Every row above, measured again: 144 of 170 pass, including 124 of 150 text rows. Rows whose ratio moves by 0.05 or more:

| Element | Mode | Default | Warm | AA |
| --- | --- | ---: | ---: | --- |
| Bold | Light | 13.72:1 | 13.78:1 | Pass |
| File explorer | Light | 4.79:1 | 4.74:1 | Pass |
| File explorer, active file | Light | 9.23:1 | 9.18:1 | Pass |
| Icons | Light | 4.79:1 | 4.74:1 | Pass |

### Higher contrast

Every row above, measured again: 170 of 170 pass, including 150 of 150 text rows. Rows whose ratio moves by 0.05 or more:

| Element | Mode | Default | Higher contrast | AA |
| --- | --- | ---: | ---: | --- |
| Faint text (h6, list markers, done tasks) | Dark | 3.22:1 | 4.61:1 | Pass |
| Link to a missing note (faded) | Dark | 3.37:1 | 6.53:1 | Pass |
| Heading 6 | Dark | 3.22:1 | 4.61:1 | Pass |
| Comment | Dark | 3.80:1 | 5.45:1 | Pass |
| Important | Dark | 5.66:1 | 6.52:1 | Pass |
| Red (danger, bug) | Dark | 4.09:1 | 4.63:1 | Pass |
| Tab | Dark | 3.60:1 | 5.16:1 | Pass |
| Status bar | Dark | 3.60:1 | 5.16:1 | Pass |
| Checkbox border | Dark | 3.22:1 | 4.61:1 | Pass |
| Red (location, fire, down) | Dark | 4.78:1 | 5.51:1 | Pass |
| Faint (cancelled, forwarded, scheduling) | Dark | 3.22:1 | 4.61:1 | Pass |
| Faint text (h6, list markers, done tasks) | Light | 3.28:1 | 4.95:1 | Pass |
| Link to a missing note (faded) | Light | 2.38:1 | 4.87:1 | Pass |
| Tag | Light | 4.20:1 | 4.59:1 | Pass |
| Heading 3 | Light | 4.83:1 | 5.28:1 | Pass |
| Heading 6 | Light | 3.28:1 | 4.95:1 | Pass |
| Comment | Light | 2.93:1 | 4.57:1 | Pass |
| String | Light | 4.31:1 | 4.71:1 | Pass |
| Property | Light | 3.93:1 | 4.73:1 | Pass |
| Value | Light | 3.75:1 | 4.71:1 | Pass |
| Tag | Light | 4.28:1 | 4.73:1 | Pass |
| Important | Light | 4.18:1 | 4.75:1 | Pass |
| Punctuation | Light | 3.42:1 | 4.57:1 | Pass |
| Cyan (tip, abstract) | Light | 3.90:1 | 4.64:1 | Pass |
| Green (success) | Light | 4.26:1 | 4.62:1 | Pass |
| Yellow (custom) | Light | 3.52:1 | 4.59:1 | Pass |
| Orange (warning, question) | Light | 3.72:1 | 4.61:1 | Pass |
| Red (danger, bug) | Light | 4.11:1 | 4.62:1 | Pass |
| Pink (custom) | Light | 4.22:1 | 4.63:1 | Pass |
| Tab | Light | 3.07:1 | 4.63:1 | Pass |
| Status bar | Light | 3.07:1 | 4.63:1 | Pass |
| Checkbox border | Light | 3.28:1 | 4.95:1 | Pass |
| Yellow (question, star, idea, key) | Light | 3.95:1 | 5.24:1 | Pass |
| Orange (important, cons, bookmark) | Light | 4.20:1 | 5.28:1 | Pass |
| Red (location, fire, down) | Light | 4.68:1 | 5.32:1 | Pass |
| Green (savings, pros, up) | Light | 4.83:1 | 5.27:1 | Pass |
| Faint (cancelled, forwarded, scheduling) | Light | 3.28:1 | 4.95:1 | Pass |

### Higher contrast on the warm background

Every row above, measured again: 170 of 170 pass, including 150 of 150 text rows. Rows whose ratio moves by 0.05 or more:

| Element | Mode | Default | Both | AA |
| --- | --- | ---: | ---: | --- |
| Faint text (h6, list markers, done tasks) | Dark | 3.22:1 | 4.62:1 | Pass |
| Link to a missing note (faded) | Dark | 3.37:1 | 6.55:1 | Pass |
| Heading 6 | Dark | 3.22:1 | 4.62:1 | Pass |
| Comment | Dark | 3.80:1 | 5.46:1 | Pass |
| Important | Dark | 5.66:1 | 6.53:1 | Pass |
| Red (danger, bug) | Dark | 4.09:1 | 4.62:1 | Pass |
| Tab | Dark | 3.60:1 | 5.17:1 | Pass |
| Status bar | Dark | 3.60:1 | 5.17:1 | Pass |
| Checkbox border | Dark | 3.22:1 | 4.62:1 | Pass |
| Red (location, fire, down) | Dark | 4.78:1 | 5.53:1 | Pass |
| Faint (cancelled, forwarded, scheduling) | Dark | 3.22:1 | 4.62:1 | Pass |
| Bold | Light | 13.72:1 | 13.78:1 | Pass |
| Faint text (h6, list markers, done tasks) | Light | 3.28:1 | 5.00:1 | Pass |
| Link to a missing note (faded) | Light | 2.38:1 | 4.90:1 | Pass |
| Tag | Light | 4.20:1 | 4.61:1 | Pass |
| Heading 3 | Light | 4.83:1 | 5.31:1 | Pass |
| Heading 6 | Light | 3.28:1 | 5.00:1 | Pass |
| Comment | Light | 2.93:1 | 4.52:1 | Pass |
| String | Light | 4.31:1 | 4.71:1 | Pass |
| Property | Light | 3.93:1 | 4.73:1 | Pass |
| Value | Light | 3.75:1 | 4.71:1 | Pass |
| Tag | Light | 4.28:1 | 4.73:1 | Pass |
| Important | Light | 4.18:1 | 4.74:1 | Pass |
| Punctuation | Light | 3.42:1 | 4.52:1 | Pass |
| Cyan (tip, abstract) | Light | 3.90:1 | 4.65:1 | Pass |
| Green (success) | Light | 4.26:1 | 4.64:1 | Pass |
| Yellow (custom) | Light | 3.52:1 | 4.61:1 | Pass |
| Orange (warning, question) | Light | 3.72:1 | 4.63:1 | Pass |
| Red (danger, bug) | Light | 4.11:1 | 4.64:1 | Pass |
| Pink (custom) | Light | 4.22:1 | 4.65:1 | Pass |
| File explorer | Light | 4.79:1 | 4.74:1 | Pass |
| File explorer, active file | Light | 9.23:1 | 9.18:1 | Pass |
| Tab | Light | 3.07:1 | 4.65:1 | Pass |
| Status bar | Light | 3.07:1 | 4.65:1 | Pass |
| Icons | Light | 4.79:1 | 4.74:1 | Pass |
| Checkbox border | Light | 3.28:1 | 5.00:1 | Pass |
| Yellow (question, star, idea, key) | Light | 3.95:1 | 5.26:1 | Pass |
| Orange (important, cons, bookmark) | Light | 4.20:1 | 5.31:1 | Pass |
| Red (location, fire, down) | Light | 4.68:1 | 5.34:1 | Pass |
| Green (savings, pros, up) | Light | 4.83:1 | 5.29:1 | Pass |
| Faint (cancelled, forwarded, scheduling) | Light | 3.28:1 | 5.00:1 | Pass |

### Darker background

Dark mode only. Every dark mode row above, measured again: 79 of 85 pass, including 69 of 75 text rows. Rows whose ratio moves by 0.05 or more:

| Element | Mode | Default | Darker | AA |
| --- | --- | ---: | ---: | --- |
| Body text | Dark | 9.37:1 | 10.48:1 | Pass |
| Bold | Dark | 10.96:1 | 12.25:1 | Pass |
| Secondary text | Dark | 5.87:1 | 6.56:1 | Pass |
| Faint text (h6, list markers, done tasks) | Dark | 3.22:1 | 3.59:1 | **Below** (4.5:1) |
| Blockquote | Dark | 5.87:1 | 6.56:1 | Pass |
| Link | Dark | 6.53:1 | 7.30:1 | Pass |
| Link (hover) | Dark | 7.79:1 | 8.71:1 | Pass |
| Link to a missing note (faded) | Dark | 3.37:1 | 3.61:1 | **Below** (4.5:1) |
| Tag | Dark | 4.94:1 | 5.49:1 | Pass |
| Tag (hover) | Dark | 4.91:1 | 5.39:1 | Pass |
| Highlighted text | Dark | 5.71:1 | 6.26:1 | Pass |
| Active highlight (search) | Dark | 4.63:1 | 5.01:1 | Pass |
| Heading 1 (about 27px) | Dark | 7.02:1 | 7.84:1 | Pass |
| Heading 2 | Dark | 6.78:1 | 7.58:1 | Pass |
| Heading 3 | Dark | 6.81:1 | 7.61:1 | Pass |
| Heading 4 | Dark | 9.37:1 | 10.48:1 | Pass |
| Heading 5 | Dark | 5.87:1 | 6.56:1 | Pass |
| Heading 6 | Dark | 3.22:1 | 3.59:1 | **Below** (4.5:1) |
| Inline code | Dark | 7.47:1 | 8.14:1 | Pass |
| Code block text | Dark | 9.77:1 | 10.66:1 | Pass |
| Comment | Dark | 3.80:1 | 4.15:1 | **Below** (4.5:1) |
| String | Dark | 8.05:1 | 8.78:1 | Pass |
| Function | Dark | 7.16:1 | 7.81:1 | Pass |
| Keyword | Dark | 6.74:1 | 7.35:1 | Pass |
| Property | Dark | 7.51:1 | 8.20:1 | Pass |
| Value | Dark | 6.77:1 | 7.38:1 | Pass |
| Tag | Dark | 6.87:1 | 7.49:1 | Pass |
| Important | Dark | 5.66:1 | 6.17:1 | Pass |
| Operator | Dark | 6.94:1 | 7.57:1 | Pass |
| Punctuation | Dark | 4.77:1 | 5.20:1 | Pass |
| Blue (note, info) | Dark | 4.98:1 | 5.55:1 | Pass |
| Cyan (tip, abstract) | Dark | 5.19:1 | 5.79:1 | Pass |
| Green (success) | Dark | 5.15:1 | 5.74:1 | Pass |
| Yellow (custom) | Dark | 5.87:1 | 6.55:1 | Pass |
| Orange (warning, question) | Dark | 4.77:1 | 5.31:1 | Pass |
| Red (danger, bug) | Dark | 4.09:1 | 4.55:1 | Pass |
| Purple (example) | Dark | 4.73:1 | 5.27:1 | Pass |
| Pink (custom) | Dark | 4.82:1 | 5.37:1 | Pass |
| Quote | Dark | 4.85:1 | 5.40:1 | Pass |
| File explorer | Dark | 6.58:1 | 7.22:1 | Pass |
| File explorer, active file | Dark | 8.09:1 | 9.14:1 | Pass |
| Tab | Dark | 3.60:1 | 3.96:1 | **Below** (4.5:1) |
| Active tab | Dark | 9.37:1 | 10.48:1 | Pass |
| Status bar | Dark | 3.60:1 | 3.96:1 | **Below** (4.5:1) |
| Text on accent (buttons) | Dark | 7.73:1 | 8.43:1 | Pass |
| Text on accent (hover) | Dark | 9.21:1 | 10.05:1 | Pass |
| Icons | Dark | 6.58:1 | 7.22:1 | Pass |
| Checkbox border | Dark | 3.22:1 | 3.59:1 | Pass |
| Checked box | Dark | 6.53:1 | 7.30:1 | Pass |
| Yellow (question, star, idea, key) | Dark | 7.31:1 | 8.17:1 | Pass |
| Orange (important, cons, bookmark) | Dark | 5.73:1 | 6.40:1 | Pass |
| Red (location, fire, down) | Dark | 4.78:1 | 5.35:1 | Pass |
| Green (savings, pros, up) | Dark | 6.29:1 | 7.03:1 | Pass |
| Purple (win) | Dark | 5.70:1 | 6.37:1 | Pass |
| Faint (cancelled, forwarded, scheduling) | Dark | 3.22:1 | 3.59:1 | Pass |
| Link, ochre accent | Dark | 6.53:1 | 7.30:1 | Pass |
| Link (hover), ochre accent | Dark | 7.79:1 | 8.71:1 | Pass |
| Text on accent, ochre accent | Dark | 7.73:1 | 8.43:1 | Pass |
| Text on accent (hover), ochre accent | Dark | 9.21:1 | 10.05:1 | Pass |
| Highlighted text, ochre accent | Dark | 5.71:1 | 6.26:1 | Pass |
| Active highlight, ochre accent | Dark | 4.63:1 | 5.01:1 | Pass |
| Link, blue accent | Dark | 6.78:1 | 7.58:1 | Pass |
| Link (hover), blue accent | Dark | 8.22:1 | 9.18:1 | Pass |
| Text on accent, blue accent | Dark | 8.02:1 | 8.75:1 | Pass |
| Text on accent (hover), blue accent | Dark | 9.71:1 | 10.60:1 | Pass |
| Highlighted text, blue accent | Dark | 5.59:1 | 6.13:1 | Pass |
| Active highlight, blue accent | Dark | 4.51:1 | 4.88:1 | Pass |
| Link, sage accent | Dark | 6.81:1 | 7.61:1 | Pass |
| Link (hover), sage accent | Dark | 8.24:1 | 9.21:1 | Pass |
| Text on accent, sage accent | Dark | 8.05:1 | 8.78:1 | Pass |
| Text on accent (hover), sage accent | Dark | 9.74:1 | 10.63:1 | Pass |
| Highlighted text, sage accent | Dark | 5.59:1 | 6.13:1 | Pass |
| Active highlight, sage accent | Dark | 4.51:1 | 4.88:1 | Pass |
| Link, rose accent | Dark | 6.31:1 | 7.06:1 | Pass |
| Link (hover), rose accent | Dark | 7.64:1 | 8.54:1 | Pass |
| Text on accent, rose accent | Dark | 7.47:1 | 8.14:1 | Pass |
| Text on accent (hover), rose accent | Dark | 9.04:1 | 9.86:1 | Pass |
| Highlighted text, rose accent | Dark | 5.77:1 | 6.33:1 | Pass |
| Active highlight, rose accent | Dark | 4.70:1 | 5.09:1 | Pass |
| Link, lavender accent | Dark | 5.70:1 | 6.37:1 | Pass |
| Link (hover), lavender accent | Dark | 7.22:1 | 8.07:1 | Pass |
| Text on accent, lavender accent | Dark | 6.74:1 | 7.35:1 | Pass |
| Text on accent (hover), lavender accent | Dark | 8.54:1 | 9.32:1 | Pass |
| Highlighted text, lavender accent | Dark | 5.93:1 | 6.51:1 | Pass |
| Active highlight, lavender accent | Dark | 4.90:1 | 5.30:1 | Pass |

### Darker warm background

Dark mode only. Every dark mode row above, measured again: 79 of 85 pass, including 69 of 75 text rows. Rows whose ratio moves by 0.05 or more:

| Element | Mode | Default | Darker warm | AA |
| --- | --- | ---: | ---: | --- |
| Body text | Dark | 9.37:1 | 10.52:1 | Pass |
| Bold | Dark | 10.96:1 | 12.30:1 | Pass |
| Secondary text | Dark | 5.87:1 | 6.55:1 | Pass |
| Faint text (h6, list markers, done tasks) | Dark | 3.22:1 | 3.60:1 | **Below** (4.5:1) |
| Blockquote | Dark | 5.87:1 | 6.55:1 | Pass |
| Link | Dark | 6.53:1 | 7.33:1 | Pass |
| Link (hover) | Dark | 7.79:1 | 8.74:1 | Pass |
| Link to a missing note (faded) | Dark | 3.37:1 | 3.64:1 | **Below** (4.5:1) |
| Tag | Dark | 4.94:1 | 5.51:1 | Pass |
| Tag (hover) | Dark | 4.91:1 | 5.41:1 | Pass |
| Highlighted text | Dark | 5.71:1 | 6.25:1 | Pass |
| Active highlight (search) | Dark | 4.63:1 | 4.99:1 | Pass |
| Heading 1 (about 27px) | Dark | 7.02:1 | 7.88:1 | Pass |
| Heading 2 | Dark | 6.78:1 | 7.61:1 | Pass |
| Heading 3 | Dark | 6.81:1 | 7.64:1 | Pass |
| Heading 4 | Dark | 9.37:1 | 10.52:1 | Pass |
| Heading 5 | Dark | 5.87:1 | 6.55:1 | Pass |
| Heading 6 | Dark | 3.22:1 | 3.60:1 | **Below** (4.5:1) |
| Inline code | Dark | 7.47:1 | 8.16:1 | Pass |
| Code block text | Dark | 9.77:1 | 10.68:1 | Pass |
| Comment | Dark | 3.80:1 | 4.14:1 | **Below** (4.5:1) |
| String | Dark | 8.05:1 | 8.80:1 | Pass |
| Function | Dark | 7.16:1 | 7.82:1 | Pass |
| Keyword | Dark | 6.74:1 | 7.36:1 | Pass |
| Property | Dark | 7.51:1 | 8.21:1 | Pass |
| Value | Dark | 6.77:1 | 7.40:1 | Pass |
| Tag | Dark | 6.87:1 | 7.51:1 | Pass |
| Important | Dark | 5.66:1 | 6.18:1 | Pass |
| Operator | Dark | 6.94:1 | 7.54:1 | Pass |
| Punctuation | Dark | 4.77:1 | 5.24:1 | Pass |
| Blue (note, info) | Dark | 4.98:1 | 5.58:1 | Pass |
| Cyan (tip, abstract) | Dark | 5.19:1 | 5.82:1 | Pass |
| Green (success) | Dark | 5.15:1 | 5.76:1 | Pass |
| Yellow (custom) | Dark | 5.87:1 | 6.56:1 | Pass |
| Orange (warning, question) | Dark | 4.77:1 | 5.32:1 | Pass |
| Red (danger, bug) | Dark | 4.09:1 | 4.55:1 | Pass |
| Purple (example) | Dark | 4.73:1 | 5.29:1 | Pass |
| Pink (custom) | Dark | 4.82:1 | 5.38:1 | Pass |
| Quote | Dark | 4.85:1 | 5.39:1 | Pass |
| File explorer | Dark | 6.58:1 | 7.18:1 | Pass |
| File explorer, active file | Dark | 8.09:1 | 9.09:1 | Pass |
| Tab | Dark | 3.60:1 | 3.95:1 | **Below** (4.5:1) |
| Active tab | Dark | 9.37:1 | 10.52:1 | Pass |
| Status bar | Dark | 3.60:1 | 3.95:1 | **Below** (4.5:1) |
| Text on accent (buttons) | Dark | 7.73:1 | 8.44:1 | Pass |
| Text on accent (hover) | Dark | 9.21:1 | 10.06:1 | Pass |
| Icons | Dark | 6.58:1 | 7.18:1 | Pass |
| Checkbox border | Dark | 3.22:1 | 3.60:1 | Pass |
| Checked box | Dark | 6.53:1 | 7.33:1 | Pass |
| Yellow (question, star, idea, key) | Dark | 7.31:1 | 8.21:1 | Pass |
| Orange (important, cons, bookmark) | Dark | 5.73:1 | 6.43:1 | Pass |
| Red (location, fire, down) | Dark | 4.78:1 | 5.37:1 | Pass |
| Green (savings, pros, up) | Dark | 6.29:1 | 7.06:1 | Pass |
| Purple (win) | Dark | 5.70:1 | 6.40:1 | Pass |
| Faint (cancelled, forwarded, scheduling) | Dark | 3.22:1 | 3.60:1 | Pass |
| Link, ochre accent | Dark | 6.53:1 | 7.33:1 | Pass |
| Link (hover), ochre accent | Dark | 7.79:1 | 8.74:1 | Pass |
| Text on accent, ochre accent | Dark | 7.73:1 | 8.44:1 | Pass |
| Text on accent (hover), ochre accent | Dark | 9.21:1 | 10.06:1 | Pass |
| Highlighted text, ochre accent | Dark | 5.71:1 | 6.25:1 | Pass |
| Active highlight, ochre accent | Dark | 4.63:1 | 4.99:1 | Pass |
| Link, blue accent | Dark | 6.78:1 | 7.61:1 | Pass |
| Link (hover), blue accent | Dark | 8.22:1 | 9.22:1 | Pass |
| Text on accent, blue accent | Dark | 8.02:1 | 8.76:1 | Pass |
| Text on accent (hover), blue accent | Dark | 9.71:1 | 10.62:1 | Pass |
| Highlighted text, blue accent | Dark | 5.59:1 | 6.17:1 | Pass |
| Active highlight, blue accent | Dark | 4.51:1 | 4.90:1 | Pass |
| Link, sage accent | Dark | 6.81:1 | 7.64:1 | Pass |
| Link (hover), sage accent | Dark | 8.24:1 | 9.25:1 | Pass |
| Text on accent, sage accent | Dark | 8.05:1 | 8.80:1 | Pass |
| Text on accent (hover), sage accent | Dark | 9.74:1 | 10.65:1 | Pass |
| Highlighted text, sage accent | Dark | 5.59:1 | 6.15:1 | Pass |
| Active highlight, sage accent | Dark | 4.51:1 | 4.89:1 | Pass |
| Link, rose accent | Dark | 6.31:1 | 7.09:1 | Pass |
| Link (hover), rose accent | Dark | 7.64:1 | 8.58:1 | Pass |
| Text on accent, rose accent | Dark | 7.47:1 | 8.16:1 | Pass |
| Text on accent (hover), rose accent | Dark | 9.04:1 | 9.88:1 | Pass |
| Highlighted text, rose accent | Dark | 5.77:1 | 6.32:1 | Pass |
| Active highlight, rose accent | Dark | 4.70:1 | 5.08:1 | Pass |
| Link, lavender accent | Dark | 5.70:1 | 6.40:1 | Pass |
| Link (hover), lavender accent | Dark | 7.22:1 | 8.11:1 | Pass |
| Text on accent, lavender accent | Dark | 6.74:1 | 7.36:1 | Pass |
| Text on accent (hover), lavender accent | Dark | 8.54:1 | 9.33:1 | Pass |
| Highlighted text, lavender accent | Dark | 5.93:1 | 6.54:1 | Pass |
| Active highlight, lavender accent | Dark | 4.90:1 | 5.32:1 | Pass |

### Higher contrast on the darker background

Dark mode only. Every dark mode row above, measured again: 85 of 85 pass, including 75 of 75 text rows. Rows whose ratio moves by 0.05 or more:

| Element | Mode | Default | Darker + HC | AA |
| --- | --- | ---: | ---: | --- |
| Body text | Dark | 9.37:1 | 10.48:1 | Pass |
| Bold | Dark | 10.96:1 | 12.25:1 | Pass |
| Secondary text | Dark | 5.87:1 | 6.56:1 | Pass |
| Faint text (h6, list markers, done tasks) | Dark | 3.22:1 | 5.15:1 | Pass |
| Blockquote | Dark | 5.87:1 | 6.56:1 | Pass |
| Link | Dark | 6.53:1 | 7.30:1 | Pass |
| Link (hover) | Dark | 7.79:1 | 8.71:1 | Pass |
| Link to a missing note (faded) | Dark | 3.37:1 | 7.30:1 | Pass |
| Tag | Dark | 4.94:1 | 5.49:1 | Pass |
| Tag (hover) | Dark | 4.91:1 | 5.39:1 | Pass |
| Highlighted text | Dark | 5.71:1 | 6.26:1 | Pass |
| Active highlight (search) | Dark | 4.63:1 | 5.01:1 | Pass |
| Heading 1 (about 27px) | Dark | 7.02:1 | 7.84:1 | Pass |
| Heading 2 | Dark | 6.78:1 | 7.58:1 | Pass |
| Heading 3 | Dark | 6.81:1 | 7.61:1 | Pass |
| Heading 4 | Dark | 9.37:1 | 10.48:1 | Pass |
| Heading 5 | Dark | 5.87:1 | 6.56:1 | Pass |
| Heading 6 | Dark | 3.22:1 | 5.15:1 | Pass |
| Inline code | Dark | 7.47:1 | 8.14:1 | Pass |
| Code block text | Dark | 9.77:1 | 10.66:1 | Pass |
| Comment | Dark | 3.80:1 | 5.94:1 | Pass |
| String | Dark | 8.05:1 | 8.78:1 | Pass |
| Function | Dark | 7.16:1 | 7.81:1 | Pass |
| Keyword | Dark | 6.74:1 | 7.35:1 | Pass |
| Property | Dark | 7.51:1 | 8.20:1 | Pass |
| Value | Dark | 6.77:1 | 7.38:1 | Pass |
| Tag | Dark | 6.87:1 | 7.49:1 | Pass |
| Important | Dark | 5.66:1 | 7.11:1 | Pass |
| Operator | Dark | 6.94:1 | 7.57:1 | Pass |
| Punctuation | Dark | 4.77:1 | 5.20:1 | Pass |
| Blue (note, info) | Dark | 4.98:1 | 5.55:1 | Pass |
| Cyan (tip, abstract) | Dark | 5.19:1 | 5.79:1 | Pass |
| Green (success) | Dark | 5.15:1 | 5.74:1 | Pass |
| Yellow (custom) | Dark | 5.87:1 | 6.55:1 | Pass |
| Orange (warning, question) | Dark | 4.77:1 | 5.31:1 | Pass |
| Red (danger, bug) | Dark | 4.09:1 | 5.15:1 | Pass |
| Purple (example) | Dark | 4.73:1 | 5.27:1 | Pass |
| Pink (custom) | Dark | 4.82:1 | 5.37:1 | Pass |
| Quote | Dark | 4.85:1 | 5.40:1 | Pass |
| File explorer | Dark | 6.58:1 | 7.22:1 | Pass |
| File explorer, active file | Dark | 8.09:1 | 9.14:1 | Pass |
| Tab | Dark | 3.60:1 | 5.67:1 | Pass |
| Active tab | Dark | 9.37:1 | 10.48:1 | Pass |
| Status bar | Dark | 3.60:1 | 5.67:1 | Pass |
| Text on accent (buttons) | Dark | 7.73:1 | 8.43:1 | Pass |
| Text on accent (hover) | Dark | 9.21:1 | 10.05:1 | Pass |
| Icons | Dark | 6.58:1 | 7.22:1 | Pass |
| Checkbox border | Dark | 3.22:1 | 5.15:1 | Pass |
| Checked box | Dark | 6.53:1 | 7.30:1 | Pass |
| Yellow (question, star, idea, key) | Dark | 7.31:1 | 8.17:1 | Pass |
| Orange (important, cons, bookmark) | Dark | 5.73:1 | 6.40:1 | Pass |
| Red (location, fire, down) | Dark | 4.78:1 | 6.16:1 | Pass |
| Green (savings, pros, up) | Dark | 6.29:1 | 7.03:1 | Pass |
| Purple (win) | Dark | 5.70:1 | 6.37:1 | Pass |
| Faint (cancelled, forwarded, scheduling) | Dark | 3.22:1 | 5.15:1 | Pass |
| Link, ochre accent | Dark | 6.53:1 | 7.30:1 | Pass |
| Link (hover), ochre accent | Dark | 7.79:1 | 8.71:1 | Pass |
| Text on accent, ochre accent | Dark | 7.73:1 | 8.43:1 | Pass |
| Text on accent (hover), ochre accent | Dark | 9.21:1 | 10.05:1 | Pass |
| Highlighted text, ochre accent | Dark | 5.71:1 | 6.26:1 | Pass |
| Active highlight, ochre accent | Dark | 4.63:1 | 5.01:1 | Pass |
| Link, blue accent | Dark | 6.78:1 | 7.58:1 | Pass |
| Link (hover), blue accent | Dark | 8.22:1 | 9.18:1 | Pass |
| Text on accent, blue accent | Dark | 8.02:1 | 8.75:1 | Pass |
| Text on accent (hover), blue accent | Dark | 9.71:1 | 10.60:1 | Pass |
| Highlighted text, blue accent | Dark | 5.59:1 | 6.13:1 | Pass |
| Active highlight, blue accent | Dark | 4.51:1 | 4.88:1 | Pass |
| Link, sage accent | Dark | 6.81:1 | 7.61:1 | Pass |
| Link (hover), sage accent | Dark | 8.24:1 | 9.21:1 | Pass |
| Text on accent, sage accent | Dark | 8.05:1 | 8.78:1 | Pass |
| Text on accent (hover), sage accent | Dark | 9.74:1 | 10.63:1 | Pass |
| Highlighted text, sage accent | Dark | 5.59:1 | 6.13:1 | Pass |
| Active highlight, sage accent | Dark | 4.51:1 | 4.88:1 | Pass |
| Link, rose accent | Dark | 6.31:1 | 7.06:1 | Pass |
| Link (hover), rose accent | Dark | 7.64:1 | 8.54:1 | Pass |
| Text on accent, rose accent | Dark | 7.47:1 | 8.14:1 | Pass |
| Text on accent (hover), rose accent | Dark | 9.04:1 | 9.86:1 | Pass |
| Highlighted text, rose accent | Dark | 5.77:1 | 6.33:1 | Pass |
| Active highlight, rose accent | Dark | 4.70:1 | 5.09:1 | Pass |
| Link, lavender accent | Dark | 5.70:1 | 6.37:1 | Pass |
| Link (hover), lavender accent | Dark | 7.22:1 | 8.07:1 | Pass |
| Text on accent, lavender accent | Dark | 6.74:1 | 7.35:1 | Pass |
| Text on accent (hover), lavender accent | Dark | 8.54:1 | 9.32:1 | Pass |
| Highlighted text, lavender accent | Dark | 5.93:1 | 6.51:1 | Pass |
| Active highlight, lavender accent | Dark | 4.90:1 | 5.30:1 | Pass |

### Higher contrast on the darker warm background

Dark mode only. Every dark mode row above, measured again: 85 of 85 pass, including 75 of 75 text rows. Rows whose ratio moves by 0.05 or more:

| Element | Mode | Default | Darker warm + HC | AA |
| --- | --- | ---: | ---: | --- |
| Body text | Dark | 9.37:1 | 10.52:1 | Pass |
| Bold | Dark | 10.96:1 | 12.30:1 | Pass |
| Secondary text | Dark | 5.87:1 | 6.55:1 | Pass |
| Faint text (h6, list markers, done tasks) | Dark | 3.22:1 | 5.17:1 | Pass |
| Blockquote | Dark | 5.87:1 | 6.55:1 | Pass |
| Link | Dark | 6.53:1 | 7.33:1 | Pass |
| Link (hover) | Dark | 7.79:1 | 8.74:1 | Pass |
| Link to a missing note (faded) | Dark | 3.37:1 | 7.33:1 | Pass |
| Tag | Dark | 4.94:1 | 5.51:1 | Pass |
| Tag (hover) | Dark | 4.91:1 | 5.41:1 | Pass |
| Highlighted text | Dark | 5.71:1 | 6.25:1 | Pass |
| Active highlight (search) | Dark | 4.63:1 | 4.99:1 | Pass |
| Heading 1 (about 27px) | Dark | 7.02:1 | 7.88:1 | Pass |
| Heading 2 | Dark | 6.78:1 | 7.61:1 | Pass |
| Heading 3 | Dark | 6.81:1 | 7.64:1 | Pass |
| Heading 4 | Dark | 9.37:1 | 10.52:1 | Pass |
| Heading 5 | Dark | 5.87:1 | 6.55:1 | Pass |
| Heading 6 | Dark | 3.22:1 | 5.17:1 | Pass |
| Inline code | Dark | 7.47:1 | 8.16:1 | Pass |
| Code block text | Dark | 9.77:1 | 10.68:1 | Pass |
| Comment | Dark | 3.80:1 | 5.96:1 | Pass |
| String | Dark | 8.05:1 | 8.80:1 | Pass |
| Function | Dark | 7.16:1 | 7.82:1 | Pass |
| Keyword | Dark | 6.74:1 | 7.36:1 | Pass |
| Property | Dark | 7.51:1 | 8.21:1 | Pass |
| Value | Dark | 6.77:1 | 7.40:1 | Pass |
| Tag | Dark | 6.87:1 | 7.51:1 | Pass |
| Important | Dark | 5.66:1 | 7.13:1 | Pass |
| Operator | Dark | 6.94:1 | 7.54:1 | Pass |
| Punctuation | Dark | 4.77:1 | 5.24:1 | Pass |
| Blue (note, info) | Dark | 4.98:1 | 5.58:1 | Pass |
| Cyan (tip, abstract) | Dark | 5.19:1 | 5.82:1 | Pass |
| Green (success) | Dark | 5.15:1 | 5.76:1 | Pass |
| Yellow (custom) | Dark | 5.87:1 | 6.56:1 | Pass |
| Orange (warning, question) | Dark | 4.77:1 | 5.32:1 | Pass |
| Red (danger, bug) | Dark | 4.09:1 | 5.16:1 | Pass |
| Purple (example) | Dark | 4.73:1 | 5.29:1 | Pass |
| Pink (custom) | Dark | 4.82:1 | 5.38:1 | Pass |
| Quote | Dark | 4.85:1 | 5.39:1 | Pass |
| File explorer | Dark | 6.58:1 | 7.18:1 | Pass |
| File explorer, active file | Dark | 8.09:1 | 9.09:1 | Pass |
| Tab | Dark | 3.60:1 | 5.67:1 | Pass |
| Active tab | Dark | 9.37:1 | 10.52:1 | Pass |
| Status bar | Dark | 3.60:1 | 5.67:1 | Pass |
| Text on accent (buttons) | Dark | 7.73:1 | 8.44:1 | Pass |
| Text on accent (hover) | Dark | 9.21:1 | 10.06:1 | Pass |
| Icons | Dark | 6.58:1 | 7.18:1 | Pass |
| Checkbox border | Dark | 3.22:1 | 5.17:1 | Pass |
| Checked box | Dark | 6.53:1 | 7.33:1 | Pass |
| Yellow (question, star, idea, key) | Dark | 7.31:1 | 8.21:1 | Pass |
| Orange (important, cons, bookmark) | Dark | 5.73:1 | 6.43:1 | Pass |
| Red (location, fire, down) | Dark | 4.78:1 | 6.19:1 | Pass |
| Green (savings, pros, up) | Dark | 6.29:1 | 7.06:1 | Pass |
| Purple (win) | Dark | 5.70:1 | 6.40:1 | Pass |
| Faint (cancelled, forwarded, scheduling) | Dark | 3.22:1 | 5.17:1 | Pass |
| Link, ochre accent | Dark | 6.53:1 | 7.33:1 | Pass |
| Link (hover), ochre accent | Dark | 7.79:1 | 8.74:1 | Pass |
| Text on accent, ochre accent | Dark | 7.73:1 | 8.44:1 | Pass |
| Text on accent (hover), ochre accent | Dark | 9.21:1 | 10.06:1 | Pass |
| Highlighted text, ochre accent | Dark | 5.71:1 | 6.25:1 | Pass |
| Active highlight, ochre accent | Dark | 4.63:1 | 4.99:1 | Pass |
| Link, blue accent | Dark | 6.78:1 | 7.61:1 | Pass |
| Link (hover), blue accent | Dark | 8.22:1 | 9.22:1 | Pass |
| Text on accent, blue accent | Dark | 8.02:1 | 8.76:1 | Pass |
| Text on accent (hover), blue accent | Dark | 9.71:1 | 10.62:1 | Pass |
| Highlighted text, blue accent | Dark | 5.59:1 | 6.17:1 | Pass |
| Active highlight, blue accent | Dark | 4.51:1 | 4.90:1 | Pass |
| Link, sage accent | Dark | 6.81:1 | 7.64:1 | Pass |
| Link (hover), sage accent | Dark | 8.24:1 | 9.25:1 | Pass |
| Text on accent, sage accent | Dark | 8.05:1 | 8.80:1 | Pass |
| Text on accent (hover), sage accent | Dark | 9.74:1 | 10.65:1 | Pass |
| Highlighted text, sage accent | Dark | 5.59:1 | 6.15:1 | Pass |
| Active highlight, sage accent | Dark | 4.51:1 | 4.89:1 | Pass |
| Link, rose accent | Dark | 6.31:1 | 7.09:1 | Pass |
| Link (hover), rose accent | Dark | 7.64:1 | 8.58:1 | Pass |
| Text on accent, rose accent | Dark | 7.47:1 | 8.16:1 | Pass |
| Text on accent (hover), rose accent | Dark | 9.04:1 | 9.88:1 | Pass |
| Highlighted text, rose accent | Dark | 5.77:1 | 6.32:1 | Pass |
| Active highlight, rose accent | Dark | 4.70:1 | 5.08:1 | Pass |
| Link, lavender accent | Dark | 5.70:1 | 6.40:1 | Pass |
| Link (hover), lavender accent | Dark | 7.22:1 | 8.11:1 | Pass |
| Text on accent, lavender accent | Dark | 6.74:1 | 7.36:1 | Pass |
| Text on accent (hover), lavender accent | Dark | 8.54:1 | 9.33:1 | Pass |
| Highlighted text, lavender accent | Dark | 5.93:1 | 6.54:1 | Pass |
| Active highlight, lavender accent | Dark | 4.90:1 | 5.32:1 | Pass |
