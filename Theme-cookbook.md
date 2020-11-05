Note: If you mix a non-`-yaml` chunk with a `-yaml` chunk, substitute like this:
### First section
```yaml
  card-mod-root: |
    app-toolbar {
      display: none;
    }
```
### Second section
```yaml
  card-mod-root-yaml: |
    paper-tabs$: |
      .not-visible {
        display: none;
      }
```
### Mixed
```yaml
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
no-top-header:
  card-mod-theme: no-top-header

  card-mod-root: |
    app-toolbar {
      display: none;
    }
```

With only one view

![image](https://user-images.githubusercontent.com/1299821/95455298-f0256580-096d-11eb-9866-2f8f4ba42d9c.png)

With multiple views

![image](https://user-images.githubusercontent.com/1299821/95455284-e865c100-096d-11eb-91c6-d048664e4514.png)


## Remove the header fully

```yaml
no-header:
  card-mod-theme: no-header

  card-mod-root: |
    app-header {
      display: none;
    }
```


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

## Put a custom secondary-info text in entities that have a battery
```yaml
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
```yaml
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
```yaml
one-column:
  card-mod-theme: one-column
  card-mod-view: |
    "hui-masonry-view$#columns" {
      flex-direction: column !important;
      margin: 0 auto;
      max-width: 500px;
    }
```

## Compact/Custom header

Card-mod themes can be used to replace much of the functionality that was previously available in the now defunct [custom-header](https://maykar.github.io/custom-header/#configuration/main). Here are a few examples. Others are possible if you find the right CSS properties to tamper with. Hopefully these examples serve as a starting point..

This example gets rid of the <img width="20" alt="image" src="https://user-images.githubusercontent.com/7644023/98288975-d21c4680-1fa7-11eb-9565-9a2d4c42d69b.png"> menu button on the left when viewing on mobile (you can still swipe from the left to open the sidebar), and the title text. 

```
  card-mod-theme: "NAME_OF_YOUR_THEME_HERE"
  card-mod-root-yaml: |
    .: |
      ha-menu-button {
        display: none !important;
      }
```
in Custom Header, you would have done this like (compact mode being default behavior built in now in v.117 of Home Assistant)
```
custom_header:
  compact_mode: true
  config:
    menu_hide: true
```

This example changes the <img width="20" alt="image" src="https://user-images.githubusercontent.com/7644023/98286011-a008e580-1fa3-11eb-8de9-d784828410e6.png"> overflow menu with a clock while keeping the menu functional. You must have the [time and date](https://www.home-assistant.io/integrations/time_date/) integration enabled and a sensor called ```sensor.time``` enabled for this to work. This is analagous to the feature from custom header

```yaml
  card-mod-theme: "NAME_OF_YOUR_THEME_HERE"
  card-mod-root-yaml: |
    .: |
    mwc-icon-button[slot="trigger"] > ha-svg-icon {
      display: none;
    }

    mwc-icon-button[slot="trigger"]::after {
      font-size: 22px;
      height: 20px; 
      width: 100px;
      margin-left: 0px;
      margin-right: 0px;
      content: "{{ states('sensor.time') }}";
      position: absolute;
      top: 14px;
      right: 0px;
    }
```

In custom header, doing the same thing would have looked like this
```yaml
        button_text:
          menu: 'menu'
          options: '{{ dayNameShort }}, {{ dayNum }} {{ monthNameShort }}       {{ hours24LZ }}:{{ minutesLZ }}'
```

If we want, we can also make the clock conditional to a specific user. In this example we will replace the overflow menu with a clock only for the 'kiosk' user. The template conditional statement ```{% if user == 'USERNAME' %}```can be used to make conditional formatting for different elements of your theme specific to the logged in user.

```yaml
  card-mod-theme: "NAME_OF_YOUR_THEME_HERE"
  card-mod-root-yaml: |
    .: |
      {% if user == 'kiosk' %}

      mwc-icon-button[slot="trigger"] > ha-svg-icon {
        display: none;
      }

      mwc-icon-button[slot="trigger"]::after {
        font-size: 22px;
        height: 20px; 
        width: 100px;
        margin-left: 0px;
        margin-right: 0px;
        content: "{{ states('sensor.time') }}";
        position: absolute;
        top: 14px;
        right: 0px;
      }
      {% endif %}
```

This conditional styling by user is similar to the custom header config
```
    - conditions:
        user: kiosk
```

This example does some changes that are applied specifically to a mobile device that's in portrait orientation. It removes the overflow menu and makes the chevrons only appear when needed.

```
  card-mod-theme: "NAME_OF_YOUR_THEME_HERE"
  card-mod-root-yaml: |
    .: |
      /* This hides the help button, menu button and title */
      ha-menu-button {
        display: none !important;
      }

      @media (orientation: portrait) {
        a.menu-link[target="_blank"], ha-button-menu, [main-title] {
          display: none;
        }
        paper-icon-button[icon="paper-tabs:chevron-right"] {
          display: none;
        }
        paper-icon-button[icon="paper-tabs:chevron-left"] {
          display: none;
        }
      }
```

This would have been similar to (but not exactly the same as) a custom header config of:
```
    - conditions:
        template: "{{ 'iPhone' in userAgent or 'iOS' in userAgent }}"
      config:
        menu_hide: true
        options_hide: true
        chevrons: false
```

Below is an example of using many different of the custom header type features to create a header that is on the bottom of the screen with changes in colors and removing items like the title and some buttons.  ⚠️ This is advanced, make sure you fully understand it before modifying it. Also, this chunk is based off of a [card-mod theme](https://github.com/KTibow/lovelace-light-soft-ui-theme/blob/main/theme.yaml), <s>and this chunk might not be regularly updated</s> For some reason now it's more frequently updated? Maybe more people [scream at me](https://community.home-assistant.io/t/card-mod-super-charge-your-themes/212176/467?u=ktibow) in the card-mod thread than in the other thread.
This supports uncommenting various items to do stuff like moving it to the bottom. Scream at @KTibow over there if you want more functionality.
*that was sarcastic*
```yaml
compact-header:
  card-mod-theme: compact-header
  header-height: 48px # Change this to 0px for header on the bottom. You're 1/3 there.
  card-mod-root-yaml: |
    paper-tabs$: |
      /* Uncomment this for header on the bottom. You're 2/3 there.
      #selectionBar {
        bottom: unset !important;
      }
      */
    .: |
      /* This moves the header up. */
      app-header {
        transform: translate3d(0px, -48px, 0px);
      }
      /* Let's change the background. */
      app-header, app-toolbar {
        background: var(--primary-background-color) !important;
        color: var(--primary-text-color) !important;
      }
      /* We're still going to need a way to see that we're in edit mode. */
      app-header.edit-mode {
        padding-bottom: calc(var(--ha-card-border-width, 2px) * 2);
        border-bottom: var(--ha-card-border-width, 2px) solid var(--primary-color);
      }
      /* This changes the color of the currently selected tab. */
      ha-tabs {
        --paper-tabs-selection-bar-color: var(--primary-color) !important;
      }
      paper-tab[aria-selected=true] {
        color: var(--primary-color) !important;
      }
      /* This hides the help button. */
      a.menu-link[target="_blank"] {
        display: none;
      }
      /* This makes the plus color the same as the background. */
      #add-view {
        color: var(--primary-background-color);
      }
      /* This hides the title. */
      [main-title] {
        display: none;
      }
      /* This hides the app-toolbar in edit mode. */
      app-toolbar.edit-mode {
        height: 0;
      }
      /* This moves the edit mode buttons back in. */
      app-toolbar.edit-mode > mwc-icon-button {
        position: absolute;
        left: 0;
        top: 0;
        z-index: 1;
      }
      app-toolbar.edit-mode > ha-button-menu {
        position: absolute;
        right: 0;
        top: 0;
        z-index: 1;
      }
      /* This adds a bit more padding, mainly for unused entities. */
      app-header.edit-mode > div {
        padding-left: 5px;
      }
      /* Uncomment this for header on the bottom. You're 3/3 there.
      app-header {
        top: calc(100vh - 60px) !important;
        bottom: 0 !important;
        transform: unset !important;
      }
      */
```
With only one view:  
![image](https://user-images.githubusercontent.com/10727862/95508102-55c22380-0967-11eb-8b2e-dec8b922ce20.png)  
With multiple views:
![image](https://user-images.githubusercontent.com/10727862/95508175-712d2e80-0967-11eb-9511-2ecb6ba486d9.png)
In edit mode:
![image](https://user-images.githubusercontent.com/10727862/96283867-a9e58d00-0f91-11eb-9baa-f943f2530157.png)


**Other components that can replace some of custom header's functionality**

Here are a few other things that can help recreate functionality from custom header.

First, [Version .117 of Home Assistant](https://www.home-assistant.io/blog/2020/10/28/release-117/#compact-header) makes the compact header without a title that made custom header famous the standard default behavior. So if you haven't already, you should upgrade.

The ```hide_tabs``` functionality of Custom Header is now also standard in homeassistant with the ```visible:``` option found in the [dashboard configuration](https://www.home-assistant.io/lovelace/dashboards-and-views/#visible) of your lovelace dashboards.

If you want to hide the header or sidebar completely, the creator of Custom Header is still supporting his [Kiosk Mode](https://github.com/maykar/kiosk-mode) addon.


