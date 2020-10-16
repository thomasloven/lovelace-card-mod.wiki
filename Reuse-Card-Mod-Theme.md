Card mod themes can be written once, such as with a compact header configuration, and called in the themes you want. To do this, add "card-mod-theme" to your original theme and point the value to the compact header theme.

### Short Example:
#### Original Theme:
```
midnight:
  card-mod-theme: compact-header_1          #Add this line
  
  accent-color: "#E45E65"
  card-background-color: "var(--primary-background-color)"
  dark-primary-color: "var(--accent-color)"
  disabled-text-color: "#7F848E"
  divider-color: "rgba(0, 0, 0, .12)"
  google-blue-500: "#4285f4"
```
#### Reusable card mod theme:
```
compact-header_1:                           #Use this name in card-mod-theme
    card-mod-root-yaml: |
  
      ha-app-layout$: |
          /* This corrects top padding for the view. */
          #contentContainer {
            padding-top: 48px !important;
          }
```