Note: If you mix a non-`-yaml` chunk with a `-yaml` chunk, substitute like this:
### First section
```
  card-mod-root: |
    app-toolbar {
      display: none;
    }
```
### Second section
```
  card-mod-root-yaml: |
    paper-tabs$: |
      .not-visible {
        display: none;
      }
```
### Mixed
```
  card-mod-root-yaml: |
    paper-tabs$: |
      .not-visible {
        display: none;
      }
    .: |
      app-toolbar {
        display: none;
      }
```
## Remove top part of header

```yaml
no-header:
  card-mod-theme: no-header

  card-mod-root: |
    app-toolbar {
      display: none;
    }
```

With only one view

![image](https://user-images.githubusercontent.com/1299821/95455298-f0256580-096d-11eb-9866-2f8f4ba42d9c.png)

With multiple views

![image](https://user-images.githubusercontent.com/1299821/95455284-e865c100-096d-11eb-91c6-d048664e4514.png)


## Make header transparent and add background to everything

```yaml
transparent-header:
  card-mod-theme: transparent-header
  card-mod-root: |
    ha-app-layout {
      background: url("https://encrypted-tbn0.gstatic.com/images?q=tbn%3AANd9GcTR-Hllcy5CR5U90nMlW8bZA_VM7w4VlP2lZg&usqp=CAU");
    }
    app-header {
      background: rgba(0,0,0,0.5) !important;
    }
    app-toolbar {
      background: none !important;
    }
```

![image](https://user-images.githubusercontent.com/1299821/95466627-d3dcf500-097c-11eb-95f3-30c687a9b462.png)

Note: `app-header` and `app-toolbar` overlap, so if you make both of them transparent, things will look weird. Better to make one have no background.
Note2: the `--lovelace-background` variable applies a background to the view, but the header is outside of the view, so you can't use that to get a background behind it - unless you also move it 🤔 

## Remove unused space when chevrons are not needed in header
```yaml
tabs-to-edge:
  card-mod-theme: tabs-to-edge
  card-mod-root-yaml: |
    paper-tabs$: |
      .not-visible {
        display: none;
      }
```
![image](https://user-images.githubusercontent.com/1299821/95467478-cbd18500-097d-11eb-9187-ff6ec2b0f837.png)


## Display battery level in background of entities with `battery` or `battery_level` attributes
```yaml
battery-rows:
  card-mod-theme: battery-rows

  card-mod-row: |
    :host {
      display: block;
      {% set battery = state_attr(config.entity, 'battery') or state_attr(config.entity, 'battery_level') %}
      {% if battery %}
        background: linear-gradient(to right, rgba(0,255,0,0.5), {{battery}}%, white {{battery}}%);
      {% endif %}
    }
```

![image](https://user-images.githubusercontent.com/1299821/95456406-902fbe80-096f-11eb-91ee-aa222171b8b3.png)

## Put a custom secodary-info text in entities that have a battery
```
custom-secondary:
  card-mod-theme: custom-secondary
  card-mod-row-yaml: |
    hui-generic-entity-row$: |
      {% set battery = state_attr(config.entity, 'battery') or state_attr(config.entity, 'battery_level') %}
      {% if battery %}
        .info.text-content::after {
          content: "{{battery}}%";
          display: block;
          color: var(--secondary-text-color);
        }
      {% endif %}
```
![image](https://user-images.githubusercontent.com/1299821/95458066-ff0e1700-0971-11eb-850a-c3a0505177f5.png)

`.info.text-content` will select only rows that don't already have a secondary-info row.
## Make fans spin while on
```
fan-spinning:
  card-mod-theme: fan-spinning
  card-mod-card: |
    @keyframes spin {
      0% {
        transform: rotate(0deg);
      }
      100% {
        transform: rotate(359deg);
      }
    }
    ha-icon[data-domain="fan"][data-state="on"] {
      animation: spin 4s infinite linear;
    }
  card-mod-row-yaml: |
    "*:first-child$": |
      @keyframes spin {
        0% {
          transform: rotate(0deg);
        }
        100% {
          transform: rotate(359deg);
        }
      }
      state-badge {
        {% if config.entity.startswith('fan.') and is_state(config.entity, 'on') %}
          animation: spin 4s infinite linear;
        {% endif %}
      }
```
## Force one column for cards
```
one-column:
  card-mod-theme: one-column
  card-mod-view: |
    "hui-masonry-view$#columns" {
      flex-direction: column !important;
      margin: 0 auto;
      max-width: 500px;
    }
```

## Compact header
⚠️ This is advanced, make sure you fully understand it before modifying it. Also, this chunk is based off of a [card-mod theme](https://github.com/KTibow/lovelace-light-soft-ui-theme/blob/main/theme.yaml), and this chunk might not be regularly updated.
This supports uncommenting various items to do stuff like moving it to the bottom, or hiding the overflow menu.
```
compact-header:
  card-mod-theme: compact-header
  card-mod-root-yaml: |
    paper-tabs$: |
      .not-visible {
        display: none;
      }
      /*Uncomment this if you want the header on the bottom
      #selectionBar {
        bottom: unset !important;
      }*/
    ha-app-layout$: |
      #contentContainer {
        padding-top: 48px !important; /*Change this to 0px if you want the header on the bottom*/
      }
    ha-button-menu$mwc-menu$mwc-menu-surface$: |
      .mdc-menu-surface {
        margin: 10px;
        box-shadow: var(--ha-card-box-shadow, 0px 2px 1px -1px rgba(0, 0, 0, 0.2), 0px 1px 1px 0px rgba(0, 0, 0, 0.14), 0px 1px 3px 0px rgba(0, 0, 0, 0.12));
      }
    .: |
      app-toolbar {
        height: 0;
      }
      .edit-mode, app-header, app-toolbar {
        background-color: var(--primary-background-color) !important;
        color: var(--primary-text-color) !important;
      }
      /*Uncomment this if you want the header on the bottom
      app-header {
        top: calc(100vh - 60px) !important;
        bottom: 60px;
        position: absolute;
      }
      */
      app-header.edit-mode {
        border-bottom: 2px var(--primary-color) solid;
        padding-bottom: 10px;
      }
      app-header[shadow] > ::before {
        box-shadow: inset 0px 5px 6px -3px rgba(0, 0, 0, 0.3);
      }
      #add-view ha-svg-icon {
        background-color: var(--primary-color) !important;
        color: #EEE !important;
        border-radius: 5px !important;
      }
      .edit-icon {
        color: var(--primary-color) !important;
      }
      mwc-icon-button[label="Start conversation"] {
        top: 0;
        right: calc(48px * 1);
        z-index: 2;
        position: absolute;
      }
      mwc-icon-button[title="Help"] {
        top: 0;
        right: calc(48px * 2);
        position: absolute;
        z-index: 2;
      }
      mwc-icon-button[title="Close"] {
        top: 0;
        left: 0;
        position: absolute;
        z-index: 2;
      }
      mwc-icon-button#add-view {
        position: fixed;
        right: calc(48px * 1);
      }
      ha-button-menu {
        top: 0;
        right: 0;
        z-index: 2;
        margin-left: 5px;
        position: absolute;
        /*Uncomment this out to hide the overflow menu
        display: none;
        */
      }
      app-toolbar > [main-title] {
        display: none;
      }
      menu-button[style="visibility: hidden;"] {
        display: none;
      }
      ha-menu-button {
        z-index: 2;
        top: 24px;
      }
      paper-tabs {
        --paper-tabs-selection-bar-color: var(--primary-color) !important;
        margin-left: 48px !important;
      }
      app-toolbar:not(.edit-mode) > div > paper-tabs {
        margin-left: 6px !important;
      }
      paper-tab[aria-selected="true"] > ha-icon {
        color: var(--primary-color) !important;
      }
      paper-tab[aria-selected="true"] {
        color: var(--primary-color) !important;
      }
      @media (orientation: portrait) {
        paper-tabs {
          margin-left: 5px !important;
          margin-right: 48px !important;
        }
        ch-header > paper-tabs {
          margin-left: 10px !important;
          margin-right: 10px !important;
        }
        mwc-icon-button[label="Start conversation"] {
          display: none !important;
        }
        ha-menu-button {
          display: none !important;
        }
      }
      ch-header > ha-button-menu {
        top: unset;
      }
      ch-header > ha-menu-button,
      app-toolbar.edit-mode > ha-menu-button {
        top: unset;
        margin-left: unset;
      }
      ch-header > paper-tabs,
      app-header.edit-mode > paper-tabs {
        margin-left: 0;
      }
      app-toolbar a {
        color: var(--primary-text-color) !important;
      }
```
With only one view:  
![image](https://user-images.githubusercontent.com/10727862/95508102-55c22380-0967-11eb-8b2e-dec8b922ce20.png)  
With multiple views:
![image](https://user-images.githubusercontent.com/10727862/95508175-712d2e80-0967-11eb-9511-2ecb6ba486d9.png)
In edit mode:
![image](https://user-images.githubusercontent.com/10727862/95508238-84d89500-0967-11eb-8c1a-8c478e46a707.png)